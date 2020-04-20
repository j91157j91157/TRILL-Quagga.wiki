**Detailed installation and configuration see [TRILL-Kernel Wiki](https://github.com/j91157j91157/TRILL-Kernel/wiki)**
<br><br>
Sample TRILL RBridge configuration (trilld.conf):
```Bash
! -*- trill -*-
!
! ISISd sample configuration file
!
hostname RB
password 123
enable password 123
log file /usr/local/etc/trill.log
log syslog warnings
log stdout

debug isis adj-packets
debug isis checksum-errors
debug isis events
debug isis local-updates
!debug isis packet-dump
debug isis protocol-errors
debug isis route-events
debug isis snp-packets
debug isis spf-events
debug isis spf-statistics 
debug isis spf-triggers
debug isis update-packets

router isis TEST
        net 00.1234.abcd.5678.00

trill instance br0
trill nickname 8787
trill nickname priority 20

interface eth0
        trill router trill TEST

interface eth1
        trill router trill TEST
```
※這裡要注意的是interface只需填入RBridge與RBridge之間的port名稱，與host那端連接的interface不需填入。