# Terraform Notes

## 1. What is Terraform?

Terraform is an **Infrastructure as Code (IaC)** tool used to provision and manage infrastructure through declarative configuration files written in HCL (HashiCorp Configuration Language).

It feels similar to Ansible, but their primary purposes are different.

- **Terraform** focuses on provisioning and managing infrastructure, such as VPCs, ECS instances, databases, load balancers, and DNS records.
- **Ansible** mainly focuses on configuring existing machines, installing packages, deploying applications, and maintaining operating system configurations.

Both tools can perform some of the same tasks.

Terraform is not limited to cloud infrastructure. It supports many services through **Providers**.

### Key Concepts

1. **HCL configuration**: Describes the desired infrastructure.
2. **Provider**: A plugin that allows Terraform to interact with an external API, such as Alibaba Cloud or AWS.
3. **Resource**: An infrastructure object managed by Terraform.
4. **Data Source**: Reads information about existing infrastructure without managing its lifecycle.
5. **State**: Records the relationship between Terraform configurations and real infrastructure.
6. **Plan**: Previews the changes required to reach the desired state.
7. **Apply**: Executes those changes through provider APIs.

Terraform follows a declarative model:

> I describe what infrastructure I want, and Terraform determines which operations are required to create or maintain it.

---

## 2. LEMP Example

LEMP stands for Linux, Nginx, MySQL, and PHP.

For example, on Alibaba Cloud, we could create:

- **VPC**: Provides an isolated virtual network.
- **VSwitch**: Creates a subnet inside the VPC.
- **Security Group**: Controls incoming and outgoing network traffic.
- **ECS**: Runs Linux, Nginx, and PHP.
- **RDS**: Provides a managed MySQL database.
- **EIP**: Provides a public IP address if required.

The ECS connects to RDS through the VPC's private network.

Terraform creates and configures the cloud infrastructure. Software installation can be handled separately using Ansible, Docker, cloud-init, or deployment scripts.

### Resource vs. Data Source

**Resource**

```hcl
resource "alicloud_vpc" "main" {
  vpc_name   = "my-vpc"
  cidr_block = "172.16.0.0/16"
}
```

Terraform manages the lifecycle of this VPC, including creation, modification, and deletion.

**Data Source**

```hcl
data "alicloud_zones" "available" {}
```

Terraform queries the Alibaba Cloud API to obtain information about existing availability zones.

The important distinction is **management vs. lookup**, not whether the object existed before Terraform.

An existing ECS can also become a managed resource through `terraform import`.

---

## 3. Terraform Workflow

The typical workflow is:

1. Prepare cloud credentials and create a project directory.
2. Write the `.tf` configuration files.
3. Run `terraform init` to initialize the working directory.
4. Run `terraform fmt` and `terraform validate`.
5. Run `terraform plan` to preview changes.
6. Run `terraform apply` to create or update resources.
7. Inspect the outputs and state.
8. Run `terraform destroy` when the infrastructure is no longer needed.

### Common Commands

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform state list
terraform graph
terraform destroy
```

The `.tf` files in the same module directory are loaded together. Their filenames and physical order do not determine resource execution order.

### terraform init

Initializes the working directory by:

- Installing required providers.
- Downloading referenced modules.
- Initializing the configured state backend.
- Creating or updating the provider dependency lock file.

The `.terraform.lock.hcl` file records provider selections and checksums. It is different from `terraform.tfstate`.

### terraform plan

Terraform generates an execution plan by comparing:

- The desired configuration in HCL.
- The previously recorded Terraform State.
- The actual infrastructure information refreshed through provider APIs.

Common symbols:

| Symbol | Meaning                                           |
| ------ | ------------------------------------------------- |
| `+`    | Create                                            |
| `-`    | Destroy                                           |
| `~`    | Update in place                                   |
| `-/+`  | Destroy and recreate                              |
| `+/-`  | Create replacement before destroying the original |

`terraform plan` does **not** create infrastructure. It is a preview, not a deployment test.

A successful plan also does not guarantee that `apply` will succeed. Cloud API operations may still fail due to permissions, quotas, or other problems.

### terraform apply

Terraform uses the execution plan to call the provider APIs and modify the infrastructure.

```bash
terraform apply
```

It normally asks for confirmation.

```bash
terraform apply -auto-approve
```

This skips interactive approval and is useful for automation, but should be used carefully.

We can also save a plan:

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

This is useful in CI/CD pipelines.

---

## 4. How Does Terraform Determine Execution Order?

Terraform uses a **Dependency Graph**, represented as a Directed Acyclic Graph (DAG).

It analyzes resource references to determine which resources depend on others.

### Implicit Dependencies

```hcl
resource "alicloud_vpc" "main" {
  vpc_name   = "my-vpc"
  cidr_block = "172.16.0.0/16"
}

