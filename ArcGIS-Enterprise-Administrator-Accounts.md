### ArcGIS Module v3.0.1 and Above

The [ArcGIS Server Primary Administrator account](https://enterprise.arcgis.com/en/server/latest/deploy/windows/accounts-used-by-arcgis-server.htm#ESRI_SECTION1_B69CCF96C731442DAEC1E8AB38A6E065) and [Portal for ArcGIS Initial Administrator account](https://enterprise.arcgis.com/en/portal/latest/administer/windows/about-the-initial-administrator-account.htm)  are now defined as two different variables: **"PortalAdministrator"** and **"PrimarySiteAdmin"**. This adds more flexibility in allowing each component to have a unique username/password. 

**Example:**

```
"ConfigData": {
	"Server": {
		"PrimarySiteAdmin": {
                "UserName": "[PrimarySiteAdmin Username]",
                "Password": "[PrimarySiteAdmin Password]"
            }
	},
	"Portal": {
		"PortalAdministrator": {
                "UserName": "[PortalAdministrator Username]",
                "Email": "[PortalAdministrator Email]",
                "Password": "[PortalAdministrator Password]",
                "SecurityQuestionIndex": 1,
                "SecurityAnswer": "vanilla"
            }
	}
}
```
### ArcGIS Module v3.0.0 and Below
The **"PrimarySiteAdmin"** variable is used for both the [ArcGIS Server Primary Administrator account](https://enterprise.arcgis.com/en/server/latest/deploy/windows/accounts-used-by-arcgis-server.htm#ESRI_SECTION1_B69CCF96C731442DAEC1E8AB38A6E065) and [Portal for ArcGIS Initial Administrator account](https://enterprise.arcgis.com/en/portal/latest/administer/windows/about-the-initial-administrator-account.htm). The **"PrimarySiteAdmin"** variable is a global parameter, specified in the [Credentials](https://devtopia.esri.com/WebGIS/arcgis-automation-dsc/blob/48920d29d30067b9c2ce5cf069e2525fa71da1eb/SampleConfigs/v2/Base%20Deployment/BaseDeployment-SingleMachine.json#L23) block of the json file, and creates the same username/password for both components.

**Example:**

```
"ConfigData": {
    "Credentials": {
        "PrimarySiteAdmin": {
            "UserName": "[PortalAdministrator Username]",
            "Email": "[PortalAdministrator Email]",
            "Password": "[PortalAdministrator Password]",
            "SecurityQuestionIndex": 1,
            "SecurityAnswer": "vanilla"
        }
    }
}
```

### Modify a v3.0.0 and below config json file to use in v3.0.1 and above

1. Add the **"PortalAdministrator"** variable to the `"Portal":{}` block. Use the same parameters and values as the ones specified in your original `"Credentials":{}` block. You can find a sample in the [BaseDeployment-SingleMachine.json](https://devtopia.esri.com/WebGIS/arcgis-automation-dsc/blob/387cfc8e760257a9beb3c8fb4b9cc18edd31aac7/SampleConfigs/v3/Base%20Deployment/BaseDeployment-SingleMachine.json#L111).
2. Add the **"PrimarySiteAdmin"** variable to the `"Server":{}` block. For the username/password use the same values as the ones specified in your original `"Credentials":{}` block. You can find a sample in the [BaseDeployment-SingleMachine.json](https://devtopia.esri.com/WebGIS/arcgis-automation-dsc/blob/387cfc8e760257a9beb3c8fb4b9cc18edd31aac7/SampleConfigs/v3/Base%20Deployment/BaseDeployment-SingleMachine.json#L92).
> Note Prior to running the module, if you want to designate a different username/password for the ArcGIS Server primary site administrator, you can modify it. Follow the steps outlined in [Edit the primary site administrator account in the ArcGIS Server help](https://enterprise.arcgis.com/en/server/latest/administer/windows/editing-the-primary-site-administrator-account.htm).
3. Remove the **"PrimarySiteAdmin"** variable from the `"Credentials":{}` block

### Security Question Index List

The **"SecurityQuestionIndex"** parameter defines a security question that will be used when retrieving forgotten passwords. In the config json file use the numerical value. A full list can be found in the [Secret questions & indexes](https://developers.arcgis.com/rest/enterprise-administration/portal/create-site.htm) page.

1. What city were you born in?
1. What was your high school mascot?
1. What is your mother's maiden name?
1. What was the make of your first car?
1. What high school did you go to?
1. What is the last name of your best friend?
1. What is the middle name of your youngest sibling?
1. What is the name of the street on which you grew up?
1. What is the name of your favorite fictional character?
1. What is the name of your favorite pet?
1. What is the name of your favorite restaurant?
1. What is the title of your favorite book?
1. What is your dream job?
1. Where did you go on your first date?