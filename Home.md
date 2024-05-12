# Welcome to the SpREaD wiki!

## Overview
SpREaD is a framework for building a Red Team infrastructure in an automated way. It includes a collection of Terraform projects, Ansible playbooks, and roles to help speed up deployment time.

## Example of C2 infrastructure

<img src="https://github.com/froyo75/SpREaD/blob/23c2fb5e71a88eee20986131266cbda20aad3ae0/images/schema.png" width="950px">

## Features
- Configure a new EC2 instance using AWS with Terraform
- Configure a new Droplet using Digital Ocean with Terraform
- Configure a new CDN using Azure RM with Terraform
- Configure a new smtp domain using Mailgun with Terraform
- Create and deploy a new VPS with firewall+sshd hardening
- Configure a new C2Proxy (with Let's Encrypt + dynamic redirect.rules support)
- Configure a new Clonesite (with Let's Encrypt support)
- Configure a new C2 server ([Havoc](https://havocframework.com/), [BRC4](https://bruteratel.com/) and [Cobalt Strike](https://www.cobaltstrike.com/) support only)
- Configure DNS records (+ SMTP templates) using Gandi's APIs
- Configure DNS Glue records (+ SMTP templates) using Gandi's APIs
- Setup a new [Evilginx3](https://github.com/kgretzky/evilginx2) Docker Container
- Setup a new [Evilginx3](https://github.com/kgretzky/evilginx2) Docker Container with CDN support
- Setup a new [Gophish](https://github.com/kgretzky/gophish) Docker Container with Evilginx support
- Setup a new [Gophish](https://github.com/gophish/gophish) Docker Container
- Setup a new [Mailu](https://github.com/Mailu/Mailu) Docker Container
- Setup a new [NextCloud](https://github.com/nextcloud) Docker Container
- Configure and deploy a new [Axiom](https://github.com/pry0cc/axiom) controller

## Supported Cloud Providers
|        Logo        |   Provider    |   Services   |
|:------------------:|:-------------:|:------------:|
|           <img src="https://github.com/froyo75/SpREaD/blob/6a12ddca2145bfeeddb212f8cb6d1863a589474e/images/aws.png" width="60px">         |      AWS         |      EC2        |
|   <img src="https://github.com/froyo75/SpREaD/blob/6a12ddca2145bfeeddb212f8cb6d1863a589474e/images/do.png" width="70px">    | Digital Ocean |   Droplet    |
|  <img src="https://github.com/froyo75/SpREaD/blob/7f55778f4d7988bcafba1e9eb10c56b0f27248ef/images/azure.png" width="90px">  |     Azure     |     CDN      |
| <img src="https://github.com/froyo75/SpREaD/blob/7f55778f4d7988bcafba1e9eb10c56b0f27248ef/images/mailgun.png" width="50px"> |    Mailgun    | SMTP domains |

## Supported Registrars
|        Logo        |   Provider    |   Services   |
|:------------------:|:-------------:|:------------:|
|            <img src="https://github.com/froyo75/SpREaD/blob/f4642984e2c8217a005883cc0826f04a07c7e0a8/images/gandi.jpg" width="100px">        |      Gandi.net         |      DNS        |

## Supported C2 Frameworks
|        Logo        |   Name    |   License   |
|:------------------:|:-------------:|:------------:|
|            <img src="https://github.com/froyo75/SpREaD/blob/f4642984e2c8217a005883cc0826f04a07c7e0a8/images/brc4.png" width="70px">        |      Brute Ratel C4         |      Commercial        |
|            <img src="https://github.com/froyo75/SpREaD/blob/fed8ba06b30437b9cb991a50884852ad5feb242a/images/cobaltstrike.png" width="250px">        |      Cobalt Strike         |      Commercial        |
|            <img src="https://github.com/froyo75/SpREaD/blob/25ac37589e5f09c58a6b65a3916d2b682ca40a76/images/havoc.png" width="70px">        |      Havoc         |      Open Source        |

## Docker Containers
|         Logo         |  Service  |    Image Path    |
|:--------------------:|:---------:|:----------------:|
| <img src="https://github.com/froyo75/SpREaD/blob/f4642984e2c8217a005883cc0826f04a07c7e0a8/images/evilginx2.png" width="70px"> | Evilginx3 | Docker/evilginx |
|  <img src="https://github.com/froyo75/SpREaD/blob/f4642984e2c8217a005883cc0826f04a07c7e0a8/images/gophish.png" width="50px">  |  Gophish  |  Docker/gophish  |
|  <img src="https://github.com/froyo75/SpREaD/blob/f4642984e2c8217a005883cc0826f04a07c7e0a8/images/gophish.png" width="50px">  |  Gophish-Evilginx (integration only)  |  Docker/gophish-evilginx  |
|  <img src="https://github.com/froyo75/SpREaD/blob/f4642984e2c8217a005883cc0826f04a07c7e0a8/images/mailu.png" width="70px">  |  Mailu  |  Docker/mailu  |
|  <img src="https://github.com/froyo75/SpREaD/blob/25ac37589e5f09c58a6b65a3916d2b682ca40a76/images/nextcloud.png" width="60px">  |  NextCloud  |  Docker/nextcloud  |

## Additional Support
|       Logo        |  Service   |
|:-----------------:| --- |
| <img src="https://github.com/froyo75/SpREaD/blob/af0374d30821ff36740c0ac1f552420b816dc8f5/images/axiom.png" width="350px"> |   Axiom  |