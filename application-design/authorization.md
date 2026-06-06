# Authorization: RBAC, ABAC, ReBAC, OAuth 2.0, JWT, and Enterprise AuthZ Design

Comprehensive reference notes on authorization patterns and models for system design interviews. Covers all major authorization paradigms from basic role-based access to Google's Zanzibar relationship model, plus OAuth 2.0, JWT, and enterprise policy-as-code design.

---

## Introduction: Authentication vs. Authorization

Before diving into models, clarify the distinction:

**Authentication (AuthN)**: Verifying *who* the user is. "Are you who you claim to be?" Mechanisms: passwords, MFA, certificates, biometrics.

**Authorization (AuthZ)**: Verifying *what* the authenticated user is allowed to do. "You are Alice — are you allowed to read this document?" Mechanisms: RBAC, ABAC, ReBAC, policies.

Both are necessary, and they are separate concerns. A system can authenticate a user perfectly and still have a broken authorization model that allows data breaches.

---

## RBAC: Role-Based Access Control

### Overview

RBAC is the most widely deployed authorization model, used in virtually every enterprise application. Access decisions are based on the **roles** assigned to users, rather than individual permissions.

Core components:
- **Users**: Individual identities (humans, service accounts)
- **Roles**: Named collections of permissions (admin, editor, viewer, auditor)
- **Permissions**: Specific allowed actions (read, write, delete, approve)
- **Role Assignments**: Mapping of users to roles
- **Permission Assignments**: Mapping of roles to permissions

```
User → Role → Permission
Alice → Admin → [read, write, delete, manage_users]
Bob   → Editor → [read, write]
Carol → Viewer → [read]
```

### Core RBAC

The simplest form: flat roles, each with a set of permissions. No hierarchy between roles.

```sql
-- Data model
CREATE TABLE roles (id, name);
CREATE TABLE permissions (id, resource, action);
CREATE TABLE role_permissions (role_id, permission_id);
CREATE TABLE user_roles (user_id, role_id);

-- Authorization check
SELECT COUNT(*) FROM user_roles ur
JOIN role_permissions rp ON ur.role_id = rp.role_id
JOIN permissions p ON rp.permission_id = p.id
WHERE ur.user_id = ? AND p.resource = ? AND p.action = ?
```

### Hierarchical RBAC

Roles form a hierarchy where child roles inherit permissions from parent roles. This reflects organizational structures (senior roles subsume junior role permissions).

```
SuperAdmin
    └── Admin
           ├── Editor
           │      └── Viewer
           └── Auditor
```

An Admin inherits all permissions of Editor, Viewer, and Auditor. A SuperAdmin inherits everything.

**Implementation**: Recurse up the role hierarchy when checking permissions, or pre-compute all inherited permissions on role assignment.

### Role Hierarchy Design Principles

From enterprise authorization design: "Authorization models should not be a replica of your department or functional hierarchy." Instead, model roles around **what a user can do**, not what their title is.

- Wrong: `SeniorEngineer`, `JuniorEngineer`, `Manager` (org chart roles)
- Right: `CodeReviewer`, `DeploymentApprover`, `TeamLead` (capability roles)

**Role explosion**: A common RBAC failure mode where teams create a unique role for each combination of permissions needed. With N permission dimensions, this produces 2^N potential roles. Solution: use RBAC for coarse-grained access and combine with ABAC for fine-grained conditions.

### Separation of Duties (SoD)

RBAC can enforce that no single user holds conflicting roles. Example: the same user cannot be both an `InvoiceCreator` and an `InvoiceApprover`. This is a financial controls requirement (four-eyes principle).

Implementation: Define conflicting role pairs in a constraint table. Reject assignments that violate SoD.

### RBAC Advantages

- Intuitive — maps to how organizations think about access
- Easy to audit — list a user's roles to understand their access
- Easy to administer — onboarding is just assigning roles
- Low performance overhead — role assignments are small, cacheable

### RBAC Disadvantages

