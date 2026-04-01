# Galactic-Expedition
Village: Cloud Village  
Conference: RSA Conference 2024  
Contributor: [Hans Raj Shrivastava](https://www.linkedin.com/in/hans-infosec/)

## Cloud Service Provider Used
AWS

## Story
A team of intrepid astronauts, comprising experts in various fields, embarks on a groundbreaking mission known as the Galactic Expedition. Their mission is to explore distant planets and uncover the mysteries of the universe. Among the planets on their itinerary is a celestial body named S3 located at http://alien-x-cv.s3-website.us-east-2.amazonaws.com/. Initial scans indicate the possibility of life forms inhabiting its surface, but should they stop or keep exploring?

## Flag
FLAG-{sX1q0j9PDa4z3mF2Hk78nY5EG6uTBWrL}

## Points & Difficulty
500 - Medium

## Hints
- Check same region.
- The EC2 instance got breached due to misconfiguration.

## Services Used
1. S3 - http://alien-x-cv.s3-website.us-east-2.amazonaws.com/
2. EC2 - i-0e5d2e7f3410cf263 (ID)
3. AMI - ami-06168199437ac3758 (ID)

## Solution
Refer [solution/](./solution) directory.

## Implementation Details
- Host a simple static website in public S3 bucket.
- Launch an EC2 instance with the same AWS account and place a flag in it's home directory.
- Create a public AMI Image of the EC2 instance.
- The player is supposed to search the AMI with the AWS account ID, launch it and retrieve the flag.

## Challenge URL
http://alien-x-cv.s3-website.us-east-2.amazonaws.com/

## Contributor
- [SONxOFxHANS](https://www.linkedin.com/in/hans-infosec/)
