## Change directory to Lab2
1. Switch directory to Lab2 in order to deploy our first API.
    ```Shell
    cd ../Lab2
    ```
## Update default_tags in the module
1. Open up the `_providers.tf` and update `AssetOwner` tag
    ```diff
    provider "aws" {
        region = "us-east-1"

        default_tags {
            tags = {
                AppName     = "basic-terraform-demo"
    -           AssetOwner  = "OwnerName"
    +           AssetOwner  = "Super Cool Name"
            }
        }
    }
    ```
## Deploy the Terraform Module
Let's run some terraform commands to deploy the Terraform module to your aws account.

1. Run these commands in your terminal
    ```Shell
    terraform init
    terraform plan
    terraform apply
    ```
2. Copy/Paste the `endpoint` output value to a new tab.
3. Congratulations, you have deployed your first API using an API Gateway and a Lambda
4. Explore the AWS console to learn which resources were created and how they interact with each other.
