# Multi-Cluster OpenShift with Centralized OPA Control

## Assignment Overview

This document demonstrates how to implement centralized policy control across multiple OpenShift clusters using OPA Gatekeeper, focusing on user access management and ingress validation.

---

## Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────────┐
│           Centralized Ingress Control - Single Architecture            │
└────────────────────────────────────────────────────────────────────────┘


                    ┌──────────────────────────┐
                    │  Centralized OPA Policy  │
                    │  ┌────────────────────┐  │
                    │  │ Policies:          │  │
                    │  │ • User Access      │  │
                    │  │ • Ingress Rules    │  │
                    │  │ • TLS Requirements │  │
                    │  │ • Network Security │  │
                    │  └────────────────────┘  │
                    └────────────┬─────────────┘
                                 │
                                 │ Enforces
                 ┌───────────────┼────────────────┐
                 │                                │
                 ▼                                ▼
    ┌────────────────────────┐      ┌────────────────────────┐
    │   Cluster A (Dev)      │      │   Cluster B (Prod)     │
    │                        │      │                        │
    │  ┌──────────────────┐  │      │  ┌──────────────────┐  │
    │  │ OPA Gatekeeper   │  │      │  │ OPA Gatekeeper   │  │
    │  │   Validates      │  │      │  │   Validates      │  │
    │  └────────┬─────────┘  │      │  └────────┬─────────┘  │
    │           │            │      │           │            │
    │           ▼            │      │           ▼            │
    │  ┌──────────────────┐  │      │  ┌──────────────────┐  │
    │  │ Ingress          │  │      │  │ Ingress          │  │
    │  │ Controller       │  │      │  │ Controller       │  │
    │  └────────┬─────────┘  │      │  └────────┬─────────┘  │
    │           │            │      │           │            │
    │           ▼            │      │           ▼            │
    │  ┌──────────────────┐  │      │  ┌──────────────────┐  │
    │  │ Ingress Rules    │  │      │  │ Ingress Rules    │  │
    │  │ HTTP ✅          │  │      │  │ HTTPS ✅         │  │
    │  │ TLS: Optional    │  │      │  │ TLS: Required    │  │
    │  └────────┬─────────┘  │      │  └────────┬─────────┘  │
    │           │            │      │           │            │
    │           ▼            │      │           ▼            │
    │     Services/Pods      │      │     Services/Pods      │
    │                        │      │                        │
    │  user1: ✅ Allowed    │      │  user1: ❌ Blocked    │
    └────────────────────────┘      └────────────────────────┘
             │                                  │
             ▼                                  ▼
    dev.example.com                    app.example.com
    (Development)                      (Production)
```

---

## Key Benefits

- ✅ **Centralized Control**: Single policy definition across multiple clusters
- ✅ **Automated Enforcement**: Policies enforced at admission time
- ✅ **Environment-Specific Rules**: Different policies for dev vs prod
- ✅ **Audit Trail**: All policy decisions logged
- ✅ **Consistent Security**: No configuration drift between clusters

---

## Implementation Steps

### Step 1: Install OPA Gatekeeper

```bash
# Login to your OpenShift cluster
oc login <cluster-url>

# Install Gatekeeper
oc apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/release-3.14/deploy/gatekeeper.yaml

# Verify installation
oc get pods -n gatekeeper-system

# Expected output:
# NAME                                             READY   STATUS
# gatekeeper-audit-xxxxxxxxxx-xxxxx               1/1     Running
# gatekeeper-controller-manager-xxxxxxxxxx-xxxxx  1/1     Running
# gatekeeper-controller-manager-xxxxxxxxxx-xxxxx  1/1     Running
```

---

### Step 2: Create User Access Policy

**File: `user-access-policy.yaml`**

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: blockuser
spec:
  crd:
    spec:
      names:
        kind: BlockUser
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package blockuser
        violation[{"msg": msg}] {
          input.review.userInfo.username == "user1"
          msg := "user1 is not authorized to access this cluster"
        }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: BlockUser
metadata:
  name: block-user1-production
spec:
  enforcementAction: deny
  match:
    kinds:
      - apiGroups: ["*"]
        kinds: ["*"]
    excludedNamespaces:
      - kube-system
      - gatekeeper-system
      - openshift-*
```

**Apply the policy:**

```bash
oc apply -f user-access-policy.yaml
```

---

### Step 3: Create Ingress Validation Policy

**File: `ingress-validation-policy.yaml`**

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: ingressrequiretls
spec:
  crd:
    spec:
      names:
        kind: IngressRequireTLS
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package ingressrequiretls
        violation[{"msg": msg}] {
          input.review.kind.kind == "Ingress"
          not input.review.object.spec.tls
          msg := "Production ingress must use HTTPS/TLS"
        }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: IngressRequireTLS
metadata:
  name: require-tls-production
spec:
  enforcementAction: deny
  match:
    kinds:
      - apiGroups: ["networking.k8s.io"]
        kinds: ["Ingress"]
    namespaces:
      - production
      - cluster-b-production
```

**Apply the policy:**

```bash
oc apply -f ingress-validation-policy.yaml
```

---

### Step 4: Create Test Namespaces

```bash
# Create development namespace
oc create namespace development

# Create production namespace
oc create namespace production

# Label them for identification
oc label namespace development environment=dev
oc label namespace production environment=prod
```

---

### Step 5: Test User Access Control

```bash
# Test as user1
oc login -u user1 -p <password>

# Try to create a pod (should be blocked on production cluster)
oc run test-pod --image=nginx -n production

