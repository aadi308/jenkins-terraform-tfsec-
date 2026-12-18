# Terraform security checks with Jenkins

This demo runs TFLint and tfsec in Docker before provisioning AWS infrastructure. The [Terraform configuration](main.tf) defines a VPC with two public subnets in Ohio (`us-east-2`) and a security group in that VPC allowing SSH from a private network.

## How it works

The [Jenkins pipeline](Jenkinsfile) checks out the code, initializes and validates Terraform, then runs lint and [security checks](.tfsec/_tfchecks.yml). Slack receives the build result and a link to the run.

**AWS changes are off by default.** For a trusted sandbox build, enable `RUN_AWS_DEMO` and approve the prompt. Jenkins then applies and destroys the infrastructure. An interrupted build can leave billable resources behind.

## Check locally

Install Terraform 1.0 or later, TFLint and tfsec, then run these commands from the repository root.

```sh
terraform init -backend=false
terraform validate
tflint
tfsec .
```

For Jenkins, configure Terraform, Docker, workspace cleanup and Slack. Keep AWS credentials in Jenkins and restrict them to trusted sandbox jobs. Keep Terraform state, saved plans and local variable files out of Git.
