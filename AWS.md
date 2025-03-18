## Amazon Simple Notification Service (SNS)

- a pub/sub messaging service (e.g. server-to-server, server-to-user, etc)

![Amazon SNS Diagram](https://docs.aws.amazon.com/images/sns/latest/dg/images/sns-delivery-protocols.png)

Use case

- real-time notifications/messages to a client using SNS along with WebSockets

## Amazon SQS (Simple Queue Service)

SQS is a fully managed message queuing service provided by AWS.

https://www.datacamp.com/blog/kafka-vs-sqs

## Rough

Source:

- AWS Networking Basics For Programmers | Hands On - by Travis Media - https://www.youtube.com/watch?v=2doSoMN2xvI

Could Fundamentals
Solutions Architect
Developer

VPC
CIDR Range

10.0.0.0/24 - can't change first 24 bits
each number is 8-bit

e.g. 2 private subnets and 2 public subnets (1 for each availability zone)
need a subnet to launch EC2 instances (can't just put it in a VPC)

Gateway - connects VPC to another network (e.g. to the internet)
Route Table - contains a set of rules, called routes, that determine where network traffic from your subnet or gateway is directed
NAT Gateway (network address translation) - allows you to reach out to the internet, but prevent people from reaching in (e.g. on a private subnet)

Create a NAT Gateway in the public subnet with public connectivity
Private Route Table - add route to NAT Gateway

Network Access Control List (NACL) - like a firewall for a subnet (and is stateless)
Security group - like a firewall for the EC2 instance (and is stateful)

Identity Access Management
set MFA
- MFA - multi-factor authentication (e.g. Google Authenticator)
Billing alarm
TIP: Never use root user (it can close account, subscribe to enterprise support, delete anything, etc) for stuff
-> If you use access/secret keys you risk exposing them and losing control of the account.
CLI
- create access key
- $ aws
- $ aws configure # input access key and secret key and ...
- $ aws ec2 describe-instances
Create EC2 instance
- key pair (for ssh)
- (look for free-tier eligible)
- ...
$ ssh -i "TravisTestKeyPair.pem" ec2-user@....compute-1.amazonaws.com

Sources

1) https://stackshare.io/stackups/amazon-sns-vs-socket-io