## Set Up Production Environment

1. Create RDS Postgres instance

2. Add production environment variables to `.env`:

```bash
# DJANGO APP KEYS

export DJ_ENV=prod
export DJ_DB_NAME=something
export DJ_DB_USER=root
export DJ_DB_PASSWORD=zsRqfjJdDVAxhUewsqnTCxlslr
export DJ_DB_HOST=something.cxsbe1vrwmpg.us-east-1.rds.amazonaws.com
export DJ_DB_PORT=5432
export DJ_SECRET_KEY=+cg9iso$a55f3ay&)pdg3k&=lq_c*55j7oyuib=a(pi#2$oj^0

# PLAID APP KEYS

export PLAID_CLIENT_ID=5b9b1df200123c4672353c2c
export PLAID_PUBLIC_KEY=5f198f5da4f3be8da6ecaaadbdfd58
export PLAID_SECRET=5ea62a857d2361250eb7ed9358133c
export PLAID_ENV=sandbox

# REACT APP KEYS
export REACT_APP_NGROK_ID=1b2ee782
export REACT_APP_PLAID_ENV=sandbox
export REACT_APP_PLAID_PUBLIC_KEY=5f198adbdf5da4ff3be8da6ecaad58

# AWS IAM ACCESS KEYS

export AWS_ACCESS_KEY_ID=AKIATEMMAIEPJOZC74GP
export AWS_SECRET_ACCESS_KEY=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

# LETS ENCRYPT CERTIFICATE PATHS

export SSL_CERTIFICATE=/etc/nginx/certs/letsencrypt/name.crt
export SSL_CERTIFICATE_KEY=/etc/nginx/certs/letsencrypt/name.key
```

3. Build, tag, and push Docker images to [Amazon Elastic Container Registry](https://console.aws.amazon.com/ecs/home?region=us-east-1#/repositories)

4. Update `image` paths in `aws-compose.yml` (from now on you may use `bash scripts/push-aws-ecr.sh` to build, tag, and push all images)

5. [Create a new keypair on EC2](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#KeyPairs:sort=keyName)

6. Add RDS's `vpc` (`--vpc vpc_id`) and `subnets` (`--subnets subnet_1,subnet_2`) to `scripts/setup-aws-ecs.sh`

7. [Configure `ecs-cli`](https://docker-curriculum.com/#aws-ecs) with cluster info by running `bash scripts/setup-aws-ecs.sh`

8. Run deploy script `bash scripts/deploy-aws-ecs.sh` ([update RDS's security group](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_SettingUp.html#CHAP_SettingUp.SecurityGroup) to accept inbound TCP connections from ECS's security group)

If all went as planned, you can navigate to the running site. (Also, need to open up ECS security group to listen for HTTPS.)