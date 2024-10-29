# Syntax
'''
[-ClientID <string>]
[-ClientSecret <string>]
[-TokenEndpoint <string>]
[-APIEndpoint <string>]
[-InstanceName <string>] [ParameterSetName create_new]
[-SelectRunningInstance <string> [ParameterSetName select_one]
'''
# Examples 1 Create New Instance
'''
Set-APIoAuth2Configuration -ClientID YOUR_CLIENT_ID -ClientSecret YOUR_CLIENT_SECRET -TokenEndpoint YOUR_TOKEN_ENDPOINT_URL -APIEndpoint YOUR_API_ENDPOINT_URL -Instance YOUR_INSTANCE_NAME
'''

# Examples 2 Select running Instance
'''
Set-APIoAuth2Configuration -ClientID YOUR_CLIENT_ID -ClientSecret YOUR_CLIENT_SECRET -TokenEndpoint YOUR_TOKEN_ENDPOINT_URL -APIEndpoint YOUR_API_ENDPOINT_URL -SelectRunningInstance  SELECT_YOUR_INSTANCE_NAME
'''

# Parameters


**-ClientID**

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|True| 
   

**-ClientSecret**

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|True|    


**-TokenEndpoint**

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|True|  


** -APIEndpoint **

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|True|

**-Proxy**

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|false|  


**-ProxyUseDefaultCredentials**

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|false|  

## Parameter Set
One is oprtion is requiered

**-InstanceName**

|||
|-|-|
|Parameter set|create_new|
|Type|String|
|Position|Named|
|Default values|False|
|Required|false| 


**-SelectRunningInstance **

|||
|-|-|
|Parameter set|select_one|
|Type|Dynamvic ValidateSet as string|
|Position|Named|
|Default values|False|
|Required|false|
