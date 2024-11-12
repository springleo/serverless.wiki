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