resource "alicloud_vswitch" "web" {
  vpc_id     = alicloud_vpc.main.id
  cidr_block = "172.16.1.0/24"
  zone_id    = data.alicloud_zones.available.zones[0].id
}
```

The important line is:

```hcl
vpc_id = alicloud_vpc.main.id
```

Terraform knows that the VSwitch depends on the VPC because it explicitly references the VPC's ID.

The execution order becomes:

```text
VPC
 |
 v
VSwitch
 |
 v
ECS
```

Terraform automatically handles this dependency. We do not need to write the creation steps manually.

**Independent resources can be created in parallel.**

For example, two ECS instances depending on the same VSwitch can be created concurrently once that VSwitch is ready.

### Explicit Dependencies

Sometimes the dependency cannot be inferred from resource references.

We can use `depends_on`:

```hcl
depends_on = [
  alicloud_instance.ecs,
  alicloud_eip_association.eip_bind
]
```

This tells Terraform that the current resource must wait for those operations to complete.

Prefer implicit dependencies whenever possible.

### Destroy Order

Terraform generally destroys dependent resources before their dependencies.

For example:

```text
Create:  VPC -> VSwitch -> ECS

Destroy: ECS -> VSwitch -> VPC
```

We can inspect the dependency graph with:

```bash
terraform graph
```

Terraform outputs DOT format, which can be visualized using Graphviz.

---

## 5. How Does Terraform State Work?

Terraform maintains a state file, usually named:

```text
terraform.tfstate
```

The state file records the mapping between Terraform resource addresses and actual infrastructure objects.

For example:

```text
alicloud_instance.web
        |
        v
Actual Alibaba Cloud ECS Instance ID
```

This allows Terraform to recognize infrastructure that it previously created or imported.

### What Happens When We Run Apply Again?

**Case 1: No configuration changes**

Terraform checks the current infrastructure and determines that no modifications are required.

```text
0 to add, 0 to change, 0 to destroy
```

It does not repeatedly create the same ECS instance.

**Case 2: An in-place update**

If we change a supported property, such as an ECS instance name, Terraform may update the existing instance.

**Case 3: Resource replacement**

Some changes cannot be performed in place.

For example, changing certain immutable resource properties may require Terraform to destroy and recreate the resource.

Whether replacement is necessary depends on the resource and provider implementation.

### State Locking

Terraform State is not read-only.

Terraform updates it as managed resources change.

When supported by the backend, Terraform automatically locks the state during operations that could modify it, preventing concurrent operations from corrupting the state.

Important:

- Do not manually edit the state JSON.
- Do not commit state files to Git.
- Use a remote backend for team collaboration.
- Treat state files as sensitive because they may contain credentials and other secret values.

---

## 6. Provider and Resource Attributes

Terraform providers translate HCL configurations into calls to external APIs.

For example:

```hcl
terraform {
  required_providers {
    alicloud = {
      source = "aliyun/alicloud"
    }
  }
}

