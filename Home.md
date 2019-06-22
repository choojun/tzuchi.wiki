# Proposal on Cloud-based Data Center in Tzuchi

### Objectives to achieve
* to move out the entire application services (reside in current building of branches at co-location) into the cloud platform.
* to reduce the maintenance efforts in handling hardware as well as software via the cloud platform.
* to centralize data collection for future data reporting-analysis (by tzuchi) and data retrieving (by volunteers)
* to serve multiple parties (from various branches) with the same cloud platform at anywhere and anytime.

### Constraints in implementation
* Branches, liaisons, staffs, volunteers, public users need to online, either with PC, mobile devices and handset, for interaction with cloud-hosted solutions. 
* Either fiber-optic-based and/or high-bandwidth of internet subscription are recommended for handling daily operation loads.

Details of implementation are listed as follows.




## 1. Cloud storage for selected activities of DZJ - [SOP](SOP1)
Suppose that we have many volunteer groups as shown in the following figure. Each volunteer group has three types of volunteer, i.e. 
* ZY1: this volunteer is in-charge of collecting inputs in videos, photos and description texts on a particular event.
* ZY2: this volunteer has the duty in composing the (raw) inputs (from ZY1) into required outputs, which are useful for publicity/documentary use. ZY1 and ZY2 may share the outputs-inputs in offline mode if they are originated from the same location.
* ZZ: this volunteer is the leader, who has the role in producing required publicity/documentary outputs for all events under his/her group.

The appointed manager has the responsibility to examine the produced outputs (for events) from ZZs, who are from various group at different locations, before publish each of them into public accessible cloud storage. The suggested examination criteria are listed as in the figure.