# Expected output:
# Error from server: admission webhook "validation.gatekeeper.sh" denied the request:
# user1 is not authorized to access this cluster
```

---

### Step 6: Test Ingress Validation

#### Create Development Ingress (No TLS Required)

**File: `dev-ingress.yaml`**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dev-app
  namespace: development
spec:
  rules:
  - host: dev.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

**Apply:**

```bash
oc apply -f dev-ingress.yaml
# ✅ SUCCESS - No TLS requirement for development
```

---

#### Create Production Ingress Without TLS (Will Fail)

**File: `prod-ingress-no-tls.yaml`**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prod-app-bad
  namespace: production
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

**Apply:**

```bash
oc apply -f prod-ingress-no-tls.yaml

# ❌ DENIED
# Error: admission webhook denied the request:
# Production ingress must use HTTPS/TLS
```

---

#### Create Production Ingress With TLS (Will Succeed)

**File: `prod-ingress-tls.yaml`**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prod-app
  namespace: production
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
  tls:
  - hosts:
    - app.example.com
    secretName: prod-tls-cert
```

**Apply:**

```bash
oc apply -f prod-ingress-tls.yaml
# ✅ SUCCESS - Has TLS configuration
```

---

## Verification Commands

### Check OPA Installation

```bash
# Check Gatekeeper pods
oc get pods -n gatekeeper-system

# List all constraint templates
oc get constrainttemplates

# List all constraints
oc get constraints
```

### View Policy Details

```bash
# View user access policy
oc describe blockuser block-user1-production

# View ingress policy
oc describe ingressrequiretls require-tls-production
```

### Check Audit Logs

```bash
# View OPA audit logs
oc logs -n gatekeeper-system -l control-plane=audit-controller --tail=20

# View controller logs
oc logs -n gatekeeper-system -l control-plane=controller-manager --tail=20
```

---

## Request Flow Diagram

```
User/Admin
    │
    │ oc apply -f ingress.yaml
    │
    ▼
┌─────────────────┐
│  oc CLI         │
└────────┬────────┘
         │
         │ API Request
         ▼
┌─────────────────────┐
│  API Server         │
└────────┬────────────┘
         │
         │ Admission Webhook
         ▼
┌─────────────────────────────────┐
│  OPA Gatekeeper                 │
│  ┌───────────────────────────┐  │
│  │ Check Constraints:        │  │
│  │ • Is user blocked?        │  │
│  │ • Does ingress have TLS?  │  │
│  │ • Is namespace allowed?   │  │
│  └───────────────────────────┘  │
│           │                     │
│      ┌────┴────┐                │
│      │         │                │
│   ALLOW      DENY               │
└──────┬─────────┬────────────────┘
       │         │
       │         │ Error message
       │         ▼
       │    ❌ Request Rejected
       │
       │ Success
       ▼
  ✅ Resource Created
```

---

## Policy Comparison: Cluster A vs Cluster B

| Feature                | Cluster A (Dev)      | Cluster B (Prod)     |
|------------------------|----------------------|----------------------|
| User: user1            | ✅ Allowed           | ❌ Blocked           |
| Ingress HTTP           | ✅ Allowed           | ❌ Blocked           |
| Ingress HTTPS/TLS      | ✅ Allowed           | ✅ Required          |
| Policy Enforcement     | Permissive           | Restrictive          |
| Use Case               | Development/Testing  | Production           |

---

## Cleanup

```bash
# Remove constraints
oc delete blockuser block-user1-production
oc delete ingressrequiretls require-tls-production

# Remove constraint templates
oc delete constrainttemplate blockuser
oc delete constrainttemplate ingressrequiretls

# Remove test namespaces
oc delete namespace development
oc delete namespace production

# Uninstall Gatekeeper (optional)
oc delete -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/release-3.14/deploy/gatekeeper.yaml
```

---

## Key Concepts

### ConstraintTemplate
- Reusable policy definition
- Contains Rego policy logic
- Creates a Custom Resource Definition (CRD)
- Deployed once, used multiple times

### Constraint
- Instance of a ConstraintTemplate
- Specifies parameters and scope
- Defines enforcement action (deny/warn/dryrun)
- Can target specific namespaces or resources

### Rego
- Policy language used by OPA
- Declarative and logic-based
- Evaluates conditions and returns violations
- Executed during admission webhook

### Admission Webhook
- Intercepts API requests
- Calls OPA for policy evaluation
- Enforces before resource creation
- Returns allow/deny decision

---

## Troubleshooting

### Gatekeeper pods not running

```bash
# Check pod status
oc get pods -n gatekeeper-system

# Check pod logs
oc logs -n gatekeeper-system <pod-name>

# Check events
oc get events -n gatekeeper-system
```

### Policy not enforcing

```bash
# Verify constraint is created
oc get constraints

# Check constraint status
oc describe <constraint-kind> <constraint-name>

# Check webhook configuration
oc get validatingwebhookconfigurations
```

### Test with dry-run

```bash
# Use server-side dry-run to test without creating resource
oc apply -f ingress.yaml --dry-run=server

# This will trigger OPA validation without persisting the object
```

---

## References

- [OPA Gatekeeper Documentation](https://open-policy-agent.github.io/gatekeeper/)
- [OpenShift Documentation](https://docs.openshift.com/)
- [Rego Language Guide](https://www.openpolicyagent.org/docs/latest/policy-language/)
- [Kubernetes Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

---

## Author

Assignment completed as part of OpenShift training program.

**Date:** January 2026
