# Lab Environment

This directory describes the environment for this session’s lab.

You can:

- Place `docker-compose.yml` here for container-based labs.
- Add Terraform, Ansible, or other infrastructure-as-code files if needed.
- Document any external dependencies or platform-specific steps.

## Example (Docker Compose)

```sh
cd lab/env
docker compose up --build
```

Then point students at the appropriate URL (e.g. `http://localhost:8080`).

