# Alerts and Anomaly Detection

Production systems require automated mechanisms to detect when something is wrong and notify the right people. This document covers alerting strategies, the Isolation Forest algorithm for unsupervised anomaly detection, Uber's Argos alert system, LinkedIn's ThirdEye platform, and classical statistical methods — all commonly tested in system design and ML system design interviews.

---

## Alerting Strategies

### Why Alerting Is Hard

A poorly designed alerting system creates more problems than it solves:
- **Too many alerts:** Engineers ignore them ("alert fatigue") — the boy-who-cried-wolf effect
- **Too few alerts:** Real incidents go unnoticed until customers complain
- **Wrong oncall:** Alert goes to team A when team B owns the affected component
- **No actionability:** Alert fires but there's no runbook or clear action — engineers are confused

**Golden rule:** Every alert should be actionable. If you can't say what to do when an alert fires, it shouldn't be an alert — it should be a dashboard panel.

### Threshold-Based Alerting

The simplest form: fire when a metric exceeds a fixed threshold.

**Examples:**
- `error_rate > 1%`
- `p99_latency > 500ms for 5 consecutive minutes`
- `cpu_usage > 90% for 10 minutes`
- `disk_free < 10%`

**Prometheus alerting rule:**
```yaml
groups:
  - name: api_alerts
    rules:
      - alert: HighErrorRate
        expr: |
          rate(http_requests_total{status=~"5.."}[5m])
          / rate(http_requests_total[5m]) > 0.01
        for: 5m
        labels:
          severity: critical
          team: backend
        annotations:
          summary: "High error rate on {{ $labels.service }}"
          description: "Error rate is {{ $value | humanizePercentage }} for the last 5 minutes"
          runbook: "https://wiki/runbooks/high-error-rate"
```

**`for` clause:** Prevents flapping — the condition must be true for 5 continuous minutes before the alert fires. Without this, a brief 30-second spike would trigger a page.

**Limitations of threshold-based:**
- Requires knowing the right threshold in advance
- Seasonal variation: `db_connections > 1000` might be normal at peak hours but alarming at 3 AM
- New services: thresholds must be manually set and updated as traffic grows
- Doesn't capture "unusual for this service/time" patterns

### Anomaly-Based Alerting

Instead of fixed thresholds, compare current value against a learned baseline.

**Approaches:**

1. **Relative thresholds:** Alert if current value > X% deviation from the same time last week
   - E.g., `error_count > 2x same_hour_last_week`
   - Simple and interpretable
   - Fails if last week also had an incident

2. **Forecasting-based:** Train a model (ARIMA, Holt-Winters, Prophet) on historical data, alert on deviation from forecast
   - Handles seasonality and trends automatically
   - Requires sufficient historical data to train

3. **Statistical control charts:** Alert when value exceeds mean ± 3σ (3-sigma rule)
   - Works well for stationary metrics
   - Requires recalibrating as the baseline shifts

4. **ML-based:** Isolation Forest, autoencoders, LSTM-based anomaly detection

### Composite / Multi-Signal Alerts

Combine multiple signals to reduce false positives.

**Example:** Alert only when ALL of these are true simultaneously:
- Error rate > 2%
- P99 latency > 2 seconds
- At least 100 requests in the last minute (prevents alerting on low-traffic periods)

**Prometheus composite rule:**
```yaml
- alert: ServiceDegraded
  expr: |
    (
      rate(http_requests_total{status=~"5.."}[5m])
      / rate(http_requests_total[5m]) > 0.02
    )
    AND
    (
      histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 2
    )
    AND
    (
      rate(http_requests_total[5m]) > 100/60
    )
```

### Alert Fatigue

Alert fatigue is when oncall engineers receive so many alerts that they start ignoring them, missing real incidents.

**Causes:**
- Thresholds set too low or not adjusted for traffic growth
- Alerts that auto-resolve without human action (transient spikes)
- Duplicate alerts for the same root cause (symptom storms)
- Alerts with no clear action

**Solutions:**
1. **Alert on symptoms, not causes:** Alert on `user_facing_error_rate_high`, not `cpu_usage_high`
2. **Alert deduplication:** Group related alerts into a single notification
3. **Alert inhibition:** If `cluster_down` fires, inhibit all downstream service alerts
4. **Alert silencing:** Scheduled silences during maintenance windows
5. **SLO-based alerting:** Alert only when you're burning your error budget faster than sustainable

