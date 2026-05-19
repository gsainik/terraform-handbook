# terraform-handbook

# Terraform lifecycle
Terraform lifecycle usually refers to the workflow/stages Terraform follows while managing infrastructure.

```bash
Write Code
   ↓
Initialize
   ↓
Plan
   ↓
Apply
   ↓
Manage State
   ↓
Update Changes
   ↓
Destroy (optional)
```

## Lifecycle Visualization
```bash
Code (.tf)
   ↓
terraform init
   ↓
terraform plan
   ↓
terraform apply
   ↓
terraform state tracking
   ↓
changes detected
   ↓
terraform apply
   ↓
terraform destroy
```
## 1. Write Terraform Code

You create ```.tf``` files.

Example:

```bash
resource "google_storage_bucket" "demo" {
  name     = "my-demo-bucket"
  location = "US"
}
```

This defines infrastructure.

## 2. Initialize Terraform

Command:

```bash
terraform init
```

What happens:

- Downloads providers
- Creates .terraform/
- Initializes backend/state

Example:

Downloads GCP provider
Prepares working directory

## 3. Plan Phase

Command:

```bash
terraform plan
```

Terraform compares:

`Current infrastructure
VS
Your .tf files`

Then shows:

- what will be created
- modified
- deleted

Example output:
```bash
+ create VM
~ modify bucket
- destroy firewall
```

This is a dry run.

## 4. Apply Phase

Command:

```bash
terraform apply
```

Terraform actually creates/updates infrastructure.

Example:

- Creates VM
- Updates IAM
- Creates bucket

Terraform talks directly to cloud APIs.

## 5. State Management

Terraform stores infrastructure state in:

```bash
terraform.tfstate
```

This file tracks:

- resource IDs
- current infra
- mappings

Without state:
Terraform cannot track resources properly.

## 6. Update Infrastructure

Modify ```.tf``` files.

Example:

```machine_type = "e2-small"```

Then:

- terraform plan
- terraform apply

Terraform updates only changed resources.

## 7. Destroy Infrastructure

Command:

```bash
terraform destroy
```

Deletes all resources managed by Terraform.

Useful for:

- learning
- temporary environments
- testing