![](https://github.com/choojun/tzuchi/blob/master/webimages/dzj2.png)

The manager should works as a team with his/her full-time staffs as well as selected trained volunteers for the rapid of delivering publicity/documentary outputs. 

| Volunteer Group             | How-to do it? | Software & skill requirements | Who in-charge it? | Remark |
|-----------------------------|---------------|-------------------------------|-------------------|--------|
| 1                           |               |                               |                   |        |
| 2                           |               |                               |                   |        |
| 3                           |               |                               |                   |        |
|                             |               |                               |                   |        |

**Concerns of data archiving:**
* Suppose that creating all free cloud storage are traceable (via handset number/s and/or pre-located email/s), especially for ZZs and the appointed manager. This is to ease the recalling forgotten password and account ID.
* Multiple free cloud storage are suggested for storing data according to required time interval, e.g. by month and/or by year. This is to distribute the congestion of storage usages and insufficient free spaces for the outputs production.
* The manager requires to takeover the ownership of created cloud storage accounts (from ZZs by changing the password) after certain time interval (e.g. 6th month after the creation), and adopt them as part of the tzuchi's DZJ data. As such, an organized and structural naming convention in storing inputs-outputs (by ZY1, ZY2 and ZZ) is required.

**Concerns of implementation cost**
* Suppose that the arrangement of storing data (inputs-outputs by ZY1, ZY2 and ZZ) are fair and moderate according to the pre-instructed time interval (e.g. free cloud storage creation by every month). There is no cost involvement in this implementation.
 




## 2. Cloud storage for legacy web-based applications - [SOP](SOP2)
Suppose that we have many web sites, e.g. tzuchi web site, TIMA web site, TzuQing web site and etc, to serve different segment of online visitors. We may adopt separated Virtual Machines (VMs) for these web sites. They are independent and can be managed by different parties independently for the following purposes:

| Event                       | How-to do it? | Software & skill requirements | Who in-charge it? | Remark |
|-----------------------------|---------------|-------------------------------|-------------------|--------|
| News & SOP updates          |               |                               |                   |        |
| Product & Service promotion |               |                               |                   |        |
| Activity acknowledgement    |               |                               |                   |        |
| Volunteers engagement       |               |                               |                   |        |
| Messages broadcasting       |               |                               |                   |        |
|                             |               |                               |                   |        |
|                             |               |                               |                   |        |

![](https://github.com/choojun/tzuchi/blob/master/webimages/webapp.png)

Whereas for those online web-based application, e.g. Volunteer Management System, Welfare Management System, Donation Management system and etc, which involve data storing with databases. Suppose web applications and database servers are hosted into separated VMs for avoid conflicting in system-level configuration and ease the remote backup activities. 

| Legacy application          | How-to do it? | Software & skill requirements | Who in-charge it? | Remark |
|-----------------------------|---------------|-------------------------------|-------------------|--------|
| Volunteer Mgnt Sys          |               | PHP 2.7, MySQL 5.6 on GCP-Instance1 |                   |        |
| Welfare Mgnt Sys            |               | Java 1.8, Tomcat 8, MySQL 5.6 on GCP-Instance 2  |                   |        |
| Donation Mgnt Sys           |               | C# .Net 4.7, MSSQL Express 2016 on Azure-Instance1  |                   |        |
|                             |               |                               |                   |        |
|                             |               |                               |                   |        |

**Concerns of manipulating Virtual Machines (VMs)**
* See this page for [Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/create-portal-availability-zone)
* See this page for [GCP](https://cloud.google.com/compute/docs/instances/windows/) and [step-by-step guide](GCP-Virtual-Machine-instances)
* See this page for [AWS](https://aws.amazon.com/getting-started/tutorials/launch-windows-vm/)

**Concerns of data/site archiving:**
* Suppose that VMs are maintained well with no hidden sabotage activities. Data and contents of site will be stayed online for 24x7 subjecting to no due payment for hosting provider/s.

**Concerns of implementation cost**
* Costs incur on each creation of VM, database and related networking configuration (IP address routing, masking and etc). Check out the prices on providers' web site respectively.




## 3. Serverless computing for New and TO-Develop online solutions (web & mobile-based application) - [SOP](SOP3)
(adapted from URL https://medium.com/google-cloud/serverless-on-google-cloud-platform-an-introduction-with-serverless-store-demo-41992dec085)

Deploying a service used to be a tremendous commitment: to get everything up and running, developers and operators have to build a server, setup OS and network, install a variety of dependencies and prepare for years (if not longer) of upgrade and maintenance ahead. Nowadays many developers choose to use VMs provided by Google, Amazon, and other cloud service providers instead, leveraging their experience in hardware and networking for better, more secure and more reliable service deployments. Nonetheless, VMs are still servers; the fact that they are running on the cloud in a virtualized form does not eliminate heavy server management workload. Additionally, VM deployments require careful capacity planning and they are charged per-second; in other words, every idling core and unit of RAM are a waste of budget.

![](https://miro.medium.com/max/700/1*2PLUjcDf3zqPCwzaVsVT2A.png)

Serverless computing promises a pay-as-you-go future with (almost) no server management at all. Serverless platforms take the code from developers and perform all the deployment tasks (networking, dependencies, maintenance, etc.) automatically behind the scenes. The greatest advantage serverless computing provides is that the deployment scales itself without additional configuration; our apps will always have exactly what they need computationally (within an understandable margin of error, of course) when running.

This is not saying that serverless computing is an ideal solution for every use case. Going serverless implies that we trust GCP, AWS, or other cloud service providers to manage a large portion of our computing stack for us and expect them to perform as we hope, which may not be the case in some scenarios. More importantly, the architecture of our app has a great impact on how well serverless computing keeps its no-server-management easily-scalable promise: for example, if we use a VM-based database backend solution, such as a Cloud SQL instance, with our serverless function deployment, its scalability will be heavily limited by the performance of the SQL instance, and unexpected errors may occur if we are not careful enough.

The ever growing popularity of **AWS Lambda** and **Google Cloud Functions** leads many to believe that **FaaS (Function as a Service)** is a synonym for serverless computing. FaaS platforms take a function from developers, build it into an app, and deploy it in the cloud; it advocates a quite special pattern for app development, where an app is broken down into a collection of functions, grouped by a (managed) gateway, and accessed by users via static HTML files served online:

![](https://miro.medium.com/max/700/1*pKKhpjQ-CVeJR8BNRWc1dg.png)

Effectively transforming the backend into an API service, this signature architecture enjoys all the benefits of serverless computing (little to none server management, scalability, low cost), and enables team collaboration on a different level (UI design, for instance, is now decoupled; team members may each work on their own functions as opposed to a full app). Many developers have successfully adopted the pattern and created compelling experiences with minimal amount of effort.

However there is a catch. This distinct design is, as with serverless computing in general, **not perfect for all use cases**, and bears the risk of gruesome fragmentation: without careful coordination software developers may end up with a large number of functions difficult to assess, monitor, maintain, orchestrate, and keep a complete picture of, in many ways akin to a 100,000-piece jigsaw puzzle. The architecture is also fairly new; it takes some time for software developers and teams to adapt to, and they may need to overhaul their workflows to accommodate.

Note that serverless and FaaS are not necessarily the same, and it would be dangerous to force a function mindset. It is recommended that software developers experiment with serverless solutions and integrate them into their apps to the extent they are most comfortable with. For teams with a comprehensive knowledge of serverless computing, it might be OK to build a service from ground up using nothing but functions; those who are interested in but not yet very comfortable with serverless computing should, however, consider taking a hybrid approach and migrating some select compatible workload to serverless platforms first. Serverless is, after all, a flexible misnomer.

**Question**: Where Should I Run My Code? Serverless, Containers, VMs and More...

**Answer**: Watch this [video clip](https://www.youtube.com/watch?v=XcHE5V82OxM) at YouTube


| To-Develop application      | How-to do it? | Software & skill requirements | Who in-charge it? | Remark |
|-----------------------------|---------------|-------------------------------|-------------------|--------|
| ABC Sys                     |               | Google Cloud Function, Google App Engine  |                   |        |
| JKL Sys                     |               | Google Cloud Function, Google Cloud AI  |                   |        |
| XYZ Sys                     |               | Azure Function, Azure IoT Hub, Azure Stream Analytics  |                   |        |
|                             |               |                               |                   |        |
|                             |               |                               |                   |        |


Read more on articles from URLs and watch video clips as follows.
1. [Set up Serverless Store: Auth, Storage, Event Streaming, and Third-Party APIs (Firebase Authentication, Cloud Storage, Cloud Firestore, Cloud Pub/Sub and Third-Party APIs)](https://medium.com/@ratrosy/set-up-serverless-store-part-1-auth-storage-event-streaming-and-third-party-apis-c4274a408574)
2. [Set up Serverless Store: Machine Learning, AI, Data Analytics, and Data Visualization (Cloud Vision API, Cloud AutoML, DialogFlow + Google Assistant integration, BigQuery and Data Studio)](https://medium.com/@ratrosy/set-up-serverless-store-part-2-machine-learning-api-data-analytics-and-data-visualization-c1399f92b4c8)
3. [Set up Serverless Store: Serverless Computing, Management Tools, and Cron Jobs (App Engine, Cloud Functions, Cloud Scheduler, Stackdriver Logging, Stackdriver Monitoring, and Stackdriver Tracing)](https://medium.com/@ratrosy/set-up-serverless-store-part-3-computing-cron-jobs-and-management-tools-34d51475df70)
4. [Serverless computing with GCP](https://cloud.google.com/serverless/)
5. [Serverless on Google Cloud](https://www.youtube.com/watch?v=iPQUdb0kssE)
6. [Building a Serverless Slack Chatbot with Google Cloud Functions with GCP](https://www.youtube.com/watch?v=sSCkcWBa-R4)
7. [Docs and Code Samples: Getting started with Cloud Functions is easy](https://cloud.google.com/functions/getting-started/)
8. [Building and Deploying Microservices with App Engine and Cloud Functions with GCP](https://www.youtube.com/watch?v=oALEthV9z_U)
9. [Serverless computing with Azure Function](https://azure.microsoft.com/en-us/services/functions/)
10. [Serverless computing with AWS](https://aws.amazon.com/serverless/)
11. [Build your first Serverless Web Application in AWS](https://aws.amazon.com/serverless/build-a-web-app/)
12. [Use a serverless, event-driven architecture to run code that scales automatically](https://developer.ibm.com/patterns/serverless-microservices-api-gateway/) with IBM Cloud platform
