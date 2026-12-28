# Toolbox

Machine: MacBook Air (Apple silicon, `darwin_arm64`). Recorded 2026-12-28.

| Tool | Version | Installed with | Used for |
|------|---------|----------------|----------|
| Homebrew | 7.0.22 | already installed | Installing everything else |
| tenv | 4.17.0 | `brew install tenv` | Installing and switching Terraform versions |
| Terraform | 1.17.3 (default) | `tenv tf install latest` then `tenv tf use latest` | All labs |
| Terraform | 1.12.2 | `tenv tf install 1.12.2` | Terraform Associate (004) exam practice |
| AWS CLI | 2.27.17 (x86_64 build, runs under Rosetta) | already installed | AWS login and identity checks (topic 0.3) |
| Git | 2.50.1 (Apple Git-155) | already installed (Xcode tools) | The `terraform-lab` repo |
| Docker | 28.5.1 | already installed | Free local labs with the Docker provider (topic 1.2) |
| VS Code + HashiCorp Terraform extension | latest | `brew install --cask visual-studio-code`, extension from the Marketplace | Editing `.tf` files, format on save |

## How Terraform versions are chosen

1. A `.terraform-version` file in the current folder (or a parent folder) wins.
2. Otherwise tenv uses the global default set with `tenv tf use` (stored in `~/.tenv/Terraform/version`).

Tested: in `old-proj/` with `.terraform-version` = `1.12.2`, `terraform version` printed `v1.12.2`; one folder up it printed `v1.17.3`.

This repo pins `1.17.3` in its root `.terraform-version`.

## Useful commands

```bash
tenv tf list            # installed versions
tenv tf list-remote     # versions available to install
tenv tf detect          # which version this folder resolves to
terraform version
terraform -install-autocomplete
```