provider "alicloud" {
  region = "cn-wulanchabu"
}
```

When we write:

```hcl
resource "alicloud_eip_address" "web_eip" {
  address_name = "my-eip"
}
```

Terraform asks the Alibaba Cloud API to create an EIP.

After creation, the provider returns its attributes, including the resource ID.

We can reference that ID:

```hcl
alicloud_eip_address.web_eip.id
```

We do not need to define the ID ourselves.

For many cloud resources, the ID is generated by the cloud provider.

### Outputs

The `output` block exposes useful values after deployment.

```hcl
output "eip_address" {
  value = alicloud_eip_address.web_eip.ip_address
}
```

Inspect outputs using:

```bash
terraform output
```

Outputs are particularly useful for instance IDs, IP addresses, and application endpoints.

Avoid exposing passwords or other sensitive information in ordinary outputs.

---

## 7. How Does Terraform Deploy an Application?

Terraform primarily manages infrastructure, but it can also coordinate application deployment.

Consider a Flask or FastAPI backend running on Alibaba Cloud ECS.

The complete process may involve:

1. Creating a VPC and VSwitch.
2. Creating a Security Group.
3. Creating an ECS instance.
4. Installing Python and the required dependencies.
5. Uploading the application.
6. Starting the backend.
7. Configuring public access.

There are several ways to handle the software deployment steps.

### Method 1: User Data / Cloud-init

An ECS instance can execute a startup script during initial boot.

For example:

```hcl
resource "alicloud_instance" "web" {
  # Other ECS configuration...

  user_data = file("${path.module}/bootstrap.sh")
}
```

Example `bootstrap.sh`:

```bash
#!/bin/bash
set -e

apt-get update
apt-get install -y python3-venv

python3 -m venv /opt/backend
/opt/backend/bin/pip install fastapi uvicorn
```

The script can also download application files, configure a systemd service, or start a Docker container.

**Important:** Terraform passes the startup script to the cloud platform. The guest operating system executes it, normally through cloud-init.

Terraform completing the ECS creation does not necessarily mean the startup script or application has finished initializing.

### Method 2: Provisioners

Terraform provides provisioners for running additional operations.

| Provisioner   | Purpose                                                 |
| ------------- | ------------------------------------------------------- |
| `file`        | Upload files to a remote machine                        |
| `remote-exec` | Execute commands on a remote machine, commonly over SSH |
| `local-exec`  | Execute commands on the machine running Terraform       |

For example:

```hcl
resource "terraform_data" "deploy" {
  triggers_replace = [
    alicloud_instance.web.id,
    filesha256("${path.module}/app.py")
  ]

  connection {
    type = "ssh"
    host = alicloud_instance.web.public_ip
    user = "ubuntu"
    # SSH authentication configuration
  }

  provisioner "file" {
    source      = "${path.module}/app.py"
    destination = "/tmp/app.py"
  }

  provisioner "remote-exec" {
    inline = [
      "sudo mkdir -p /opt/myapp",
      "sudo cp /tmp/app.py /opt/myapp/app.py"
    ]
  }
}
```

This illustrates the mechanism and assumes the ECS is reachable over SSH and the destination is properly configured.

Our course uses `null_resource` and its `triggers` argument for a similar purpose.

`terraform_data` is a built-in alternative. Its `triggers_replace` argument forces replacement when the tracked values change, allowing the provisioners to run again.

However, **provisioners should generally be a last resort** because Terraform cannot fully model or verify the effects of arbitrary shell commands.

### Method 3: Terraform + CI/CD

A more maintainable approach separates infrastructure provisioning from application deployment.

**Terraform**

- Creates ECS instances or a container platform.
- Creates networking and security resources.
- Creates databases and load balancers.

**CI/CD**

- Tests application code.
- Builds a Docker image.
- Pushes the image to a registry.
- Deploys a new application version.

**Docker / systemd / container platform**

- Starts the application.
- Manages its runtime and restarts.
- Supports application health monitoring.

This separation avoids using Terraform as an application release management tool.

---

## 8. Adding RDS MySQL

Suppose we want to add a MySQL database for our Flask backend.

Terraform can manage:

- `alicloud_db_instance`: RDS database instance.
- `alicloud_db_account`: Database user.
- `alicloud_db_database`: Database.
- `alicloud_db_account_privilege`: Account permissions.

RDS must be reachable from the ECS through the correct VPC/network configuration and database access rules.

The application connects to the database using its private endpoint or IP, database name, username, and password.

The database should not need a public IP for this architecture.

**Dependency consideration:** Creating the RDS instance and database does not automatically guarantee that the database is ready for application queries. Application-level health checks and connection retries may still be necessary.

---

## 9. Adding a Load Balancer (CLB)

To improve availability and distribute traffic, we can run two ECS instances behind an Alibaba Cloud CLB.

```text
              Client
                 |
                 v
            Public EIP
                 |
                 v
                CLB
              /     \
             v       v
           ECS 1   ECS 2
             \       /
              v     v
              RDS MySQL
