# Proposal on Cloud-based Data Center

### Objective to achieve
* to move out the entire application services (reside in current building of branches at co-location) into the cloud platform.
* to reduce the maintenance efforts in handling hardware as well as software via the cloud platform.
* to centralize data collection for future data reporting-analysis (by tzuchi) and data retrieving (by volunteers)
* to serve multiple parties (from various branches) with the same cloud platform at anywhere and anytime.

### Constraint in implementation
* Tzuchi branches, staffs, volunteers, public users need to online, either with PC, mobile devices and handset, for interaction with cloud-hosted solutions. 
* Fiber-optic-based or high-bandwidth of internet subscription are recommended for tzuchi branches in handling daily operation loads.

Details of implementation are listed as follows.

## 1. Cloud storage for selected activities of DZJ
Suppose that we have many volunteer groups as shown in the following figure. Each volunteer group has three types of volunteer, i.e. 
* ZY1: this volunteer is in-charge of collecting inputs in videos, photos and description texts on a particular event.
* ZY2: this volunteer has the duty in composing the (raw) inputs (from ZY1) into required outputs, which are useful for publicity/documentary use. ZY1 and ZY2 may share the outputs-inputs in offline mode if they are originated from the same location.
* ZZ: this volunteer is the leader, who has the role in producing required publicity/documentary outputs for all events under his/her group.

The appointed manager has the responsibility to examine the produced outputs (for events) from ZZs, who are from various group at different locations, before publish each of them into public accessible cloud storage. The suggested examination criteria are listed as in the figure.

![](https://github.com/choojun/tzuchi/blob/master/webimages/dzj.png)

The manager should works as a team with his/her full-time staffs as well as selected trained volunteers for the rapid of delivering publicity/documentary outputs. 

**Concern of data archiving:**
* Suppose that creating all free cloud storage are traceable (via handset number/s and/or pre-located email/s), especially for ZZs and the appointed manager. This is to ease the recalling forgotten password and account ID.
* Multiple free cloud storage are suggested for storing data according to required time interval, e.g. by month and/or by year. This is to distribute the congestion of storage usages and insufficient free spaces for the outputs production.
* The manager requires to takeover the ownership of created cloud storage accounts (from ZZs by changing the password) after certain time interval (e.g. 6th month after the creation), and adopt them as part of the tzuchi's DZJ data. As such, an organized and structural naming convention in storing inputs-outputs (by ZY1, ZY2 and ZZ) is required.

**Concern of implementation cost**
* Suppose that the arrangement of storing data (inputs-outputs by ZY1, ZY2 and ZZ) are fair and moderate according to the pre-instructed time interval (e.g. free cloud storage creation by every month). There is no cost involvement in this implementation.
 

## 2. Cloud storage for selected (legacy) web-based applications 
Suppose that we have many web sites, e.g. tzuchi web site, TIMA web site, TzuQing web site and etc, to serve different segment of online visitors. We may adopt separated Virtual Machines (VMs) for these web sites. They are independent and can be managed by different parties independently for the following purposes:

| Event                       | How-to do it? | Software & skill requirements | Who in-charge it? | Remark |
|-----------------------------|---------------|-------------------------------|-------------------|--------|
| News updates                |               |                               |                   |        |
| Product & Service promotion |               |                               |                   |        |
| Activity acknowledgement    |               |                               |                   |        |
| Volunteers engagement       |               |                               |                   |        |
| Messages broadcasting       |               |                               |                   |        |
|                             |               |                               |                   |        |
|                             |               |                               |                   |        |

![](https://github.com/choojun/tzuchi/blob/master/webimages/webapp.png)

Whereas for those online web-based application, e.g. Volunteer Management System, Welfare Management System, Donation Management system and etc, which involve data storing with databases. Suppose web applications and database servers are hosted into separated VMs for avoid conflicting in system-level configuration and ease the remote backup activities. 

**Concern of manipulating Virtual Machines (VMs)**
* See this page for [Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/create-portal-availability-zone)
* See this page for [GCP](https://cloud.google.com/compute/docs/instances/windows/) and [step-by-step guide](GCP-Virtual-Machine-instances)
* See this page for [AWS](https://aws.amazon.com/getting-started/tutorials/launch-windows-vm/)

**Concern of data/site archiving:**
* Suppose that VMs are maintained well with no hidden sabotage activities. Data and contents of site will be stayed online for 24x7 subjecting to no due payment for hosting provider/s.

**Concern of implementation cost**
* Costs incur on each creation of VM, database and related networking configuration (IP address routing, masking and etc). Check out the prices on providers' web site respectively.



## 3. Cloud storage for selected (new and to develop) web-based applications 
