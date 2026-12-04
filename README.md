# Secure Deployment of PrestaShop on AWS

## Project overview

This project documents the deployment of the open-source PrestaShop 8.2.9 e-commerce application on Amazon Web Services (AWS). The application runs on an Amazon EC2 web server, while its MySQL database is hosted separately on Amazon RDS.

The objective was to provision the cloud infrastructure, deploy the application, connect it to the external database, apply basic security controls, and verify that the storefront and administration interface worked.

| Item | Configuration |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Region | Europe (Stockholm) |
| Operating system | Ubuntu Server 24.04 LTS |
| Application | PrestaShop 8.2.9 |
| Web server | Apache2 |
| PHP | 8.3 |
| Database service | Amazon RDS |
| Database engine | MySQL Community 8.4.11 |

The deployment used AWS Free Tier-eligible resource configurations. Actual eligibility and charges depend on the AWS account, service terms, and usage.

## Architecture

The deployment uses a two-tier architecture:

- **Application tier — Amazon EC2:** Ubuntu Server 24.04 LTS, Apache2, PHP 8.3, and PrestaShop 8.2.9.
- **Database tier — Amazon RDS:** A separate managed MySQL 8.4.11 database.

The RDS instance was configured with Public Accessibility disabled. Its security group allows inbound MySQL traffic on TCP port 3306 only from the EC2 web server's security group.

```text
Public users
     |
     | HTTP (TCP 80)
     v
EC2 web server
Ubuntu 24.04 / Apache2 / PHP 8.3 / PrestaShop 8.2.9
     |
     | MySQL (TCP 3306)
     | Allowed from the web server security group only
     v
Amazon RDS
MySQL Community 8.4.11
Public Accessibility: Disabled
```

## AWS resources

| Resource | Configuration used |
|---|---|
| EC2 instance | t3.micro |
| EC2 operating system | Ubuntu Server 24.04 LTS |
| EC2 storage | 8 GiB GP3 SSD |
| RDS instance class | db.t4g.micro |
| RDS storage | 20 GiB GP2 SSD |
| RDS encryption at rest | Enabled |
| Database name | prestashop |
| Database port | 3306 |
| RDS public accessibility | No |

Environment-specific identifiers, public IP addresses, DNS names, database endpoints, account details, and credentials are intentionally not published in this repository.

## 1. Configure the AWS security groups

Two security groups were created in the Europe (Stockholm) region, using the default VPC.

### Web server security group

![Web server security group inbound rules](screenshots/01_Web_Server_Security_Group.png)

The web server security group was configured with these inbound rules:

| Protocol | Port | Source | Purpose |
|---|---:|---|---|
| SSH | TCP 22 | Administrator's public IP address (/32) | Restricted server administration |
| HTTP | TCP 80 | 0.0.0.0/0 | Public storefront access |
| HTTPS | TCP 443 | 0.0.0.0/0 | Inbound rule prepared for HTTPS if TLS is configured |

SSH was restricted to the administrator's IP address rather than opened to the public internet.

### Database security group

![Database security group inbound rule](screenshots/02_Database_Security_Group.png)

The database security group had one inbound rule:

| Protocol | Port | Source | Purpose |
|---|---:|---|---|
| MySQL/Aurora | TCP 3306 | Web server security group | Allows the application server to connect to the database |

The database rule references the web server security group as its source. It does not allow MySQL connections from arbitrary public IP addresses.

## 2. Provision the Amazon RDS database

![Amazon RDS database configuration](screenshots/04_RDS_Database_Configuration.png)

A separate RDS database was created so that the application's data would not be stored on the public-facing EC2 instance.

1. Open **Amazon RDS** in the AWS Management Console and select **Create database**.
2. Select **Full configuration**.
3. Choose **MySQL Community Edition**, version **8.4.11**.
4. Select the **Free Tier** template and configure the instance class as **db.t4g.micro**.
5. Set a database identifier.
6. Configure the master username and create a strong password.
7. Set the initial database name to `prestashop`.
8. Configure storage as **20 GiB GP2 SSD** and enable encryption at rest.
9. Under Connectivity, set **Public access** to **No**.
10. Attach the database security group created in Step 1 and remove the default security group if it is not required.
11. Create the database and wait until its status is **Available**.

