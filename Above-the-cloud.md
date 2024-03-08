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
TBD
```
### [Lab06]
```
TBD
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