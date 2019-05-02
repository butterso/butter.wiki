Used for building and deploying to AWS. First, [create an AWS IAM user](https://console.aws.amazon.com/iam/home?region=us-east-1#/users$new?step=details) `circleci` with the following permissions:

- [AmazonS3FullAccess](https://console.aws.amazon.com/iam/home?region=us-east-2#/policies/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonS3FullAccess)
- [CloudFrontFullAccess](https://console.aws.amazon.com/iam/home?region=us-east-2#/policies/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FCloudFrontFullAccess)
- [AmazonEC2ContainerServiceFullAccess](https://console.aws.amazon.com/iam/home?region=us-east-2#/policies/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonEC2ContainerServiceFullAccess)
- [AmazonEC2ContainerRegistryPowerUser](https://console.aws.amazon.com/iam/home?region=us-east-2#/policies/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonEC2ContainerRegistryPowerUser)

Next [add a CircleCI context](https://circleci.com/gh/organizations/tmm/settings#contexts), called `butter`, along with individual project environment variables.

### `butter` context

    AWS_ACCESS_KEY_ID	••••RJXQ	
    
    AWS_ACCOUNT_ID ••••1091	
    
    AWS_DEFAULT_OUTPUT json	
    
    AWS_DEFAULT_REGION us-east-1	
    
    AWS_SECRET_ACCESS_KEY	••••Sg4h

### `api` environment variables

    AWS_ECR_REPOSITORY_NAME	butter-prod/api
    
    AWS_S3_BUCKET_NAME api-assets.butter.so
    
    DJANGO_ENV prod	
    
    DJANGO_SECRET_KEY	circleci	
    
    DJANGO_STATIC_URL	https://api-assets.butter.so/

### `nginx` environment variables

    AWS_ECR_REPOSITORY_NAME	butter-prod/nginx

### `web` environment variables

    AWS_CLOUDFRONT_DISTRIBUTION_ID [https://console.aws.amazon.com/cloudfront/]
    
    AWS_S3_BUCKET_NAME www.butter.so
    
    REACT_APP_PLAID_ENV production
    
    REACT_APP_PLAID_PUBLIC_KEY 5f198adbdf5da4ff3be8da6ecaad58