## REQUIREMENT: 

If incoming call in VICIdial list let it connect to define INGROUP, else hangup the call. 

## SOLUTION:

Using AGI (Asterisk Gateway Interface) to query CALLERID in vicidial_list table in asterisk database and drop it if it not exists.

![VICIdial Whitelist](https://github.com/Omid-Mohajerani/VICIdial/blob/main/screenshots/vicidial_whitelist-agi-script.png?raw=true)

# How to do it? 
## edit /etc/asterisk/extensions.conf

Change from:
```
[trunkinbound]
exten => _X.,1,AGI(agi-DID_route.agi)
exten => _X.,n,Hangup()
```
to:
```
[trunkinbound]
exten => _X.,1,AGI(/usr/src/agi-scripts/whitelist.php,${CALLERID})
exteb => _X.,n,AGI(agi-DID_route.agi)
exten => _X.,n,Hangup()
```

## Create a folder for agi scripts 
``` 
cd /usr/src/
mkdir agi-scripts
```
## Copy agi scirpts  in /usr/src/agi-scripts 
```
wget -c https://raw.githubusercontent.com/Omid-Mohajerani/VICIdial/main/agi-scripts/phpagi-asmanager.php
wget -c https://raw.githubusercontent.com/Omid-Mohajerani/VICIdial/main/agi-scripts/phpagi.php
wget -c https://raw.githubusercontent.com/Omid-Mohajerani/VICIdial/main/agi-scripts/whitelist.php 
```
## Reload asterisk DialPlan
```
asterisk -rx "dialplan reload"
```
## WARNING
- ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) `If you have huge list of numbers in your vicidial list it will add a delay as it wants to search in database to check if its exists or not `

```diff
- If you have huge list of numbers in your vicidial list it will add a delay as it wants to search in database to check if its exists or not
```
