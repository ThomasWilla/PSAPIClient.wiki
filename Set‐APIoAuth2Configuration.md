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
|----|-----|
|Type||
|Aliases||
|Position||
|Default values||
|Required||    

        # USer Proxy Credentinals
        [Parameter(Mandatory = $false)]
        [switch]
        $ProxyUseDefaultCredentials,
        [Parameter(ParameterSetName = "create_new")]
        [string]
        $InstanceName = $null