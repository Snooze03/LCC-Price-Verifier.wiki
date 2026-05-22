The application's routing tier is split into two distinct namespaces based on their target consumers and security boundaries:
1. **Internal Routes:** Dedicated API endpoints exposed exclusively for consumption by the central_client.
2. **Remote Routes:** API endpoints used by external, on-premise `local_client` and `local_server` instances running at individual branch locations.

```text
central_server/
└── src/
    └── routes/
        ├── internal/
        └── remote/
```
### 