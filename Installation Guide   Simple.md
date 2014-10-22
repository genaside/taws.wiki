# Don't intstall, there are too many changes being made for this guide to work properly. 
## Introduction
This is a guide to get Taws up and running with minimal configurations.

## Dependencies
* Mysql
* Sphinx-Search 2.1.9
* Apache2 ( with php support )

## Assumptions
I assume you know how to use Mysql, Apache, and the linux cli. 

## Download and Extract Source
1. Download the taws master source [here](https://github.com/genaside/taws/archive/master.zip)
2. Extract the zip file

## Adding the Taws Web Interface ( local website )
1. Copy the file `./src/apache/taws.conf` to your apache vhost directory.
2. Copy the contents of `./src/web/` into a new folder `/var/www/taws/`.
3. Make sure taws.conf is registered with apache. 
4. Restart apache.
5. Open up your favorite browser and enter 'http://localhost:4132' in the address bar.
6. You should see the site, if not then something is wrong and you'll need to fix it before continuing. 

## Create a Mysql Database
1. Create a database, `create database taws_db;`
2. Create a user for that database `GRANT ALL PRIVILEGES ON taws_db.* TO taws@localhost IDENTIFIED BY '';`
3. Flush rights `FLUSH PRIVILEGES;`

## Adding the Sphinx Search Config
1. Copy the file `./src/sphinx/conf/sphinx.conf` to the sphinx config directory( it's usally /etc/sphinx*/ )

## Add Other Sphinx files
These files contains stopwords and other data a user can use.
1. Copy the contents of `./src/sphinx/data/` and place them into `/var/sphinx/`


## Getting The Data to Search From
1. cd into the site's root directory (/var/www/taws/) and run the command `sudo php middleman.php --update`, this will update the the database for you, but it will take a while.
2. When its done , you can go back to the site and begin your searches.

## Other Notes
I notice when testing this guide that it can be more diffulcult on other destros. I have to figure what to do about that.   
