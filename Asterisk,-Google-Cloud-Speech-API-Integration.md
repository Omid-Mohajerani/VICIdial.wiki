Install Asterisk
```shell
cd /usr/src/
wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-18-current.tar.gz
tar -xvf asterisk-18-current.tar.gz
ls
cd asterisk-18.21.0/contrib/scripts/   #Change based on your asterisk version folder name
./install_prereq install
cd ../../
./configure
make
make install
make samples
make config
asterisk
asterisk -rvvvvvvv
core show version 
exit
```