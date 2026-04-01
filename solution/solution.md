## Solution

1. Player is given the URL http://alien-x-cv.s3-website.us-east-2.amazonaws.com/. There's no flag at this URL and bucket.
2. Player will need to use their own AWS account and configure AWS credentials with iam:* / Admin permissions on their local system. 
3. Player will need to create IAM role with s3:GetObject and s3:ListBucket permission in their own account. The trust policy can trust any IAM user on their own account.
4. Install s3-account-search using `pip install s3-account-search`. Then find the account ID - "s3-account-search arn:aws:iam::730335298712:role/testing s3://alien-x-cv/index.html" <- here `testing` is the role created in step 3
5. The output of the command will provide the account ID of S3 bucket - 975050030809 (the command might take 5-7 mins to complete)
6. Player will search for the account ID 975050030809 in public AWS resources such as EBS snapshots, public AMIs, etc in all regions
7. Theres a public AMI called Alien-X in us-east-2 (Ohio) - ami-06168199437ac3758
8. Player launchs an instance in player's AWS account in us-east-2 region with the AMI and find the flag in home directory
-- Flag Location: /home/ubuntu/flag.txt