BST Connect is a low-code/no-code iPaaS solution from BST Global in the Microsoft Azure Cloud that makes it easy for you to connect, automate, and develop your business apps and processes using Microsoft Logic Apps, Microsoft Power Automate, and Microsoft Power Apps.
## Prerequisites
You will need the following to proceed:
- A Microsoft Azure subscription
- Access to Microsoft Logic Apps and/or a Microsoft Power Apps or Power Automate plan
- An active BST11 ERP or Work Management subscription and user account

## How to get credentials
To get started, sign into the BST Connect connector using your BST11 login credentials to authenticate against your instance of BST11.


1. Enter the **BST Connect Hostname** URL address to the instance of BST Connect that you want to connect to. Format: https://{customer-name}.azure-api.net 
1. Select **Sign In.**
1. When the **Microsoft Authentication** dialog displays, select the Microsoft Azure AD login associated with your BST11 user account.

## Get started with your connector
### Supported Triggers
The connector supports the following triggers:
- **When a workflow event occurs:** This trigger allows you to start a flow when a workflow action has been completed in BST11 that matches the selected options.   
### Supported Actions
The connector supports the following actions:
- **Create Document:** This action creates a new parent document, like Project or Client, or child document, like Project Task or Client Address.
- **Add Child Document:** This action adds a new child document to an existing parent. For example, adding new Tasks to a Project or adding new Addresses to a Client.
- **Delete Document:** This action deletes an existing parent or child document by id.
- **Get Document:** This action retrieves an existing parent or child document by id. If you do not have the id of the document, you can use List Documents to look it up.
- **Get Reference:** This action retrieves a valid list of values for a reference lookup by searching the underlying business keys based on a “Find” value that you provide.
- **List Documents:** This action retrieves a list of parent or child document summary information based upon Filter criteria that you provide.
- **Update Document:** This action updates an existing parent document, like Project or Client, or child document, like Project Task or Client Address.
## Known issues and limitations
- BST Connect requires Azure AD and OAuth2 security configuration to enable user authentication with BST11. 
- BST Connect requires BST11 User Authorization security configuration to enable user access to BST11 documents.

## Common errors and remedies
Please contact your BST11 system administration or help desk or [BST Global Support](support@bstglobal.com) if you are having issues using BST Connect.

## FAQ
**Q. What version of BST11 do I need to have to use BST Connect?** 
A. BST Connect requires BST11 version 4.0 or higher.

**Q. I get an “access denied” or “not authorized” message when I try to sign in and access BST Connect. What do I need to do to get access?**
A. Please contact your BST11 system administrator or help desk to ensure that your Azure AD user login and BST11 Authorization security are configured so that you can access BST Connect.

