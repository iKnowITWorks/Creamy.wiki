# Installation

Creamy only has three-step installation process to have your Creamy CRM up and running in just minutes.

## Step 1
Go to the web root directory where you want to install the Creamy CRM and then clone the git:

    cd /var/www/html
    
    git clone https://github.com/iKnowITWorks/CreamyCRM creamy

## Step 2
Create a new database to be used by the CRM:

    CREATE DATABASE db_creamcrm;

Create a new user and grant all privileges to the newly created database:

    CREATE USER 'creamcrm'@'localhost' IDENTIFIED BY 'creamcrm';
    
    GRANT ALL PRIVILEGES ON db_creamcrm.* TO 'creamcrm'@'localhost';

## Step 3
Open the URL where you installed the CRM and fill-up all the necessary fields on the installation page. In our case, it's inside the sub-directory `creamy`.

    http://localhost/creamy/

![](http://iknowitworks.org/images/creamy_install.png)

And click **Start**.