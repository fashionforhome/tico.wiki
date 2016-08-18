To deploy "TiCo" you will need a web server and a few other things:

### Requirements

1. [A web server (no PHP needed)](https://httpd.apache.org/)
2. [Apache FOP](https://xmlgraphics.apache.org/fop/)
3. [Java](https://www.java.com/de/download/)
4. [CUPS](https://de.wikipedia.org/wiki/Common_Unix_Printing_System)
5. [Composer](https://getcomposer.org/)
6. [Jira](https://de.atlassian.com/software/jira)
7. [gulp] (http://gulpjs.com/)
8. [bower] (http://bower.io/)

####Configure the Jira API:
You have to fill your login credentials in the .env file as:

JIRA_USERNAME=--JiraUsername--

JIRA_PASSWORD=--JiraPassword--

FOP_PATH=--Path to your FOP file--


Also you have to create the _config/jira.php_ config file. Therefor you copy or rename the _config/jira.php.example_ file.

    cp config/jira.php.example config/jira.php
    
Then you open this file with your favourite editor.

    vi config/jira.php
    
Now change the basUrl to your RestAPI URL e.g.: 'baseUrl' => 'https://yourJira.atlassian.net/rest/api/2/issue/'.
Optional you can also setup the custom fields. Custom fields in Jira are fields which are set individual on every Jira installation. _Tico_ supports the following information to be printed:

* devTeam
* epic
* sprintName
* storyPoints

Just map your custom field from Jira (e.g. customfield_10300) to the corresponding information.

####Configure the printer:
The printer you want to use have to be installed over cups, and has to be usable as a printer queue. The standard name for the queue is "ticketprinter", but in can be adjusted in the config/printer.php e.g.: 'printerName' => 'ticketprinter'

### Setup the software stack on Ubuntu 14.04

You can use the [SiSa-Project](https://bitbucket.org/Rebel-L/sisa) to install NodeJS, PHP5-CLI and Composer. Therefor you need [chef-solo](https://docs.chef.io/chef_solo.html). You find an example configuration in the [Vagrant](https://github.com/fashionforhome/tico/blob/master/Vagrantfile)-File of this repository.  
For the rest some manual work has to be done. Use the terminal of your server and run the following commands:

    sudo apt-get install apache2 php5 php5-curl php5-sqlite php5-xsl fop
    sudo npm -g install bower
    git clone https://github.com/fashionforhome/tico.git [your_project_folder]

ATTENTION: if you use rebel-l/sisa server setup then do the following:
    
    git clone https://github.com/fashionforhome/tico.git [your_project_folder]
    cd [your_project_folder]
    composer install
    vagrant up

    ssh [your vm]
    sudo apt-get install php5.6-curl php5.6-sqlite php5.6-xsl php5.6-mbstring fop
    sudo npm -g install bower
 
### Build the tool:
To build the tool you have to run:

    cd [your_project_folder]
    composer install
    npm install
    bower install
    gulp
    php artisan key:generate
    touch storage/database.sqlite
    sudo chown -R root:www-data [your_project_folder]
    sudo chmod -R 775 storage
    php artisan migrate
    
### Configure the apache virtual host
Now you have to edit your virtual host configuration with your favourite editor at _/etc/apache2/sites-available/000-default.conf_. It should look like the following:
    
    <VirtualHost *:80>
    
            ServerName [your_server_name]
            DocumentRoot [your_project_folder]/public
    
            <Directory />
                    Options FollowSymLinks
                    AllowOverride None
            </Directory>
            <Directory [your_project_folder]>
                    AllowOverride All
            </Directory>
    
            ErrorLog ${APACHE_LOG_DIR}/error.log
            LogLevel warn
            CustomLog ${APACHE_LOG_DIR}/access.log combined
            
    </VirtualHost>

At last enable the rewrite module and restart apache:

    sudo a2enmod rewrite
    sudo service apache2 restart
    