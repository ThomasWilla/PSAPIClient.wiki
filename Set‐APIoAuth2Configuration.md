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

'''

# Examples 2 Select running Instance
'''

'''

# Parameters


**-ClientID **

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|True| 
   

** -ClientSecret  **

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|True|    


** -TokenEndpoint  **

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

** -Proxy**

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|false|  


** -ProxyUseDefaultCredentials**

|||
|-|-|
|Type|String|
|Position|Named|
|Default values|False|
|Required|false|  

## Parameter Set (one is requiered)

** -InstanceName **

|||
|-|-|
|Parameter set|create_new|
|Type|String|
|Position|Named|
|Default values|False|
|Required|false| 


** -SelectRunningInstance  **

|||
|-|-|
|Parameter set|select_one|
|Type|Dynamvic ValidateSet as string|
|Position|Named|
|Default values|False|
|Required|false|
