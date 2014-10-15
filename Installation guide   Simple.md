This is a very simple and quick guide to get Taws up and running with minimal configurations. Currently mysql is being supported now.
WARNING: This is for a beta, Iam not liable if something goes wrong. 
## Dependencies
* A SQL engine ( Mysql ) Note: Only mysql is supported for now
* Sphinx 2.1.9 
* Apache with php support
## Assumptions
I assume you know some bash and linux
## Download and extract
download the sorace and extract it, so that you have a folder call taws(taws-master)
## Using The Installer Script
The installer.sh will get the files out of the source folder and place it in the right locations. Make sure you read all the steps before uning the installer.sh
1. The apache vhost config for taws will be installer in '/etc/apache2/vhosts.d/'
2. The installer will copy the web interface to  '/var/www/taws/', if you don't like that location then change the 'site_dir' value in installer.sh
3. The sphinx.conf will be to the correct place of '/etc/sphinx/', if you already have other configerations in there that you dont want changed then just copy a portion of taws' source file from the top until #### END OF TAWS DEFINATION ####, and insert it anywere in your own sphinx.conf 
4. Extra data for sphinx will be copied to /var/sphinx/
5. Read the installer to see you under stand what will be happening, its not a big file,
Now your rady to use the installer
1. cd into to the taws folder
2. run the instaler.sh
## Mysql
In mysql
1. Create a database, perferbly named taws_data -> 'create database taws_data;'
2. Create a user for that database 'grant ALL PRIVILEGES ON roundcube.* TO taws@localhost IDENTIFIED BY 'password_goes_here';
 flush privileges;'
## View The Web Site
1. make sure you restert yur apache server
2. Open your favorit browser and enete 'http://localhost:4132' in the address bar
3. you see the site then your almost there, if not then something went wrong.
## Getting The Data to Search From
1. cd into the site's root directory (/var/www/taws/) and run the command 'sudo php middleman.php --update', this will update the the database for you, but it will take a while.
2. When its done , you can go back to the site and begin searching.
> dddddd > 