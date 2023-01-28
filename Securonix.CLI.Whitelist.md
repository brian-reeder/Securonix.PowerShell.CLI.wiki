# Add-SecuronixAttributeToWhitelist
Add an entity to a Global whitelist.

## Syntax
```
Add-SecuronixAttributeToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-ViolationType] <string>
    [-AttributeName] <string>
    [-AttributeValue] <string>
    [-ExpiryDate <string>]
```
```
Add-SecuronixAttributeToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-ViolationType] <string>
    -SourceIp <string>
    [-ExpiryDate <string>]
```
```
Add-SecuronixAttributeToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-ViolationType] <string>
    -ResourceType <string>
    [-ExpiryDate <string>]
```
```
Add-SecuronixAttributeToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-ViolationType] <string>
    -TransactionString <string>
    [-ExpiryDate <string>]
```

## Description
Add-SecuronixAttributeToWhitelist makes an API call to the incident/addToWhitelist Securonix Web API. If successful, the attribute is added to the Attribute whitelist.

## Examples

### Example 1: Add an Ip Address to an Attribute Whitelist with an expiration date.
Request
```
Add-SecuronixAttributeToWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'test_policy_name' -TenantName 'PA-Scranton' \
-ViolationType 'Policy' -SourceIp '192.168.0.1'
-ExpiryDate '05/16/2013'
```

Response
```
Data added to whitelist successfully...!
```

### Example 2: Add an resource to an Attribute Whitelist
Request
```
Add-SecuronixAttributeToWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'functionality_name' -TenantName 'NY-New_York_City' \
-ViolationType 'Functionality' -ResourceType 'Microsoft Windows'
```

Response
```
Data added to whitelist successfully...!
```

## Parameters

### -Url
Url endpoint for your Securonix instance.
It must be in the following format:
```
https://<hostname or IPaddress>/Snypr
```

### -Token
Valid authentication token.

### -WhitelistName
A required API Parameter, the name of the Attribute whitelist you want to add an entity to. This should match the target violation name based on your ViolationType: Policy name, ThreatModel name, or Functionality name.

### -TenantName
A required API Parameter, the name of the tenant the whitelist belongs to.

### -ViolationType
A required API Parameter, enter any of the following: "Policy", "ThreatModel", "Functionality"

### -AttributeName
A required API Parameter, enter the name of the attribute being added. It is recommended to use the following parameters instead: -sourceip, -resourcetype, -transactionstring. May be the following types: 'source ip', 'resourcetype', 'transactionstring'.

### -AttributeValue
The attribute value to add to an Attribute whitelist. Required for use with the AttributeName parameter.

### -SourceIp
A required API Parameter, automatically specifies the AttributeName as source ip. Enter the ip address to add to the Attribute whitelist. 

### -ResourceType
A required API Parameter, automatically specifies the AttributeName as resourcetype. Enter the resourcetype to add to the Attribute whitelist. 

### -TransactionString
A required API Parameter, automatically specifies the AttributeName as transactionstring. Enter the transactionstring to add to the Attribute whitelist. 

### -ExpiryDate
An optional API Parameter, enter the date Securonix will remove the entity from the whitelist. Format: MM/DD/YYYY