- **Context-blindness**: RBAC cannot express "Alice can only read documents in her own department" without creating per-department roles
- **Role explosion**: Fine-grained access requirements create combinatorially many roles
- **Static nature**: Cannot express time-based or location-based conditions

---

## ABAC: Attribute-Based Access Control

### Overview

ABAC evaluates access decisions based on attributes of the **subject** (user), the **resource** (object), the **action**, and the **environment** (context). Policies express rules over these attributes.

### The Four Attribute Categories

**Subject Attributes** (who is requesting?):
- `user.department = "Engineering"`
- `user.clearance_level = "Secret"`
- `user.employment_type = "Full-time"`
- `user.location = "US"`

**Resource Attributes** (what is being accessed?):
- `document.classification = "Confidential"`
- `document.owner_department = "Finance"`
- `document.status = "Draft"`
- `file.size = 1024`

**Action** (what is being done?):
- `read`, `write`, `delete`, `approve`, `export`

**Environment Attributes** (contextual conditions):
- `request.time = "09:00-17:00"`
- `request.ip_location = "Corporate Network"`
- `request.mfa_verified = true`
- `request.day_of_week = "Weekday"`

### ABAC Policy Example

```
ALLOW IF:
  user.department == resource.department
  AND user.clearance_level >= resource.classification_level
  AND action == "read"
  AND request.time BETWEEN "09:00" AND "18:00"
  AND request.mfa_verified == true
```

### ABAC Policy Languages

**XACML (eXtensible Access Control Markup Language)**: W3C standard XML-based policy language. Very expressive but verbose and complex.

**Rego (OPA — Open Policy Agent)**: Modern, readable policy language used by Open Policy Agent. Increasingly popular.

```rego
# Rego policy: allow read if same department
allow {
    input.action == "read"
    input.user.department == input.resource.owner_department
    input.user.clearance >= input.resource.classification
}
```

**Cedar (AWS)**: Amazon's open-source policy language for ABAC, used in AWS Verified Permissions.

### ABAC Advantages

- **Fine-grained control**: Express any access condition expressible in terms of attributes
- **Context-aware**: Time-of-day, location, MFA status all factor into decisions
- **Dynamic**: No need to change role assignments when attributes change
- **Scalable**: Policies scale better than roles for complex permission models
- **Regulatory compliance**: GDPR, HIPAA data residency rules map naturally to ABAC

### ABAC Disadvantages

- **Complexity**: Policy authoring and testing requires specialized skills
- **Performance**: Policy evaluation involves multiple attribute lookups per request; caching is critical
- **Debuggability**: "Why was I denied?" is harder to answer than in RBAC
- **Operational overhead**: Attribute stores must be maintained and kept consistent

### RBAC vs ABAC — When to Use Each

| Factor | RBAC | ABAC |
|---|---|---|
| Team size | Small to medium | Large, distributed |
| Permission complexity | Coarse-grained | Fine-grained, contextual |
| Implementation speed | Fast | Slower |
| Auditability | Simple | Complex |
| Dynamic conditions | Limited | Strong |
| Common in | Internal tools, SaaS | Enterprise, healthcare, government |

**Best practice**: Use RBAC as the base layer and layer ABAC conditions on top for fine-grained rules. This hybrid approach is the most common in enterprise systems.

---

## ReBAC: Relationship-Based Access Control

### Overview

ReBAC grants access based on the **relationships** between entities in a graph, rather than static role assignments or attribute policies. Access is determined by traversing a relationship graph.

The canonical example: Google Drive. You can read a file if:
- You own the file, OR
- You have been explicitly granted reader access to the file, OR
- You have reader access to a folder containing the file, OR
- You are a member of a group that has reader access to the file

This is expressed as a relationship graph, not roles or attributes.

### Google Zanzibar: The Reference ReBAC System

Google published Zanzibar (2019), their global authorization system, as a landmark paper. Zanzibar powers authorization for Google Drive, YouTube, Calendar, Maps, and more — at the scale of hundreds of billions of access check requests per second.

