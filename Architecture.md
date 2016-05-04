#### Authentication and Security

Authentication is handled by the "SharePoint - Integration Manager" plugin. It provides a method that gets the current authentication by the SharePoint Url. The Integration Manager plugin also provides a list of all the providers from the configuration. It also includes sub-sites along with the site root.

**Anonymous**

The ClientContext ExecuteQuery method is called without setting any credentials.

**Service Account**

NOTE:  This configuration is meant for development and local testing only and is not supported for use in a production implementation.

The ClientContext.Credentials property is set with the user name, password and domain stored in the Integration Manager plugin before calling the ExecuteQuery method.

**Windows**

Windows Authentication uses System.Security.Principal.WindowsIdentity to impersonate the Windows logged on user. 

**SAML**

When the ExecuteQuery method is called, the ExecutingWebRequest event is triggered. During this event, the FedAuth cookie is added to the header.  

SAML Authentication requires Zimbra Social as a Trusted Identity Provider in SharePoint; please see SAML Authentication Plugin.

**OAuth**

When the ExecuteQuery method is called, the ExecutingWebRequest event is triggered. During this event, the AuthorizationOffice cookie is added to the header. Please see Integration Manager Plugin.

#### Permission levels

The Microsoft SharePoint Connector uses SharePoint's Client Side Object Model for making API calls. This allows us to respect permissions from SharePoint based on the authentication used.

**Sites and Lists**

Upon creation, Lists and Libraries will be set to inherit permissions and can be modified by the SharePoint Site Collection admin in SharePoint. The ListCreationInformation class contains the following properties:

- Title: Passed in via SharePoint.Client.Api.Version1.SPListCreateOptions
- Description: Passed in via SharePoint.Client.Api.Version1.SPListCreateOptions
- TemplateType: Set by SharePoint.Client.ListTemplateType.DocumentLibrary.

`Microsoft.SharePoint.Client.ListCreationInformation.ListCreationInformation`

**Content**

Setting permissions for documents and folders is supported through the Document Library widget. A List of Role Assignments that are returned includes:

- Member
- RoleDefinitionBindings > Id
- RoleDefinitionBindings > Name
- RoleDefinitionBindings > Description

When updating permissions, a RoleDefinitionBindingCollection object is created, and new role definitions are added. Then either the Microsoft.SharePoint.Client.Group or Microsoft.SharePoint.Client.User is added to the List's RoleAssignments.

`Microsoft.SharePoint.Client.RoleDefinitionBindingCollection`

#### Application programming interface

All APIs go through a ClientContext wrapper called SPContext. This is what allows the integration to support multiple authentication methods in the back end instead of the new APIs.

**Widget API**

Widget APIs are extensions used in our widgets and the full documentation can be found in the SharePoint category under Widget Studio > Manage Widgets > Developer Tools > API Documentation. 

**In-Process API**

The In-Process API can be used for extending the integration by creating new plugins or Job Service tasks. The reference to these APIs can be found in Telligent.Evolution.Extensions.SharePoint.Client.Api.Version1.PublicApi. The PublicApi has access to the following:

**Documents**

- Add
- CheckIn
- CheckOut
- Create
- Current
- Delete
- Get
- GetInfo
- GetVersions
- IsCheckedOut
- List
- Restore
- UndoCheckOut
- Update

**Folders**

- Create
- Delete
- Get
- GetParent
- List
- Rename

**Libraries**

- Events
- Current
- Add
- Create
- Get
- List
- Delete

**ListItems**

- Add
- CanEdit
- Create
- Current
- Delete
- Get
- List
- Update

**Lists**

- Add
- CanEdit
- Create
- Current
- Delete
- Events
- Get
- List

**Permissions**

- Levels
- Get
- List
- Update
- Remove
- GetInheritance
- RestInheritance

**SharePointUrls** Returns Urls in the Zimbra context.

- Current
- Library
- Document
- List
- ListItem
- View
- Edit
- Create

#### REST API

The following endpoints are available through the REST API.

- /api.ashx/v2/sharepoint/lists
- /api.ashx/v2/sharepoint/lists/{listId}
- /api.ashx/v2/sharepoint/lists/{listId}/views
- /api.ashx/v2/sharepoint/lists/{listId}/views/{viewId}
- /api.ashx/v2/sharepoint/users
- /api.ashx/v2/sharepoint/groups
- /api.ashx/v2/sharepoint/usersAndGroups