```

The CLB can:

- Forward incoming HTTP requests to backend ECS instances.
- Perform health checks.
- Distribute traffic between healthy backend servers.

Terraform manages the CLB instance, listeners, server groups, and ECS attachments.

The ECS instances and RDS can remain inside the private VPC network.

The CLB's health checks determine whether the backend application is ready to receive traffic. Healthy ECS instances may receive different numbers of requests depending on the load-balancing algorithm and connection behavior.

---

## 10. The Relationship Between Terraform and Ansible

Terraform and Ansible are complementary rather than identical.

For example, we want to deploy a FastAPI application.

**Terraform**

```text
Create VPC
    |
Create VSwitch
    |
Create ECS
    |
Create Security Group
    |
Create RDS
```

**Ansible**

```text
Connect to ECS
    |
Install Python/Docker
    |
Configure Nginx
    |
Deploy FastAPI
    |
Configure systemd
```

Terraform handles the infrastructure lifecycle, while Ansible is generally better suited for configuring and maintaining software inside the machines.

Both are designed to be repeatable, but Terraform uses an explicit state model and resource dependency graph, while Ansible typically checks and reconciles host configuration through modules.

---

## 11. Important Takeaways

1. Terraform is a declarative Infrastructure as Code tool.
2. Providers allow it to communicate with cloud APIs and other external systems.
3. Resources are managed objects; data sources are read-only lookups.
4. Terraform State maps configurations to real infrastructure.
5. `plan` previews changes, while `apply` performs them.
6. Terraform builds a DAG to determine execution order.
7. Resource references create implicit dependencies.
8. Independent resources can be processed in parallel.
9. Repeating `apply` does not automatically recreate unchanged resources.
10. Terraform can assist with application deployment, but Docker, Ansible, and CI/CD are generally better suited for managing application releases.

**My understanding:** Terraform mainly answers _what infrastructure should exist and how to reconcile it with the current environment_. Tools such as Ansible and CI/CD answer _how to configure machines and deploy software onto that infrastructure_.

## 12. Multi-Cloud Management

One of Terraform's main advantages is that it can manage infrastructure from multiple cloud providers using the same configuration language.

For example, we can manage Alibaba Cloud and AWS in one Terraform project.

```hcl
terraform {
  required_providers {
    alicloud = {
      source = "aliyun/alicloud"
    }
    aws = {
      source = "hashicorp/aws"
    }
  }
}

provider "alicloud" {
  region = "cn-hangzhou"
}

provider "aws" {
  region = "ap-northeast-1"
}
```

Now we can define resources belonging to different cloud providers:

```hcl
resource "alicloud_vpc" "ali_network" {
  vpc_name   = "ali-vpc"
  cidr_block = "172.16.0.0/16"
}

resource "aws_vpc" "aws_network" {
  cidr_block = "10.0.0.0/16"
}
```

Terraform communicates with both providers and manages their resources through a unified workflow.

However, **Terraform does not make cloud providers interchangeable**. AWS and Alibaba Cloud still have different resource types, arguments, APIs, and capabilities.

The configuration language and lifecycle management are unified, not the underlying infrastructure.

### Provider Architecture

Terraform uses a plugin-based architecture.

```text
            Terraform Core
                  |
          Provider Protocol
             /         \
            v           v
     AliCloud Provider  AWS Provider
            |           |
            v           v
      Alibaba API     AWS API
