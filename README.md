## Database migration from EC2 to RDS (from IaaS to PaaS)
### Introduction
This project shows how to move a MariaDB database from an EC2 instance to Amazon RDS. It includes creating a backup of the database on EC2 and restoring it on RDS. It helps users switch from managing their own database to using AWS’s managed database service.
### Prerequisites
* AWS EC2 instance with SSH access
* AWS RDS MariaDB instance (Primary)
* Security Group allowing:
Port 22 (SSH),
Port 3306 (MariaDB)
* RDS endpoint, username, and password

### Steps for Migration
#### Step 1: Create RDS Instance

1. Create RDS using following configurations:

![Instance](./Image/1.png)

![Instance](./Image/2.png)

![Instance](./Image/3.png)


![Instance](./Image/4.png)

![Instance](./Image/5.png)

![Instance](./Image/6.png)

![Instance](./Image/7.png)

![Instance](./Image/8.png)

![Instance](./Image/rds%20create%20sucessfully.png)

Note: [I am using the auto-generated RDS password, which can be found by clicking on “View Credentials” after the instance is created.]


#### Step 3: Launch EC2 Instance


![Instance](./Image/ec2%201.1.png)




![Instance](./Image/1.2.png)

![Instance](./Image/1.3.png)

![Instance](./Image/1.4.png)

![Instance](./Image/1.5.png)

#### Step 4: Connect EC2 instance to git bash terminal via SSH

1. Install MariaDB on EC2

        sudo yum update -y
        sudo yum install mariadb105-server -y
        sudo systemctl start mariadb
        sudo systemctl enable mariadb

![Instance](./Image/git%20bash%201.1.png)

2. Login to MYSQL

       sudo mysql

3. Set Password 'root'

       ALTER USER 'root'@'localhost' identified by 'root';

       exit

![Instance](./Image/1.6.png)

4. Now login with password and create database

        Sudo mysql -u root -p
        Create database myntra;
        Use Myntra;  

5. Create table and insert data in it  


       create teble user(id int, name varchar(10),Addr varchar(10)); 

       insert into user values(1,"riya", "pune"),(2, "rohan", "mumbai");

       Select * from user;

       exit;




       

       



![Instance](./Image/1.7.png)


6. Backup Local Database

       Mysqldump -u root -p myntra > mysql_bkp.sql

       enter a password 'root'


7. Now, let's connect to RDS Instance through password

       Sudo mysql -h <endpoint> -u admin -p



![Instance](./Image/1.8.png)

8. Create the database and its table on the RDS instance

       CREATE DATABASE myntra;

       USE myntra;

       CREATE TABLE user(id int, name varchar(10), Addr varchar(10));

       Show table;

![Instance](./Image/1.9.png)

9. Backup Local Database through password

          mysql -h <endpoint> -u admin -p myntra < myntra_bkp.sql


          

10. Verify Migration on RDS

         sudo mysql -h <endpoint> -u admin -p

         Show databases;

         use myntra;

         Select * from user;
  
    

![Instance](./Image/1.10.png)

The migration of all data from the EC2-hosted MariaDB database to Amazon RDS is now complete.



### Summary

This project shows how to move a MariaDB database from an EC2 server to Amazon RDS. We created a backup from EC2 and restored it on RDS. After completing these steps, all the data was successfully moved. This makes the database easier to manage because RDS handles most of the work automatically.