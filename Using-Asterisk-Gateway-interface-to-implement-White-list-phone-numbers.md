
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

```php
#!/usr/bin/php -q
<?php
require "/usr/src/agiscripts/phpagi.php";

$servername = "localhost";
$username = "root";
$password = "";
$dbname = "asterisk";


$agi = new AGI();
$clid = $argv[1];


// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);
// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$sql = "select lead_id from vicidial_list where phone_number = $clid limit 1";
$result = $conn->query($sql);
if ($result) {
        $row = mysqli_fetch_array($result);
        if($row){
                $Lead_ID = $row["lead_id"];
                $agi->verbose(" --- caller $clid valid with lead id $Lead_ID --- ");
                return;
        }
        else{
                $agi->verbose(" --- caller $clid is NOT VALID ---");
                $agi->hangup();
        }

} else{
        echo "Error: " . $sql . "\n" . $conn->error;
}

$conn->close();
?>

```