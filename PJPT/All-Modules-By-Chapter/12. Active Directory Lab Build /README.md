##  Active Directory Lab Build:
### ISO Necessary:
Link: https://www.microsoft.com/en-us/evalcenter

Instalam rolul de DC + Certificate Authority pe serverul Windows:

`SPN`                          - Service Principal Name; un identificator unic folosit de Kerberos pentru a lega un serviciu 
(ex: MSSQL, HTTP, CIFS) de un cont din Active Directory. Permite autentificarea Kerberos și poate fi abuzat pentru atacuri precum Kerberoasting dacă e configurat greșit.

Este o comandă Active Directory folosită pentru a adăuga un SPN (Service Principal Name) unui anumit cont de serviciu.
```powershell
setspn -a HYDRA-DC/SQLService.MARVEL.local:60111 MARVEL\SQLService
Checking domain DC=MARVEL,DC=local
Registering ServicePrincipalNames for CN=SQL Service,CN=Users,DC=MARVEL,DC=local
        HYDRA-DC/SQLService.MARVEL.local:60111
Updated object
```

Este echivalent cu „arată-mi tot ce are asociat SPN în AD”.
```powershell
setspn -T MARVEL.local -Q */*
Checking domain DC=MARVEL,DC=local
CN=HYDRA-DC,OU=Domain Controllers,DC=MARVEL,DC=local
        Dfsr-12F9A27C-BF97-4787-9364-D31B6C55EB04/HYDRA-DC.MARVEL.local
        ldap/HYDRA-DC.MARVEL.local/ForestDnsZones.MARVEL.local
        ldap/HYDRA-DC.MARVEL.local/DomainDnsZones.MARVEL.local
        DNS/HYDRA-DC.MARVEL.local
        GC/HYDRA-DC.MARVEL.local/MARVEL.local
        RestrictedKrbHost/HYDRA-DC.MARVEL.local
        RestrictedKrbHost/HYDRA-DC
        RPC/5e93da09-87ac-40d9-8d99-6af92fe3fe43._msdcs.MARVEL.local
        HOST/HYDRA-DC/MARVEL
        HOST/HYDRA-DC.MARVEL.local/MARVEL
        HOST/HYDRA-DC
        HOST/HYDRA-DC.MARVEL.local
        HOST/HYDRA-DC.MARVEL.local/MARVEL.local
        E3514235-4B06-11D1-AB04-00C04FC2DCD2/5e93da09-87ac-40d9-8d99-6af92fe3fe43/MARVEL.local
        ldap/HYDRA-DC/MARVEL
        ldap/5e93da09-87ac-40d9-8d99-6af92fe3fe43._msdcs.MARVEL.local
        ldap/HYDRA-DC.MARVEL.local/MARVEL
        ldap/HYDRA-DC
        ldap/HYDRA-DC.MARVEL.local
        ldap/HYDRA-DC.MARVEL.local/MARVEL.local
CN=krbtgt,CN=Users,DC=MARVEL,DC=local
        kadmin/changepw
CN=SQL Service,CN=Users,DC=MARVEL,DC=local
        HYDRA-DC/SQLService.MARVEL.local:60111

Existing SPN found!
```