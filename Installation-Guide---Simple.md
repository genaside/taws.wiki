## Introduction
This is a guide to get Taws 0.0.2 beta up and running with minimal configurations.
I am not explaining how to install apache or to configue php, I assume you will be able to do it.

## Requirements
### Software
* Mysql
* Sphinx-Search 2.1.9 
( you could use other versions, just change the sphinx.php to the correct version )
* Apache2 ( with php support )

### Hardware
These are recommended for a pleasant experience, but you probably could manage with less 
* 4GB of RAM
* Solid State Drive with 150MB+ read/write speed and at least 6GB of freespace( it depends ).  
* CPU - Intel Core Duo or better

## Assumptions
I assume you know how to use Mysql, Apache, and the linux cli. 

## Download and Extract Source
1. Download and Extact the Taws master source [here](https://github.com/genaside/taws/archive/master.zip)

## Adding the Taws Web Interface ( local website )
1. Copy the file `./src/apache/taws.conf` to your apache vhost directory.
3. Make sure taws.conf is registered with apache. 
2. Copy the contents of `./src/web/` into a new folder `/var/www/taws/` and change the user:group to apache.
4. Make sure php is enabled for apache.
5. Restart apache.
6. Open up your favorite browser and enter 'http://localhost:4132' in the address bar.
7. You should see some php warnings for mysqli, this means we need to set up the database. 

## Create a Mysql Database
1. Create a database, `create database taws_db;`
2. Create a user for that database `GRANT ALL PRIVILEGES ON taws_db.* TO taws@localhost IDENTIFIED BY '';`
3. Flush rights `FLUSH PRIVILEGES;`
4. Make sure tables can hold up to 2GB of data. Look at 'innodb_data_file_path'

## Adding the Sphinx Search Config
1. Copy the file `./src/sphinx/conf/sphinx.conf` to the sphinx config directory( it's usally /etc/sphinx*/ )

## Add Other Sphinx files
These files contains stopwords and other data a user can use.

1. Copy the contents of `./src/sphinx/data/` and place them into `/var/sphinx/`
2. Note that Sphinx uses '/var/lib/data/' for its indexes, make sure the directory exists.

## Getting The Data to Search From
This is I/O heavy, meaning this will take a while

1. cd into the site's root directory (/var/www/taws/).
2. Run the command `sudo php middleman.php --create-tables` to create the tables.
3. Run the command `sudo php middleman.php --initial` to downlaod the csv dumps and populate the database.
4.  Run the command `sudo php middleman.php --index` to index the the database.

## You're done
Check  `http://localhost:4132` again and begin searching

## Other Notes
I notice when testing this guide that it can be more diffulcult on other destros. I have to figure what to do about that. Maybe I'll set up a install guide for different destros.    
