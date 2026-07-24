# Assignment 2 – EC2 Deployment with Cloud-Init

Deploys an EC2 instance that installs and configures NGINX automatically on
first boot, using a cloud-init YAML file passed in through Terraform's
`user_data`. No manual login or setup steps are required after `terraform apply`.

## Files

| File | Purpose |
|---|---|
| `cloud-init.yaml` | The cloud-config file: installs NGINX, writes a custom homepage, starts the service |
| `main.tf` | AWS provider, security group, EC2 instance (passes cloud-init via `user_data`) |
| `variables.tf` | Input variables |
| `outputs.tf` | Instance ID, public IP/DNS, site URL |
| `terraform.tfvars.example` | Copy to `terraform.tfvars` and fill in your own values |

## How `user_data` and cloud-init work together

1. Terraform's `aws_instance` resource has a `user_data` argument. Whatever
   text you put there gets attached to the instance's metadata when AWS
   creates it.
2. Terraform reads our `cloud-init.yaml` file with `file(...)` and passes its
   raw text into `user_data`. Terraform automatically base64-encodes this
   before sending it to the AWS API (this is why `user_data_base64` exists
   as an alternative — it's only needed if *you* want to pre-encode the data
   yourself; we let Terraform handle it).
3. On first boot, Ubuntu's built-in **cloud-init** service reads that
   metadata. Because our file starts with the `#cloud-config` header,
   cloud-init knows to parse it as a structured YAML config (as opposed to
   treating it as a raw shell script).
4. Cloud-init then works through the YAML top to bottom:
   - `package_update` / `package_upgrade` — refreshes the package list and upgrades existing packages
   - `packages` — installs NGINX
   - `write_files` — writes a custom `index.html` so we can visually confirm the config ran
   - `runcmd` — enables and restarts the NGINX service
5. All of this happens automatically before you ever touch the instance —
   `terraform apply` finishes, you wait a minute for cloud-init to run, then
   the site is live.

## Step-by-step

### 1. Prerequisites
Same as Assignment 1 — Terraform, AWS CLI configured (`aws configure`), and
an existing EC2 key pair. If you already have `my-ec2-keypair` from
Assignment 1, you can reuse it here.

### 2. Set your variables
```bash
cp terraform.tfvars.example terraform.tfvars
```
Edit `terraform.tfvars`:
- `key_name` → your existing key pair name
- `allowed_ssh_cidr` → your IP + `/32` (find it with `curl -4 ifconfig.me`)

### 3. Initialize, plan, apply
```bash
terraform init
terraform plan
terraform apply
```
Type `yes` when prompted.

### 4. Get your site URL
```bash
terraform output site_url
```

### 5. Wait ~1 minute for cloud-init to finish, then visit the URL
Open the printed `site_url` in your browser. You should see the custom
"NGINX installed automatically via cloud-init" page — proof the instance
configured itself with zero manual steps.

**📸 Screenshot this page for your submission.**

You can also verify cloud-init's own log directly on the instance (optional,
requires SSH):
```bash
ssh -i my-ec2-keypair.pem ubuntu@$(terraform output -raw public_ip)
cat /var/log/cloud-init-complete.log
sudo cloud-init status
```

### 6. Tear down when finished
```bash
terraform destroy
```

## Design notes

- **Ubuntu 22.04** is looked up automatically via the `aws_ami` data source
  — no hardcoded, potentially-stale AMI ID.
- **Security group** only opens port 80 (NGINX) and port 22 (SSH, restricted
  to your IP) — no unnecessary ports.
- **`user_data_replace_on_change = true`** means if you edit
  `cloud-init.yaml` and re-run `terraform apply`, Terraform will replace the
  instance so the new config actually takes effect (EC2 only runs
  `user_data` on first boot, not on every restart).
- Kept as a single Terraform "root module" for clarity at this scale. For a
  larger project, the security group and instance could be split into a
  reusable child module (e.g. `modules/web-server`) — noted here to show
  awareness of that pattern, though not necessary for a single-instance
  assignment.
# cloudinit-terraform-assignment