Record the RDS endpoint for the application configuration step. Do not publish the endpoint or database password in a public repository.

**Database settings used by the PrestaShop installer:**

| Setting | Value |
|---|---|
| Database server address | Your RDS endpoint |
| Database name | `prestashop` |
| Database username | The configured RDS master username |
| Database password | The password configured during RDS creation |
| Tables prefix | `ps_` |
| Database port | `3306` |

The deployment used the RDS master account for the application connection. For a production deployment, create a separate database user with only the permissions the application requires.

## 3. Launch the EC2 web server

![EC2 web server instance summary](screenshots/03_EC2_Web_Server_Summary.png)

1. Open **Amazon EC2** and select **Launch instance**.
2. Set the instance name to `PrestaShop-Web-Server`.
3. Select **Ubuntu Server 24.04 LTS**.
4. Select instance type **t3.micro**.
5. Configure **8 GiB GP3 SSD** storage.
6. Generate an **RSA** key pair for SSH authentication and download the private key securely.
7. Attach the web server security group created in Step 1.
8. Launch the instance and wait until its state is **Running**.
9. Note its public DNS name or public IP for SSH and browser access. Do not commit these values or the private key to GitHub.

Connect from a terminal using the downloaded private key. Replace the placeholders with your own local key path and EC2 address:

```bash
ssh -i <path-to-key.pem> ubuntu@<EC2-PUBLIC-DNS-OR-IP>
```

The SSH username for the Ubuntu image is `ubuntu`.

## 4. Install the web server environment

![SSH connection to the Ubuntu EC2 server](screenshots/05_SSH_Connection_Success.png)

![PrestaShop files deployed to the web root](screenshots/06_PrestaShop_Files_Deployed.png)

After connecting to the EC2 instance:

1. Update the Ubuntu system packages.
2. Install Apache2 and PHP 8.3.
3. Install the PHP extensions listed in the deployment report:
   - `php-mysql`
   - `php-curl`
   - `php-gd`
   - `php-intl`
   - `php-mbstring`
   - `php-soap`
   - `php-xml`
   - `php-zip`
4. Set the PHP `memory_limit` to `512M`.
5. Enable Apache's `mod_rewrite` module.
6. Download the official PrestaShop 8.2.9 release package from the PrestaShop GitHub releases to `/tmp/ps.zip`.
7. Extract the downloaded release archive. It contains a second archive named `prestashop.zip`; extract that archive into `/var/www/html/` to deploy the application files.
8. Remove Apache's default `index.html` page so it cannot take precedence over the PrestaShop application.
9. Set ownership to `www-data:www-data`, directories to `755`, and files to `644`.
10. Restart Apache.

**Environment Setup Commands (Ubuntu 24.04 LTS / PHP 8.3)**

The following commands were used to install and configure Apache, PHP and its required extensions, deploy PrestaShop 8.2.9, configure file permissions, and restart Apache.

```bash
# 1. Update packages and install Apache, PHP 8.3 and required extensions
sudo apt update
sudo apt install -y apache2 php8.3 libapache2-mod-php8.3 \
  php8.3-mysql php8.3-curl php8.3-gd php8.3-intl \
  php8.3-mbstring php8.3-soap php8.3-xml php8.3-zip \
  unzip wget

# 2. Configure PHP memory limit and enable Apache mod_rewrite
sudo sed -i 's/^memory_limit = .*/memory_limit = 512M/' \
  /etc/php/8.3/apache2/php.ini
sudo a2enmod rewrite

# 3. Download the official PrestaShop 8.2.9 release archive
wget -O /tmp/ps.zip \
  https://github.com/PrestaShop/PrestaShop/releases/download/8.2.9/prestashop_8.2.9.zip

# 4. Remove Apache's default page, if present
sudo rm -f /var/www/html/index.html

# 5. Extract the release archive, then the application archive inside it
sudo unzip -q /tmp/ps.zip -d /var/www/html/
sudo unzip -q /var/www/html/prestashop.zip -d /var/www/html/

# 6. Set ownership and permissions
sudo chown -R www-data:www-data /var/www/html/
sudo find /var/www/html/ -type d -exec chmod 755 {} \;
sudo find /var/www/html/ -type f -exec chmod 644 {} \;

# 7. Restart Apache
sudo systemctl enable --now apache2
sudo systemctl restart apache2
```

