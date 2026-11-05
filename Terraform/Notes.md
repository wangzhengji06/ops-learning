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
