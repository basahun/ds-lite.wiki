Introduction

Since available IPv4 addresses are running out, but the transition to IPv6 is not even nearly completed, internet provider have a big challange to transition every customer to the IPv6 space.

Obviously the best choice would be to provide a dual-stack connection to everyone, but apart from a few exceptions, the majority of the providers provide nowdays an IPv6 only address(range) for their customers.
DS-Lite users access IPv4 resources via a 4in6 tunnel, also known as CGN (Carrier Grade NAT) or AFTR (Address Family Transition Router).
The customer has an IPv6 only connection to the provider.  The CPE ( aka modem, or router provided by the carrier ) assigns private IP4 addresses to the end-user and routes all IPv4 traffic to the carriers own AFTR server via a 4in6 tunnel.

![4in6 schema](https://upload.wikimedia.org/wikipedia/commons/f/f6/DSLite.svg)

Problem

As more and more customers are transitioned to DS-Lite (they will get their IPv4 address removed), the more traffic needs to pass the providers CGN appliances. Personally I see this as a potencial bottleneck, but I doubt that any network provider will ever agree with me and will probably say, our solution is good and you should not expect any performance issues.

I have been transitioned from a IPv4 only connection with a dedicated fix IP to DS-Lite like 6 months ago. (at the time of writing)
Everyday since I regularly expirience long respoonse times, random disconnects and timeouts from IPv4 sites, while IPv6 sites ( Google, Youtube, Teams, Office365 ) always work without a hassle.

Since Covid, I mainly work from home and 99% of the connections to my customers and 50% of the resources I use for work are based on IPv4, so having a reliable IPv4 connection is essential.

I was wondering whether it is only me, who is suffering with the DS-Lite solution, and after some research (Google) I quickly found out that many other people are having the same issues and looking for workarounds.

It became then my mission to look for alternatives and it took me like 3 months to get a working solution that fits the best to me.

Workaround

Getting a virtual server with dual stack connectivity.
I chose an a virtual server running Ubuntu Server 20.04 from IONOS.
The smallest node should just fit perfectly.
I've assigned an IPv4 and IPv6 address.

In order get the server acting as an AFTR I simply used the following steps

assing a public IPv4 address to the server.
assign 2 public IPv6 addresses to the server. ( One for the network interface **ens192 **and one for the tunnel **mytun**)

`apt-get update`
`apt-get install 6tunnel net-tools tcpdump`

`ip -6 tunnel add mytun mode ipip6 local {IPV6 Address of the tunnel} remote {your wan IPv6} dev ens192`
`ip -6 addr add {IPV6 Address of the tunnel} dev mytun`
`ifconfig mytun 192.0.0.1/29`
`iptables -A FORWARD -i ens192 -o mytun -m state --state RELATED,ESTABLISHED -j ACCEPT`
`iptables -t nat -A POSTROUTING -s 192.0.0.0/29 -o ens192 -j SNAT --to-source {IPv4 Address of the server}`




 


 