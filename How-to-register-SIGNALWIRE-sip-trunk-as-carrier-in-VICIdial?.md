[![SignalWire as SIP carrier in VICIdial](https://raw.githubusercontent.com/Omid-Mohajerani/VICIdial/main/screenshots/01_VICIdial_SignalWire.png)](https://www.youtube.com/watch?v=4RBHBDTshdc)


Registration String:
```
register => testvicidial:yourpassword@omid-3b54775746f0.sip.signalwire.com
```
Account Entry:
```
[testvicidial]
type=friend
port=5060
nat=force_rport,comedia
insecure=port,invite
host=omid-3b54775746f0.sip.signalwire.com
username=testvicidial
fromuser=testvicidial
fromdomain=omid-3b54775746f0.sip.signalwire.com
secret=yourpasssword
context=trunkinbound
disallow=all
allow=ulaw
```

Global string: 
```
TESTSIPTRUNK = SIP/testvicidial
```

Dialplan Entry: 

```
exten => 98042221111,1,AGI(agi://127.0.0.1:4577/call_log)
exten => 98042221111,2,Dial(${TESTSIPTRUNK}/+18042221111,,To)
exten => 98042221111,3,Hangup

exten => _9.,1,AGI(agi://127.0.0.1:4577/call_log)
exten => _9.,2,Dial(${TESTSIPTRUNK}/+1${EXTEN:1},,To)
exten => _9.,3,Hangup
```

add the hostname to /etc/hosts 

vim /etc/hosts

127.0.0.1 pbx

above hostname will be used in below command for generating SSL CERT

Generate SSL Cert: 
```
wget https://raw.githubusercontent.com/asterisk/asterisk/master/contrib/scripts/ast_tls_cert

chmod 777 ast_tls_cert

./ast_tls_cert  -C pbx.omid.blog -O "pbx" -d /etc/asterisk/keys
```
pbx.omid.blog is the FQDN that you can set with using command "yast lan" in hostname part.

sip.conf:

```
[general]
tlsenable=yes
tlsbindaddr=10.10.10.221
tlscertfile=/etc/asterisk/keys/asterisk.pem
tlscafile=/etc/asterisk/keys/ca.crt
```

extensions.conf
```
[trunk inbound]

exten => s,1,Set(HEADER_TO=${SIP_HEADER(To)}) ;This saves the sip header into HEADER_TO
exten => s,n,Set(CALLED_NUMBER=${HEADER_TO:5:12}) ;This gets the DID number part
exten => s,n,Goto(${CALLED_NUMBER:1},1) ;This will send you to where you can handle the DID
```

