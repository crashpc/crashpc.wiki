It was only two files...

**sudo vim /etc/sysconfig/network-scripts/ifcfg-<ethernet>**

Make sure the following is included:

`BOOTPROTO=static`

`IPADDR=10.240.100.1`

`NETMASK=255.255.255.0`

`NETWORK=10.240.100.0`

`IPV6INIT=no`

`ONBOOT=yes`

**sudo vim /etc/dhcp/dhcpd.conf**

This is the whole file:

`ddns-update-style interim;`

`allow booting;`

`allow bootp;`

`ignore client-updates;`

`set vendorclass = option vendor-class-identifier;`

`subnet 10.240.100.0 netmask 255.255.255.0 {`

	`option routers	10.240.100.1;`

	`option subnet-mask	255.255.255.0;`

	`range	10.240.100.100 10.240.100.254;`

	`filename	"/pxelinux.0";`

	`default-lease-time	21600;`

	`max-lease-time	43200;`

	`next-server	10.240.100.1`
`}`