**Alertmanager (Prometheus):** Handles routing, deduplication, inhibition, silencing:
```yaml
route:
  group_by: [alertname, cluster, service]
  group_wait: 30s        # Wait to group alerts before sending
  group_interval: 5m     # Wait before re-sending for same group
  repeat_interval: 12h   # Resend if still firing after 12h

inhibit_rules:
  - source_match:
      severity: critical
      alertname: ClusterDown
    target_match:
      severity: warning
    equal: [cluster]
```

---

## Isolation Forest Algorithm

### Concept

Isolation Forest is an **unsupervised** anomaly detection algorithm (no labeled anomaly data required). It was proposed by Liu et al. (2008) and is particularly effective for high-dimensional data.

**Core insight:** Anomalies are few and different. They are "isolated" more easily than normal points. In other words, you need fewer splits in a random decision tree to isolate an anomaly than to isolate a normal point.

### How It Works

1. **Build isolation trees:**
   - Randomly select a feature
   - Randomly select a split value between the feature's min and max
   - Recurse on each partition
   - Stop when the point is isolated (leaf node) or max tree depth is reached

2. **Compute anomaly score:**
   - For each data point, compute its average path length across all trees in the forest
   - Short path length → the point was easy to isolate → likely anomalous
   - Long path length → required many splits to isolate → likely normal

3. **Anomaly score formula:**
   ```
   score(x, n) = 2^(-E(h(x)) / c(n))
   ```
   Where:
   - `E(h(x))` = average path length of x across all trees
   - `c(n)` = expected path length for a BST with n samples (normalization factor)
   - Score near 1.0 → anomaly
   - Score near 0.5 → normal
   - Score near 0.0 → definitely normal

### Example

Metric: (request_rate, error_rate) for 10,000 data points.
- Normal points cluster around (500 rps, 0.5% errors)
- Anomaly: (50 rps, 15% errors) — unusual combination

An isolation tree would split on `error_rate > 5%` early on (because 99% of points have error_rate < 1%, making this a very discriminating split). The anomaly point would be isolated in 3-4 splits. Normal points take 15-20 splits.

### Hyperparameters

- **n_estimators:** Number of trees (default 100). More trees = more stable scores, diminishing returns after ~100.
- **max_samples:** Number of samples to draw for each tree (default: min(256, n_samples)). Small samples are intentional — helps isolate anomalies faster.
- **contamination:** Expected proportion of anomalies in the dataset (default 0.1 = 10%). Used to set the decision threshold.
- **max_features:** Features to use per tree (default: 1.0 = all features).

### Strengths and Weaknesses

**Strengths:**
- No labels needed (unsupervised)
- O(n log n) time complexity — scales to large datasets
- Works well in high dimensions (unlike distance-based methods like KNN)
- Handles large datasets efficiently

**Weaknesses:**
- Struggles with high-density anomalies (anomaly clusters score as normal)
- Extended Isolation Forest (2018) fixes axis-parallel cut bias in original
- Doesn't explain WHY a point is anomalous (black box)
- Requires clean historical data to learn normal behavior

---

## Uber Argos: Real-Time Alert Correlation

### Background

Uber's Argos (from their engineering blog) is a real-time alerting system designed to handle the signal-to-noise problem at Uber's scale — thousands of microservices, millions of metrics, and alert storms during incidents.

### Core Problems Argos Solves

1. **Alert storms:** A single root cause (e.g., datacenter network partition) triggers thousands of alerts. Oncall is paged 500 times in 5 minutes.
2. **Flapping alerts:** Metric oscillates around threshold, causing alert to fire and resolve repeatedly.
3. **Manual threshold management:** With 1000+ services, maintaining per-service thresholds is unsustainable.
4. **Missing root cause:** Engineers see symptoms (high latency in service X) but can't quickly identify cause (disk failure in storage Y).

### Key Features

**Real-time alert correlation:**
- Argos builds a dependency graph of services (from service mesh / call graph data)
- When multiple alerts fire simultaneously, Argos clusters them using the dependency graph
- Identifies the alert closest to the root cause (deepest in the call chain with the earliest onset)
- Suppresses downstream alerts, pages only for the root cause alert

