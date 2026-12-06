# Usage

1. Namesapce secrets
```bash
  namespace-secrets:
    name: Create namespace secrets
    if: ${{ !inputs.LINT_ONLY }}
    needs: go-linting
    uses: admin/reusable-workflows-kubernetes/.gitea/workflows/kubernetes_namespace_secrets.yaml@main
    with:
      imagePullSecrets: harbor-pull
      existingSecretName: openbao-creds
      NAMESPACE: "dev staging live"
    secrets:
      VAULT_ADDR:
      VAULT_ROLE_ID:
      VAULT_SECRET_ID:
```
2. Docker build
```bash
  uses: admin/reusable-workflow-docker-push/.gitea/workflows/docker_build_push.yaml@main
  with:
      IMAGE_REPO:
      IMAGE_TAG:
  secrets:
      VAULT_ADDR:
      VAULT_ROLE_ID:
      VAULT_SECRET_ID:
```
3. Deploy docker image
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
4. Depkoy grafana helm
```bash
  uses: admin/reusable-workflow-docker-push/.gitea/workflows/kubernetes_grafana_deploy.yaml@main
  with:
    NAMESPACE:
    RELEASE_NAME:
    HELM_CHART_PATH:
  secrets:
      VAULT_ADDR:
      VAULT_ROLE_ID:
      VAULT_SECRET_ID:
```
