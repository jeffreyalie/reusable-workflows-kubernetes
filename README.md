# Usage

1. Docker build
```bash
uses: admin/reusable-workflow-docker-push/.gitea/workflows/docker_build_push.yaml@main
with:
    IMAGE_REPO:
    IMAGE_TAG:
secrets:
    VAULT_ADDR:
    VAULT_ROLE_ID:
    VAULT_SECRET_ID:
    IMAGE_REPO:
    IMAGE_TAG:
```
2. Deploy namespace
```bash
      NAMESPACE:
        type: string
        required: true
      RELEASE_NAME:
      HELM_CHART_PATH:
      VALUES_FILE:e
      IMAGE_REPO:
      IMAGE_TAG:
      ACCESS_UR:
    secrets:
      VAULT_ADDR:
      VAULT_ROLE_ID:
      VAULT_SECRET_ID:
    
```