## Links
[Securonix 6.4 REST API Categories - Whitelist Endpoints](https://documentation.securonix.com/onlinedoc/Content/6.4%20Cloud/Content/SNYPR%206.4/6.4%20Guides/Web%20Services/6.4_REST%20API%20Categories.htm#WhitelistEndpoints)

---

# Add-SecuronixEntityToWhitelist
Add an entity to a Global whitelist.

## Syntax
```
Add-SecuronixEntityToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-EntityType] <string>
    [-EntityId] <string>
    -ResourceName <string>
    -ResourceGroupId <string>
    [-ExpiryDate <string>]
```
```
Add-SecuronixEntityToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    -UsersEntityId <string>
    [-ResourceName <string>]
    [-ResourceGroupId <string>]
    [-ExpiryDate <string>]
```
```
Add-SecuronixEntityToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    -ActivitaccountEntityId <string>
    -ResourceName <string>
    -ResourceGroupId <string>
    [-ExpiryDate <string>]
```
```
Add-SecuronixEntityToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    -ActivityipEntityId <string>
    [-ResourceName <string>]
    [-ResourceGroupId <string>]
    [-ExpiryDate <string>]
```
```
Add-SecuronixEntityToWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    -ResourcesEntityId <string>
    [-ResourceName <string>]
    [-ResourceGroupId <string>]
    [-ExpiryDate <string>]
```

## Description
Add-SecuronixEntityToWhitelist makes an API call to the incident/addToWhitelist Securonix Web API. If successful, the entity is added to the Global whitelist.

## Examples

### Example 1: Add an Activityaccount to a Global Whitelist
Request
```
Add-SecuronixEntityToWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'remote_users' -TenantName 'PA-Scranton' \
-ActivityaccountId 'jhalpert' \
-ResourceName 'dundermifflin_msft365_azuread' -ResourceGroupId '35' \
-ExpiryDate '05/16/2013'
```

Response
```
Data added to whitelist successfully...!
```

### Example 2: Add an IP address to a Global Whitelist
Request
```
Add-SecuronixEntityToWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'infosec_servers' -TenantName 'NY-New_York_City' \
-ActivityipEntityId '192.168.1.55'
```

Response
```
Data added to whitelist successfully...!
```

## Parameters

### -Url
Url endpoint for your Securonix instance.
It must be in the following format:
```
https://<hostname or IPaddress>/Snypr
```

### -Token
Valid authentication token.

### -WhitelistName
A required API Parameter, the name of the whitelist you want to add an entity to.

### -TenantName
A required API Parameter, the name of the tenant the whitelist belongs to.

### -EntityType
A required API Parameter, enter the type of entity being added. It is recommended to use the following parameters instead: -UsersEntityType, -ActivityaccountEntityType, -ActivityipEntityType, -ResourcesEntityType. May be the following types: 'Users', 'Activityaccount', 'Activityip', 'Resources'.

### -EntityId
The entity id to to add a whitelist. Required for use with the EntityType parameter.

### -UsersEntityId
A required API Parameter, automatically specifies the EntityType as Users. Enter the entity id of the user being added. 

### -ActivityaccountEntityType
A required API Parameter, automatically specifies the EntityType as Activityaccount. Enter the entity id of the activityaccount being added.

### -ActivityipEntityType
A required API Parameter, automatically specifies the EntityType as Activityip. Enter the entity id of the activityip being added.

### -ResourcesEntityType
A required API Parameter, automatically specifies the EntityType as Resources. Enter the entity id of the resource being added.

### -ResourceName
This parameter is required if the EntityType is Activityaccount. Enter the resource name that an account belongs to.

### -ResourceGroupId
This parameter is required if the EntityType is Activityaccount. Enter the resourcegroupid assigned to the Resource the account belongs to.

### -ExpiryDate
An optional API Parameter, enter the date Securonix will remove the entity from the whitelist. Format: MM/DD/YYYY

## Links
[Securonix 6.4 REST API Categories - Whitelist Endpoints](https://documentation.securonix.com/onlinedoc/Content/6.4%20Cloud/Content/SNYPR%206.4/6.4%20Guides/Web%20Services/6.4_REST%20API%20Categories.htm#WhitelistEndpoints)

---

# Get-SecuronixWhitelist
Get a list of Securonix whitelists.

## Syntax
```
Get-SecuronixWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [[-TenantName] <string>]
```

## Description
Get-SecuronixWhitelist makes an API call to the incident/getlistofWhitelist Securonix Web API. If successful, the API will respond with a list of whitelists.

## Examples

### Example 1: Get a whitelist.
Request
```
Get-SecuronixWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'test_policy_name' -TenantName 'PA-Scranton'
```

Response
```
{
	"status": "OK",
	"messages": [
		" WhiteList Name | Whitelist Type | Tenant Name "
	],
	"result": [
		" Whitelistname1 | whitelisttype1 | tenantname1 ",
		" Whitelistname2 | whitelisttype2 | tenantname2 ",
		" Whitelistname3 | whitelisttype3 | tenantname3 ",
		" Whitelistname4 | whitelisttype4 | tenantname4 ",  
	]
}
```

## Parameters

### -Url
Url endpoint for your Securonix instance.
It must be in the following format:
```
https://<hostname or IPaddress>/Snypr
```

### -Token
Valid authentication token.

### -WhitelistName
A required API Parameter, the name of the whitelist you want to find.

### -TenantName
The name of the tenant the whitelist belongs to. This parameter is optional for non-MSSP.

## Links
[Securonix 6.4 REST API Categories - Whitelist Endpoints](https://documentation.securonix.com/onlinedoc/Content/6.4%20Cloud/Content/SNYPR%206.4/6.4%20Guides/Web%20Services/6.4_REST%20API%20Categories.htm#WhitelistEndpoints)

---

# Get-SecuronixWhitelistMemberList
Get a list of members in a Securonix whitelist.

## Syntax
```
Get-SecuronixWhitelistMemberList
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
```

## Description
Get-SecuronixWhitelistMemberList makes an API call to the incident/listWhitelistEntities Securonix Web API. If successful, the API will respond with a list of entities in a whitelist.

## Examples

### Example 1: Get a list of entities in a whitelist.
Request
```
Get-SecuronixWhitelistMemberList -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'test_policy_name' -TenantName 'PA-Scranton'
```

## Parameters

### -Url
Url endpoint for your Securonix instance.
It must be in the following format:
```
https://<hostname or IPaddress>/Snypr
```

### -Token
Valid authentication token.

### -WhitelistName
A required API Parameter, the name of the whitelist you want to find.

### -TenantName
A required API Parameter, the name of the tenant the whitelist belongs to.

## Links
[Securonix 6.4 REST API Categories - Whitelist Endpoints](https://documentation.securonix.com/onlinedoc/Content/6.4%20Cloud/Content/SNYPR%206.4/6.4%20Guides/Web%20Services/6.4_REST%20API%20Categories.htm#WhitelistEndpoints)

---

# New-SecuronixWhitelist
Create a new whitelist.

## Syntax
```
New-SecuronixWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-EntityType] <string>
```

## Description
New-SecuronixWhitelist makes an API call to the incident/createGlobalWhitelist Securonix Web API. If successful, a new whitelist is created in Securonix with the desired name.

## Examples

### Example 1: Create a new Whitelist.
Request
```
New-SecuronixWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'test_whitelist' -TenantName 'PA-Scranton' \ 
-EntityType 'Users'
```

Response
```
New Global whitelist created successfully..!
```

## Parameters

### -Url
Url endpoint for your Securonix instance.
It must be in the following format:
```
https://<hostname or IPaddress>/Snypr
```

### -Token
Valid authentication token.

### -WhitelistName
A required API Parameter, the name of the whitelist you want to create.

### -TenantName
A required API Parameter, the name of the tenant this whitelist should belong to.

### -EntityType
A required API Parameter, enter the type of entity thie whitelist is intended to hold. May be the following types: 'Users', 'Activityaccount', 'Resources', 'IpAddress'.

## Links
[Securonix 6.4 REST API Categories - Whitelist Endpoints](https://documentation.securonix.com/onlinedoc/Content/6.4%20Cloud/Content/SNYPR%206.4/6.4%20Guides/Web%20Services/6.4_REST%20API%20Categories.htm#WhitelistEndpoints)

---

# Remove-SecuronixAttributeFromWhitelist
Remove an entity from an Attribute whitelist.

## Syntax
```
Remove-SecuronixAttributeFromWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-AttributeName] <string>
    [-AttributeValue] <string>
```
```
Remove-SecuronixAttributeFromWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-AttributeName] <string>
    [-AttributeValueList] <string[]>
```

## Description
Remove-SecuronixAttributeFromWhitelist makes an API call to the incident/removeFromWhitelist Securonix Web API. If successful, the attribute or attributes are removed from the Attribute whitelist.

## Examples

### Example 1: Remove an accountname from an Attribute whitelist
Request
```
Remove-SecuronixAttributeFromWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'remote_users' -TenantName 'PA-Scranton' \
-AttributeName 'accountname' -AttributeValue 'jhalpert'
```

Response
```
Entity removed from whitelist Successfully ..!
```

### Example 2: Remove a list of accountnames from an Attribute whitelist
Request
```
Remove-SecuronixAttributeFromWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'remote_users' -TenantName 'PA-Scranton' \
-AttributeName 'accountname' -AttributeValueList @('jhalpert','dshrute','mscott')
```

Response
```
Entity removed from whitelist Successfully ..!
```

## Parameters

### -Url
Url endpoint for your Securonix instance.
It must be in the following format:
```
https://<hostname or IPaddress>/Snypr
```

### -Token
Valid authentication token.

### -WhitelistName
A required API Parameter, the name of the whitelist to remove an attribute from.

### -TenantName
A required API Parameter, the name of the tenant the whitelist belongs to.

### -AttributeName
A required API Parameter, the name of an attribute being removed. Possible values include: accountname, transactionstring, sourcetype.

### -AttributeValue
A required API Parameter, the value of the attribute to remove from a whitelist.

### -AttributeValueList
A required API Parameter, a list of Attribute Values to remove from a white list. Max number of 5 at a time.

## Links
[Securonix 6.4 REST API Categories - Whitelist Endpoints](https://documentation.securonix.com/onlinedoc/Content/6.4%20Cloud/Content/SNYPR%206.4/6.4%20Guides/Web%20Services/6.4_REST%20API%20Categories.htm#WhitelistEndpoints)

---

# Remove-SecuronixEntityFromWhitelist
Remove an entity from a Global whitelist.

## Syntax
```
Remove-SecuronixEntityFromWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-EntityId] <string>
```
```
Remove-SecuronixEntityFromWhitelist
    [-Url] <string>
    [-Token] <string>
    [-WhitelistName] <string>
    [-TenantName] <string>
    [-EntityIdList] <string[]>
```

## Description
Remove-SecuronixEntityFromWhitelist makes an API call to the incident/removeFromWhitelist Securonix Web API. If successful, the entity or entities are removed from the Global whitelist.

## Examples

### Example 1: Remove a user from a Global whitelist
Request
```
Remove-SecuronixEntityFromWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'remote_users' -TenantName 'PA-Scranton' -EntityId 'jhalpert'
```

Response
```
Entity removed from whitelist Successfully ..!
```

### Example 2: Remove a list of ipaddresses from a Global Whitelist
Request
```
Remove-SecuronixEntityFromWhitelist -Url 'DunderMifflin.securonix.com/Snypr' -Token '12345678-90AB-CDEF-1234-567890ABCDEF' \
-WhitelistName 'datacenter_ips' -TenantName 'NY-New_York_City' \
-EntityIdList @('192.168.0.1','172.16.0.1','10.0.0.1','127.0.0.1')
```

Response
```
Entity removed from whitelist Successfully ..!
```

## Parameters

### -Url
Url endpoint for your Securonix instance.
It must be in the following format:
```
https://<hostname or IPaddress>/Snypr
```

### -Token
Valid authentication token.

### -WhitelistName
A required API Parameter, the name of the whitelist to remove entities from.

### -TenantName
A required API Parameter, the name of the tenant the whitelist belongs to.

### -EntityId
A required API Parameter, the id to remove from a whitelist.

| Entity Type | Entity Id    |
| ----------- | ------------ |
| User        | accountname  |
| Resources   | resourcename |
| IpAddress   | ipaddress    |

### -EntityIdList
A required API Parameter, a list of EntityIds to remove from a whitelist. Max number of 5 at a time.

## Links
[Securonix 6.4 REST API Categories - Whitelist Endpoints](https://documentation.securonix.com/onlinedoc/Content/6.4%20Cloud/Content/SNYPR%206.4/6.4%20Guides/Web%20Services/6.4_REST%20API%20Categories.htm#WhitelistEndpoints)
