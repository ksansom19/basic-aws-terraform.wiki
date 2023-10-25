## Setup for the lab

1. Clone the basic-terraform-aws Git Repository

    ```Shell
    git clone https://github.com/ksansom19/basic-aws-terraform.git
    ```

2. Open VS-Code at the location of the newly cloned repository
3. Open up the terminal in VS code and change to `Lab1`` directory.
    > Shortcut for opening terminal is ^ &uarr; `

    ```Shell
    cd Lab1
    ```

## Set the Terraform AWS Provider

1. Create a `_providers.tf` file under `Lab1` directory. Right click left side panel in VS Code to create the file.
2. Set the Terraform AWS Provider in the `_providers.tf` file.

    ```HCL
    terraform {
        required_version = "~> 1.1"
        required_providers {
            aws = {
                version = "~> 5.2"
            }
        }
        backend "local" {}
    }

    provider "aws" {
        region = "us-east-1"

        default_tags {
            tags = {
                AppName              = "basic-terraform-demo"
                AssetOwner           = "<Full Name>"
            }
        }
    }
    ```

    > Notice that Terraform version is set along with the desired AWS Terraform Provider version. We also specify the region to deploy the resources in and default tags we want to set for each resource. In addition, for the purposes of this lab, the backend configuration is set to local. It is recommended to use S3 Backend for deployments.

3. Replace AssetOwner tag with your name to tag your deployed resources.

    ```diff
        default_tags {
            tags = {
                AppName              = "basic-terraform-demo"
    -           AssetOwner           = "<Full Name>"
    +           AssetOwner           = "Kory Sansom"
            }
        }
    ```

4. Now initialize the Terraform module.

    ```Shell
    terraform init
    ```

## Create first Terraform resource

1. Create a `main.tf` file under `Lab1` directory
2. Write your first Terraform resource.
    ```HCL
    resource "aws_s3_bucket" "example" {
        bucket_prefix = "<unique-identifier>"
    }
    ```
    > Please note that S3 Buckets must be globally unique across all AWS accounts.

    The first phrase `resource` specifies the type of Terraform entity. `resource` entities will create the resource and store metadata information in the Terraform state file. The second phrase `aws_s3_bucket` refers to the type of resource such as S3 Bucket. The last component `example` is the Terraform identifier used in the state file for that particular resource block.
3. Run terraform plan to see what changes would occur.
    ```Shell
    terraform plan
    ```

## Parameterize Terraform code

To parameterize your terraform code, we will use variables to pass values during the `terraform plan`.

1. Create `variables.tf` file under `Lab1` directory.
2. Write your first Terraform variable in `variables.tf`.
    ```HCL
    variable "bucket-prefix" {
        type        = string
        description = "Prefix for S3 Bucket"
    }
    ```
3. Now we must reference that variable in `main.tf`. Update the bucket_prefix attribute with the variable reference.
    ```diff
    resource "aws_s3_bucket" "example" {
    -    bucket_prefix = "<unique-identifier>"
    +    bucket_prefix = var.bucket-prefix
    }
    ```
4. When you Terraform plan, the terminal will ask you to provide the value for `bucket-prefix`.

## Configure outputs

Let's set some outputs for your terraform module so we can see the complete bucket name.

1. Create `outputs.tf` file under `Lab1` directory.
2. Write a few outputs in `outputs.tf`.
    ```HCL
    output "bucket_name" {
        value = aws_s3_bucket.example.bucket
    }

    output "bucket_region" {
        value = aws_s3_bucket.example.region
    }
    ```

## Deploy to AWS account
Okay now that we have our first Terraform module, it's time to deploy this to AWS.
1. Run `terraform apply` command in terminal.
    ```Shell
    terraform apply
    ```
2. Open up the AWS console and navigate to `S3` services with the above search bar
3. Validate that you are in the same region as the `bucket_region` output value. 
> Region is specified top right next to your account details.
4. You should see your newly created s3 bucket.
