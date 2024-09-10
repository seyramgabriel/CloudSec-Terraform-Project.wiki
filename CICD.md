This repo deploys the terraform configuration using the .github/workflows/action.yml file.

It is set to be triggered manually, by choosing either "apply" or "destroy" as inputs.

It also uses AWS access key and secret key defined in the repository secret to authenticate to the AWS account.

The load balancer dns is to be output once an apply is complete. 


