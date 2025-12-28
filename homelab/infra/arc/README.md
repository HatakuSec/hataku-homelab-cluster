
APP_ID="2197471"
INSTALL_ID="92042952"
PRIVATE_KEY_PATH="$HOME/Downloads/hataku-homelab-runners.2025-10-28.private-key.pem"

  kubectl --context=homelab -n arc-runners create secret generic arc-gha-app \
  --from-literal=github_app_id="${APP_ID}" \
  --from-literal=github_app_installation_id="${INSTALL_ID}" \
  --from-file=github_app_private_key="${PRIVATE_KEY_PATH}"