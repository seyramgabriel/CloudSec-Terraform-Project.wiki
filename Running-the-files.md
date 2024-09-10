## How to run the configuration files

* git clone the repo 
```
git clone https://github.com/seyramgabriel/CloudSec-Terraform-Project
```
* move into the source directory
```
cd source/
```
* Open to the variable.tf file and edit default values (such as resource names, cidr blocks, ACMS certificate) to your choice.
* Modify the domain name to your domain name
* Run 
```
terraform validate
```