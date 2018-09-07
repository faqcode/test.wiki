Azure optimization
High availability, security, performance, cost

report =>Impacted resources, recommandations


Methods of creating VM
Azure Portal
ARM template
Azure Powershell
Visual Studio

Basic series
A0/A1/A2/A3/A4 
Standard series
Standard A0/A1/A2/A3/A4/A8/A9/A10/A11
Standard D1/D2/D3/D4/D11/D12/D13/D16
Standard D1_V2/D2_V2/D3_V2/D4_V2/D5_V2/D11_V2/D12_V2/D13_V2/D14_V2
Standard DS1/DS2/DS3/DS4/DS11/DS12/DS13/DS14
Standard G1/G2/G3/G4/G5
Standard GS1/GS2/GS3/GS4/GS5

Web / Worker role
Fault domain
Hardware fails work load keeps running, A fault domain represents a single point of failure

Uptime Domain
Collection of resource that can be updated at the same time

Availability Sets
Method of allowing to deploy workload, that a fault or an update does not bring the workload down
workload distributed across fault and updgarde domains when added to an availability set

Azure Network Architecture
Point-to-site VPN             =>Allows connection from individual computers to VM's on Azure
Site-to-site VPN =>Used for connecting on-prepmises network to Azure networks, VPN tunnle between in premises router and Azure
Express Route                   =>Dedicated private high throughput network connection between on premises network environment and data center 

Create self signed certificate 
Azure Load Balancer will distrinute load  =>Internet facing load balancer / internal load balancer

NSG =>input/output rules, works on one or more VM's


Azure Availability
Distributed systems differ in the cloud
spanning in cloud, avalability zones
Avoid any single point of failure
Azure Services
Compute/Networking/Storage/Databases/Data and Analytices/Artficial & Congnitive services/IOT/Enterprise Integration (Messaging,directory services )/Monitoring Management

Patterns of High Availability

Storage 
Azure Storage 
Storage Types
Files, Blobs, Queue, Disk
Access
Role based

Azure Storage: Blob, File, Table, Queue  
Blobs are accessible through URLs, SDKs/APIs for programmatically working with blob storage .NET SDK, Java, PHP, node JS, Ruby
REST API for all storage services useable by any application which can send/receive HTTP or HTTPS requests/responses



Cloud Compute  =>Avoids over provisioning, 
Physical or Virtual Servers
Application Platform
Container Runtime
Functions (Serverlesss platform)

Azure VM            =>On demand virtual servers, virtual instances, custom VM images, horisontal/verti sc, multiple storage options, availability sets vs scale sets

Azure App Service=>Managed platform for runningn web apps, API's, Jobs, Integration with CI/CD tools
Azure Functions=>Event-driven code run as a service, pay per use, 
Azure Container Service
Azure Batch
Azure Service Fabric

Azure Service Integration=>Azure Logic Apps, Azure Service Bus, Azure Event Grid, Azure API managment, Azure Event Hubs, Azure Data Factory

Azure Service=>Reliable messaging service in the cloud, 



Virtual Machine Provisioning using PowerShell:  
New-AzureQuickVM –Windows –ServiceName "MySvc1" –name "MyWinVM1" –ImageName $image –Password $adminPasswd

This use combination of commands to build a configuration object for VM. Command line to use is 
New-AzureVMConfig

provisioning through ARM templete
New-AzureRmResourceGroupDeployment 


Virtual Machine Scalability (Scaleset), Scale Set are an Azure compute resources you can deploy and manage a set of identical VMs

Azure Optimization
Azure Advisor analyzes your resource configuration and usage telemetry and recommends solutions to reduce costs and improve the security, performance, and reliability of your applications



Azure Stack Scale Unit –Implementation 

Azure Kubernetes Service (AKS):Kubernetes is an open source container management tool. It is a Go-Lang based, lightweight, and portable application. You can set up a Kubernetes cluster to deploy, manage, and scale the Docker container applications on multiple hosts.





Building an Azure Template

An Azure Template is a JSON file that captures the infrastructure requirements of your application. An Azure Template defines a number of related resources that are required by your application. Each resource represents a manageable entity, such as an Azure Website, a virtual machine, a SQL database, an identity, a load balancer, or an autos-scaling rule, etc.

The ARM template is broken down into four sections: Parameters, Variables, Resources and Outputs. Only one section is actually required to have content - resources - the others help to make the templates more dynamic and flexible.




Azure automate the common activities of Azure, creation, deployment, monitoring, and maintenance of resources in your Microsoft Azure environment using runbooks, which ultimately uses Windows PowerShell workflows.

An Automation Credential is both a username and password that can be used with Windows PowerShell commands or a certificate that is uploaded to the server. We will use certificate based approach. Therefore we need certificate to authenticate azure subscription. Best way is to use self-signed certificate either created from makecert command or created from IIS itself.