**Core concepts:**

**Tuples**: The atomic unit of authorization data. A tuple represents one relationship:
```
(object, relation, user)

Examples:
(doc:123, owner, user:alice)
(doc:123, viewer, user:bob)
(doc:123, editor, group:engineering#member)
(folder:projects, viewer, user:carol)
(doc:123, parent_folder, folder:projects)
```

**Namespace Configuration**: Defines the relationship types and inheritance rules for each object type.
```
namespace document {
  relation owner: user
  relation editor: user | group#member
  relation viewer: user | group#member | editor | owner
  
  // viewers inherit from editors, editors inherit from owners
  // "can view if: is viewer OR is editor OR is owner"
}
```

**Userset Rewrites**: The mechanism for expressing derived permissions. "You can view this document if you are in the `viewer` relation, OR in the `editor` relation (because editors can view)."

**Check API**: `check(user, action, object)` → returns ALLOW or DENY by traversing the relationship graph.

### Zanzibar's Consistency Model: Zookies

A critical design challenge: when a document's ACL changes (revoking access), all subsequent checks must reflect the change. But in a distributed system, some replicas may lag.

Zanzibar solves this with **zookies** (Zanzibar cookies): a causality token returned with every ACL write. Subsequent check requests include the zookie to guarantee they're evaluated against at least as recent a snapshot of the ACL store as when the zookie was issued.

This provides "new-enemy" problem prevention: you cannot use a stale replica to check access after access has been revoked.

### Zanzibar-Inspired Open Source Systems

- **OpenFGA**: Open-source, maintained by Auth0/Okta. CNCF project.
- **SpiceDB**: Production-grade open source Zanzibar implementation by AuthZed.
- **Permify**: Open-source with a Zanzibar-like modeling language.
- **Ory Keto**: Open-source access control server inspired by Zanzibar.

### ReBAC Modeling Example: Google Drive

```
# User Alice owns a folder
(folder:my-projects, owner, user:alice)

# Folder contains document
(doc:spec, parent, folder:my-projects)

# Bob is in the engineering group
(group:engineering, member, user:bob)

# Engineering group has viewer access to the folder
(folder:my-projects, viewer, group:engineering#member)

# Namespace rules propagate folder viewer to doc viewer
# via parent relationship

# Check: Can Bob view doc:spec?
# Resolution:
# bob → member of group:engineering
# group:engineering → viewer of folder:my-projects
# folder:my-projects → parent of doc:spec
# folder viewer → doc viewer (via namespace rule)
# → ALLOW
```

### ReBAC Advantages

- **Naturally models real-world sharing**: Files, folders, organizations, teams
- **Fine-grained**: Every object can have its own ACL
- **Scales with data**: No role explosion — relationships scale with the number of objects
- **Recursive inheritance**: Folder-level permissions propagate to nested items

### ReBAC Disadvantages

- **Complexity**: Namespace modeling and userset rewrites require specialized expertise
- **Performance**: Graph traversal for deep relationships can be expensive at scale (Zanzibar uses heavy caching and indexing)
- **Operational complexity**: Maintaining and debugging the relationship tuple store

---

## OAuth 2.0 + OpenID Connect (OIDC)

### OAuth 2.0: Authorization Framework

OAuth 2.0 is a **delegation framework** — it allows a user to grant a third-party application limited access to their resources on another service, without sharing their credentials.

