# terraform
brew install hashicorp/tap/terraform
brew upgrade hashicorp/tap/terraform

terraform --version

terraform -help

terraform init -- initialize
terraform plan  -- dry run
terraform apply
terraform destroy


set credentials as environment variables

bashexport AWS_ACCESS_KEY_ID="your-access-key-id"
export AWS_SECRET_ACCESS_KEY="your-secret-access-key"
export AWS_DEFAULT_REGION="us-east-1"   # or whatever region you're using

Then run terraform plan again in the same terminal session.


Check if you have it:

aws --version
If that gives an error, install it (macOS):

brew install awscli
Step 3: Configure your credentials

aws configure

AWS Access Key ID [None]: <paste your access key id>
AWS Secret Access Key [None]: <paste your secret access key>
Default region name [None]: us-east-1   (or your preferred region)
Default output format [None]: json
Step 4: Verify it worked

aws sts get-caller-identity
This should print back your account ID, user ARN, etc. — confirming the credentials are valid.

Then go back and run:

terraform plan



