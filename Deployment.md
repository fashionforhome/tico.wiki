To deploy "TiCo" you will need a web server and a few other things:

### Requirements

1. [A web server (no PHP needed)](https://httpd.apache.org/)
2. [Apache FOP](https://xmlgraphics.apache.org/fop/)
3. [Java](https://www.java.com/de/download/)
4. [CUPS](https://de.wikipedia.org/wiki/Common_Unix_Printing_System)
5. [Composer](https://getcomposer.org/)
6. [Jira](https://de.atlassian.com/software/jira)
7. [gulpt] (http://gulpjs.com/)
7. [bower] (http://bower.io/)

####Configure the Jira API:
You have to fill your login credentials in the .env file as:

JIRA_USERNAME=--JiraUsername--

JIRA_PASSWORD=--JiraPassword--

FOP_PATH=--Path to your FOP file--


Also you have to adjust the config/jira.php config file, to be more precisely you have to adjust the basUrl to your RestAPI URL e.g.: 'baseUrl' => 'https://yourJira.jira.com/rest/api/2/issue/',

####Configure the printer:
The printer you want to use have to be installed over cups, and has to be usable as a printer queue. The standard name for the queue is "ticketprinter", but in can be adjusted in the config/printer.php e.g.: 'printerName' => 'ticketprinter'

### Build the tool:
to build the tool you have to run:

`composer install`

`bower install`

`gulp`