# Usage

1. Docker build
```bash
  uses: admin/reusable-workflow-docker-push/.gitea/workflows/docker_build_push.yaml@main
  with:
      HARBOR_ADDRESS:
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
  uses: admin/reusable-workflow-docker-push/.gitea/workflows/deploy_harbor_image.yaml@main
  with:
    NAMESPACE:
    RELEASE_NAME:
    HELM_CHART_PATH:
    VALUES_FILE:
    IMAGE_REPO:
    IMAGE_TAG:
    ACCESS_URL:
  secrets:
      VAULT_ADDR:
      VAULT_ROLE_ID:
      VAULT_SECRET_ID:
```