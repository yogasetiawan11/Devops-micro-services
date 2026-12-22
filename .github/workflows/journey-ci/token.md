1. Biarkan act baca dari environment (tanpa nilai di command)
-s GITHUB_TOKEN tanpa =nilai → act mengambil dari env var dengan nama sama, jadi token tidak tercetak di log/command:
tasks:
  trigger-workflow:
    env:
      GITHUB_TOKEN:
        sh: gh auth token
    cmds:
      - |
        act workflow_dispatch \
          -s GITHUB_TOKEN \
          -e {{.PWD}}/event.json \
          --directory ../../.. \
          -W .github/workflows/ci.yaml \
          -P ubuntu=catthehacker/ubuntu:act-latest
          
2. Pakai file .secrets / .vars (opsi default act)
Buat .secrets berisi GITHUB_TOKEN=xxx, lalu --secret-file .secrets. Untuk non-secret pakai .vars + --var-file .vars. Wajib masukkan ke .gitignore:
.secrets
.vars
3. Untuk GitHub Actions asli (bukan lokal), set di repo:
gh secret set GITHUB_TOKEN
gh variable set DOCKERHUB_USERNAME
atau Settings → Secrets and variables → Actions.
Catatan penting:
- Jangan pakai --insecure-secrets (justru menonaktifkan masking).
- Token gho_... yang tadi tercetak di output sudah bocor — segera revoke/regenerate: gh auth refresh atau hapus token di GitHub Settings → Developer settings.
Mau saya terapkan opsi 1 ke Taskfile.yaml + tambahkan .secrets/.vars ke .gitignore?