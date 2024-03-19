## Terraform set up infra
https://www.reddit.com/r/aws/comments/12yh7fh/fastterraform_terraform_tutorial_handson_labs_and/
https://github.com/omerbsezer/Fast-Terraform

## to run docker, open -a docker

### [lab00](https://github.com/omerbsezer/Fast-Terraform/blob/main/LAB00-Terraform-Install-AWS-Configuration.md) 
1. amend docker provider and point to corresponding docker.sock in main.tf 
```
docker context ls

desktop-linux *                                             **unix:///Users/hwchan/.docker/run/docker.sock**                  

And then update your provider block accordingly with the socket address

provider "docker" {
  host = "unix:///Users/hwchan/.docker/run/docker.sock"
}
```
### [lab01](https://github.com/omerbsezer/Fast-Terraform/blob/main/LAB01-Terraform-Docker-Without-Cloud.md)

```
Find out the image: https://hub.docker.com/_/microsoft-powershell

provider "docker" {
  # host    =  "npipe:////.//pipe//docker_engine"
  host = "unix:///Users/hwchan/.docker/run/docker.sock"
}


resource "docker_image" "windows" {
  # name         = "mcr.microsoft.com/powershell:lts-windowsservercore-1809"
  # name         = "mcr.microsoft.com/powershell:preview"
  name 	       = "mcr.microsoft.com/powershell:ubuntu-jammy"
  keep_locally = true
}

# unable to terraform apply

docker: Error response from daemon: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: exec: "powershell": executable file not found in $PATH: unknown.


```
### [Lab02](https://github.com/omerbsezer/Fast-Terraform/blob/main/LAB02-Resources-Basic-EC2.md)
```
provider "aws" { 
        # region = "eu-central-1"
        region = "ap-southeast-2"
}

```
```
data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  owners = ["099720109477"] # Canonical
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  tags = {
    Name = "HelloWorld"
  }
}
```

```
╷
│ Error: creating EC2 Instance: InvalidAMIID.NotFound: The image id '[ami-0d1ddd83282187d18]' does not exist
│ 	status code: 400, request id: 2c5ac614-9be8-43b5-bc60-6ba3d1d19c51

```

### [Lab03](https://github.com/omerbsezer/Fast-Terraform/blob/main/LAB03-Variables-Locals-Output-EC2.md)
summary
```
'var.xxxxx per the definition' of a variable "xxxxx"
'data.aws_iam_policy_document.admin_policy.json' per the definition of a data "aws_iam_policy_document" "admin_policy"  (with nested content)


```

Create variables.tf
```
variable "location" {
    type = string
    description = "The project region"
    # default = "eu-central-1"
    default = "ap-southeast-2"
}

variable  "availability_zone" {
    type = string
    description = "The project availability zone"
    # default = "eu-central-1c"
    default = "ap-southeast-2a"
}

 # location          =   "eu-central-1"
 # availability_zone =   "eu-central-1c"
 location          =   "ap-southeast-2"
 availability_zone =   "ap-southeast-2a"

# ami               =   "ami-0e067cc8a2b58de59" # Ubuntu 20.04 eu-central-1 Frankfurt
 ami               =   "ami-0d6f74b9139d26bf1"

```
```

In decimal notation, the first two octets (10.0) represent the network, and the third and fourth octets (0.0) are available for host addresses. This allows for a total of 2^16 (or 65,536) unique host addresses within this subnet.

IP address range "10.0.0.0/16" encompasses all IP addresses from 10.0.0.0 to 10.0.255.255. This is a large address space that can be further subdivided into smaller subnets as needed for organizing and managing resources within an AWS Virtual Private Cloud (VPC).
```

### [Lab04](https://github.com/omerbsezer/Fast-Terraform/blob/main/LAB04-Meta-Arguments-IAM-User-Group-Policy.md)
resource group - user - policy
count = length(var.user_names) vs for_each = var.user_names

```
data "aws_iam_policy_document"  as a json for 'embedding' inside an aws_iam_policy
e.g.
resource "aws_iam_policy" "admin_policy" {
  name        = "admin-policy"
  description = "Admin policy"
  policy      = data.aws_iam_policy_document.admin_policy.json
}

```

### [Lab05](https://github.com/omerbsezer/Fast-Terraform/blob/main/LAB05-Dynamic-Blocks-Security-Groups-EC2.md)
```

aws_instance.ubuntu2204: Creating...
╷
│ Error: creating EC2 Instance: InvalidKeyPair.NotFound: The key pair 'testkey' does not exist
│ 	status code: 400, request id: 511723fe-c0df-4aff-ae3f-e89cd28da0fe
│ 
│   with aws_instance.ubuntu2204,
│   on main.tf line 99, in resource "aws_instance" "ubuntu2204":
│   99: resource "aws_instance" "ubuntu2204" {
│ 


what is key_name?

SSH Authentication:
When you create an EC2 instance, you can associate it with an existing EC2 key pair. This key pair is typically used for SSH authentication when connecting to the instance from your local machine or another server. The public key of the key pair is added to the EC2 instance, allowing you to authenticate using the corresponding private key.

Access Control:
The key pair serves as a form of access control to your EC2 instances. Without the private key that corresponds to the key pair associated with an instance, users cannot SSH into the instance. This helps secure your instances by limiting access to authorized users who possess the private key.

Terraform Configuration:
In Terraform, the key_name attribute is specified within the aws_instance resource block to indicate the name of the existing key pair that should be associated with the EC2 instance being created or managed by Terraform. Terraform uses this information to configure the EC2 instance with the correct key pair during provisioning.

```
To create a key pair
![image](https://github.com/kcbear/devpos-essential/assets/26342445/fe45998c-6c22-47fe-8188-93114c83fff6)


Define a block and loop through
```
locals { <===
   ingress_rules = [{
      port        = 22
      description = "Ingress rules for port SSH"
   },
   {
      port        = 80
      description = "Ingress rules for port HTTP"
   },
   {
      port        = 443
      description = "Ingress rules for port HTTPS"
   }]
}

resource "aws_security_group" "main" {
   name        = "resource_with_dynamic_block"
   description = "Allow SSH inbound connections"
   vpc_id      =  aws_vpc.my_vpc.id 

   dynamic "ingress" {
      for_each = local.ingress_rules <===

      content {
         description = ingress.value.description
         from_port   = ingress.value.port
         to_port     = ingress.value.port
         protocol    = "tcp"
         cidr_blocks = ["0.0.0.0/0"]
      }
   }
```
### [Lab06]
```
use Data Source to fetch/retrieve data (existed resource information) from AWS


# filter/select the existed instances
# depends_on if aws_instance.instance is created

data "aws_instance" "data_instance" {
    filter {
      name = "tag:Name"
      values = ["Basic Instance"]
    }

    depends_on = [
      aws_instance.instance
    ]
} 
```
### [Lab07]
```
TBD
```
### [Lab08]
```
TBD
```
### [Lab09]
```
TBD
```
### [Lab10]
```
TBD
```
### [Lab11]
```
TBD
```

## Setup K8s cluster with 1 node
## Run a pod with a simple spring boot web page
## ingress controller, etc
## explore the lightweight K3s