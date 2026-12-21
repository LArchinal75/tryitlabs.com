# Runbook 0.3: Git Version Control and LabOps Hygiene

Season 0 | Episode 0.3 | Cross-OS (Windows, macOS, Linux) | Build | Instrument | Break-Fix | Harden

> "In enterprise IT infrastructure, if your configs aren't defined in version control, you don't have a repeatable lab, you have a guessing game. Commit your configurations, protect your secrets, and keep your main branch clean." - APTLee

## 1. Install Git (All Operating Systems)

```powershell
# Windows (PowerShell):
winget install --id Git.Git -e --source winget
```
```bash
# macOS:
brew install git

# Linux (Ubuntu/Debian):
sudo apt update && sudo apt install -y git
```

## 2. SSH Key Hygiene: Ed25519 Authentication

```powershell
# Windows (PowerShell):
New-Item -ItemType Directory -Path "$env:USERPROFILE\.ssh" -Force | Out-Null
ssh-keygen -t ed25519 -a 100 -C "labops@tryitlabs.local" -f "$env:USERPROFILE\.ssh\id_ed25519_tryitlabs"
icacls "$env:USERPROFILE\.ssh\id_ed25519_tryitlabs" /inheritance:r /grant:r "$($env:USERNAME):(R)"
```
```bash
# macOS & Linux:
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -a 100 -C "labops@tryitlabs.local" -f ~/.ssh/id_ed25519_tryitlabs
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_tryitlabs
chmod 644 ~/.ssh/id_ed25519_tryitlabs.pub
```

## 3. Master Enterprise Lab .gitignore

```gitignore
*.pem
*.key
*.pfx
*.p12
*.crt
*.enc
id_rsa*
id_ed25519*
*.env
*.env.local
.vault-pass
secrets.yaml
vault_secret.txt
*.qcow2
*.vmdk
*.vdi
*.iso
*.img
*.raw
*.dmp
*.pcap
*.pcapng
/logs/
/telemetry/raw/
.terraform/
*.tfstate
*.tfstate.backup
*.tfvars
.DS_Store
Thumbs.db
.vscode/
.idea/
```

## 4. Pre-Commit Secret Scanning (detect-secrets)

```bash
# macOS & Linux:
python3 -m pip install detect-secrets
detect-secrets scan > .secrets.baseline
cat << 'EOF' > .git/hooks/pre-commit
#!/usr/bin/env bash
detect-secrets-hook --baseline .secrets.baseline "$@"
EOF
chmod +x .git/hooks/pre-commit
```
```powershell
# Windows (PowerShell):
python -m pip install detect-secrets
detect-secrets scan | Out-File -Encoding utf8 .secrets.baseline
@'
#!/usr/bin/env sh
detect-secrets-hook --baseline .secrets.baseline "$@"
'@ | Set-Content -Path ".git/hooks/pre-commit" -NoNewline -Encoding ascii
```

## 5. Hardening (Lock It Down - Production Mindset)

1. **Sign Every Commit With Ed25519 SSH Keys:**
   ```bash
   git config --global gpg.format ssh
   git config --global user.signingkey ~/.ssh/id_ed25519_tryitlabs.pub
   git config --global commit.gpgsign true
   git config --global --get-regexp "gpg\.format|user\.signingkey|commit\.gpgsign"
   ```
2. **Enable GitHub Secret Scanning, Push Protection & `main` Force-Push Protection.**
3. **Time-Limited `ssh-agent` Sessions (`ssh-add -t 3600`):** Auto-clears unlocked keys after 60 minutes.
4. **Strict Repo Isolation:** Never clone your private LabOps repo into VLAN 50 (Test Sandbox) and keep `ForwardAgent no`.

## 6. 4-Check Lab Verification (Trust, But Verify)

### Check 1: Verify Git Installation & Commit Identity
```bash
git --version && git config --get user.name && git config --get user.email
```

### Check 2: Verify Ed25519 SSH Key & GitHub Auth
```bash
# macOS & Linux:
ls -la ~/.ssh/id_ed25519_tryitlabs && ssh -T -i ~/.ssh/id_ed25519_tryitlabs git@github.com
```
```powershell
# Windows (PowerShell):
Test-Path "$env:USERPROFILE\.ssh\id_ed25519_tryitlabs"; ssh -T -i "$env:USERPROFILE\.ssh\id_ed25519_tryitlabs" git@github.com
```

### Check 3: Verify .gitignore Actively Blocks Secrets & Binaries
```bash
git check-ignore -v terraform.tfvars id_ed25519_test sample.exe PBS-Storage.enc
```

### Check 4: Verify Pre-Commit Secret Scanner (detect-secrets)
```bash
# macOS & Linux:
detect-secrets --version && ls -la .secrets.baseline .git/hooks/pre-commit
```
```powershell
# Windows (PowerShell):
detect-secrets --version; Test-Path .secrets.baseline; Test-Path .git\hooks\pre-commit
```
