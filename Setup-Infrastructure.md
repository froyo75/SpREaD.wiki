## Install Ansible+Terraform+Azure CLI

**Install Ansible ([Ubuntu/Debian](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#installing-ansible-on-ubuntu))**
```shell
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common curl
sudo apt-add-repository "deb [arch=amd64] http://ppa.launchpad.net/ansible/ansible/ubuntu focal main"
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 93C4A3FD7BB9C367
sudo apt-get update && sudo apt-get install ansible
```

**Install Terraform ([Ubuntu/Debian](https://learn.hashicorp.com/tutorials/terraform/install-cli))**

```shell
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common curl
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
sudo apt-get update && sudo apt-get install terraform
```

**Install Azure CLI to authenticate with the Azure Backend with Terraform ([Ubuntu/Debian](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt))**

***Terraform Azure provider (aka azurerm) requires "az" cli tool to obtain _authentication_ token !***

```shell
sudo apt-get install ca-certificates curl apt-transport-https lsb-release gnupg
curl -sL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null
AZ_REPO=$(lsb_release -cs) echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" | sudo tee /etc/apt/sources.list.d/azure-cli.list
sudo apt-get update && sudo apt-get install azure-cli
```

## Generate an SSH Key Pair

An SSH key pair need to be defined to allow Ansible to connect to the target hosts and configure the new VPS instance. 

***<u>Quick reminder :</u> Ansible is "agentless", using SSH to push changes from a single source to multiple remote resources***

This key pair can be stored on "***./Ansible/.ssh***" folder for simplicity but need to be defined in "***Terraform/infra.env***" file using "***TF_VAR_do_ssh_public_key***" and "***TF_VAR_do_ssh_private_key***" variables.

**Create a new SSH key pair with ed25519 algorithm**
```shell
ssh-keygen -t ed25519 -C "rtops@example.com" -f ./Ansible/.ssh/id_rtops
```

## Setup environment variables

All API tokens and global variables need to be stored in "***Terraform/infra.env***" file.

```shell
TF_VAR_ansible_path=../../../Ansible
TF_VAR_aws_access_key_id=<AWS Access Key>
TF_VAR_aws_secret_access_key=<AWS Secret Access Key>
TF_VAR_aws_ssh_user=root
TF_VAR_aws_ssh_key_name=rtops
TF_VAR_aws_ssh_public_key=$TF_VAR_ansible_path/.ssh/id_rtops.pub
TF_VAR_aws_ssh_private_key=$TF_VAR_ansible_path/.ssh/id_rtops
TF_VAR_do_token=<API key Digital Ocean)>
TF_VAR_do_ssh_user=root
TF_VAR_do_ssh_key_name=rtops
TF_VAR_do_ssh_public_key=$TF_VAR_ansible_path/.ssh/id_rtops.pub
TF_VAR_do_ssh_private_key=$TF_VAR_ansible_path/.ssh/id_rtops
TF_VAR_dns_token=<API Key Registrar (e.g Gandi.net))>
TF_VAR_mailgun_token=<API key Mailgun)>
TF_VAR_op_name=rtops
#TF_LOG=debug
```

## Build a new infrastructure (for a given provider)

**Switch to a given provider folder (e.g. aws)**
```shell
cd aws
```

**Create a new folder (e.g. rtest)**
```shell
mkdir rtest
```

**Copy the folder structure as follows to keep the necessary files untouched (*-P option no-dereference, preserve links*)**
```shell
cp -P sample/* rtest/
```

**Change to the new project directory**
```shell
cd rtest/
```

**Create a variables definitions file to declare a new infrastructure as code**
*The existing "sample.tfvars" file can be modified directly to create your custom infrastructure*
```shell
mv sample.tfvars rtest.tfvars
nano rtest.tfvars
```

**Run the "*init-infra.sh*" bash script to deploy/or destroy the custom infrastructure**
```shell
./init-infra.sh rtest.tfvars <deploy|destroy>
```

## Configure a specific target using Ansible

**Run a specific playbook "init-vps.yml" against a specific target "vps_test"**
```shell
ansible-playbook -i inventory/ --limit vps_test init-vps.yml
```

**Run a specific role "configure_timezone" against a specific target "vps_test"**
```shell
# Run "setup" module to display facts from a single host "vps_test" and store them indexed at `/tmp/facts` 
ansible -m setup -i inventory vps_test
# Run "service_facts" module to return service state information as fact data against a single host "vps_test"
ansible -m service_facts -i inventory vps_test
######################################################################
ansible -i inventory -m import_role -a name=configure_timezone vps_test
```
## Configure Axiom

To set up a new Axiom instance, you need to create a new profile and add it to the Ansible folder`Ansible/axiom/<ansible_inventory_hostname>`. If no profile is found, the configuration file `Ansible/axiom/default.json` will be used instead.

## Configure Iptables

This file contains the iptables rules for a specific host`Ansible/iptables/<service_type>/<ansible_inventory_hostname>`. If no iptables rules are provided, the default rules located in `Ansible/iptables/<service_type>/rules.v4` will be used instead for the corresponding service type (e.g. c2proxy, c2server, clonesite, evilginx2, gophish, mailu, axiom, recon or website).