**Adaptive thresholds:**
- Instead of static thresholds, Argos computes dynamic baselines per metric per service
- Baseline = rolling median + standard deviation over a configurable window
- Alert if value deviates by > N standard deviations from the rolling baseline
- Automatically adapts to traffic growth, diurnal patterns, day-of-week variation

**Signal-to-noise reduction:**
- Minimum duration: alert must persist for a minimum window before paging
- Minimum magnitude: deviation must exceed a minimum absolute value (prevents tiny %-changes from alerting on near-zero baseline)
- Confirmation: alert must be confirmed by multiple metric sources (e.g., both error rate and latency elevated)

**Root cause analysis:**
- Argos correlates alerts with recent deployment events (new deployment in service Z 10 minutes before alerts started)
- Correlates with infrastructure events (host failures, network issues)
- Surfaces probable cause in the alert notification: "Alert cluster likely caused by deploy of payment-service v2.3.1 at 10:15 UTC"

### Architecture

```
[Metrics Pipeline] → [Argos Detection Engine]
                              ↓
[Service Dependency Graph] → [Correlation Engine]
                              ↓
[Deployment Events]         [Alert Cluster]
[Infra Events]                ↓
                        [Root Cause Ranker]
                              ↓
                        [Notification (PagerDuty/Slack)]
```

**Detection engine:** Stateful stream processing (Flink/Kafka Streams). For each metric, maintains a sliding window of values, computes current baseline, emits anomaly events.

**Correlation engine:** Graph algorithm on the service dependency graph. Groups anomaly events that are connected in the dependency graph and temporally correlated (within a time window).

---

## LinkedIn ThirdEye: Multi-Dimensional Anomaly Detection

### Background

LinkedIn's ThirdEye is a self-service anomaly detection and root cause analysis platform. It handles LinkedIn's enormous metric volume — hundreds of thousands of time series.

### Multi-Dimensional Anomaly Detection

Many metrics have multiple dimensions (labels). A global metric might look fine while a specific dimension combination is severely impacted.

**Example:** `website_errors{country, device_type, browser}`
- Total errors: stable at 1000/min (looks fine globally)
- But: errors for `{country=US, device_type=mobile, browser=Safari}` spiked 10x
- Global metric masks the spike because Safari mobile US is 2% of traffic

ThirdEye's approach:
1. Detect an anomaly in the rollup (global) metric
2. Slice the metric by each dimension and combination
3. Identify which dimension slices explain the anomaly
4. Rank slices by "contribution to the anomaly" = (actual - expected) * slice_volume

### Contribution Analysis

**Algorithm:**
1. Compute expected baseline for each dimension slice
2. Compute "contribution score" for each slice:
   ```
   contribution = (actual_value - expected_value) / total_anomaly_magnitude
   ```
3. Rank slices by |contribution|
4. Report top-K contributing slices

**Example output:**
```
Total error spike: +800 errors/min
Top contributors:
  - country=US, device=mobile: +600 errors/min (75%)
  - country=US, device=desktop: +150 errors/min (18.75%)
  - country=EU: +50 errors/min (6.25%)

Most specific root cause: country=US, device=mobile, browser=Safari (+580 errors/min)
```

### Self-Service Dashboards

ThirdEye enables non-engineers (product managers, analysts) to:
- Create anomaly detection monitors for their metrics without writing code
- Define expected patterns (business hours, weekly seasonality)
- Receive alerts with human-readable root cause analysis
- View "why did this change?" comparisons between time periods

### Seasonality-Aware Detection

ThirdEye handles weekly and daily patterns:
- **WoW (Week-over-Week):** Compare this Monday to last Monday
- **DoD (Day-over-Day):** Compare today's 10 AM to yesterday's 10 AM
- **Moving average with seasonal decomposition:** Subtract seasonal component, alert on residual

---

## Statistical Methods for Anomaly Detection

### Z-Score

The Z-score measures how many standard deviations a value is from the mean of a reference window:

```
Z = (x - μ) / σ
```

- |Z| > 2: ~5% probability under normal distribution → moderate alert
- |Z| > 3: ~0.3% probability → strong alert

**Rolling Z-score:** Compute μ and σ over a sliding window (e.g., last 1 hour of data) to adapt to the current baseline.

**Limitations:**
- Sensitive to outliers (they inflate σ, masking future anomalies)
- Assumes normal distribution (many metrics are log-normal or heavy-tailed)
- Solution: use **modified Z-score** (with median and MAD instead of mean and std)

