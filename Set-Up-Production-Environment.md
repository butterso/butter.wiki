Clone the `[terraform](https://github.com/butterso/terraform)` repository:

    > git clone https://github.com/butterso/terraform.git
    > cd terraform

[Create an AWS IAM user](https://console.aws.amazon.com/iam/home?region=us-east-1#/users$new?step=details), `terraform`, with the `AdministratorAccess` permission.

Create a file, named `terraform.tfvars`, in the root terraform directory with the following:

    aws_access_key = "PLIAS1F9332TPPOID8VA"
    
    aws_secret_key = "y6dk7MdF83fjD8il00wJZE/u1kfK389fP0lkXOBp"
    
    cloudflare_email = "thom.meagher@gmail.com"
    
    cloudflare_token = "5305dfacd9a5f7cbb658105c14945ac8aa7sf"
    
    database_name = "butter"
    
    database_username = "butter"
    
    database_password = "merpw/LpdKuZ8idKPPaEbUqZW"
    
    django_env = "prod"
    
    django_secret_key = "+cg9iso$a55f3ay&)pdg3k&=lq_c*55j7oyuib=a(pi#2$oj^0"
    
    plaid_client_id = "5b9b1df23753c200123c462c"
    
    plaid_public_key = "5f198adbdf5da4ff3be8da6ecaad58"
    
    plaid_secret = "5ea62a857d2361935813250eb7ed3c"
    
    plaid_env = "production"

Add domain to Cloudflare.

Create two [Amazon Elastic Container Registry (ECR)](https://us-east-1.console.aws.amazon.com/ecr/repositories) repositories for the api and nginx containers:

- `butter-prod/api`
- `butter-prod/nginx`

Then [run the CircleCI workflows](https://circleci.com/gh/tmm) for the `api` and `nginx` repositories to seed AWS resources with code.

Add `butter.pem` and `butter.pub` from 1password to the root directory. Then, active a virtualenv, install requirements, and spin up the infrastructure.

    > pyenv activate budget
    (budget) > terraform init && terraform apply

Add `[butter.so](http://butter.so)` to [Mailgun](https://www.mailgun.com/) and add DNS records to Cloudflare.