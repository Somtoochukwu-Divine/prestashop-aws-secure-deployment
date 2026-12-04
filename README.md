# PrestaShop E-commerce Deployment on AWS

## Project overview

This project documents the deployment of an open-source PrestaShop e-commerce application on Amazon Web Services (AWS). The application was hosted on an Amazon EC2 web server, while its MySQL database was hosted separately on Amazon RDS.

The work involved setting up the AWS resources, configuring the web server, installing PrestaShop, connecting the application to the RDS database, applying basic security controls, and testing the deployment.

**Cloud Provider:** AWS  
**Region:** Europe (Stockholm)  
**Operating System:** Ubuntu Server 24.04 LTS  
**Application:** PrestaShop 8.2.9

The deployment used AWS Free Tier-eligible resource configurations.

## Architecture

The deployment uses two separate tiers:

1. **Application tier:** An Amazon EC2 instance running Ubuntu Server 24.04 LTS, Apache2, PHP 8.3, and PrestaShop.
2. **Database tier:** An Amazon RDS instance running MySQL Community 8.4.11.

The RDS instance has Public Accessibility disabled. Its security group allows inbound MySQL traffic on TCP port 3306 only from the web server's security group.

## AWS Resources

| Resource | Configuration |
|---|---|
| EC2 instance | t3.micro |
| Operating system | Ubuntu Server 24.04 LTS |
| Web server | Apache2 |
| PHP | PHP 8.3 |
| PrestaShop | 8.2.9 |
| RDS database | MySQL Community 8.4.11 |
| RDS instance class | db.t4g.micro |
| RDS storage | 20 GiB |
| RDS encryption | Encryption at rest enabled |
| RDS public accessibility | Disabled |

## Security Group Rules

| Security group | Port | Source | Purpose |
|---|---|---|---|
| Web server | TCP 22 (SSH) | Restricted administrator access | Server administration |
| Web server | TCP 80 (HTTP) | Public internet | Storefront access |
| Web server | TCP 443 (HTTPS) | Public internet | Reserved for future HTTPS configuration |
| Database | TCP 3306 (MySQL) | Web server security group only | Application-to-database connection |

## Implementation

1. Created separate security groups for the EC2 web server and RDS database.
2. Restricted SSH access to the administrator's permitted IP address.
3. Created the RDS MySQL database and disabled public accessibility.
4. Launched an EC2 instance using Ubuntu Server 24.04 LTS.
5. Installed Apache2, PHP 8.3, and the PHP extensions required by PrestaShop.
6. Downloaded and deployed PrestaShop 8.2.9 to the web server.
7. Configured PrestaShop to connect to the RDS MySQL database. The installer confirmed that the database connection was successful.
8. Removed the PrestaShop installation directory and temporary installation files after setup.
9. Tested the storefront and accessed the Back Office after authentication.

## Security Measures

- RDS Public Accessibility was disabled.
- The database security group allows inbound TCP port 3306 only from the web server security group.
- SSH access is restricted to permitted administrator access.
- RDS encryption at rest is enabled.
- The PrestaShop installation directory and temporary installation files were removed after installation.
- Database passwords, private SSH keys, public IP addresses, database endpoints, account identifiers, and other secrets or environment-specific identifiers are not included in this README.

## Testing and Verification

- Confirmed that the EC2 instance was running.
- Confirmed that the RDS database instance was available.
- Confirmed that the PrestaShop storefront loaded successfully.
- Confirmed that the application connected successfully to the RDS database during installation.
- Accessed the Back Office after authentication.

**Back Office access:** The administration interface was verified after authentication. Further access-path hardening can be considered.

## Limitations

- **HTTPS:** HTTPS was not configured for this deployment. The storefront was accessed over HTTP. The inbound TCP 443 rule was reserved for a future TLS configuration.
- **Database user:** The application was configured using the RDS master database account. A separate database user with limited permissions would be a further security improvement.
- **Network design:** The deployment used the default VPC and did not include a custom private-subnet architecture.
- **Availability:** The deployment uses a single EC2 web server and a single RDS database instance.

## Screenshots and Report

Screenshots from the deployment will be added to the screenshots directory. The full implementation report will be added to the documentation directory after sensitive details have been reviewed and redacted.

| Evidence | Screenshot |
|---|---|
| Web server security group | [01_Web_Server_Security_Group.png](screenshots/01_Web_Server_Security_Group.png) |
| Database security group | [02_Database_Security_Group.png](screenshots/02_Database_Security_Group.png) |
| EC2 web server summary | [03_EC2_Web_Server_Summary.png](screenshots/03_EC2_Web_Server_Summary.png) |
| RDS database configuration | [04_RDS_Database_Configuration.png](screenshots/04_RDS_Database_Configuration.png) |
| SSH connection | [05_SSH_Connection_Success.png](screenshots/05_SSH_Connection_Success.png) |
| PrestaShop files deployed | [06_PrestaShop_Files_Deployed.png](screenshots/06_PrestaShop_Files_Deployed.png) |
| RDS connection verified | [07_PrestaShop_RDS_Connection_Verified.png](screenshots/07_PrestaShop_RDS_Connection_Verified.png) |
| Installation directory removed | [08_Security_Hardening_Install_Folder_Deleted.png](screenshots/08_Security_Hardening_Install_Folder_Deleted.png) |
| Installer files removed | [08b_Installer_Files_Removed.png](screenshots/08b_Installer_Files_Removed.png) |
| Public storefront | [09_Live_PrestaShop_Public_Storefront.png](screenshots/09_Live_PrestaShop_Public_Storefront.png) |
| Back Office dashboard | [10_PrestaShop_Back_Office_Dashboard.png](screenshots/10_PrestaShop_Back_Office_Dashboard.png) |

The detailed deployment report will be available here: [PrestaShop AWS Deployment Report](documentation/PrestaShop_AWS_Deployment_Report.pdf).

## Repository Structure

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
    ├── 08_Security_Hardening_Install_Folder_Deleted.png
    ├── 08b_Installer_Files_Removed.png
    ├── 09_Live_PrestaShop_Public_Storefront.png
    └── 10_PrestaShop_Back_Office_Dashboard.png
```
