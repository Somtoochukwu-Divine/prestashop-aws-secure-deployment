# PrestaShop E-commerce Deployment on AWS

## Project overview

This project documents the deployment of an open-source PrestaShop e-commerce application on Amazon Web Services (AWS). The application was hosted on an Amazon EC2 web server, while its MySQL database was hosted separately on Amazon RDS.

The work focused on provisioning the cloud resources, configuring the application and database connection, applying network access restrictions, performing basic post-installation hardening, and verifying that the storefront and administration interface were accessible.

> **Status:** Private portfolio documentation. The repository is being prepared while the associated practical assessment is under review.

## Live application

- **Storefront:** http://ec2-13-60-19-141.eu-north-1.compute.amazonaws.com
- **Cloud region:** Europe (Stockholm) — `eu-north-1`

The deployment currently uses HTTP. HTTPS/TLS was not configured as part of this implementation.

## Architecture

The deployment uses a two-tier design:

1. **Application tier:** Ubuntu Server 24.04 LTS running on an Amazon EC2 `t3.micro` instance. Apache, PHP 8.3 and PrestaShop 8.2.9 were installed on this instance.
2. **Database tier:** Amazon RDS for MySQL 8.4.11, using a `db.t4g.micro` instance and a separate 20 GiB storage volume.

The RDS instance was configured with **Public accessibility disabled**. Its security group permits inbound MySQL traffic on TCP port 3306 only from the EC2 web server's security group.

## Technologies and services

- Amazon EC2
- Amazon RDS for MySQL
- AWS VPC security groups
- Ubuntu Server 24.04 LTS
- Apache HTTP Server
- PHP 8.3 and required PHP extensions
- PrestaShop 8.2.9
- SSH
- MySQL

## Implementation summary

1. Created separate security groups for the web server and database.
2. Configured the web server security group to allow HTTP (TCP 80) and HTTPS (TCP 443) from the internet, and SSH (TCP 22) from the administrator's IP address.
3. Provisioned the RDS MySQL database separately from the application server and disabled public accessibility.
4. Launched the EC2 instance using Ubuntu Server 24.04 LTS.
5. Installed and configured Apache, PHP and the extensions required by PrestaShop.
6. Deployed PrestaShop 8.2.9 to the web root and connected it to the RDS database.
7. Removed the PrestaShop installation directory after setup.
8. Verified the public storefront and authenticated access to the PrestaShop Back Office.

## Security considerations

- The database is hosted separately from the application server.
- RDS public accessibility is disabled.
- Database ingress is restricted to the web server security group on TCP port 3306.
- SSH ingress is restricted to the administrator's IP address.
- The PrestaShop installation directory was removed after installation.
- Credentials, private keys and other secrets are intentionally excluded from this repository.

**Known limitation:** The storefront is served over HTTP in this deployment. HTTPS/TLS should be configured before using the store for real customers or handling sensitive information.

## Evidence and documentation

The detailed implementation report and screenshots will be added to this repository after a final review and redaction of account-specific or sensitive information.

Planned structure:

```text
prestashop-aws-secure-deployment/
├── README.md
├── documentation/
│   └── PrestaShop_AWS_Deployment_Report.pdf
└── screenshots/
    ├── 01_Web_Server_Security_Group.png
    ├── 02_Database_Security_Group.png
    ├── 03_EC2_Web_Server_Summary.png
    ├── 04_RDS_Database_Configuration.png
    ├── 05_SSH_Connection_Success.png
    ├── 06_PrestaShop_Files_Deployed.png
    ├── 07_PrestaShop_RDS_Connection_Verified.png
    ├── 08_Security_Hardening.png
    ├── 09_Live_Storefront.png
    └── 10_Back_Office_Dashboard.png
```

## Disclaimer

This repository contains deployment documentation for learning and portfolio purposes. PrestaShop is an open-source application; this project documents its deployment and configuration rather than development of the PrestaShop software itself.
