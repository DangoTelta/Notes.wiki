# **Recon**

...

# **Internal Network** 
## Enumeration
### Linux

### Windows
How many NICs? Connection to different network?

`ipconfig`

More than one NIC?
What is the subnet of the other network?

Enumerate network:
Pivot - Set up proxy on currently exploited machine

**Meterpreter Session**

Set up routing rule:

background session and set up autoroute

`post/multi/manage/autoroute`

Confirm routing rule:

`meterpreter > run auotroute -p`

or

background meterpreter session

`route`

**Find active hosts on subnet**

`meterpreter > run post/windows/gather/arp_scanner RHOSTS=<subnet>/24`

Port Scan (with meterpreter):

`set auxiliary/scanner/portscan/tcp`

`set RHOSTS <IP/Range>`

`set RPORT <range>`


Port Scan (with meterpreter + proxychains + NMAP):

background meterpreter session

`use auxiliary/server/socks_proxy`

SRVHOST leave as 0.0.0.0

`set SRVPORT <port>`

Check it is running:

`netstat -antp | grep <port>`

Edit proxychains.conf file if needed:

`mousepad /etc/proxychains4.conf`

Scan subnet utilising proxychains and NMAP:

* Can only perform TCP scan, No ping

`sudo proxychains4 nmap -sT -Pn <IP/Range>`