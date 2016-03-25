How to send a notification?

1. [Install Pushwoosh Powershell module](https://msdn.microsoft.com/en-us/library/dd878350(v=vs.85).aspx)
2. [Import Pushwoosh Powershell module] (https://technet.microsoft.com/en-us/library/hh849725.aspx)
3. Use Send-PushwooshMessage CmdLet

```powershell
Import-Module -Name Pushwoosh
New-PushwooshSession -ApiAccessToken 'YOUR_API_ACCESS_TOKEN' -ApplicationCode 'YOUR_APP_CODE' | Send-PushwooshMessage -Message 'Hello World' -PushTokenDevice 'YOUR_DEVICE_TOKEN'
```

  