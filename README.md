# Jiwa Customer Portal

##### Table of Contents  
[About](#About)

[Functions](#Functions)

[Deployment](#Deployment)

# About
A simple web portal which uses the Jiwa 8 REST API to provide basic account functions.

Requires Jiwa 8.0.65 or later - the introduction of Quote Approve/Decline required some changes to the API and data structure which are used by the portal, so it will not work with versions of Jiwa prior to 8.0.65.

The portal is built using ASP.NET 10 Server Side Blazor, ServiceStack Client 8.10 and Bootstrap 5.3.3

# Functions

* Add, Edit and Remove contacts
* View Mailing and Delivery Addresses
* View Balances, Transactions and Statements
* View Sales Orders
* View Quotes
* View Backorders
* Password change
* Forgot password
* Dark Mode / Light Mode

Users of the portal authenticate using their email address and password from the debtor contact name, or can authenticate as a staff member using their Jiwa user credentials.

Users are able to request a password reset token to be emailed to them.

Any enabled Jiwa staff member can login, or any debtor contacts with a debtor contact name tag "Customer Web Portal - User" or "Customer Web Portal - Admin"

If authenticated as a debtor contact, only those debtor contacts with the debtor contact name tag "Customer Web Portal - Admin" are able edit or delete contact records.

For Jiwa staff members, API route permissions will control what functions they are able to perform.

## Application integration sign-in

Open `https://<portal-host>/integration/auth` in a JavaScript-enabled browser or embedded browser control. Customer sign-in requires `AllowCustomerLogin` and the same customer portal role and API permissions as the normal customer sign-in. If the email matches multiple contacts, the user selects an identity and re-enters the password.

Staff sign-in requires `AllowStaffLogin: true` and a matching `StaffLoginAllowedCidrs` entry, just like normal portal staff login. When both methods are allowed, a staff toggle is shown; when only staff login is allowed, the staff form is shown directly. After authenticating with Jiwa staff credentials, staff can search and select any debtor before continuing. Their Jiwa user needs GET permissions for `/Queries/OR/DebtorList`, `/Debtors/{DebtorID}`, `/Sessions/Current` and `/auth/logout`. No customer portal contact tag is required for staff login. Returning to the sign-in form or abandoning an unfinished staff flow attempts to revoke the temporary session.

On completion the browser navigates via POST to `/integration/auth/result`, which returns an `application/json` document. An embedded browser host should detect that navigation and read the completed response body (rather than extracting the session from the URL). For example:

```json
{"success":true,"errorMessage":null,"sessionId":"<Jiwa session ID>","debtor":{"id":"<debtor ID>","name":"<debtor name>","contactNameId":"<contact name ID>"}}
```

For staff login, `debtor.contactNameId` is null. The returned session is a staff session, not a customer impersonation session: selecting a debtor does not limit the staff user's API permissions or modify the Jiwa session. The integrating application must supply the selected debtor ID on debtor-specific API requests.

Authentication failures, input validation and selection errors remain on the sign-in page so the user can correct them and try again. The sign-in flow sends a completion JSON response only on success. Closing the browser without completing sign-in produces no response and should be treated as cancellation by the host. A malformed or expired completion token produces an HTTP 400 JSON failure; it is not an authentication result. The completion POST is an internal browser step, not an API for submitting credentials. Do not retry or replay it; its protected payload expires after two minutes.

The returned session ID is a bearer credential for the configured Jiwa REST API: protect it, do not log it or put it in a URL, and use it as the `ss-id` cookie for API requests. Log out via the Jiwa API `/auth/logout` when finished. Use HTTPS for both the portal and API. The flow does not sign the browser into the portal, and does not provide an OAuth redirect or cross-origin `postMessage` callback. A web application must arrange a trusted browser-host integration capable of reading the same-origin result; embedding it in an unrelated origin does not grant access to the response.

### Integration tickets

An integrating application can request a customer identity handoff by opening `/integration/auth?purpose=integration-ticket&context=<URL-encoded-JSON-object>`. The optional context is a JSON object for application-specific values. It must be no larger than 4096 bytes; property names are limited to 64 characters, must be unique case-insensitively, and cannot be `DebtorId`, `ContactNameId`, `SessionId`, `IntegrationTicket` or `Context` (case-insensitive). This flow requires fresh customer credentials and portal-role validation; staff sign-in is not allowed. Ordinary integration sign-in is unchanged. On success, the normal authentication result includes an additional `integrationTicket`: a random 256-bit, single-use ticket expiring two minutes after issuance. Completion retries do not extend that expiry.

The integrating application redeems the ticket server-to-server using **POST** `/integration/ticket/redeem`, with `Authorization: Bearer <shared-secret>` and a JSON body of `{"integrationTicket":"<ticket>"}`. Redemption atomically consumes the ticket and rechecks the current Jiwa customer session, contact identity and portal roles. The JSON response contains `DebtorId`, `ContactNameId`, and the properties supplied in `context`; it never includes the session credential. Do not put the ticket or session ID in a URL. The caller is responsible for interpreting and validating its context values.

Configure the portal's shared secret as `IntegrationTicket:RedemptionSecret`, for example in `appsettings.json` or through a secure configuration provider. The equivalent environment variable is `IntegrationTicket__RedemptionSecret`. The committed appsettings value is only a placeholder; replace it in the deployment's private configuration and do not commit a real secret. Use a cryptographically random secret of at least 32 characters with no whitespace, and configure the same secret on the trusted integrating server. Without it, ordinary sign-in works, but integration-ticket sign-in and redemption are unavailable.

Use HTTPS for all non-loopback endpoints. Redemption does not follow redirects. Keep portal and API in the same trusted Jiwa environment, restrict the redemption endpoint to trusted integrating servers where practical, and exclude ticket bodies and Authorization headers from request/proxy logging. Consider rate limits at the reverse proxy. Tickets live in a bounded, process-local store; portal restarts invalidate outstanding tickets. Run a single portal instance, or provide instance affinity for both sign-in and redemption; a multi-instance deployment without that affinity requires a shared atomic ticket store. Every failed redemption requires a new sign-in rather than ticket reuse. Verify unauthorized redemption, forged/expired/replayed tickets, logged-out sessions and removed portal roles are rejected. Concurrent redemption of one ticket must authorize at most one request.

### Testing with Postman

Import `Scripts\JiwaCustomerPortal-IntegrationAuth.postman_collection.json` and set the collection variable `portalBaseUrl` to the portal origin. The first three requests check the HTML entry point and the missing/invalid-token responses. Run the optional captured-token request separately; it requires `completionToken` and will fail in a collection run without one.

Postman cannot perform the interactive Blazor sign-in or debtor selection. Test those in a JavaScript-enabled browser. To test the completion endpoint in Postman, pause the browser before the completion form is submitted (for example, with a breakpoint at `form.submit()` in `integrationAuthentication.js`), copy the form's hidden `token` value into Postman's local `completionToken` variable, and send the optional request to the same portal within two minutes. Do not resume the browser's form submission or otherwise replay the token. Clear the variable afterward and avoid sharing or retaining Postman history containing the token or returned session ID.

![image](https://github.com/user-attachments/assets/b9d36636-3e14-48a7-8b6b-0b6b35e5f8a8)

![image](https://github.com/user-attachments/assets/5656bc11-6689-44fe-9303-c1c9d3c5bc43)

![image](https://github.com/user-attachments/assets/e9d437ed-11fe-454c-b7f1-4299a6a5a5e8)

![image](https://github.com/user-attachments/assets/d3b51b13-2431-4922-9146-ab7c6a40663b)

![image](https://github.com/user-attachments/assets/aa1d6822-bea7-49cc-944e-a3081d158102)

# Live Demo
https://portal.demo.jiwa.com.au/ is a demo which consumes https://api.jiwa.com.au - which is connected to a demo database.

# Deployment

## Staff login IP whitelist
Staff login requires both `AllowStaffLogin: true` and a matching entry in `StaffLoginAllowedCidrs` in `appsettings.json`. Missing or empty whitelists block all staff logins, including remembered staff sessions. Customer login is unaffected.

```json
"StaffLoginAllowedCidrs": [
  "192.168.10.0/24",
  "203.0.113.42/32",
  "2001:db8:1234::/48",
  "::1/128"
]
```

Replace these examples with your trusted networks. Use `/32` for a single IPv4 address or `/128` for a single IPv6 address. Invalid entries prevent startup with a configuration error. Restart the portal after changing the whitelist.

Only matching visitors see the staff login toggle (when customer login is also enabled), or the staff login form when customer login is disabled. Authentication and session restoration enforce the same restriction on the server. IPv4-mapped IPv6 connection addresses are matched against IPv4 ranges, and circuit reconnects refresh the client IP.

This configuration is for visitors connecting directly to Kestrel: it uses the connection's remote IP and does not trust client-supplied forwarding headers. Do not place the portal behind a reverse proxy without configuring trusted-proxy forwarding first; otherwise the proxy address would be checked instead of the visitor's address. The whitelist restricts portal access, not direct access to the Jiwa REST API.

## Jiwa REST API 
The Jiwa 8 REST API must be configured and running.

## Customer Web Portal plugin
This standard plugin can be found in the /Plugins folder of your Jiwa installation - import it if it is not present in your database.
Once imported, log out of Jiwa and back in and open the System Configuration form and set the values on the _Customer Web Portal_ tab.

![image](https://github.com/user-attachments/assets/c4807772-5943-41c2-bc3b-be46fff6e781)

The _PasswordResetTokenExpiryDays_ setting is the number of days a password reset token is valid for.  Users can self-reset their passwords if they do not know or have forgotten their passwords, and this setting controls how long a reset token emailed to them remains valid.

The _PasswordResetEmailTemplate_ setting is the email template to use for emailing password resets.  Jiwa will have a template already to use, _TCP001 - Customer Portal Reset Template #1_ - it is shown below
![image](https://github.com/user-attachments/assets/abe46805-a76f-4854-9770-48ea92d3f184)

It is not recommended to modify the standard template _TCP001 - Customer Portal Reset Template #1_, as it may change during future Jiwa upgrades automatically - instead copy this template, modify that copy and set the system setting _PasswordResetEmailTemplate_ to be your custom template.

The _Sales Order Report_ setting is the Jiwa report to use to generate a PDF of a customer invoice.  It defaults to the standard Jiwa invoice report. Change this to your own invoice format if you have one.

The _Debtor Statement Report_ setting is the Jiwa report to use to generate a PDF of a debtor statement.  It defaults to the standard Jiwa debtor statement report. Change this to your own statement format if you have one.

The _Sales Quote Report_ setting is the Jiwa report to use to generate a PDF of a quote for a customer.  It defaults to the standard Jiwa quote report. Change this to your own quote format if you have one.

## User Group
A user group should be created to define the necessary REST API route permissions.

Import the user group https://github.com/JiwaFinancials/JiwaCustomerPortal/blob/master/User%20Group%20Customer%20Web%20Portal.xml to create a user group named Customer Web Portal with all the required permisssions, or create and enable your own group.

### Route permissions
Grant the following REST API permissions to the Customer Web Portal User Group:

| # | Route | Verb |
|---|-------|------|
| 1 | /auth/logout | GET |
| 2 | /CustomerWebPortal/Role | GET |
| 3 | /CustomerWebPortal/Settings | GET |
| 4 | /Debtors | GET |
| 5 | /Debtors/{DebtorID}/Backorders | GET |
| 6 | /Debtors/{DebtorID}/ContactNames | POST |
| 7 | /Debtors/{DebtorID}/ContactNames | GET |
| 8 | /Debtors/{DebtorID}/ContactNames/{ContactNameID} | DELETE |
| 9 | /Debtors/{DebtorID}/ContactNames/{ContactNameID} | PATCH |
| 10 | /Debtors/{DebtorID}/ContactNames/{ContactNameID}/TagMembership | PUT |
| 11 | /Debtors/{DebtorID}/StatementReport/{ReportID}/At/{AsAtDate} | GET |
| 12 | /Debtors/ContactNames/{ContactNameID}/PasswordChange | POST |
| 13 | /Debtors/ContactNames/{ContactNameID}/PasswordReset | POST |
| 14 | /Debtors/ContactNames/{Token}/TokenisedPasswordChange | POST |
| 15 | /Debtors/ContactNamesTag | GET |
| 16 | /Inventory/{InventoryID}/Pricing/{DebtorID}/{IN_LogicalID}/{Date}/{Quantity} | GET |
| 17 | /Inventory/{InventoryID}/Images | GET |
| 18 | /Inventory/Picture | GET |
| 19 | /Queries/ContactNameMultiples | GET |
| 20 | /Queries/DebtorTransactionList | GET |
| 21 | /Queries/FX_Currency | GET |
| 22 | /Queries/OR/InventoryItemListImmutableWarehouse | GET |
| 23 | /Queries/PluginExceptions | GET |
| 24 | /Queries/SalesOrderList | GET |
| 25 | /Queries/SalesQuoteList | GET |
| 26 | /Queries/StartupLog | GET |
| 27 | /SalesOrders/{InvoiceHistoryID}/InvoiceSnapshotReport/{ReportID} | GET |
| 28 | /SalesOrders/{InvoiceID} | GET |
| 29 | /SalesOrders/CustomFields | GET |
| 30 | /SalesOrders/Historys/CustomFields | GET |
| 31 | /SalesOrders/Lines/CustomFields | GET |
| 32 | /SalesQuotes/{QuoteHistoryID}/QuoteSnapshotReport/{ReportID} | GET |
| 33 | /SalesQuotes/{QuoteID} | GET |
| 34 | /SalesQuotes/CustomFields | GET |
| 35 | /SalesQuotes/Lines/CustomFields | GET |
| 36 | /Sessions/Current | GET |
| 37 | /SystemInfo | GET |
| 39 | /SalesQuotes/{QuoteHistoryID}/Accept | POST |
| 40 | /SalesQuotes/{QuoteHistoryID}/Decline | POST |
| 41 | /CustomerWebPortal/Events/Eligible | GET |
| 42 | /CustomerWebPortal/Events/{EventID}/Sessions/{SessionID}/Register | POST |
| 43 | /CustomerWebPortal/Events/{EventID}/Sessions/{SessionID}/Deregister | DELETE |

If you are allowing staff members to login to the portal, the following permissions are also required for the Customer Web Portal User Group:
| # | Route | Verb |
|---|-------|------|
| 1 | /Staff/{Username}/PasswordReset | POST |
| 2 | /Staff/{Token}/TokenisedPasswordChange | POST |


Also if you are allowing staff members to login to the portal, they will need to be a member of the Customer Web Portal group, and another group with these additional permissions:
| # | Route | Verb |
|---|-------|------|
| 1 | /Staff/{StaffID}/PasswordChange | POST |
| 2 | /Queries/OR/DebtorList | GET |
| 3 | /SalesOrders | POST |
| 4 | /SalesOrders/{InvoiceID} | PATCH |
| 5 | /SalesOrders/{InvoiceID}/Historys/{InvoiceHistoryID}/Lines/{InvoiceLineID} | DELETE |
| 6 | /SalesQuotes | POST |
| 7 | /SalesQuotes/{QuoteID} | PATCH |
| 8 | /SalesQuotes/{QuoteID}/Historys/{QuoteHistoryID}/Lines/{QuoteLineID} | DELETE |
| 9 | /Debtors/{DebtorID} | GET |

<img width="1287" height="1021" alt="image" src="https://github.com/user-attachments/assets/656862e7-5a41-4b05-b5f3-b0a055cdf32a" />

## Create user Customer Web Portal
Create a new Staff Member in the Staff Maintenance form with the name Customer Web Portal.  Add this Staff member to the Customer Web Portal User Group.
![image](https://github.com/user-attachments/assets/3c3f2f78-0a96-4205-8215-904fd222d457)

Set the password by pressing the Set Password... button and then check the Set to No Password checkbox on the change password dialog.
![image](https://github.com/user-attachments/assets/20b47920-3924-4f07-81e0-2767a404d388)

This user should only authenticate via the API Key and should not be used to log in interactively, and setting the Set to No Password option enforces this.

### Assign a licence
Assign the user Customer Web Portal a licence for the Jiwa Application resource.
![image](https://github.com/user-attachments/assets/00f09fa3-8486-457c-9ae5-2f0e8a3e04d3)

### Emailing configuration
In order for users of your portal to be able to request a password reset, the system must be configured to be able to send emails and the Web Portal staff member must have an email provider configured.

Make sure at least one email provider plugin is enabled and configured which does not require interactive authentication (for example, the _Email - Microsoft 365 Username Password Credentials_ plugin).

Also ensure the staff member Customer Web Portal has this email provider selected, and the Email username and password set in the Email Settings section.
![image](https://github.com/user-attachments/assets/e2a2a6d8-447f-4a54-8ca2-0ba3659cd32d)

### API Key
Generate an API Key for the Staff member Customer Web Portal.  You will need to enter this key into the appsettings.json of the customer portal app in a later step.
![image](https://github.com/user-attachments/assets/ddc6b89d-2acd-4b88-ba68-55977ff9b497)

There are only a handful of routes that that the customer web portal uses this API Key for - specifically, they are:
* GET /Queries/ContactNameMultiples
* GET /SystemInfo
* GET /CustomerWebPortal/Settings
* GET /Queries/FX_Currency

## Debtor Contacts
The Customer Web Portal will only allow login if the debtor contact has a valid email address and has one of two tags - Customer Web Portal - Admin or Customer Web Portal - User.

### Debtor Contact Tags
Create the tags _Customer Web Portal - Admin_ and _Customer Web Portal - User_ if they are not already present - ensure the _Customer Web Portal_ custom field is checked for these two tags.

![image](https://github.com/user-attachments/assets/504d84d7-bb80-4e62-ae80-7fde2d3334f3)

Debtor contacts with the tag _Customer Portal - Admin_ will be able to add, edit and delete contacts themselves - this includes adding or removing contact name tags.

Only tags with the custom field _Customer Web Portal_ checked are exposed to the customer portal - so any other tags you want to allow your customers to self-manage, you can also check and allow them to add or remove tags from their contacts.

Add at least one of these tags to the users you wish to be able to login to the portal, and ensure they have a valid email address.  You can set their password using the Customer Web Portal Password button, or they can self-reset via the portal themselves - as long as their email address is correct.
![image](https://github.com/user-attachments/assets/fa0a0b08-ae02-4eda-99d8-f337f9898f57)

## REST API System Setting
The CustomerWebPortalJiwaUser setting of the REST API tab of the System Configuration form should be set to the user created earlier.  You may need to restart the Jiwa REST API Self Hosted service after setting this value.
![image](https://github.com/user-attachments/assets/9be19ca9-3c15-4fc8-9fe8-4a16fd25149c)

## Linux VM

The Jiwa customer portal can be deployed on Linux or Windows machines.  The following instructions are for a Linux machine, created as a VM in the Azure platform.

### Create an Azure linux VM 
In the Azure Portal, create a new VM with the following properties (mostly only those deviating from defaults are shown)

| Poperty | Value |
| ---  | --- |
| Virtual machine name | CustomerPortal  |
| Region | Australia East (same region as SQL DB) |
| Availability options | No infrastructure redundancy required |
| Security type | Standard |
| Image | Debian 12 x64 Gen2 |
| VM architecture | x64 |
| Size | B1s - 1 vcpu, 1GB RAM |
| Authentication type | Password |
| Username | Choose a username |
| Password | Choose a password |
| Inbound port rules | SSH (22) |
| OS disk size | default (30GB) |
| OS disk type | Standard SSD |
| Public IP | create new |
| Boot Diagnostics | Disable |

#### Network Settings
After creating the VM, edit the Network settings to limit SSH to only your IP address, and add port 80 and 443 to be open to any address.
80 is used by the Lets Encrypt certbot to validate domain ownership for the generation of SSL certificates, not for the portal itself - that requires port 443.

##### SSH (22)
Edit the following two properties, leave the rest as they were.
Source : IP addesses
Source IP addresses / CIDR Ranges: {Your IP}/32
![image](https://github.com/user-attachments/assets/85f850bc-8972-4296-81fb-2373200daf73)

##### HTTP (80) and HTTPS (443)
Create an inbound port rule for port 80 (HTTP) by selecting the Service as HTTP
![image](https://github.com/user-attachments/assets/5e0b0fbf-8f5f-4db9-a08d-959860b49458)

And do the same for HTTPS
![image](https://github.com/user-attachments/assets/c26a02b2-ed8f-4532-9c51-d1b716669985)

The network settings should look like the following after adding the required rules
![image](https://github.com/user-attachments/assets/8e2ab71c-a072-42d3-b5f9-a5f24ce02212)

#### DNS
Assign a DSN Name to the machine in the Overview tab, Essentials group of the VM.
![image](https://github.com/user-attachments/assets/0031003e-aeae-4cb0-8455-19af473667d0)

Given the DNS name label a suitable value and save.
![image](https://github.com/user-attachments/assets/39a2ec89-caf8-4b04-b903-b9a14c479650)

Back on the Overview tab, essentials group you should see the DNS name now as customerportal.australiaeast.cloudapp.azure.com (or whatever you chose) - copy that into your clipboard
![image](https://github.com/user-attachments/assets/b97ad5c6-a6ea-4824-9843-4aa338300b1d)

##### Public DNS
In your public DNS provider, add a CNAME entry to point portal.yourdomain.com to the DNS name created previously - customerportal.australiaeast.cloudapp.azure.com (or whatever you chose)
For example, in the below we are using Cloudflare to create a CNAME record pointing portal.jiwa.com.au to customerportal.australiaeast.cloudapp.azure.com
![image](https://github.com/user-attachments/assets/3eeeea25-0825-4833-b8fd-2a088ea570d6)

### Jiwa REST API Firewall
Unless you have good reason, your Jiwa 8 REST API should only accept requests from the IP address of the provisioned customer portal machine.
Assuming that the Jiwa 8 REST API is also running on an Azure VM, add an inbound security rule to allow access to the Jiwa 8 REST API on the port it is configured to use, to the IP Address of the custome portal machine.

Copy the IP address of the customer portal VM 
![image](https://github.com/user-attachments/assets/da240e22-8eb5-45bf-909d-d6042bc6ced7)

Open the Network Settings for the machine runing the Jiwa 8 REST API and create a new inbound security rule for the port used by the API to be accessible only by the IP address of the Customer Portal VM.
![image](https://github.com/user-attachments/assets/5fd91303-e3e6-4185-a0d8-0009965d5732)

#### Configuring the linux environment

Use a terminal client such as PuTTY to connect via SSH

![image](https://github.com/user-attachments/assets/5d2b577a-d59f-41e3-a139-189c72f13182)

When the shell appears, login as with the credentials used to create the VM - note that the password will not be echoed back to you.

![image](https://github.com/user-attachments/assets/09bb47fb-7230-475a-8902-5503b32efa4b)

![image](https://github.com/user-attachments/assets/d8f3d619-dbbd-479e-be5d-df3b1ef7a204)

##### Set the timezone 
we need an accurate timezone set to ensure overdue invoices are displayed appropriately
```console
timedatectl set-timezone Australia/Sydney
```

##### Update the system
```console
sudo  apt-get update
```

##### Install Cron
To run in a screen automatically on startup, we’ll use a crontab - used to run programs or scripts on a schedule - but can also be used to run scripts on startup - but first we need to install cron:
```console
sudo apt-get install cron
```

##### SSL Certificate
###### Install certbot
This generates an SSL certificate
```console
sudo apt-get install certbot
```

###### Run certbot
Issue the command to get a stand-alone SSL certificate - when asked, enter the DNS name matching that of the CNAME record created - eg: portal.jiwa.com.au.
```console
sudo certbot certonly --standalone 
```

#### Publish JiwaCustomerPortal project
If building from source, the following applies - or you can use the linux-x64 release binaries instead

Publish the project by opening a Visual Studio command prompt and running the following command from the same folder as the project:
```console
dotnet publish -c release -r linux-x64 --self-contained
```
When finished, the published folder will be located in the \bin\Release\net10.0\linux-x64\publish relative to the project.

SFTP the publish folder to the linux machine. We use Filezilla, but any FTP client capable of SFTP will do.
Your hostname will be sftp:// and the name of the machine - eg: sftp://portal.domain.com
The username and password is the username and password provided in the Azure portal when you created the virtual machine.

![image](https://github.com/user-attachments/assets/9471bd18-1f0e-4aba-b772-4b115206a143)

When the transfers complete, go back to the terminal (PuTTY or whatever you used) and rename the remote site folder "publish" to "customerportal"
```console
mv publish customerportal 
```

Set the folder contents to be executable
```console
chmod -R 777 customerportal
```

Use your editor of choice and edit the customerportal/appsettings.json
```console
pico customerportal/appsettings.json
```

You must set the JiwaAPIURL, JiwaAPIKey, AllowedHosts, Kestrel.Endpoints.MyHttpEndpoint.Url , Kestrel.Certificates.Default.Path and Kestrel.Certificates.Default.KeyPath.
AllowedHosts and Kestrel.Endpoints.MyHttpEndpoint.Url must match the CNAME DNS record created earlier in the public DNS and what certbot was instructed to generate the SSL certificate for.

```json
{
  "JiwaAPIURL": "https://yourjiwaapi.domain.com:5492",
  "JiwaAPIKey": "Your Jiwa API Key",
  "AllowCustomerLogin": true,
  "AllowStaffLogin": true,
  "StaffLoginAllowedCidrs": [],
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "portal.domain.com",
  "Kestrel": {
      "Endpoints": {
        "MyHttpEndpoint": {
          "Url": "https://portal.domain.com:443"
        }
      },
    "Certificates": {
      "Default": {
          "Path": "/etc/letsencrypt/live/portal.domain.com/fullchain.pem",
          "KeyPath": "/etc/letsencrypt/live/portal.domain.com/privkey.pem"
        }
    }
  }
}
```

###### Create startup script
We will create a script to run the customer portal in a screen, and we’ll get the crontab to execute that on reboot.
change to the home folder of the current user
```console
cd $home
```
Then use pico to create and edit startportal.sh
```console
pico startportal.sh
```
We want to add the following 3 lines:
```console
screen -dmS customerportalscreen
screen -S customerportalscreen -p 0 -X stuff 'cd /home/YourUsername/customerportal\n'
screen -S customerportalscreen -p 0 -X stuff 'sudo ./JiwaCustomerPortal\n'
```
Set execute permissions on that shell script now:
```console
chmod +x startportal.sh
```
Test the script:
Note we need to use sudo to run any apps which attempt to use ports < 1000 - so when running the script to run the app, we must prefix sudo to each command
```console
sudo ./startportal.sh
```
It should appear to have done nothing, but run the command to show all running screens:
```console
sudo screen -ls
```
and it should appear in the list of running screens:
![image](https://github.com/user-attachments/assets/995b7f95-e2b8-44ad-93ac-0b54589061a2)

Connect to the screen with the command:
```console
sudo screen -x customerportalscreen
```
And it should show the output from that screen:
![image](https://github.com/user-attachments/assets/98683857-679e-403b-b9b3-5ccf0e061ac2)
Press CTRL-AD to exit the screen and leave the web app running.
If you wanted to stop the screen and the web app, press CTRL-C when connected and then type exit to end the screen session.

Check using a browser that your portal is accessible by visting the configured url in the appsettings.json (eg: https://portal.jiwa.com.au)

##### Configure Crontab
Now edit the crontab with the command:
```console
crontab -e
```

If asked to choose an editor, do so - I use nano (aka pico):
![image](https://github.com/user-attachments/assets/34eeff43-769a-47ef-aeda-f602853f36a1)

Then the crontab will be shown:
![image](https://github.com/user-attachments/assets/c395cbf1-e080-4239-a9cb-1fca29f27477)

Add the following line (be sure to include the space after the first period (.)):
```console
@reboot . /home/YourUsername/startportal.sh
```

then CTRL-X and then answer Y to save and exit.

Reboot the machine and ensure that https://portal.domain.com is accessible.

#### Secure the machine
Remove the Azure firewall rule to allow access via port 22 for SSH.  Add the rule as needed for subsequent maintenance operations where you need to SSH back in.

## Windows

### Publish JiwaCustomerPortal project (if required)
If building from source, the following applies - or you can use the win-x64 release binaries instead
Publish the project by opening a Visual Studio command prompt and the following command from the same folder as the project:
```console
dotnet publish -c release -r win-x64 --self-contained
```
When finished, the published folder will be located in the \bin\Release\net10.0\win-x64\publish relative to the project.

### use sc.exe to configre the JiwaCustomerPortal.exe as a service, with automatic start
   ```powershell
   sc.exe create JiwaCustomerPortal binPath="C:\Jiwa\JiwaCustomerPortal\JiwaCustomerPortal.exe" start=auto   
   ```

### configure appsettings.json
Use your editor of choice and edit the appsettings.json

You must set the JiwaAPIURL, JiwaAPIKey, AllowedHosts, Kestrel.Endpoints.MyHttpEndpoint.Url , Kestrel.Certificates.Default.Path and Kestrel.Certificates.Default.KeyPath.
AllowedHosts and Kestrel.Endpoints.MyHttpEndpoint.Url must match the CNAME DNS record for the SSL Certificate, if using HTTPS.

```json
{
  "JiwaAPIURL": "https://yourjiwaapi.domain.com:5492",
  "JiwaAPIKey": "Your Jiwa API Key",
  "AllowCustomerLogin": true,
  "AllowStaffLogin": true,
  "StaffLoginAllowedCidrs": [],
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "portal.domain.com",
  "Kestrel": {
      "Endpoints": {
        "MyHttpEndpoint": {
          "Url": "https://portal.domain.com:443"
        }
      },
    "Certificates": {
      "Default": {
          "Path": "/etc/letsencrypt/live/portal.domain.com/fullchain.pem",
          "KeyPath": "/etc/letsencrypt/live/portal.domain.com/privkey.pem"
        }
    }
  }
}
```
### Start the Windows service
Using services.msc, find the JiwaCustomerPortal service, right click and select Start.
