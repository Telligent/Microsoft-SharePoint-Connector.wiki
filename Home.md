## Overview

This package provides integration between Microsoft SharePoint 2010, 2013, Office 365 and Zimbra Social. 

##Changes in this release

- Updated UI for 8.x
- Improved SAML support for Zimbra Social Roles
- Added SharePoint 2013/Office 365 OAuth support
- Support for Managed Metadata/Taxonomy
- Support for Drag and Drop in Document Libraries
- Full Document text search for imported Libraries

##Supported versions

This package has been developed and tested on the following platforms:

- Microsoft SharePoint Server 2010
- Microsoft SharePoint Server 2013
- Microsoft Office 365
- Zimbra release 8.x

##Requirements

Minimum SharePoint requirements:

- CPU: 64-bit Quad-Core CPU
- RAM: 12 GB
- HDD: 80 GB

##Authentication

The Microsoft SharePoint Connector supports both Windows and Forms Authentication. Regardless of the authentication mode, you must ensure both the user name and email address match on both sides of the integration. Zimbra Social sets user names and email addresses differently based on the authentication mode:

- In Windows Authentication, the username and email fields are populated by the Active Directory.
- In Forms Authentication, the user enters those values directly when they join a community.
- In SAML Authentication, the user signs into SharePoint with Social credentials.
- In OAuth, users will sign in with SharePoint 2013 or Office 365 credentials.

> Please note SharePoint Forms Base Authentication is not supported.

##Set up SQL script for Profile Sync

The Profile Sync feature uses a table in the database to store information. Please run the SharePointSync.sql file located in the SqlScripts folder found in *src/Setup/InstallScript*.

##Deploy files to Zimbra Social

Copy the contents of the *builds* folder to the Zimbra Social site's Web directory. 

The Job Service also requires a copy of the DLL files below. These are located in the bin folder of the SharePoint install package.

- Microsoft.IdentityModel.dll
- Microsoft.IdentityModel.Extensions.dll
- Microsoft.SharePoint.Client.dll
- Microsoft.SharePoint.Client.Runtime.dll
- Microsoft.SharePoint.Client.Taxonomy.dll
- MSOIDCLIL.DLL
- Telligent.Evolution.Extensions.SharePoint.Client.dll
- Telligent.Evolution.Extensions.SharePoint.Components.dll
- Telligent.Evolution.Extensions.SharePoint.IdentityProvider.dll
- Telligent.Evolution.Extensions.SharePoint.IntegrationManager.dll
- Telligent.Evolution.Extensions.SharePoint.ProfileSync.dll
- Telligent.Evolution.Extensions.SharePoint.WebServices.dll