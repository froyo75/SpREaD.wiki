# Welcome to the SpREaD wiki!

## Overview
Spread ReD is a collection of Ansible playbooks and roles with Terraform projects to build a Red Teaming infrastructure in an automated way. 
Using Ansible with Terraform help to speedup deployment time. 

## Features
- Configure a new EC2 instance using AWS with Terraform
- Configure a new Droplet using Digital Ocean with Terraform
- Configure a new CDN using Azure RM with Terraform
- Configure a new smtp domain using Mailgun with Terraform
- Create and deploy a new VPS with firewall+sshd hardening
- Configure a new C2Proxy (with Let's Encrypt + dynamic redirect.rules support)
- Configure a new Clonesite (with Let's Encrypt support)
- Configure a new C2 (BRC4 support only)
- Configure DNS records (+ SMTP templates) using Gandi's APIs
- Configure DNS Glue records (+ SMTP templates) using Gandi's APIs
- Setup a new Evilginx2 Docker Container
- Setup a new Gophish Docker Container

## Supported Cloud Providers

|        Logo        |   Provider    |   Services   |
|:------------------:|:-------------:|:------------:|
|           <img src="https://github.com/froyo75/SpREaD/blob/6a12ddca2145bfeeddb212f8cb6d1863a589474e/images/aws.png" width="60px">         |      AWS         |      EC2        |
|   <img src="https://github.com/froyo75/SpREaD/blob/6a12ddca2145bfeeddb212f8cb6d1863a589474e/images/do.png" width="70px">    | Digital Ocean |   Droplet    |
|  <img src="https://github.com/froyo75/SpREaD/blob/7f55778f4d7988bcafba1e9eb10c56b0f27248ef/images/azure.png" width="90px">  |     Azure     |     CDN      |
| <img src="https://github.com/froyo75/SpREaD/blob/7f55778f4d7988bcafba1e9eb10c56b0f27248ef/images/mailgun.png" width="50px"> |    Mailgun    | SMTP domains |