Key roles:
- **Resource Owner**: The user who owns the data
- **Client**: The third-party application requesting access
- **Authorization Server**: Issues access tokens (e.g., Google's OAuth server)
- **Resource Server**: Hosts the protected resources (e.g., Google Drive API)

### Authorization Code Flow (Most Secure — For Web/Mobile Apps)

```
1. Client redirects user to Authorization Server with:
   - client_id
   - redirect_uri
   - scope (e.g., "read:profile email")
   - state (CSRF protection)
   - code_challenge (PKCE, for public clients)

2. User authenticates and grants consent

3. Authorization Server redirects to redirect_uri with:
   - code (short-lived authorization code)
   - state (verify matches)

4. Client exchanges code for tokens (server-to-server):
   POST /token
   code, client_id, client_secret, code_verifier (PKCE)

5. Authorization Server returns:
   - access_token (short-lived, e.g., 1 hour)
   - refresh_token (long-lived, e.g., 30 days)
   - id_token (OIDC, if openid scope requested)

6. Client uses access_token to call Resource Server
   Authorization: Bearer <access_token>
```

### PKCE (Proof Key for Code Exchange)

For mobile and SPA applications that cannot keep a `client_secret` secure, PKCE provides an additional layer:
1. Client generates a `code_verifier` (random high-entropy string)
2. Client computes `code_challenge = SHA256(code_verifier)`
3. `code_challenge` is sent in step 1; `code_verifier` in step 4
4. The authorization server verifies them match — proving the token exchange is from the same client that initiated the flow

This prevents authorization code interception attacks.

### Token Types

**Access Token**: Short-lived credential authorizing access to specific resources. Sent in every API request. Should be JWT for stateless validation.

**Refresh Token**: Long-lived credential for obtaining new access tokens. Stored securely (server-side or HttpOnly cookie). Not sent to resource servers.

**ID Token** (OIDC): JWT containing claims about the authenticated user (sub, email, name, picture). Consumed by the client application, not sent to resource servers.

### Scopes

Scopes define what permissions the client is requesting. They are declared by the resource server and granted by the user:
- `read:orders` — can read the user's orders
- `write:orders` — can create/modify orders
- `offline_access` — client wants a refresh token
- `openid profile email` — standard OIDC scopes for user identity

The principle of least privilege applies: clients should request only the scopes they need.

### OpenID Connect (OIDC)

OIDC is an identity layer on top of OAuth 2.0 that adds user authentication semantics. While OAuth 2.0 is about authorization ("what can this app access?"), OIDC is about authentication ("who is this user?").

OIDC adds:
- `openid` scope: signals an OIDC flow
- **ID Token**: A JWT with standardized claims about the user
- **UserInfo endpoint**: Additional user profile information
- **Discovery document**: `/.well-known/openid-configuration` — tells clients where to find endpoints

Standard OIDC claims in ID tokens: `sub` (subject/user ID), `email`, `email_verified`, `name`, `given_name`, `family_name`, `picture`, `iat` (issued at), `exp` (expiry), `iss` (issuer), `aud` (audience).

---

## JWT (JSON Web Tokens)

### Structure

A JWT is a compact, URL-safe, self-contained token. Format: `header.payload.signature` (three base64url-encoded segments separated by dots).

**Header:**
```json
{
  "alg": "RS256",
  "typ": "JWT"
}
```

**Payload (Claims):**
```json
{
  "sub": "user_123",
  "iss": "https://auth.example.com",
  "aud": "https://api.example.com",
  "iat": 1700000000,
  "exp": 1700003600,
  "email": "alice@example.com",
  "roles": ["editor", "viewer"],
  "org_id": "org_456"
}
```

**Signature:**
```
RS256(base64url(header) + "." + base64url(payload), private_key)
```

### Claim Types

**Registered claims** (standard, defined in RFC 7519):
- `iss` (issuer): Who created the token
- `sub` (subject): Who the token is about (user ID)
- `aud` (audience): Who the token is intended for (API server)
- `exp` (expiration): Unix timestamp after which the token is invalid
- `nbf` (not before): Token is not valid before this time
- `iat` (issued at): When the token was created
- `jti` (JWT ID): Unique identifier for this token (for revocation)

**Custom claims (private claims)**: Application-specific data embedded in the token (roles, org_id, tenant_id, permissions).

### Stateless Authentication

JWTs enable stateless authentication: the server validates the token's signature and expiry without a database lookup. This is the key scalability advantage.

```
Request arrives at API server:
1. Extract JWT from Authorization: Bearer <token> header
2. Verify signature using public key (no DB lookup)
3. Check exp claim (not expired)
4. Check aud claim (this token is for this API)
5. Extract sub, roles, org_id claims
6. Make authorization decision
```

### JWT Signing Algorithms

**HS256 (HMAC-SHA256)**: Symmetric — same secret key for signing and verification. Simple but requires sharing the secret with all verification parties (bad for microservices).

**RS256 (RSA-SHA256)**: Asymmetric — private key signs, public key verifies. The authorization server holds the private key; API servers only need the public key. Better for microservices.

**ES256 (ECDSA-SHA256)**: Asymmetric like RS256 but smaller signatures and faster verification. Preferred for mobile and constrained environments.

### JWT Security Considerations

**Short expiry**: Access tokens should expire in 15 minutes to 1 hour. Compromised tokens have limited damage window.

**Never store sensitive data**: JWTs are base64-encoded, not encrypted. Anyone can decode the payload. Don't include PII, secrets, or anything the user shouldn't see (unless using JWE — encrypted JWT).

**Algorithm confusion attack**: Accept only the expected algorithm. Never accept `alg: none`.

**Token revocation challenge**: JWTs are stateless — if a user's access is revoked mid-session, their valid JWT continues to work until expiry. Solutions:
- Short expiry + refresh tokens (most common)
- Token revocation list (checked via Redis on each request — partially defeats statelessness)
- Use `jti` claim with a revocation store for high-security scenarios

**`aud` validation**: Always verify the `aud` (audience) claim matches the API server's identifier. Prevents a token issued for Service A from being used to access Service B.

---

## Enterprise Authorization Design

### Policy-as-Code (Cerbos)

Cerbos is a policy-as-code authorization engine that externalizes authorization logic from application code into version-controlled policy files. This decouples authorization decisions from business logic.

**Key principles:**
- Authorization policies live in code (YAML/JSON), versioned in Git
- Policies are deployed to the Cerbos Policy Decision Point (PDP) — a sidecar or centralized service
- Application calls the Cerbos API (`check(principal, resource, action)`) and receives ALLOW/DENY
- Policies are auditable, testable, and reviewable through standard code review processes

**Policy example:**
```yaml
apiVersion: api.cerbos.dev/v1
resourcePolicy:
  resource: order
  version: default
  rules:
    - actions: ["view"]
      effect: EFFECT_ALLOW
      roles: ["admin", "customer-service"]
    
    - actions: ["view"]
      effect: EFFECT_ALLOW
      roles: ["user"]
      condition:
        match:
          expr: request.resource.attr.owner_id == request.principal.id
    
    - actions: ["cancel"]
      effect: EFFECT_ALLOW
      roles: ["user"]
      condition:
        match:
          expr: >
            request.resource.attr.owner_id == request.principal.id &&
            request.resource.attr.status == "PENDING"
```

### Audit Trails

Enterprise authorization must maintain complete, tamper-evident audit trails for:
- **Compliance**: GDPR, SOC 2, HIPAA, PCI-DSS require demonstrating who accessed what and when
- **Security incidents**: Forensic investigation of unauthorized access
- **Access reviews**: Periodic recertification of user permissions

**What to log for every authorization decision:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_abc123",
  "principal": {
    "id": "user_456",
    "type": "user",
    "roles": ["editor"]
  },
  "resource": {
    "type": "document",
    "id": "doc_789",
    "attributes": { "classification": "confidential" }
  },
  "action": "read",
  "decision": "ALLOW",
  "policy_version": "v2.3.1",
  "matched_rule": "rule_004"
}
```

**Key audit design considerations:**
- Append-only audit log (cannot be modified or deleted)
- Structured, machine-parseable format (JSON)
- Include the specific policy rule that made the decision (not just ALLOW/DENY)
- Store in a separate, high-durability system (not the application database)

### Centralized vs. Decentralized Authorization

**Centralized Authorization Service**:
- Single Policy Decision Point (PDP) for all services
- Consistent policy enforcement
- Single place to update policies
- Risk: Single point of failure; all services depend on its availability
- Mitigated by: caching decisions locally, running the PDP as a sidecar

**Decentralized (Embedded) Authorization**:
- Each service enforces its own policies
- No network hop for authorization decisions
- Risk: Policy drift — different services may have inconsistent rules
- Mitigated by: Policy-as-code deployed to all services from a central repo

**Hybrid (Recommended)**: Centralized policy store + sidecar/embedded PDP. Policies are authored and versioned centrally but evaluated locally for performance and resilience.

### Multi-Tenant Authorization

When building SaaS applications, authorization must be tenant-aware:
- Every authorization check must include tenant context
- A user's roles are scoped to their tenant (Alice is Admin in Tenant A, Viewer in Tenant B)
- Data isolation: users in Tenant A must never access Tenant B's resources
- Implementation: Include `tenant_id` in JWT claims; include in all authorization policies

**Row-level security (RLS)** in the database is a defense-in-depth measure: even if authorization logic has a bug, the database enforces tenant isolation at query time.

### Zero Trust Authorization

Modern enterprise authorization adopts Zero Trust principles:
- "Never trust, always verify" — no implicit trust based on network location
- Verify every request, regardless of origin (internal or external network)
- Least privilege access — grant minimum permissions needed for the task
- Short-lived credentials — minimize the blast radius of credential compromise
- Continuous verification — re-evaluate authorization on each request, not just on login
- Micro-segmentation — service-to-service calls also require authorization, not just human users

---

## Authorization Models Comparison

| Model | Core Concept | Granularity | Complexity | Best For |
|---|---|---|---|---|
| RBAC | User → Role → Permission | Coarse | Low | Enterprise apps, SaaS |
| ABAC | Policy over attributes | Fine | High | Healthcare, gov, complex rules |
| ReBAC | Relationship graph | Very fine | Very high | File sharing, social, content |
| ACL | Per-resource access list | Very fine | Medium | File systems, per-object sharing |

### Choosing an Authorization Model

1. **Start with RBAC** — it handles 80% of use cases and is easy to implement, audit, and explain
2. **Add ABAC conditions** when RBAC roles alone cannot express the needed rules (e.g., "can edit documents in own department")
3. **Consider ReBAC** when the domain is fundamentally relational (file systems, organizational hierarchies, social graphs) and per-object ownership/sharing is required
4. **Avoid premature complexity** — RBAC with 5 roles handles a startup; don't implement Zanzibar on day one

---

## Key Takeaways

1. **RBAC** is the right default for most applications. Design roles around capabilities (what users can do), not organizational titles. Beware role explosion — combine with ABAC for fine-grained conditions.

2. **ABAC** enables context-aware authorization (time of day, location, clearance level) but requires careful policy management and attribute stores. Use it on top of RBAC, not as a replacement.

3. **ReBAC / Zanzibar** is the right model when the access model is inherently relational (file sharing, organizational membership, social graphs). Open-source implementations: OpenFGA, SpiceDB.

4. **OAuth 2.0** is a delegation framework, not an authentication protocol. Always use the Authorization Code flow with PKCE for user-facing applications. Never implement implicit flow.

5. **JWTs** enable stateless authentication but present a revocation challenge. Mitigate with short expiry times (15min–1hr access tokens) and refresh token rotation. Always validate `iss`, `aud`, `exp`, and signature.

6. **Policy-as-code** (Cerbos, OPA) externalizes authorization logic from application code, enabling centralized management, versioning, testing, and auditing of authorization policies.

7. **Audit trails** are not optional for enterprise systems — every authorization decision (especially denials) should be logged with enough context to reconstruct who accessed what, when, and why the decision was made.

8. **Zero Trust** means every request — even internal service-to-service calls — must carry credentials and be verified. Network location provides no implicit trust.
