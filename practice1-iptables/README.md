# Introduction

For packet filtering and network address translation, the iptables utility provides

# Setup

See the [Common Setup](../common-setup/README.md) in the common-setup directory of this repo.


NOTE: there are alias set for each of the docker containers, as shown below:

```
alias ext1="docker exec -it  clab-mod3-2ext2int-ext1"
alias ext2="docker exec -it  clab-mod3-2ext2int-ext2"
alias int1="docker exec -it  clab-mod3-2ext2int-int1"
alias int2="docker exec -it  clab-mod3-2ext2int-int2"
alias gw="docker exec -it  clab-mod3-2ext2int-gw"
```

So, when a command is shown like gw iptables, that is executing the command iptables inside of the gw container


It can be helpful to refer to this picture, to understand what table / chain to use (from https://en.wikipedia.org/wiki/Netfilter):
![Netfilter Packet Flow](https://upload.wikimedia.org/wikipedia/commons/thumb/3/37/Netfilter-packet-flow.svg/1920px-Netfilter-packet-flow.svg.png)


# Part 1 - Simple filtering on a source IP


See what rules there are (-v is verbose, -n is numeric)
```
gw iptables -L -v -n --line-numbers
```

filter out traffic from ext1 (100.100.100.1)

```
gw iptables -A FORWARD -s 100.100.100.1 -j DROP
```

we'll use nc to open a server at port 1000 (container int1).  nc (or netcat) allows for arbitrary TCP and UDP connections and listens

```
int1 nc -l -p 1000 -v -k
```

we'll use nc to connect to that server from ext1 this is echoing xxx and piping that to nc which will send that to the server.
- -N shuts down after EOF from input (meaning it won't continue waiting for more input)
- -w sets a wait time to 2 seconds
- -v 

```
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 10.10.0.2 1000'
ext2 bash -c 'echo "xxx" | nc -N -w 2 -v 10.10.0.2 1000'
```

you should see ext1 failed, ext2 succeeded

to delete rules, you use a command like this (delete the rule at line number 1 from the FORWARD chain)

```
gw iptables -D FORWARD 1
```


# Part 2 - block all traffic except to port 1000

Now, let's block all traffic except to port 1000 first set the default policy to DROP, then add a rule to accept tcp traffic dest to port 1000

```
gw iptables -P FORWARD DROP
gw iptables -A FORWARD -p tcp --dport 1000 -j ACCEPT
```


we can use watch to continually update the output of iptables -L
```
gw watch iptables -L -v -x --line-numbers
```

Note: this didn't work.  We're blocking the return traffic (from int to ext)

so, let's allow everything from eth2
```
gw iptables -A FORWARD -i eth2 -j ACCEPT
```

or allow 10.10.0.0/16) - let's replace it (-R FORWARD 2 says to replace rule 2 in the FORWARD chain)
```
gw iptables -R FORWARD 2 -s 10.10.0.0/16 -j ACCEPT
```

Delete those two rules

```
gw  iptables -D FORWARD 1
gw  iptables -D FORWARD 1
```

# Part 3 - block everything except connections initiated internally

Now, let's block everything from external, unless it was a connection initiated internally.  We'll use connection tracking. We'll keep the default policy as DROP

```
gw iptables -A FORWARD -s 10.10.0.0/16 -j ACCEPT
gw iptables -A FORWARD -d 10.10.0.0/16 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

Again, use nc to create connections.  This time, we'll run the server on ext1, and have the client be int1.  So, int1 is initiating a connection internally to an external server, so the gw node will do connection tracking and allow return traffic from ext1 to int1 for that specific connection.

```
ext1 nc -l -p 2000 -v -k
int1 bash -c 'echo "xxx" | nc -N -w 2 -v 100.100.100.1 2000'
```



# Part 4 - Network Address Translation (NAT)

Now let's do some NATing.  

Need to set the default policy back to accept
```
gw iptables  -P FORWARD ACCEPT
```


for ext to int direction, change the destination from 111.111.0.1 to 10.10.0.2 - do that before routing

```
gw iptables -t nat -A PREROUTING -d 111.111.0.1 -p tcp --dport 1000 -j DNAT --to-destination 10.10.0.2
```

for int to ext, the destination will be ext1's ip address so, we want that to get forwarded, but we'll want to change the source to 111.111.0.1 after routing decision has been made

```
gw iptables -t nat -A POSTROUTING -s 10.10.0.2 -p tcp --sport 1000 -j SNAT --to-source 111.111.0.1
```

We'll have the server running internally, again using nc.  So, int1 is running nc
```
int1 nc -l -p 1000 -v -k
```

ext1 will try to connect to 111.111.0.1 (which gets DNAT to 10.10.0.2)
```
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.1 1000'
```

delete these entries
```
gw iptables -t nat -D PREROUTING 1
gw iptables -t nat -D POSTROUTING 2
```


# Part 5 - Real-world NAT practice (the 3 NAT use cases from the slides)

Part 4 showed one DNAT and one SNAT rule. The exercises below practice each of the three use cases from the slides with more realistic scenarios. They reuse the same topology (`2ext2int-mod3.clab.yml`) - no changes needed.

| Slide use case | iptables building block | Chain (table `nat`) | Typical real-world use |
|---|---|---|---|
| 1. Static mapping (internal <-> external) | `DNAT` + `SNAT` (one public IP per private host) | PREROUTING + POSTROUTING | Servers that each own a public and a private IP (1:1 NAT) |
| 2. Dynamic mapping, single external IP | `MASQUERADE` / `SNAT --to-source IP:port-range` | POSTROUTING | Home/office router sharing one public IP among many devices |
| 3. Port forwarding | `DNAT` with `-p tcp --dport` | PREROUTING (+ POSTROUTING for hairpin) | Publishing a game/web/SSH server that lives on a private IP |

Addresses used (from the topology): gw is `111.111.0.1` (WAN, `eth1`) and `10.10.0.1` (LAN, `eth2`); ext1 `100.100.100.1`; ext2 `101.101.101.1`; int1 `10.10.0.2`; int2 `10.10.0.3`.

Two things to remember when reading the rules:
- The `nat` table is only consulted for the first packet of a connection (state NEW). The kernel remembers the translation in the connection-tracking (conntrack) table and automatically applies the reverse translation to reply packets. So you only write rules for the direction that starts the connection.
- `DNAT` happens in PREROUTING, i.e. before the routing decision, so the FORWARD chain already sees the translated (private) destination. `SNAT`/`MASQUERADE` happen in POSTROUTING, after the routing decision, so FORWARD still sees the private source.

## Part 5.0 - Reset and sanity checks (run before every exercise)

Start every exercise from a clean gateway (these also remove the rules left over from Parts 1-4):

```
gw iptables -F
gw iptables -t nat -F
gw iptables -P FORWARD ACCEPT
gw iptables -t nat -L -n -v --line-numbers
```

Check IP forwarding is on in the gateway (should print `= 1`) and that basic routing works:

```
gw sysctl net.ipv4.ip_forward
int1 ping -c 1 100.100.100.1
```

To see which connections an external host really received (including the source address it saw after NAT):

```
ext1 ss -tn
```

## Use Case 1 - Static mapping (internal to external, 1:1 NAT)

Slide: every server gets a public IP and a private IP. The gateway keeps a fixed table:

| Public IP | Private IP |
|---|---|
| 111.111.0.11 | 10.10.0.2 (int1) |
| 111.111.0.12 | 10.10.0.3 (int2) |

`111.111.0.11` and `111.111.0.12` are deliberately not assigned as interface addresses in the topology YAML. Think of them as two additional public IPs routed to the gateway by an ISP; only the translated public identity appears on the wire. The current lab already provides that routing behavior because the external hosts use `111.111.0.1` (gw) as their default gateway, so a packet addressed to either `.11` or `.12` reaches `gw`.

### Exercise 1.1 - Publish int1 and int2 on their own public IPs

Scenario: a company has two servers on the LAN. The ISP gave it two extra public addresses, one per server. Outside users must reach each server through "its" public IP on any port, and when a server connects out, the Internet must see that server's own public IP (not the gateway's).

Explanation of the rules:
- Inbound: a packet to `111.111.0.11` gets its destination rewritten to `10.10.0.2` (DNAT, PREROUTING). Because no `-p`/`--dport` is given, the mapping applies to every protocol and port (TCP, UDP, ICMP ...), which is what "static 1:1 mapping" means.
- Outbound: a packet from `10.10.0.2` leaving through the WAN interface gets its source rewritten to `111.111.0.11` (SNAT, POSTROUTING). `-o eth1` keeps LAN-to-LAN traffic untouched.
- No IP needs to be added to `gw eth1` for `.11` / `.12`: the external hosts send packets for those destinations to their default gateway (`111.111.0.1`), and PREROUTING DNAT rewrites the destination before `gw` makes a routing decision. In a real network, the upstream router/ISP must route these public addresses to the gateway instead.

```
gw iptables -t nat -A PREROUTING  -d 111.111.0.11 -j DNAT --to-destination 10.10.0.2
gw iptables -t nat -A PREROUTING  -d 111.111.0.12 -j DNAT --to-destination 10.10.0.3
gw iptables -t nat -A POSTROUTING -s 10.10.0.2 -o eth1 -j SNAT --to-source 111.111.0.11
gw iptables -t nat -A POSTROUTING -s 10.10.0.3 -o eth1 -j SNAT --to-source 111.111.0.12
```

Test inbound (ext to int). Run a listener on each server (one terminal each):

```
int1 nc -l -p 1000 -v -k
int2 nc -l -p 1000 -v -k
```

Connect from the outside to the public addresses. Each message must show up on the matching server:

```
ext1 bash -c 'echo "hello int1" | nc -N -w 2 -v 111.111.0.11 1000'
ext2 bash -c 'echo "hello int2" | nc -N -w 2 -v 111.111.0.12 1000'
ext1 ping -c 1 111.111.0.12
```

The ping is answered by int2 (10.10.0.3) even though ext1 only knows `111.111.0.12`: the mapping works for ICMP too.

Test outbound (int to ext). Listen on ext1 and connect from both servers:

```
ext1 nc -l -p 2000 -v -k
int1 bash -c 'echo "from int1" | nc -N -w 2 -v 100.100.100.1 2000'
int2 bash -c 'echo "from int2" | nc -N -w 2 -v 100.100.100.1 2000'
```

The `nc -v` output on ext1 must report the connections coming from `111.111.0.11` (int1) and `111.111.0.12` (int2), never from `10.10.0.x`. Compare with the packet counters:

```
gw iptables -t nat -L -n -v --line-numbers
```

Clean up: run the Part 5.0 reset.

### Exercise 1.2 - Static NAT behind a "default drop" firewall

Scenario: same mapping as 1.1, but only the partner network (ext1) may reach the public server `111.111.0.11`, and only on TCP port 1000. ext2 must be blocked. The LAN may still initiate connections outwards. This combines Part 3 (stateful filtering) with static NAT.

```
gw iptables -P FORWARD DROP
gw iptables -t nat -A PREROUTING  -d 111.111.0.11 -j DNAT --to-destination 10.10.0.2
gw iptables -t nat -A POSTROUTING -s 10.10.0.2 -o eth1 -j SNAT --to-source 111.111.0.11
gw iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
gw iptables -A FORWARD -i eth2 -j ACCEPT
gw iptables -A FORWARD -s 100.100.100.1 -d 10.10.0.2 -p tcp --dport 1000 -m conntrack --ctstate DNAT -j ACCEPT
```

Explanation:
- The FORWARD chain matches on the already translated destination (`10.10.0.2`), not on `111.111.0.11`, because DNAT ran earlier in PREROUTING.
- `--ctstate DNAT` only matches packets whose destination was rewritten by a DNAT rule, so nothing can reach `10.10.0.2` directly unless it came through the published mapping.
- The first rule lets reply traffic back in, `-i eth2` lets the LAN initiate connections.

Test (server on int1, clients from both external hosts):

```
int1 nc -l -p 1000 -v -k
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.11 1000'     # succeeds
ext2 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.11 1000'     # fails (dropped)
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.11 1001'     # fails (wrong port)
int1 bash -c 'echo "xxx" | nc -N -w 2 -v 100.100.100.1 2000'    # works if ext1 listens on 2000
gw iptables -L FORWARD -n -v --line-numbers
```

The FORWARD counters show which rule matched which attempt. Clean up with the Part 5.0 reset.

## Use Case 2 - Dynamic mapping with a single external IP (port translation / PAT)

Slide: many private devices share one public address (`111.111.0.1`). For each new connection the gateway picks a free external TCP port and remembers `external port <-> private IP:port` in the conntrack table. Replies to that port are translated back.

### Exercise 2.1 - Home router: the whole LAN shares the gateway IP

Scenario: every LAN host must reach the outside, nobody outside may initiate connections. This is the typical home gateway.

Explanation: `MASQUERADE` is SNAT where the new source address is simply the current address of the outgoing interface. It is the right choice when the public address can change (DHCP/PPPoE). When the public address is fixed, `SNAT --to-source` is slightly cheaper.

```
gw iptables -t nat -A POSTROUTING -s 10.10.0.0/24 -o eth1 -j MASQUERADE
```

Test: one listener on each external host, then connect from both internal hosts:

```
ext1 nc -l -p 2000 -v -k
ext2 nc -l -p 2000 -v -k
int1 bash -c 'echo "from int1" | nc -N -w 2 -v 100.100.100.1 2000'
int2 bash -c 'echo "from int2" | nc -N -w 2 -v 101.101.101.1 2000'
int1 ping -c 1 100.100.100.1
```

Both external hosts report the connection as coming from `111.111.0.1`. They have no idea that `10.10.0.2` / `10.10.0.3` exist. Confirm that the MASQUERADE rule processed packets by checking its counters:

```
gw iptables -t nat -L POSTROUTING -n -v --line-numbers
```

Verify that nobody outside can start a connection to a LAN host (there is no DNAT rule and `10.10.0.0/24` is not routable from outside):

```
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 10.10.0.2 1000'      # fails
```

### Exercise 2.2 - Two hosts, same source port: the gateway must pick another port

Scenario: int1 and int2 both happen to use source port 5000 towards the same server. If the gateway kept port 5000 for both, the two connections would look identical to the server (`111.111.0.1:5000 -> 100.100.100.1:2500`). The gateway has to dynamically select a different TCP port for the second one - exactly what the slide shows.

Keep the MASQUERADE rule from 2.1 (re-add it after a reset if needed). Use a new destination port (2500) so no old conntrack entry interferes. Start the listener, then open two long-lived connections (separate terminals; `-p 5000` forces the client source port, `sleep` keeps the connection open for 60 s):

```
ext1 nc -l -p 2500 -k
int1 bash -c 'sleep 60 | nc -p 5000 100.100.100.1 2500'
int2 bash -c 'sleep 60 | nc -p 5000 100.100.100.1 2500'
```

While they are open, look at the connections on the external host:

```
ext1 ss -tn
```

Expected result: `ext1` sees both connections from `111.111.0.1`, but with two different source ports. Because both clients tried to use port 5000 for the same external destination, the first connection can keep `5000`, while the gateway must remap the second connection to another available source port.

### Exercise 2.3 - Limit the pool of external ports (and see port exhaustion)

Scenario: the ISP/firewall policy only allows the gateway to use TCP source ports `1000-1004` towards the outside (the slide's "available: 1000, 1001, ..." table). That is a pool of just 5 ports, so at most 5 simultaneous connections to the same destination can be translated.

```
gw iptables -t nat -F POSTROUTING
gw iptables -t nat -A POSTROUTING -s 10.10.0.0/24 -o eth1 -p tcp -j SNAT --to-source 111.111.0.1:1000-1004
```

Start a listener on a fresh port and open connections from the LAN (use separate terminals, 3 from int1 and 3 from int2; change the `-p` value so the client ports differ, e.g. 6001..6006):

```
ext1 nc -l -p 3000 -k
int1 bash -c 'sleep 60 | nc -p 6001 -w 5 100.100.100.1 3000'
int1 bash -c 'sleep 60 | nc -p 6002 -w 5 100.100.100.1 3000'
int1 bash -c 'sleep 60 | nc -p 6003 -w 5 100.100.100.1 3000'
int2 bash -c 'sleep 60 | nc -p 6004 -w 5 100.100.100.1 3000'
int2 bash -c 'sleep 60 | nc -p 6005 -w 5 100.100.100.1 3000'
int2 bash -c 'sleep 60 | nc -p 6006 -w 5 100.100.100.1 3000'
ext1 ss -tn
```

Expected result: `ext1` only sees source ports from `111.111.0.1:1000-1004` (the exact order within the range is chosen by the kernel and is not necessarily sequential, unlike the slide's table). Only 5 connections can exist at the same time, because the pool is exhausted: the 6th connection cannot get a free port and times out (`nc` exits after the `-w 5` timeout). Real gateways avoid this by using a large port range (the default for MASQUERADE) and by expiring idle entries.

Clean up: run the Part 5.0 reset.

## Use Case 3 - Port forwarding (publish a service that lives on a private IP)

Slide: a Minecraft server runs on a private IP, the world connects to `123.11.11.11:25565` and the gateway forwards to `10.0.1.1:25565`. In our lab the public address is `111.111.0.1` and the private servers are int1/int2.

Explanation: unlike Use Case 1 (a whole IP is mapped), here only a specific (public IP, public port) pair is mapped to a (private IP, private port). The rule matches on `-p tcp --dport`, so the gateway keeps all its other ports for itself.

### Exercise 3.1 - Game server: same port outside and inside

Scenario: int1 runs a game server on TCP 25565 and players on the Internet connect to the gateway's public address.

```
gw iptables -t nat -A PREROUTING -d 111.111.0.1 -p tcp --dport 25565 -j DNAT --to-destination 10.10.0.2:25565
gw iptables -t nat -A POSTROUTING -s 10.10.0.0/24 -o eth1 -j MASQUERADE
```

(The second rule is only needed so that int1 can also initiate connections to the Internet; replies to the forwarded connection do not need it.)

```
int1 nc -l -p 25565 -v -k
ext1 bash -c 'echo "player1" | nc -N -w 2 -v 111.111.0.1 25565'
ext2 bash -c 'echo "player2" | nc -N -w 2 -v 111.111.0.1 25565'
```

The server on int1 reports connections coming from the players' real addresses (`100.100.100.1`, `101.101.101.1`): port forwarding changes only the destination, the source address is preserved. Any other port on `111.111.0.1` is not forwarded:

```
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.1 25566'    # fails (refused by gw itself)
```

### Exercise 3.2 - Two web servers behind one public IP (port translation)

Scenario: only one public IP is available, but there are two internal web servers listening on port 80. Publish them on different public ports: `8080` goes to int1, `8081` goes to int2. The destination port is changed as well, which is the difference to Exercise 3.1.

```
gw iptables -t nat -A PREROUTING -d 111.111.0.1 -p tcp --dport 8080 -j DNAT --to-destination 10.10.0.2:80
gw iptables -t nat -A PREROUTING -d 111.111.0.1 -p tcp --dport 8081 -j DNAT --to-destination 10.10.0.3:80
```

Test (one terminal per server, `nc` plays the web server):

```
int1 nc -l -p 80 -v -k
int2 nc -l -p 80 -v -k
ext1 bash -c 'echo "GET / HTTP/1.0" | nc -N -w 2 -v 111.111.0.1 8080'     # arrives at int1
ext2 bash -c 'echo "GET / HTTP/1.0" | nc -N -w 2 -v 111.111.0.1 8081'     # arrives at int2
```

If the containers have a real web server (for example `int1 python3 -m http.server 80`), you can use `ext1 curl http://111.111.0.1:8080/` instead of `nc`.

Check the counters to see which rule handled the traffic:

```
gw iptables -t nat -L PREROUTING -n -v --line-numbers
```

### Exercise 3.3 - Hairpin NAT: LAN users use the public address too

Scenario: the web site is published as `111.111.0.1:8080` (rules from 3.2 in place). A LAN host (int2) also uses that public name to reach int1's web server, because DNS only knows the public address. This is a classic "works from outside but not from inside" problem.

Try it first (int1 listener from 3.2 still running):

```
int2 bash -c 'echo "hi" | nc -N -w 2 -v 111.111.0.1 8080'     # fails / hangs
```

Why it fails: the gateway rewrites the destination to `10.10.0.2` and forwards the packet, but the source is still `10.10.0.3`. int1 and int2 are on the same LAN, so int1 answers directly to int2 (`10.10.0.2 -> 10.10.0.3`), bypassing the gateway. int2 receives a reply from an address it never talked to, and drops it (it expected `111.111.0.1`). The gateway never sees the reply, so it cannot reverse the translation.

Fix: also translate the source of these hairpinned packets, so that the server replies to the gateway:

```
gw iptables -t nat -A POSTROUTING -s 10.10.0.0/24 -d 10.10.0.2 -o eth2 -p tcp --dport 80 -j MASQUERADE
int2 bash -c 'echo "hi" | nc -N -w 2 -v 111.111.0.1 8080'     # now works
```

Now int1 reports that the connection comes from `10.10.0.1` (the gateway) instead of `10.10.0.3`. This is the price of hairpin NAT: the server loses the real client address for internal clients.

### Exercise 3.4 - Locked-down gateway that only forwards published ports

Scenario: put it all together as a production-style policy. Default DROP, LAN can go out (through MASQUERADE), return traffic is allowed, and from outside only the published services are reachable: TCP 8080 -> int1:80 for everybody, TCP 8081 -> int2:80 only from ext1.

```
gw iptables -F
gw iptables -t nat -F
gw iptables -P FORWARD DROP

gw iptables -t nat -A PREROUTING -d 111.111.0.1 -p tcp --dport 8080 -j DNAT --to-destination 10.10.0.2:80
gw iptables -t nat -A PREROUTING -d 111.111.0.1 -p tcp --dport 8081 -j DNAT --to-destination 10.10.0.3:80
gw iptables -t nat -A POSTROUTING -s 10.10.0.0/24 -o eth1 -j MASQUERADE

gw iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
gw iptables -A FORWARD -i eth2 -j ACCEPT
gw iptables -A FORWARD -d 10.10.0.2 -p tcp --dport 80 -m conntrack --ctstate DNAT -j ACCEPT
gw iptables -A FORWARD -s 100.100.100.1 -d 10.10.0.3 -p tcp --dport 80 -m conntrack --ctstate DNAT -j ACCEPT
```

Test (servers from 3.2 running on int1 and int2):

```
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.1 8080'     # ok (int1)
ext2 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.1 8080'     # ok (int1)
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.1 8081'     # ok (int2, ext1 is allowed)
ext2 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.1 8081'     # fails (dropped by FORWARD)
ext1 bash -c 'echo "xxx" | nc -N -w 2 -v 111.111.0.1 9999'     # fails (not published)
int1 bash -c 'echo "xxx" | nc -N -w 2 -v 100.100.100.1 2000'   # ok if ext1 listens on 2000
gw iptables -L FORWARD -n -v --line-numbers
```

Think about it: the DNAT rule for `8081` still rewrites the packets from ext2, but the FORWARD policy drops them afterwards. DNAT only changes addresses; allowing or blocking is always the job of the filter table.

Clean up when you are done: run the Part 5.0 reset.

## Quick cheat sheet

| Goal | Rule |
|---|---|
| 1:1 inbound | `iptables -t nat -A PREROUTING -d PUBLIC_IP -j DNAT --to-destination PRIVATE_IP` |
| 1:1 outbound | `iptables -t nat -A POSTROUTING -s PRIVATE_IP -o WAN_IF -j SNAT --to-source PUBLIC_IP` |
| Share one (dynamic) public IP | `iptables -t nat -A POSTROUTING -s LAN_CIDR -o WAN_IF -j MASQUERADE` |
| Share one fixed public IP | `iptables -t nat -A POSTROUTING -s LAN_CIDR -o WAN_IF -j SNAT --to-source PUBLIC_IP` |
| Limit the external port pool | `... -p tcp -j SNAT --to-source PUBLIC_IP:1000-1004` |
| Port forward | `iptables -t nat -A PREROUTING -d PUBLIC_IP -p tcp --dport PUB_PORT -j DNAT --to-destination PRIVATE_IP:PRIV_PORT` |
| Allow only published traffic through FORWARD | `iptables -A FORWARD -d PRIVATE_IP -p tcp --dport PRIV_PORT -m conntrack --ctstate DNAT -j ACCEPT` |
| Hairpin (LAN to public address) | `iptables -t nat -A POSTROUTING -s LAN_CIDR -d PRIVATE_IP -o LAN_IF -p tcp --dport PRIV_PORT -j MASQUERADE` |
| Inspect | `iptables -t nat -L -n -v --line-numbers` |