```

Provider plugins run separately from Terraform Core and communicate using a plugin protocol based on RPC.

Terraform Core handles configuration evaluation, dependency graphs, planning, and state management.

Providers implement resource-specific operations, such as reading, creating, updating, and deleting cloud resources.

### Custom Providers

If Terraform does not support a particular service, developers can implement a custom Provider.

The course also introduces two alternatives:

- Use an existing resource or service integration to implement special behavior.
- Create a Terraform Module that combines multiple existing resources.

A Module is not a new Provider resource type. It simply packages reusable Terraform configurations.

---

## 13. Variables, Locals, and Outputs

These concepts are especially important when building reusable Terraform configurations.

### Input Variables

Input variables allow external configuration to be passed into a Terraform module.

```hcl
variable "instance_type" {
  type        = string
  description = "ECS instance type"
  default     = "ecs.e-c1m1.large"
}
```

We reference the variable using `var`:

```hcl
resource "alicloud_instance" "web" {
  instance_type = var.instance_type

  # Other required arguments...
}
```

Variables are similar to function parameters.

### Common Terraform Types

| Type           | Example                       |
| -------------- | ----------------------------- |
| `string`       | `"cn-hangzhou"`               |
| `number`       | `20`                          |
| `bool`         | `true`                        |
| `list(string)` | `["dev", "prod"]`             |
| `map(string)`  | `{ env = "dev" }`             |
| `object(...)`  | `{ name = "web", port = 80 }` |

An `object` is useful when different attributes have different types.

```hcl
variable "db_config" {
  type = object({
    host = string
    port = number
  })

  default = {
    host = "localhost"
    port = 3306
  }
}
```

Access attributes using:

```hcl
var.db_config.host
var.db_config.port
```

### Supplying Variable Values

Variables can be supplied through several methods.

**Default values**

```hcl
variable "environment" {
  default = "dev"
}
```

**Environment variables**

```bash
export TF_VAR_environment=prod
```

**Terraform variable files**

```hcl
# terraform.tfvars
environment = "prod"
```

**Command-line arguments**

```bash
terraform apply -var="environment=prod"
```

Or:

```bash
terraform apply -var-file="prod.tfvars"
```

Terraform automatically loads `terraform.tfvars` and `*.auto.tfvars` files from the root module directory.

Explicit `-var` and `-var-file` values take precedence over values automatically loaded from variable files.

### Local Values

`locals` define reusable expressions inside a module.

```hcl
locals {
  name_prefix = "${var.environment}-backend"
}
```

Usage:

```hcl
resource "alicloud_vpc" "main" {
  vpc_name   = local.name_prefix
  cidr_block = "172.16.0.0/16"
}
```

The difference:

- `var.name` is an input received by a module.
- `local.name` is a named expression calculated inside a module.

### Outputs

Outputs expose values from Terraform configurations.

```hcl
output "vpc_id" {
  value = alicloud_vpc.main.id
}
```

They behave similarly to function return values.

For child modules, outputs are the interface through which the parent module can access information about resources created inside them.

---

## 14. Terraform Modules

A **Module** is a collection of Terraform configuration files that can be reused as a single unit.

It is similar to a function or library in programming.

A module may contain resources, data sources, variables, locals, and outputs.

### Root Module vs. Child Module

**Root Module**

The Terraform configuration in the working directory where we execute Terraform commands.

**Child Module**

A module called by another module.

For example:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Here, `terraform-project/` is the root module.

The `network/` directory is a child module.

Terraform loads all `.tf` files within each module directory together. The filenames are organizational conventions, not separate execution units.

### Creating a Network Module

`modules/network/variables.tf`:

```hcl
variable "vpc_name" {
  type = string
}