### Moving Average

Smooth out short-term fluctuations:

- **Simple Moving Average (SMA):** Average of last N data points. Equal weight to all.
- **Exponential Moving Average (EMA):** Recent points weighted more heavily.
  ```
  EMA(t) = α * x(t) + (1 - α) * EMA(t-1)
  ```
  α close to 1: very responsive, noisy. α close to 0: very smooth, slow to react.
- **Double/Triple Exponential Smoothing (Holt-Winters):** Handles trend (double) and seasonality (triple).

**Alert rule:** Alert when current value deviates from the moving average by > K standard deviations of the historical residuals.

### ARIMA (AutoRegressive Integrated Moving Average)

A classical time series forecasting model:
- **AR (p):** Value is a linear combination of its p previous values
- **I (d):** Differencing d times to make the series stationary
- **MA (q):** Value includes a moving average of q previous forecast errors

**ARIMA(p,d,q):** E.g., ARIMA(2,1,2) is common for stationary metrics with short-range autocorrelation.

**SARIMA:** Seasonal ARIMA — adds seasonal AR and MA terms. Useful for daily/weekly patterns.

**Use case:** Forecast the next hour's request rate. Alert if actual rate deviates > 3σ from forecast.

### Seasonal Decomposition (STL)

Decomposes a time series into:
```
Y(t) = Trend(t) + Seasonal(t) + Residual(t)
```

- **Trend:** Long-term direction (traffic growing over months)
- **Seasonal:** Recurring pattern (daily/weekly cycle)
- **Residual:** What's left after removing trend and seasonality

Anomaly detection on the **residual component** is much more effective than on the raw signal, because you've already accounted for expected variation.

**STL (Seasonal and Trend decomposition using Loess):** Robust decomposition algorithm. Facebook Prophet uses STL-like decomposition internally.

### Interquartile Range (IQR) Method

Robust to outliers:
```
IQR = Q3 - Q1
Lower fence = Q1 - 1.5 * IQR
Upper fence = Q3 + 1.5 * IQR
```
Values outside the fences are potential anomalies. 1.5x is standard; 3x for extreme outliers only.

### Choosing the Right Method

| Scenario | Recommended Method |
|----------|--------------------|
| Simple threshold with history | Rolling Z-score or IQR |
| Strong seasonality (daily/weekly) | Holt-Winters or STL decomposition |
| Complex multi-seasonal patterns | Facebook Prophet |
| Unsupervised, high-dimensional | Isolation Forest |
| Online/streaming anomaly detection | RRCF (Robust Random Cut Forest) |
| Root cause attribution | ThirdEye contribution analysis |

---

## Key Takeaways

1. **Alert on symptoms, not causes** — "user-facing error rate > 1%" is actionable; "CPU > 80%" is not. Alerts that don't correspond to user impact create alert fatigue.

2. **The `for` clause in Prometheus alerting is essential** — without minimum duration requirements, transient spikes trigger unnecessary pages. Require 5+ minutes for critical alerts.

3. **Isolation Forest isolates anomalies in fewer splits** — this insight is the key interview explanation. Short path length = easy to isolate = anomalous. No labels needed, scales to high dimensions.

4. **Uber Argos reduces alert storms through dependency graph correlation** — when a root cause triggers hundreds of downstream alerts, Argos pages oncall once for the root cause and suppresses the rest.

5. **Adaptive thresholds are critical at scale** — manually maintaining thresholds for 1000+ services is impossible. Adaptive systems learn baselines from history and adjust automatically.

6. **Multi-dimensional anomaly detection catches what global metrics miss** — a 2% traffic segment can be 100% broken without moving the global metric. Always drill down by dimensions.

7. **STL decomposition makes anomaly detection much more accurate** — by removing the seasonal component, your anomaly detector sees clean residuals instead of fighting expected daily patterns.

8. **Rolling Z-score works well for simple cases** — it's interpretable, fast, and requires no training. Use it as a baseline before investing in more complex models.

9. **Composite alerts (AND conditions) dramatically reduce false positives** — requiring multiple signals to be simultaneously anomalous means you only page when there's a real problem.

10. **Alert inhibition and grouping are as important as detection** — even perfect detection creates noise without proper routing, deduplication, and inhibition. Alertmanager's routing tree is a critical operational design.
