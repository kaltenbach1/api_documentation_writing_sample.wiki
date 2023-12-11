# BST Connect Connector
BST Connect provides a subscription-based iPaaS product in the Microsoft Azure Cloud from BST Global. Using this API, you can connect, automate, and develop your business apps and processes. 

This connector is available in the following products and regions:
| **Service** | **Class** | **Regions**                                                                                                                                                         |
|----------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Logic Apps | Standard | All [Logic Apps regions](https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/?products=logic-apps&regions=all) except the following: |
|                |           | -   Azure Government regions                                                                                                                                        |
|                |           | -   Azure China regions                                                                                                                                             |
|                |           | -   US Department of Defense (DoD)                                                                                                                                  |
| Power Automate | Premium | All [Power Automate regions](https://learn.microsoft.com/en-us/power-automate/regions-overview) except the following:                                               |
|                |           | -   Azure Government regions                                                                                                                                        |
|                |           | -   Azure China regions                                                                                                                                             |
|                |           | -   US Department of Defense (DoD)                                                                                                                                  |
| Power Apps | Premium | All [Power Apps regions](https://learn.microsoft.com/en-us/power-platform/admin/regions-overview#what-regions-are-available) except the following:                  |
|                |           | -   Azure Government regions                                                                                                                                        |
|                |           | -   Azure China regions                                                                                                                                             |
|                |           | -   US Department of Defense (DoD)                                                                                                                                  |

| **Connector Metadata** |                                       |
|------------------------|---------------------------------------|
| Publisher              | Microsoft                             |
| Website                | https://bstglobal.com                 |
| Privacy Policy         | https://bstglobal.com/privacy-policy/ |

# Prerequisites
You will need the following to proceed:
- A Microsoft Azure subscription
- Access to Microsoft Logic Apps and/or a Microsoft Power Apps or Power Automate plan
- An active BST11 ERP or Work Management subscription and user account


# Throttling Limits

| **Name** | **Calls** | **Renewal Period** |
|--------------------------|-----------|--------------------|
| API calls per connection | 2,400     | 60 seconds         |