# Configure OAuth for SharePoint On Premises

You must follow the steps below to configure SharePoint hybrid sites to allow OAuth on premises. 

A proxy to SharePoint Online (Office 365) will handle Active Directory users that are synchronized to Azure Active directory where Office 365 manages authentication.  

+ [Configure Office 365 for SharePoint hybrid](https://technet.microsoft.com/en-us/library/mt125509.aspx)
+ [Set up SharePoint services for hybrid environments](https://technet.microsoft.com/en-us/library/dn957480.aspx)
+ [Install the September PU for SharePoint Server 2013](https://support.microsoft.com/en-us/kb/3085481)
+ [Configure server-to-server authentication from SharePoint Server 2013 to SharePoint Online](https://technet.microsoft.com/en-us/library/dn197169.aspx)

## Configure Office 365 for SharePoint hybrid

Get Office 365 set up for hybrid integration with SharePoint Server 2013.

https://technet.microsoft.com/en-us/library/mt125509.aspx

## Set up SharePoint services for hybrid environments

Learn how to set up the SharePoint services you'll need for a hybrid environment.

https://technet.microsoft.com/en-us/library/dn957480.aspx

You must have a Subscription Settings service application and proxy.

    $AppPool = New-SPServiceApplicationPool -Name SettingsServiceAppPool -Account (Get-SPManagedAccount <Your User>)
    $App = New-SPSubscriptionSettingsServiceApplication -ApplicationPool $appPool -Name SettingsServiceApp -DatabaseName SettingsServiceDB
    $proxy = New-SPSubscriptionSettingsServiceApplicationProxy -ServiceApplication $App
    Get-SPServiceInstance | where{$_.TypeName -eq "Microsoft SharePoint Foundation Subscription Settings Service"} | Start-SPServiceInstance

## Install the September PU for SharePoint Server 2013

Microsoft SharePoint Server 2013 released an update on September 8, 2015

https://support.microsoft.com/en-us/kb/3085481

## Configure server-to-server authentication for SharePoint

Learn how to build a server-to-server trust between SharePoint Server 2013 and SharePoint Online.

https://technet.microsoft.com/en-us/library/dn197169.aspx

Be sure to install the following:
+ [Microsoft .net 4.5.2](https://www.microsoft.com/en-us/download/details.aspx?id=42642)
+ [Microsoft Online Services Sign-In Assistant](http://go.microsoft.com/fwlink/?LinkId=391943)
+ [Azure Active Directory Module](http://go.microsoft.com/fwlink/p/?linkid=236297)
+ [SharePoint Online Management Shell](http://go.microsoft.com/fwlink/?LinkId=392323)

For testing purposes you may disable https for OAuth.

    $serviceConfig = Get-SPSecurityTokenServiceConfig
    $serviceConfig.AllowOAuthOverHttp = $true
    $serviceConfig.Update()

The following Powershell commands should be run in sections and copy and pasted. Make sure they run properly before continuing.

### Load Modules

    Add-PSSnapin Microsoft.SharePoint.PowerShell
    Import-Module Microsoft.PowerShell.Utility
    Import-Module MSOnline -force
    Import-Module MSOnlineExtended -force
    Import-Module Microsoft.Online.SharePoint.PowerShell -force

### Setup Remoting

Run `enable-psremoting` first and enter 'Y' at prompts before continuing.

	enable-psremoting	
	new-pssession

### Login to your SharePoint Online tenant

Run `$cred=Get-Credential` first and wait for the credentials dialog box. Enter your SharePoint Online admin login here.

	$cred=Get-Credential
	Connect-MsolService -Credential $cred

### Update the settings of the SharePoint security token service (STS) identity provider

Make sure you have a valid certificate located on your machine. Copy the paths and replace the values in the variables below along with the password.

	$pfxPath = "<path to replacement certificate (.pfx file)>"
	$pfxPass = "<certificate password>"
	$cerPath = "<path to replacement certificate (.cer file)>"
	$stsCertificate = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2 $pfxPath, $pfxPass, 20
	Set-SPSecurityTokenServiceConfig -ImportSigningCertificate $stsCertificate

After `Set-SPSecurityTokenServiceConfig -ImportSigningCertificate $stsCertificate` enter 'Y' at the prompt. 

	certutil -addstore -enterprise -f -v root $cerPath
	iisreset
	net stop SPTimerV4
	net start SPTimerV4

Verify by running `$stsCertificate |fl`

### Setup Veriables

	$spcn="*.<public_root_domain_name>.com"
	$spsite=Get-Spsite <principal_web_application_URL>		
	$site=Get-Spsite $spsite
	$spoappid="00000003-0000-0ff1-ce00-000000000000"
	$spocontextID = (Get-MsolCompanyInformation).ObjectID
	$metadataEndpoint = "https://accounts.accesscontrol.windows.net/" + $spocontextID + "/metadata/json/1"
	$metadataEndpoint

### Upload the STS certificate to SharePoint Online

	$cer = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2
	$cer.Import($cerPath)
	$binCert = $cer.GetRawCertData()
	$credValue = [System.Convert]::ToBase64String($binCert);
	New-MsolServicePrincipalCredential -AppPrincipalId $spoappid -Type asymmetric -Usage Verify -Value $credValue

### Add an SPN for your public domain name to Azure Active Directory

	$msp = Get-MsolServicePrincipal -AppPrincipalId $spoappid
	$spns = $msp.ServicePrincipalNames
	$spns.Add("$spoappid/$spcn") 
	Set-MsolServicePrincipal -AppPrincipalId $spoappid -ServicePrincipalNames $spns

You can verify the settings by running the following. This will show you a list of service principal names. If your entry already exists you do not need to run this again.

	$msp = Get-MsolServicePrincipal -AppPrincipalId $spoappid
	$spns = $msp.ServicePrincipalNames 
	$spns

### Register the SharePoint Online application principal object ID with SharePoint Server

	$spoappprincipalID = (Get-MsolServicePrincipal -ServicePrincipalName $spoappid).ObjectID
	$sponameidentifier = "$spoappprincipalID@$spocontextID"
	$appPrincipal = Register-SPAppPrincipal -site $site.rootweb -nameIdentifier $sponameidentifier -displayName "SharePoint Online"

Verify by running `$appPrincipal | fl`

### Set the SharePoint authentication realm

	Set-SPAuthenticationRealm -realm $spocontextID

To verify make sure the output of the following commands are equal.

	$spocontextID
	Get-SPAuthenticationRealm

### Configure an on premises proxy for Azure Active Directory

	New-SPAzureAccessControlServiceApplicationProxy -Name "ACS Proxy" -MetadataServiceEndpointUri $metadataEndpoint -DefaultProxyGroup
	New-SPTrustedSecurityTokenIssuer -MetadataEndpoint $metadataEndpoint -IsTrustBroker:$true -Name "ACS Token"

Verify by running `Get-SPTrustedSecurityTokenIssuer`


## Register App 

+ Register your Telligent app in SharePoint at http://your-sharepoint-url/_layouts/15/appregnew.aspx 
+ Click Generate for both Id and Secret
+ Add a Title, ex. "Telligent"
+ Add your domain name in the App Domain field.
+ When registering the Redirect URI must include the type parameter as sharepoint.
+ Sample URI: https://your-community-url/oauth?type=sharepoint
+ Copy the Client Id and Secret.
+ Configure the SharePoint OAuth Client plugin and add the Client Id, Client Secret and SharePoint Url.

![](./images/SPOAuth.png)
 
Please note that the same app needs to be registered on the SharePoint online side as well. Copy and Paste all the information including the Id and Secret into the SharePoint online form. The Client Id and Client Secret must match on both on premises and online.

### Configure SharePoint Oauth Plugin

The SharePoint OAuth Client plugin in your Community must be enabled in order to select the OAuth option.

+ Copy the Client Id from the app registration and enter into the OAuth Client plugin.
+ Copy the Secret and paste it into the plugin as well.
+ Enter the SharePoint Url for your on premises SharePoint instance.

![](./images/SharePointOAuth.png)

Finish setting up the configuration according to the [SharePoint Integration Manager](https://community.telligent.com/documentation/w/telligent-community-85/47513/integration-manager-plugin) document.
 
Please note the Login and Password for OAuth will be used for community admins and for the Job Scheduler when indexing for search. The login should have sufficient permissions in SharePoint to complete these tasks. For on premises configurations the login should contain the domain ex. domain\username.

### Troubleshooting a 401

	Set-SPAppPrincipalPermission -Site $site.rootweb -AppPrincipal $appPrincipal -Scope Site -Right FullControl