Inetmgr=>Server Certificate=>Create Self-Signed Certificate


===============================================
Puppet
Puppet is Ruby -based configuration management software, and it can run in either client-server or stand-alone mode. It can be used to manage configuration on UNIX (including OS X), Linux, and Microsoft Windows platforms. It is designed to interact with your hosts in continuous fashion,Unlike other provisioning tools that build your hosts and leave them on their own. 

=>Install Puppet master on server machine                                          sudo yum -y install puppetserver
=>Update the memory allocation for puppet master
=>Start and enable the puppet server                                                     sudo systemctl start puppetserver                                           sudo systemctl enable puppetserver
=> Install Puppet agent on desktop or client machine (desktop.example.com) and run the puppet agent as a service                 sudo yum -y install puppet-agent
=> Start and enable the puppet agent on client node
=> Configure certificates on both server and desktop sudo vi /etc/puppetlabs/puppet/puppet.conf  
=>Open firewall port from server for desktop to connect  8140 TCP port for connection
=>Restart the puppet server and puppet agent sudo systemctl restart puppetserver sudo systemctl restart puppet 
=>Verify puppet client by running the below on desktop.example.com machine sudo /opt/puppetlabs/bin/puppet agent --test  --noop

===============================================
Jenkins

Steps to install jenkins in local machine
At first, install Java8 if you haven't installed it yet
download Jenkins from here: https://jenkins-ci.org/
And start the installation of Jenkins

On CMD, go to the directory where you installed Jenkins and start Jenkins:
cd "C:\Program Files (x86)\Jenkins"
java -jar jenkins.war

Now, on a browser, go to "http://localhost:8080" and write your password. The password should be at:
C:\Program Files (x86)\Jenkins\secrets\initialAdminPassword

Install apache tomcat server
Download latest jenkins war file from http://jenkins-ci.org/
Deploy jenkins.war file in tomcat webapps folder
Once jenkins.war deployed successfully, start the tomcat server
Open http://localhost:8080/jenkins in browser once server starts properly
Now configure JDK and ANT which can be used to build the project
Install File System SCM Plugin from Manage Jenkins >> Manage Plugins section
This plugin is useful to read code from File system. If you want to read code from SVN or other repository , then you may have to install more related plugins
Now create new job to configure the project and for that follow below steps
Click on New Job link from left navigation
Give the name if job and select appropriate options. Here we wil select "Build a free-style software project" option (See Below screenshot)

For that you have to click on manage Jenkins >> Configure System



=======================================
An Azure Template defines a number of related resources that are required by your application. Each resource represents a manageable entity, such as an Azure Website, a virtual machine, a SQL database, an identity, a load balancer, or an autos-scaling rule, etc. When an Azure Template is deployed on Azure, Azure Resource Manager ensures that all resources are brought to the specified states so that your application runs under the exact desired environments.


Azure provides a rich set of Azure Templates in its Azure Gallery. I


e we can have Runbooks (PowerShell workflows) to automate long running , error prone tasks.


So before we start doing anything else we need a mechanism in place to authenticate to Azure against my subscription. There are two ways to achieve that (links in Resource section) :

Using Azure Active Directory
Using Certificate Based Authentication




Create the Assets
Let's look at what we are trying to do here, We are going to author a PowerShell Workflow which will deploy a VM with Server Technical Preview on Azure and then add the machine to my domain :)

avigate to Azure Automation > Your Automation Account > Assets > Click on "Add Setting" (at the bottom). After this you will be presented with a page like below :


Under the Automation account in Azure portal, I can create a new RunBook from Scratch (supports authoring workflows) or create a workflow locally and upload it using the Azure Automation cmdlets. The Azure Automation cmdlets are evolving at the moment , So for this post let's focus more on using the portal to author RunBooks.

Let's get familiarize with how a  runbook looks like in the Azure portal.
To create a new runbook in portal you can click "New" and give it a name (see below)

Azure Resource Manager (ARM) is the new set of APIs for deploying and managing Microsoft Azure services,

Notice that the Workflow Name and the Runbook name has to be the same.

The Workflow editor is pretty cool, you can play with that. This is one way of authoring things up in the Web browser.

Now the Runbooks in Azure Automation are essentially PowerShell workflows and they have few differences from the workflows which we author locally (if you have done that ). The whole workflow is available at the below link: 
https://gist.github.com/DexterPOSH/e9dceb72a6f171bd3d97


Runbooks in Azure Automation are essentially PowerShell workflows and they have few differences from the workflows which we author locally (if you have done that )

Basically you copy the whole workflow and paste it in your runbook. 
Once you have your workflow authored and tested well, you can Publish it. This way you can use that Runbook inside another runbooks too.



Once the workflow is Published, you can run it by clicking on the "Start" button at the end (this only shows up after you publish it...If you want to run a workflow while authoring it then there is "Test" button see above pic):


Subscription Name ($AzureConnectionName)
Cloud Service Name ($ServiceName)
Name of the new VM to provision ($VMname)
Instance size of the VM ($InstanceSize which by default is Medium)

Azure PowerShell to automate that process,  creating new Virtual Machines, Virtual Networks, load balancers etc. 

Automated deployments in the new Azure Portal
The new Azure Portal, codename Ibiza, (http://portal.azure.com) is all about Azure Resource Manager (ARM). 


Instead of creating individual resources, you start by thinking about the entire solution, a resource group, which contains all the resources you need for your solution. You manage and deploy a resource group as a sort of a logical unit, which helps identify all the resources a solution uses. Another benefit of ARM is that it allows you to retrieve billing and monitoring information for all the resources within a resource group and manage the access to those resources as a set rather than individually.

create a PowerShell script to automate the commands needed to create objects in Azure. When you run such a script those PowerShell commands are fired off sequentially creating your deployment. ARM provides the opportunity to have Azure create that same deployment for you in the most optimal way. For example, by defining dependencies ARM knows it must create a virtual NIC prior to the Virtual Machine and can for example create 10 Virtual Machines at the same time. This significantly improves the overall deployment time for any Azure deployment.


JSON (JavaScript Object Notation) template. JSON is a syntax for storing and exchanging data in lightweight data-interchange format and an easier-to-use alternative to XML. Basically you create a JSON template with the Azure objects you want to have created, provide that to ARM and ARM will provision everything for you in the most optimal way. The end result is an x amount of Azure Objects grouped together in an Azure Resource Group.

There are various editors out there to create JSON Templates, in my case I choose Virtual Studio Enterprise 15 because it has awesome integration with the Azure Portal as you can start and monitor your deployments directly from Virtual Studio. Make sure you install the Azure SDK for this as well.

There are various editors out there to create JSON Templates, in my case I choose Virtual Studio Enterprise 15 because it has awesome integration with the Azure Portal as you can start and monitor your deployments directly from Virtual Studio. Make sure you install the Azure SDK for this as well.


The goal was to create an automated RDS deployment in Azure IaaS using JSON Templates. As a starting point for the execution of this JSON template I assume that the following exists

- An active Azure Subscription
- A Virtual machine with a basic Active Directory deployment
- A Virtual Network containing a Subnet

As mentioned before you can trigger ARM to start building the resources you defined in your JSON Template directly from Visual Studio. To do so, select the Deploy option and provide the parameters to connect to the correct subscription and Resource Group.

Basically what Visual Studio does is launch the PowerShell command to initiate ARM to process your JSON template. This means that you can also use PowerShell yourself to initiate ARM by running the script Deploy-AzureResourceGroup.ps1.

We can push DSC configurations to the deployed servers to perform actions inside the machines. And you can also use extensions to launch PowerShell scripts inside the Virtual Machines. In my case I’m using custom extensions to have DSC add the servers to the domain and launch various custom extensions to run PowerShell scripts to perform the RDS deployment, perform HA settings etc


using Azure Key Vault to store & retrieve credentials safely. General advice; use Azure Key Vault when dealing with passwords in ARM deployments!

Azure Migrations
Migrate workloads to Microsoft Azure and reduce your day-to-day costs related to your on-prem infrastructure. 
Azure Migrate Tool, is a tool that allows you to make an inventory of your virtual machines under VMware and offers a real assessment based on your workloads, and help you migrate to Azure. 


As such it’s very tempting for companies to move their current on-premise workloads as-is to the Azure cloud.
Just rebuild your on-premise IT in the cloud and migrate. This is also called Lift & Shift migrations
Cloud is nothing but a BIG data center. Period. In real life however, the cloud means DIGITAL TRANSFORMATION.

import-module Azure

OMS. It enables companies to set a daily volume cap and limit the daily ingestion for your workspace. It helps companies to manage unexpected increases in their data volume from managed resources and stay within the limit.Setting up Kubernetes nodes and control planes can be cumbersome. Furthermore, many people want leverage and integrate it with their own Continuous Delivery pipeline but getting to know the whole story and making it work well can be time-consuming.

Azure Kubernetes Service (AKS) reduces the complexity and operational overhead of managing a Kubernetes cluster by offloading much of that responsibility to Azure. As a hosted Kubernetes service, Azure handles critical tasks like health monitoring and maintenance for you. In addition, you pay only for the agent nodes within your clusters, not for the masters. As a managed Kubernetes service, AKS provides:




















