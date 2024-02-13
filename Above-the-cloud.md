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
  name         = "mcr.microsoft.com/powershell:latest"
  keep_locally = true
}



```


## Setup K8s cluster with 1 node
## Run a pod with a simple spring boot web page
## ingress controller, etc
## explore the lightweight K3s