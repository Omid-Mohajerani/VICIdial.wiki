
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