variable "vpc_cidr" {
  type = string
}
```

`modules/network/main.tf`:

```hcl
resource "alicloud_vpc" "main" {
  vpc_name   = var.vpc_name
  cidr_block = var.vpc_cidr
}
```

`modules/network/outputs.tf`:

```hcl
output "vpc_id" {
  value = alicloud_vpc.main.id
}
```

Now call the child module from the root module.

`main.tf`:

```hcl
module "network" {
  source = "./modules/network"

  vpc_name = "production-vpc"
  vpc_cidr = "172.16.0.0/16"
}
```

### Referencing Module Outputs

This is one of the most important concepts.

Inside the child module:

```hcl
output "vpc_id" {
  value = alicloud_vpc.main.id
}
```

Inside the root module:

```hcl
module.network.vpc_id
```

The flow is:

```text
Root Module
    |
    | passes inputs
    v
Network Module
    |
    | creates VPC
    v
alicloud_vpc.main
    |
    | returns VPC ID
    v
module.network.vpc_id
```

The root module does not need to reference the internal resource directly.

The child module exposes its result through `output`.

### Modules Are Reusable

Suppose we create an ECS module at:

```text
modules/ecs/
```

Then we can call that module twice:

```hcl
module "ecs_1" {
  source        = "./modules/ecs"
  instance_name = "backend-1"
}

module "ecs_2" {
  source        = "./modules/ecs"
  instance_name = "backend-2"
}
```

This example assumes the module only requires the displayed arguments or provides defaults for the rest.

Terraform creates two independent instances of the same module.

We can access their outputs separately:

```hcl
module.ecs_1.instance_id
module.ecs_2.instance_id
```

Even though they share the same source code, Terraform tracks their resources independently.

This is analogous to calling the same function with different parameters, except each module instance manages persistent infrastructure.

---

## 15. The Course Project: Modular Flask Infrastructure

The course reorganizes the Flask application into four major modules.

```text
terraform-flask-app/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    ├── rds/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    ├── ecs/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── clb/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### Module Responsibilities

| Module    | Responsibility                                |
| --------- | --------------------------------------------- |
| `network` | VPC, VSwitch, Security Group                  |
| `rds`     | MySQL instance, database, account, privileges |
| `ecs`     | ECS instance and Flask initialization         |
| `clb`     | Load balancer, listener, EIP, server group    |

The root module connects these modules together.

### Passing Data Between Modules

For example, the RDS module requires the VSwitch and Security Group created by the network module.

```hcl
module "rds" {
  source = "./modules/rds"

  vpc_id            = module.network.vpc_id
  vswitch_id        = module.network.vswitch_id
  security_group_id = module.network.security_group_id

  # Other RDS-specific arguments...
}
```

Terraform automatically recognizes these references as dependencies.

Therefore, resources inside the RDS module cannot consume the VSwitch ID until that value becomes available.

### Reusing the ECS Module

The course creates two ECS instances using the same child module.

```hcl
module "ecs_1" {
  source = "./modules/ecs"

  instance_name = "backend-1"
  private_ip    = "172.16.1.100"
  vswitch_id    = module.network.vswitch_id

  # Other required arguments...
}

module "ecs_2" {
  source = "./modules/ecs"

  instance_name = "backend-2"
  private_ip    = "172.16.1.200"
  vswitch_id    = module.network.vswitch_id

  # Other required arguments...
}
```

Both instances use the same internal resource definition.

Their different inputs produce different cloud instances.

### Connecting the CLB

The load balancer must know the backend ECS IDs.

```hcl
server_id = module.ecs_1.instance_id
```

and:

```hcl
server_id = module.ecs_2.instance_id
```

The final architecture is:

```text
               Client
                  |
                  v
                 EIP
                  |
                  v
                 CLB
                /   \
               v     v
            ECS 1   ECS 2
               \     /
                v   v
                 RDS
```

The dependencies are derived from references between module inputs and outputs.

**Key point:** Modules do not replace Terraform's dependency graph. They organize resources while preserving their dependency relationships.

---

## 16. Multi-Environment Deployment

The course extends the project to support three environments:

- Development (`dev`)
- Testing (`test`)
- Production (`prod`)

