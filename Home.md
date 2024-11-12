### Welcome to the serverless wiki!

This is a simple code of creating a serverless function on AWS Lambda. For this, we need:
  1. serverless  framework
  2. python handler
  3. terraform

Following commands were on a WSL Ubuntu instance

### To deploy serverless function on AWS IAM account, using only serverless framework:
`cd infra` \
`serverless deploy` 

### To create infra using terraform CLI
`cd infra` \
`terraform init` \
`terraform apply` 

