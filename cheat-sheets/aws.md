aws configure list-profiles
aws configure list --profile PROFILE
aws login --profile PROFILE
# run this when logged out of aws or when local credentials expire
eval "$(aws configure export-credentials --profile PROFILE --format env)"
aws sts get-caller-identity --profile PROFILE
aws sts get-caller-identity --profile PROFILE
aws configure get region --profile PROFILE
"eu-north-1" # Use your project's actual region