The goal is to reuse the same Terraform configuration and modules while assigning different infrastructure parameters to each environment.

### Variable Files

Example directory:

```text
environments/
├── dev/
│   └── terraform.tfvars
├── test/
│   └── terraform.tfvars
└── prod/
    └── terraform.tfvars
```

Example development environment:

```hcl
# environments/dev/terraform.tfvars

environment  = "dev"
vpc_name     = "dev-vpc"
vpc_cidr     = "10.0.0.0/16"
vswitch_cidr = "10.0.1.0/24"
```

Production:

```hcl
# environments/prod/terraform.tfvars

environment  = "prod"
vpc_name     = "prod-vpc"
vpc_cidr     = "10.2.0.0/16"
vswitch_cidr = "10.2.1.0/24"
```

We do not need to duplicate the entire Terraform configuration.

Only the values that differ between environments need to be overridden.

The remaining variables can come from their `default` values or other automatically loaded variable files.

### Terraform Workspaces

A Terraform CLI Workspace is a separate instance of State associated with the same Terraform configuration.

```bash
terraform workspace new dev
terraform workspace new test
terraform workspace new prod
```

Select one:

```bash
terraform workspace select dev
```

Deploy using development variables:

```bash
terraform apply \
  -var-file="environments/dev/terraform.tfvars"
```

Select production:

```bash
terraform workspace select prod
```

Deploy with production variables:

```bash
terraform apply \
  -var-file="environments/prod/terraform.tfvars"
```

Because these workspaces have different State instances, Terraform manages different sets of infrastructure.

### Workspace vs. Variable File

This distinction is essential.

**Workspace:** Determines which State instance Terraform uses.

**Variable file:** Determines which input values Terraform uses.

They are independent mechanisms.

```text
Workspace: dev
Variable file: dev.tfvars
State: dev infrastructure

Workspace: prod
Variable file: prod.tfvars
State: prod infrastructure
```

Terraform does not automatically associate the workspace named `dev` with `dev.tfvars`.

We must ensure that the selected workspace and variable file match.

Otherwise, we could accidentally apply production parameters to the development State.

### Limitations of Workspaces

Workspaces are useful for experiments and multiple copies of similar infrastructure.

However, different CLI workspaces in the same configuration generally share the same Backend configuration.

For stronger production isolation, separate root configurations and Backend access controls are usually preferable.

---

## 17. Remote State and Backend

Terraform State records the mapping between declared resources and real infrastructure.

By default, Terraform stores this information locally.

```text
terraform.tfstate
```

This is sufficient for simple local experiments, but becomes problematic when multiple engineers collaborate.

### What Is a Backend?

A Backend controls where Terraform State is stored and how Terraform accesses it.

Examples:

- Local filesystem
- Alibaba Cloud OSS
- AWS S3
- HCP Terraform

A Backend is different from a Provider.

**Provider:** Communicates with infrastructure APIs.

**Backend:** Stores and manages Terraform State.

### Local State Problems

With local State, different engineers might have different copies.

For example:

```text
Engineer A: terraform.tfstate
Engineer B: terraform.tfstate
```

If both run Terraform against the same cloud infrastructure without coordinating their State, they can cause conflicting operations.

Local State may also contain sensitive information.

### Remote State with Alibaba Cloud OSS

The course uses Alibaba Cloud OSS as the remote State storage location.

A simplified configuration:

```hcl
terraform {
  backend "oss" {
    bucket = "my-terraform-state-bucket"
    key    = "terraform.tfstate"
    region = "cn-hangzhou"

    tablestore_endpoint = "https://example.cn-hangzhou.ots.aliyuncs.com"
    tablestore_table    = "terraform-locks"

    encrypt = true
  }
}
```

The bucket, TableStore instance, and locking table must be prepared beforehand.

The endpoint above is only a placeholder.

### State Locking

State locking prevents concurrent Terraform operations from writing conflicting updates to the same State.

For example:

```text
Engineer A
    |
    v
Acquire State Lock
    |
    v
terraform apply
    |
    v
Update
```
