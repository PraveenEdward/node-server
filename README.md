## Simple CRUD based App using Express and MySQL to manage a name list.

## Frontend : Html, css, javascript
## backend : nodejs, Express Framework
## database : mysql

## Features:

✅ Add a name  
✅ Get all names  
✅ Get a name by ID  
✅ Update a name  
✅ Delete a name  


### Install mysql

```
sudo apt install mysql-server -y
```

### login into mysql server and set password for root user

```
sudo mysql
```

```
ALTER USER 'root'@'localhost' IDENTIFIED BY 'YourStrongPassword@123';
FLUSH PRIVILEGES;
exit;
```
### verify mysql login with password and create database named node

```
sudo mysql -u root -p
````

```
create database node;
```


### Clone the Repo in your Machine
```
git clone <url>
```


### Install Node.js on your server, use the following commands:

```
sudo apt update -y
curl -fsSL https://deb.nodesource.com/setup_21.x | sudo -E bash -
sudo apt install -y nodejs
```
Check version:

```
node -v
npm -v
```

## Install dependencies from node package manager
```
cd nodeserver
sudo npm install express mysql2 dotenv
```


### create a .env file for database connection     
```
DB_TYPE=rds
DB_HOST=localhost
DB_USER=root
DB_PASS=<your_password>
DB_NAME=node
DB_PORT=3306
```
 

### Start the Server

```node server.js```

### Open the Website using

`http://<server-ip>:3000`

