### Welcome to the serverless wiki!

This is a simple code of creating a serverless function on AWS Lambda. For this, we need:
  1. serverless  framework
  2. python handler
  3. terraform

Following commands were run on a WSL Ubuntu instance
### Ensure that the correct access|secret keys are set, double check the same using `aws configure` 
`AWS Access Key ID [****************2AGN]:` \
`AWS Secret Access Key [****************UJrO]:` \
`Default region name [ap-south-1]:` \
`Default output format [json]:`

### To deploy serverless function on AWS IAM account, using only serverless framework:
`cd infra` \
`serverless deploy` 

### To create infra using terraform CLI
`cd infra` \
`terraform init` \
`terraform apply` 

### To test locally
`cd infra` \
`serverless invoke local --function saveFeedback --path mock-event.json` 

One might face an issue like this \
`ModuleNotFoundError: No module named 'boto3'` 

To fix, follow steps as below: 

1. attach to a virtual environment to run and install python modules in isolation \
`python3 -m venv myenv` \
`source myenv/bin/activate`
2. install boto3 modules \
`pip3 install boto3`

The output of local test will be a simple json on stdout


### To ensure the terraform state file is persistently saved
Github workflow was unable to create and destroy infra on AWS because of unavailable terraform state file. This happens because the tfstate file was getting created on ephemeral github build agents. To avoid this, use terraform backend block to specify a directory under S3 bucket on AWS
```
terraform {
  backend "s3" {
    bucket         = "serverless-framework-deployments-ap-south-1-3264d127-bbb4"
    key            = "tfstate/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-lock-table"
    encrypt        = true
  }
}

```