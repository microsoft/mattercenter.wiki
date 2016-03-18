# Matter Center new design document for service layer

The current Matter Center code (both UI and Web Services) will be re-factored using latest technologies and the new re-factored code will be designed in such a way that it is extensible for future business requirements
The current service code of Matter Center has been written using WCF technologies and this will be re-factored using WEB API Technologies. This document will cover what are the changes that are getting incorporated into this new re-factored code
The below picture depicts how the new architecture for the re-factored code

# Azure Active Directory (AAD)
1. In the new re-factored code, the Matter Center application leverages Azure Active Directory for authentication purposes. 
1. First the Matter Center service application needs to be created in Azure
1. The Matter Center service application first has to be registered inside Azure Active Directory and proper permissions has to be given to the Matter Center service application to access “SharePoint Online”
The following screenshot shows how to configure Matter Center service application to access “SharePoint Online”
[[https://github.com/Microsoft/mattercenter/blob/master/WikiImages/Wiki_WebAPI2.JPG]]

1. In the above picture, Matter Center service application has been configured to have full control for all site collections
1. Need to follow the same process for the Matter Center UI application. But the Matter Center UI has to be configured to access Matter Center service application in the Azure Active Directory and not SharePoint Online.


# Security

[[https://github.com/Microsoft/mattercenter/blob/master/WikiImages/Wiki_WebAP1I.JPG]]
1. As shown in the above picture, the new authentication is based on Azure Active Directory (AAD). When the user makes any request to the Matter Center service application from Matter Center UI, the user will be authenticated using AAD.
1. The AAD will send JWT authentication token (Bearer Token) to the UI and the UI will send that authentication token to the WEB API for each and every request.
1. The Web API will use the JWT authentication token to make calls to SharePoint online.
1. The Matter Center UI will be re-developed using AngularJS and adal.js and adal.angular.js libraries will be used for authenticating the users against AAD

# Web API
The new Web API will expose well defined end points for each Matter Center functionality that can be called from the front end applications, provided the front end application provides proper authentication token which the SharePoint application accepts

1. `https://serviceurl/api/matter`
1. `https://serviceurl/api/document`
1. `https://serviceurl/api/taxonomy`
1. `https://serviceurl/api/user`
1. `https://serviceurl/api/ondrive`
1. `https://serviceurl/api/config`
1. `https://serviceurl/api/shared`


#Business Layer
The Web Api service layer will internally calls the business layer where the actual business logic related to each api will be implemented
The business layer internally calls the data layer for persistence. 
#Models
The models contain entities which are Data Transfer Objects (DTO’s) which contains properties (getters and setters) which will be used to transfer the data from the UI->Service->Business->Data Layer
#Data layer
The data layer consists of method which will make the actual call to SharePoint API for data persistence and for data retrieval.
