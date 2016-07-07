External sharing will allow users to share a matter to external users outside their organization. By enabling external sharing, user can invite other users outside the organization to collaborate.

1.	Sharing a particular matter
2.	Sharing document library associated to a matter that is getting shared
3.	Sharing one note library associated to a matter that is getting shared
4.	Sharing a calendar list associated to a matter that is getting shared
5.	Sharing a task list associated to a matter that is getting shared
6.	Other associated JavaScript files and CSS which will be used in rendering the matter landing and other associated pages

If a matter is shared externally to a user, the user access is limited to only the shared matter. 
 
**Prerequisites for external sharing**

Before using external sharing, the site collections should be enabled for “External Sharing”. If the site collection is not enabled for “External Sharing”, the API’s associated with external sharing will not work. Please refer the below link for enabling external sharing for a site collection.
https://support.office.com/en-us/article/Manage-external-sharing-for-your-SharePoint-Online-environment-c8a462eb-0723-4b0b-8d0a-70feafe4be85

**External sharing scenarios**

Matter Creation: External users can be assigned when creating a new matter. The system will decide whether the entered user is present in the system. If the user is not present in the system, the system will send the notification to that user with an invitation to join as a team member. 

Matter landing page: After matter has been successfully created, matter owner, can assign that matter to external users with proper permissions in the matter landing page. Once the user accepts that invitation, access will be granted to that matter. The access will be limited to the matter shared.







**API’s for external sharing**

SharePoint Online provides API for web site sharing, document sharing for external users and list sharing for external users

For matter center, only document libraries and lists will be shared to external users and not the whole site collection.

SharePoint online API allows a single document file in a document library and not the whole document library. In order to share a document to external users, a two-step approach/process is followed. 

Step 1:


1.	First to external users, an invitation will be sent for a matter (Matter Landing Page) that needs to be shared
2.	Once the user accepts the invitation, by clicking on the “Sign in” button in the email invitation, the user will get consent screen.
3.	Once the user enters his or her credential, the external user will be given permission to that matter.
4.	As explained earlier, sharing a matter also involves, sharing its associated document libraries and lists
5.	Since the invitation has been sent to only to the matter page and not to its associated document libraries and lists, the matter landing page will get access denied to the user for all the content on the matter landing page
6.	Before sending invitation to external users, the complete matter information will be serialized as a string in azure table storage with status as “Pending”
7.	The SharePoint API, also stores the invitation that is sending to a SharePoint list called “Access Requests” list
 

Step 2:


1.	In step 2, all the required permissions to matter lists and document libraries will be given to the user
2.	The Azure web job will read all the rows from the Azure table storage and will compare the records which are in “Pending” state in Azure table storage to lists items in the “Access Requests” lists which are in accepted state
3.	The web job, will take the “Accepted” records from “Access Requests” list and for that matter, permission will be given to its associated document libraries and lists
Architecture


The following architecture diagram, illustrates the whole process of External Sharing    




![External Sharing Design](https://github.com/Microsoft/mattercenter/blob/master/WikiImages/Wiki_ExternalSharingDesign.jpg)





 

