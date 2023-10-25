This section explains how to configure basic settings with an IAM user. These include your security credentials using the config and `credentials` files.

## Step 1: Create your IAM user
Create your IAM user by following the Creating IAM users (console) procedure in the IAM User Guide.

+ For **Permission options**, choose **Attach policies directly** for how you want to assign permissions to this user.
+ For this lab, you will want to attach `AdministratorAccess` policy to your user.

> Please note that AdministratorAccess gives full access to the AWS account. Typically, we want to follow least-privilege when assigning permissions. For the purposes of this lab, we will use `AdministratorAccess` to ensure the Terraform modules can be deployed.

## Step 2: Get your access keys
1. Sign in to the AWS Management Console and open the IAM console at [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/).

2. In the navigation pane of the IAM console, select **Users** and then select the User name of the user that you created previously.

3. On the user's page, select the **Security credentials** page. Then, under Access keys, select **Create access key**.

4. For **Create access key Step 1**, choose **Command Line Interface (CLI)**.

5. For **Create access key Step 2**, enter an optional tag and select **Next**.

6. For **Create access key Step 3**, select **Download .csv file** to save a `.csv` file with your IAM user's access key and secret access key. You need this information for later.

7. Select Done.


## Configure the AWS CLI
For general use, the AWS CLI needs the following pieces of information:

+ Access key ID
+ Secret access key
+ AWS Region
+ Output format

The AWS CLI stores this information in a profile (a collection of settings) named default in the `credentials` file. By default, the information in this profile is used when you run an AWS CLI command that doesn't explicitly specify a profile to use. For more information on the `credentials` file, see [Configuration and credential file settings](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html).

To configure the AWS CLI, use one of the following procedures:

#### Topics

+ [Using aws configure](#using-aws-configure)
+ [Importing access keys via .CSV file](#importing-access-keys-via-csv-file)

### Using aws configure

For general use, the `aws configure` command is the fastest way to set up your AWS CLI installation. This configure wizard prompts you for each piece of information you need to get started. Unless otherwise specified by using the `--profile` option, the AWS CLI stores this information in the `default` profile.

The following example configures a `default` profile using sample values. Replace them with your own values as described in the following sections.

```Shell
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```

### Importing access keys via .CSV file
Instead of using `aws configure` to enter in access keys, you can import the `.csv` file you downloaded after you created your access keys.

The `.csv` file must contain the following headers.

+ User Name - This column must be added to your `.csv`. This is used to create the profile name when you import.
+ Access key ID
+ Secret access key

> **_NOTE:_** During initial access keys creation, once you close the Download `.csv` file dialog box, you cannot access your secret access key after you close the dialog box. If you need a .csv file, you'll need to create one yourself with the required headers and your stored access keys information. If you do not have access to your access keys information, you need to create a new access keys.

To import the `.csv` file, use the `aws configure import` command with the `--csv` option as follows:
```Shell
$ aws configure import --csv file://credentials.csv
```
For more information, see [aws_configure_import](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html#cli-config-aws_configure_import).