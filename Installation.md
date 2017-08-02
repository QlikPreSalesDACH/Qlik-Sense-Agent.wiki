### Requirements:

**General**
* Qlik Sense June 2017
* Governed Metrics Service 2.0.5
* Node.js 6.11.0

**Frontend (Mashup)**
* refer to [Qlik Sense System Clients Requirements](http://help.qlik.com/en-US/sense/June2017/Subsystems/PlanningQlikSenseDeployments/Content/Introduction/system-requirements.htm)

--------

### Unpack the package:

#### Installation
#
This sections describes how to install physically all necessary project files from the zip package to your local drive using npm (node package manager).

1. After downloading the project please extract the content of the zip package to a dedicated folder on your harddisk (e.g. C.\node\QSA).
2. Run command line prompt (cmd) as an administrator and navigate to your dedicated folder.
3. Run "**npm install**"
npm will install all required packages in the folder node_modules
![npm install](https://raw.githubusercontent.com/QlikPreSalesDACH/Qlik-Sense-Agent/master/docs/img/6.png)

4. All files are stored now.


#### App
#
The app will gather all necessary metadata from your BI environment. The app is stored under "bin/QSA - Metadata App.qvf".
    
1. [Import](http://help.qlik.com/en-US/sense/June2017/Subsystems/ManagementConsole/Content/import-apps.htm) the application into your Qlik Sense QMC.
2. Open the imported application through the Qlik Sense HUB.
3. In order to gather all information from your Qlik Sense Enterprise System you need to create a Dataconnection for the Qlik PostgreSQL Database.
![npm install](https://raw.githubusercontent.com/QlikPreSalesDACH/Qlik-Sense-Agent/master/docs/img/8.png)
4. Test the connection. If it is possible to connect to the database successfully reload the application.

#### QSA Backend
#### Configure Usecases

--------

### Run the solution:
