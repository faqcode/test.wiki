Understanding Microsoft Azure at glance,  finally put my efforts on Azure Cloud to help those who are already familiar with cloud and who wish to quickly develop understanding knowledge on 'Microsoft Azure'.


Microsoft Azure is an open and flexible cloud platform that enables us to quickly build, deploy and manage applications across a global network of Microsoft-managed datacenters, A resource group consisting of a website, virtual machine, and other resources, An integrated platform that allows businesses to build, deploy, run ,and manage applications on-premises, with third-party hosting services providers,A collective name of Microsoft’s Platform as a Service (PaaS) offering which provides a programming platform, a deployment vehicle, and a runtime environment of cloud computing hosted in Microsoft datacenters.


Iot, B2B AD collabration, mobile engagment, analytics from single dashboard

general=>compute=>networking=>storage=>mobile=>database=>intelligence+Analytics=>IOT=>Enterprise Integration=>Security+Identitiy=>Developper Tools(DevTest Labs, Application Insights)=>Monitoring +Mangament (Intune)=>add-ons=>others b2c tenants, market place, recent, templete



Windows Azure An open and flexible cloud platform for building, deploying,
and managing applications and workloads hosted on a global network.

Windows Server 2012 R2 is the foundation on which businesses, hosters, and Microsoft can
build different kinds of cloud solutions. Microsoft System Center 2012 R2 then provides the
infrastructure for deploying and managing such cloud solutions. Hosters can use System Center to create public clouds and shared private clouds for their customers. Microsoft uses System Center to create and manage their Windows Azure public cloud platform. And businesses can use System Center to build and deploy on-premises private clouds that can be integrated with cloud services offered by hosters or provided by Windows Azure



Windows Azure provides businesses with four basic categories of cloud-based services:
Compute services=>vm,websites,cloudservice,mobileservice
Network services=>virtualnetwork, traffice manager
Data services=>datamanagment, businessanalytics,HDInsight(Microsofts Hadoop),cache, backup, recoverymanager
App services=>Media services, messaging, notifiation hubs, BizTalk, Active directory, Multifactorauthentication


Windows Azure provides businesses with four basic categories of cloud-based services:
Compute services=>vm,websites,cloudservice,mobileservice
Network services=>virtualnetwork, traffice manager
Data services=>datamanagment, businessanalytics,


Compute=>Create websites

Web Sites and Cloud Services Web Role are both PaaS offerings in Windows
Azure, and they both provide a scalable platform to run your web
applications



When you request
a site, Windows Azure simply allocates one of the IIS instances in one of the
virtual machines to run your app code. If you need to scale, Windows Azure just
replicates your assets to additional IIS instances. If you want a dedicated virtual
machine instance, Windows Azure takes a virtual machine out of this pool, and only
provision your web app onto it. 


Windows Azure provides the platform at the IIS level, it can achieve much
higher management and resource efficiency than if it provided the platform at the
virtual machine level, and consequently the cost efficiency can be passed on to you,
hence the low unit price for the Web Sites service. In fact, Windows Azure even
gives you 10 shared websites for free to get started! 


Provisioning a new virtual machine
Creating a new virtual machine in Windows Azure is easy. Just open the Windows Azure
Management Portal and select the Virtual Machines tab on the left and click the New button
in the command bar at the bottom. The command bar expands and displays two options for
creating virtual machines: Quick Create or From Gallery.
The Quick Create option lets you create a new virtual machine which you can configure
later. As Figure 2-5 shows, all you need to specify for this option is the DNS name for your
virtual machine, the image to use as a template for your virtual machine, the size of the virtual
machine (number of cores), a user name and password for administrative access to the virtual
machine, and the region or affinity group to which the virtual machine should be assigned. 


Using Windows PowerShell with Windows Azure IaaS
It’s very common to focus on the great web interface for Windows Azure IaaS as
the means to interact with the environment, create virtual machines, and manage
them, however, when thinking about automation, using any web portal is not an
option. Microsoft offers a number of automation and orchestration solutions,
however, when looking at the strategic direction for automation, workflow, and
even command-line interfaces (CLI) for Microsoft technologies your preferred
option should be Windows PowerShell. In Windows Server 2012 every aspect of
the operating system can be configured and managed using Windows PowerShell.
Additionally, not only does nearly every Microsoft offering provide Windows
PowerShell cmdlets (essentially commands added to the Windows PowerShell
environment) for its management but many third-party software and hardware
vendors also offer full Windows PowerShell support and cmdlet modules. As you would expect, Windows Azure is no exception.  It offers a very comprehensive
Windows PowerShell module to enable comprehensive Windows PowerShell
support.



If the Windows PowerShell environment was not launched via the Windows Azure
PowerShell program, then the first step is to actually import the Windows Azure
PowerShell module which is accomplished using the following command:
Import-Module "C:\Program Files (x86)\Microsoft SDKs\Windows Azure\
PowerShell\Azure\Azure.psd1"
Once imported, all the available cmdlets in the Windows Azure module can be
viewed using the command:
Get-Command –Module Azure


Windows Azure Diagnostics
Running a PaaS application in a Windows Azure Cloud Service provides many
advantages. No longer do you need to worry about managing the operating
system, but how are you supposed to monitor and troubleshoot?
Windows Azure Diagnostics (WAD) is a framework built into Windows Azure which
will facilitate the collection and storing of common logs and data. 


Windows Azure network
services
Windows Azure network services provide the foundation for building hybrid cloud
solutions for your business. Windows Azure Virtual Network lets you securely
connect your cloud infrastructure to your on-premises datacenter


Hybrid On-Premise and Cloud

In all enterprises, there will be applications that cannot be migrated to the cloud. This can be due to governing policies, readiness or even the need to support for legacy systems. In such situations, all hopes are not lost as Windows Azure also provides the ability to connect on-premise applications to the cloud.

A common method may be to deploy certain servers to Virtual Machines in an Azure Virtual Network and then configure VPN to connect back to the on-premise environment. Windows Azure provides Site-to-Site and Point-to-Site VPN connectivity for this purpose.















