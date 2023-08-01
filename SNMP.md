### Send SNMP Trap Test Command
```
$ snmptrap -v1 -c public 127.0.0.1 1.3.6.1.4.1.20408.4.1.1.2 127.0.0.1 1 1 123 1.3.6.1.2.1.1.1.0 s test
$ snmptrap -v2c -c public 127.0.0.1 123 1.3.6.1.2.1.1.1.0
$ snmptrap -v2c -c public udp6:[::1] 123 1.3.6.1.6.3.1.1.5.1 1.3.6.1.2.1.1.5.0 s test

$ snmptrap -v3 -u usr-md5-des -l authPriv -A authkey1 -X privkey1 -e 8000000001020304 127.0.0.1 123 1.3.6.1.6.3.1.1.5.1
$ snmptrap -v3 -u usr-md5-none -l authNoPriv -A authkey1 -e 8000000001020304 127.0.0.1 123 1.3.6.1.6.3.1.1.5.1
```
https://github.com/etingof/pysnmp/blob/master/examples/v3arch/twisted/manager/ntfrcv/multiple-usm-users.py

### Receive SNMP Trap
Modify /etc/snmp/snmptrapd.conf
`authCommunity log,execute,net public`

```
$ snmptrapd -f -c /etc/snmp/snmptrapd.conf -Lo
```

### PySNMP:
https://pysnmp.readthedocs.io/en/latest/quick-start.html

https://blog.laisky.com/p/snmp/

https://pysnmp.readthedocs.io/en/latest/faq/pass-custom-mib-to-manager.html

https://pysnmp.readthedocs.io/en/latest/docs/pysnmp-hlapi-tutorial.html

### Install SNMP MIBS
`$ sudo apt-get install snmp-mibs-downloader`

From: https://thejoyofstick.com/blog/2019/05/28/installing-snmp-mib-files-in-linux-ubuntu-12-04-lts/



### SNMP Command
```
$ snmpget -v 3 -u admin -a SHA -A Password1 -x AES -X Password1 -l AuthPriv 10.245.29.67 1.3.6.1.2.1.1.1.0
$ snmpget -v 3 -u admin -a SHA -A Password1 -x AES -X Password1 -l AuthPriv -m ALL 10.245.29.67 SNMPv2-MIB::sysDescr.0
```