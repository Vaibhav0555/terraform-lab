# 0.4 How Terraform works

A five-line configuration that uses the `hashicorp/local` provider to manage one file, `hello.txt`. Free: nothing touches AWS.

## How the pieces fit

```mermaid
flowchart LR
    code["main.tf<br/>(what I want)"] --> core["Terraform Core<br/>(terraform binary)"]
    core -- "gRPC" --> prov["Provider plugin<br/>hashicorp/local"]
    prov --> real["Real thing<br/>hello.txt on disk"]
    core <--> state[("terraform.tfstate<br/>(what Terraform built last time)")]
    reg["Terraform Registry"] -- "terraform init downloads" --> prov
```

1. `terraform init` downloads the provider into `.terraform/` and records its exact version in `.terraform.lock.hcl`.
2. `terraform plan` **refreshes** (reads the real file), compares it with `main.tf` and state, and shows the difference.
3. `terraform apply` makes the change and saves the result in `terraform.tfstate`.
4. `terraform destroy` removes everything in state.

## What I saw

| Experiment                                                | Plan said                                                             | Why                                                                                                                                             |
| --------------------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Second `plan` right after `apply`                         | `No changes.`                                                         | Code, state and the real file all match, so Terraform is idempotent                                                                             |
| Changed `content`                                         | `1 to add, 0 to change, 1 to destroy` (`-/+`, `# forces replacement`) | The `local` provider can't change `content` in place, so it replaces the file. Always check for "forces replacement" before typing yes          |
| `rm hello.txt`, then `plan`                               | `1 to add`                                                            | The refresh found the file missing (drift), dropped it from state and planned to create it again. Terraform puts reality back to match the code |
| Provider listed as `aws = { source = "hashicorp/local" }` | Warning: Duplicate required provider                                  | The local name must match the resource-type prefix: `local_file` needs `local`                                                                  |

## Files

| File                  | Commit? |
| --------------------- | ------- |
| `main.tf`             | yes     |
| `.terraform.lock.hcl` | yes     |
| `.terraform/`         | no      |
| `terraform.tfstate*`  | never   |

## Run it

```bash
terraform init
terraform plan
terraform apply
terraform destroy
```