**Apache rewrite configuration for fresh reproductions:** Enabling `mod_rewrite` loads the module, but Apache must also permit the PrestaShop `.htaccess` rules to run. The following optional configuration enables overrides for the PrestaShop document root. Apply it if you use PrestaShop's rewrite rules or Friendly URLs:

```bash
sudo tee /etc/apache2/conf-available/prestashop.conf > /dev/null <<'EOF'
<Directory /var/www/html>
    AllowOverride All
    Require all granted
</Directory>
EOF

sudo a2enconf prestashop
sudo systemctl reload apache2
```

This follows the [PrestaShop Apache configuration guidance](https://devdocs.prestashop-project.org/8/basics/installation/advanced/httpd/).

## 5. Run the PrestaShop installation wizard

![PrestaShop installer database connection test](screenshots/07_PrestaShop_RDS_Connection_Verified.png)

1. Open the EC2 public DNS address in a browser using HTTP.
2. Wait for the PrestaShop 8.2.9 Installation Assistant to load.
3. Select **English** as the installation language and accept the licence terms.
4. Enter the store details:
   - Store name: `My Cyber Store`
   - Country: `Nigeria`
5. Create the administrator Back Office credentials.
6. Leave **Enable SSL** set to **No**, because HTTPS/TLS was not configured for this deployment.
7. Enable demo products to populate the store with sample catalogue data.
8. At the System Configuration stage, enter the RDS connection settings:
   - Database server address: the RDS endpoint
   - Database name: `prestashop`
   - Database username: the configured RDS username
   - Database password: the configured RDS password
   - Tables prefix: `ps_`
   - Port: `3306`
9. Select **Test your database connection now!**.
10. Continue only after the installer confirms **Database is connected**.
11. Complete the installation. The installer should display **Your installation is finished!**.

The database connection test confirmed that the EC2 application server could reach the separate RDS database over TCP port 3306.

## 6. Remove installation files after setup

![PrestaShop installation directory removed](screenshots/08_Security_Hardening_Install_Folder_Deleted.png)

![Remaining installer files removed](screenshots/08b_Installer_Files_Removed.png)

After installation, reconnect to the EC2 instance over SSH.

The following command was used to remove the PrestaShop installation directory and temporary archive, then list the web root:

```bash
sudo rm -rf /var/www/html/install /tmp/ps.zip && ls -la /var/www/html
```

The remaining installer files were then removed:

```bash
sudo rm -v /var/www/html/prestashop.zip /var/www/html/Install_PrestaShop.html /var/www/html/INSTALL.txt
```

The report records that `Install_PrestaShop.html` and `INSTALL.txt` were removed, while `prestashop.zip` had already been removed. A final check was run:

```bash
ls /var/www/html | grep -i -E "install|prestashop" || echo "No installer files remain in web root"
```

This cleanup reduces the risk of unauthorised reinstallation and avoids leaving unnecessary installer files in the public web root.

## 7. Verify the deployment

The following checks were completed:

### Storefront

![Deployed PrestaShop storefront](screenshots/09_Live_PrestaShop_Public_Storefront.png)

- Opened the public storefront in a desktop browser.
- Tested access using an external mobile data connection.
- Confirmed that the storefront loaded.
- Confirmed that the home page slider and Popular Products section displayed the demo catalogue.
- Confirmed that no HTTP 500 or database connection errors were displayed.

### Back Office

![Authenticated PrestaShop Back Office dashboard](screenshots/10_PrestaShop_Back_Office_Dashboard.png)

- Opened the PrestaShop Back Office login page.
- Authenticated using the administrator credentials created during installation.
- Confirmed that the dashboard opened successfully.

### AWS infrastructure and database

- Confirmed that the EC2 instance was in the **Running** state.
- Confirmed that the RDS instance was **Available**.
- Confirmed that RDS Public Accessibility was disabled.
- Confirmed that inbound MySQL traffic on TCP port 3306 was restricted to the web server security group.
- Confirmed that the application and database were hosted on separate AWS services.

## Security controls implemented

- **Application and database separation:** The application and database were hosted on separate AWS services.
- **Restricted database accessibility:** RDS Public Accessibility was disabled.
- **Security group referencing:** The database security group allowed inbound MySQL connections only from the web server security group.
- **Restricted SSH access:** SSH was limited to the administrator's public IP address.
- **Key-based SSH authentication:** The EC2 server was accessed using an RSA key pair.
- **Encryption at rest:** Encryption was enabled for the RDS database storage.
- **Installer cleanup:** The installation directory and remaining installer files were removed after setup.

## Limitations and possible improvements

1. **HTTPS and Custom Domain:** The deployment currently uses the EC2 public DNS address over HTTP. For production, configure a custom domain, obtain an SSL/TLS certificate through AWS Certificate Manager (ACM) for use with an Application Load Balancer or another supported AWS integration, or use Let's Encrypt, and enforce HTTPS redirects.

2. **Database Least-Privilege Access:** The deployment uses the RDS master account for the application connection. For production, create a dedicated MySQL user, such as `prestashop_user`, with only the permissions required by PrestaShop on the `prestashop` schema. These may include `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`, `INDEX`, and `DROP`, subject to the application's installation, upgrade, and maintenance requirements.

3. **Default VPC:** The deployment used the default AWS VPC and did not include a custom private-subnet architecture.

4. **High Availability and Scalability:** The deployment uses a single EC2 web server and a single RDS database instance. For production, consider a Multi-AZ RDS deployment and an EC2 Auto Scaling Group behind an Application Load Balancer to improve availability and accommodate changing traffic levels.

5. **Back Office Access-Path Hardening:** PrestaShop uses a randomized administration directory, but the Back Office remained reachable over the public internet. For production, restrict access through IP allowlisting at the web server or AWS WAF level, consider placing administrative access behind a VPN or bastion host, and enable Multi-Factor Authentication (MFA).

6. **PHP Version Compatibility:** This deployment used PHP 8.3 on Ubuntu 24.04, and the PrestaShop installation, storefront, and Back Office were verified in that environment. However, the [official PrestaShop 8 system requirements](https://devdocs.prestashop-project.org/8/basics/installation/system-requirements/) list PHP 8.1 as the recommended version for the 8.0–8.2 branch and do not list PHP 8.2 or later as supported. Treat PHP 8.3 in this project as the tested deployment environment, not as an officially supported PrestaShop 8.2 configuration. For a new production deployment, choose a PrestaShop release and PHP version combination that is officially supported and receives security updates.

## Screenshots

Add reviewed and redacted screenshots to the `screenshots/` directory. The screenshots should not expose passwords, private keys, session tokens, AWS account identifiers, public IP addresses, database endpoints, or other sensitive environment details.

| Evidence | File |
|---|---|
| Web server security group | `01_Web_Server_Security_Group.png` |
| Database security group | `02_Database_Security_Group.png` |
| EC2 web server summary | `03_EC2_Web_Server_Summary.png` |
| RDS database configuration | `04_RDS_Database_Configuration.png` |
| SSH connection | `05_SSH_Connection_Success.png` |
| PrestaShop files deployed | `06_PrestaShop_Files_Deployed.png` |
| RDS connection verified | `07_PrestaShop_RDS_Connection_Verified.png` |
| Installation directory removed | `08_Security_Hardening_Install_Folder_Deleted.png` |
| Remaining installer files removed | `08b_Installer_Files_Removed.png` |
| Storefront | `09_Live_PrestaShop_Public_Storefront.png` |
| Back Office dashboard | `10_PrestaShop_Back_Office_Dashboard.png` |


## Repository structure

```text
prestashop-aws-secure-deployment/
├── README.md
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

## Project outcome

PrestaShop 8.2.9 was deployed on an Ubuntu 24.04 LTS EC2 instance and connected to a separate Amazon RDS MySQL 8.4.11 database. The storefront and authenticated Back Office were verified, and database access was restricted to the web server security group.
