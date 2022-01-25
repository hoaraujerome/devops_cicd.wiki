Welcome to the devops_cicd wiki!

# DevOps With Terraform
https://cloudcasts.io/course/terraform/environment-directories

https://github.com/cloudcastsapp/terraform-course

# CIDR Calculator
https://www.davidc.net/sites/default/subnets/subnets.html

https://cidr.xyz

# Jenkins As Code
https://www.linkedin.com/pulse/make-your-jenkins-code-gain-speed-guilherme-sesterheim/

https://github.com/guisesterheim/Jenkins-As-Code


# Amazon Linux 2 AMI (HVM) - Kernel 5.10, SSD Volume Type 
## AWS API 
`aws ec2 describe-images --owners=amazon --filters "Name=architecture,Values=x86_64" "Name=virtualization-type,Values=hvm" "Name=name,Values=amzn2-ami-kernel-5.10*" "Name=block-device-mapping.volume-type,Values=gp2"`

## Terraform
data "aws_ami" "amazon_linux" {
  most_recent = true
  name_regex  = "amzn2-ami-kernel-5.10*"

  filter {
    name   = "state"
    values = ["available"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  filter {
    name   = "block-device-mapping.volume-type"
    values = ["gp2"]
  }

  owners = ["amazon"]
}