# Certificate Process


```
FreeIPA CA
    │
    │ signs certificates
    ▼
ClusterIssuer
    │
    │ used by
    ▼
cert-manager
    │
    │ creates CSRs
    ▼
Certificate resources
    │
    ▼
TLS secrets used by applications
```
