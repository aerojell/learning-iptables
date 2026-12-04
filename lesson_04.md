## Lesson 4: nftables

### Exercise 1: Rebuild the stateful ruleset in nft

#### Step 1 - Check the baseline

Server VM

```
user1@server:~$ sudo iptables -L INPUT -v -n
[sudo: authenticate] Password:                                            
Chain INPUT (policy ACCEPT 1801 packets, 129K bytes)
 pkts bytes target     prot opt in     out     source               destination         

user1@server:~$ sudo nft list ruleset
table ip filter {
        chain INPUT {
                type filter hook input priority filter; policy accept;
        }
}
```

#### Step 2 - Create the table and chain, still accepting

Server VM

```
user1@server:~$ sudo nft add table inet fw

user1@server:~$ sudo nft add chain inet fw input '{ type filter hook input priority 0; policy accept; }'

user1@server:~$ sudo nft list ruleset
table ip filter {
        chain INPUT {
                type filter hook input priority filter; policy accept;
        }
}
table inet fw {
        chain input {
                type filter hook input priority filter; policy accept;
        }
}
```

#### Step 3 - Add the rules, in this order

```
user1@server:~$ sudo nft add rule inet fw input ct state established,related counter accept
user1@server:~$ sudo nft add rule inet fw input ct state invalid counter drop
user1@server:~$ sudo nft add rule inet fw input iifname "lo" counter accept
user1@server:~$ sudo nft add rule inet fw input tcp dport 22 counter accept
user1@server:~$ sudo nft add rule inet fw input tcp dport 80 counter accept
user1@server:~$ sudo nft add rule inet fw input icmp type echo-request counter accept
user1@server:~$ sudo nft -a list table inet fw
table inet fw { # handle 4
        chain input { # handle 1
                type filter hook input priority filter; policy accept;
                ct state established,related counter packets 979 bytes 65164 accept # handle 4
                ct state invalid counter packets 0 bytes 0 drop # handle 5
                iifname "lo" counter packets 0 bytes 0 accept # handle 6
                tcp dport 22 counter packets 0 bytes 0 accept # handle 7
                tcp dport 80 counter packets 0 bytes 0 accept # handle 8
                icmp type echo-request counter packets 0 bytes 0 accept # handle 9
        }
}
```

#### Step 4 - Switch the policy to drop

```
user1@server:~$ sudo nft add chain inet fw input '{ policy drop; }'
user1@server:~$ sudo nft list chain inet fw input
table inet fw {
        chain input {
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 1216 bytes 81128 accept
                ct state invalid counter packets 0 bytes 0 drop
                iifname "lo" counter packets 0 bytes 0 accept
                tcp dport 22 counter packets 0 bytes 0 accept
                tcp dport 80 counter packets 0 bytes 0 accept
                icmp type echo-request counter packets 0 bytes 0 accept
        }
}
```

#### Step 5 - Test

```
user1@client:~$ curl -m 5 -I http://10.0.2.10
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Thu, 03 Dec 2026 20:27:55 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Mon, 09 Nov 2026 20:59:24 GMT
Connection: keep-alive
ETag: "6af2342c-267"
Accept-Ranges: bytes

user1@client:~$ ping -c 3 10.0.2.10
PING 10.0.2.10 (10.0.2.10) 56(84) bytes of data.
64 bytes from 10.0.2.10: icmp_seq=1 ttl=64 time=5.84 ms
64 bytes from 10.0.2.10: icmp_seq=2 ttl=64 time=2.98 ms
64 bytes from 10.0.2.10: icmp_seq=3 ttl=64 time=1.77 ms

--- 10.0.2.10 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2013ms
rtt min/avg/max/mdev = 1.769/3.527/5.836/1.705 ms
user1@client:~$ nc -zv -w 3 10.0.2.10 22
Connection to 10.0.2.10 22 port [tcp/ssh] succeeded!
user1@client:~$ nc -zv -w 3 10.0.2.10 9000
nc: connect to 10.0.2.10 port 9000 (tcp) timed out: Operation now in progress
```

```
# setup the http server on the client
user1@client:~$ python3 -m http.server 8000 &
[1] 4376

user1@client:~$ Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
10.0.2.10 - - [03/Dec/2026 20:30:24] "HEAD / HTTP/1.1" 200 -
```

```
user1@server:~$ curl -m 5 -I http://10.0.2.20:8000
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.4
Date: Thu, 03 Dec 2026 20:30:24 GMT
Content-type: text/html; charset=utf-8
Content-Length: 551

user1@server:~$ sudo nft -a list table inet fw
[sudo: authenticate] Password:                                            
table inet fw { # handle 4
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 4018 bytes 288385 accept # handle 4
                ct state invalid counter packets 0 bytes 0 drop # handle 5
                iifname "lo" counter packets 52 bytes 3824 accept # handle 6
                tcp dport 22 counter packets 1 bytes 60 accept # handle 7
                tcp dport 80 counter packets 1 bytes 60 accept # handle 8
                icmp type echo-request counter packets 1 bytes 84 accept # handle 9
        }
}


```

### Exercise 2: Sets

#### Step 1 - An anonymous set (inline list)

Server VM

```
user1@server:~$ sudo nft -a list chain inet fw input
table inet fw {
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 4524 bytes 336041 accept # handle 4
                ct state invalid counter packets 0 bytes 0 drop # handle 5
                iifname "lo" counter packets 124 bytes 9148 accept # handle 6
                tcp dport 22 counter packets 1 bytes 52 accept # handle 7
                tcp dport 80 counter packets 0 bytes 0 accept # handle 8
                icmp type echo-request counter packets 0 bytes 0 accept # handle 9
        }
}
user1@server:~$ sudo nft add rule inet fw input tcp dport { 22, 80 } counter accept
user1@server:~$ sudo nft delete rule inet fw input handle 7
user1@server:~$ sudo nft delete rule inet fw input handle 8
user1@server:~$ sudo nft -a list chain inet fw input
table inet fw {
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 4979 bytes 367321 accept # handle 4
                ct state invalid counter packets 0 bytes 0 drop # handle 5
                iifname "lo" counter packets 124 bytes 9148 accept # handle 6
                icmp type echo-request counter packets 0 bytes 0 accept # handle 9
                tcp dport { 22, 80 } counter packets 0 bytes 0 accept # handle 11
        }
}
```

Client VM

```
# test from the client VM
user1@client:~$ curl -m 5 -I http://10.0.2.10
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Thu, 03 Dec 2026 23:42:15 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Mon, 09 Nov 2026 20:59:24 GMT
Connection: keep-alive
ETag: "6af2342c-267"
Accept-Ranges: bytes

user1@client:~$ nc -zv -w 3 10.0.2.10 22
Connection to 10.0.2.10 22 port [tcp/ssh] succeeded!
```
#### Step 2 - A named set you can change without touching the rules

Server VM
```
user1@server:~$ sudo nft add set inet fw allowed_ports '{ type inet_service; }'

user1@server:~$ sudo nft add element inet fw allowed_ports '{ 22, 80 }'

user1@server:~$ sudo nft add rule inet fw input tcp dport @allowed_ports counter accept

user1@server:~$ sudo nft -a list chain inet fw input
table inet fw {
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 6196 bytes 453975 accept # handle 4
                ct state invalid counter packets 0 bytes 0 drop # handle 5
                iifname "lo" counter packets 124 bytes 9148 accept # handle 6
                icmp type echo-request counter packets 0 bytes 0 accept # handle 9
                tcp dport { 22, 80 } counter packets 2 bytes 120 accept # handle 11
                tcp dport @allowed_ports counter packets 0 bytes 0 accept # handle 13
        }
}

user1@server:~$ sudo nft list set inet fw allowed_ports
table inet fw {
        set allowed_ports {
                type inet_service
                elements = { 22, 80 }
        }
}

user1@server:~$ sudo nft list ruleset
table ip filter {
        chain INPUT {
                type filter hook input priority filter; policy accept;
        }
}
table inet fw {
        set allowed_ports {
                type inet_service
                elements = { 22, 80 }
        }

        chain input {
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 6482 bytes 474659 accept
                ct state invalid counter packets 0 bytes 0 drop
                iifname "lo" counter packets 124 bytes 9148 accept
                icmp type echo-request counter packets 0 bytes 0 accept
                tcp dport { 22, 80 } counter packets 2 bytes 120 accept
                tcp dport @allowed_ports counter packets 0 bytes 0 accept
        }
}

user1@server:~$ sudo nft -a list chain inet fw input
table inet fw {
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 6636 bytes 485167 accept # handle 4
                ct state invalid counter packets 0 bytes 0 drop # handle 5
                iifname "lo" counter packets 124 bytes 9148 accept # handle 6
                icmp type echo-request counter packets 0 bytes 0 accept # handle 9
                tcp dport { 22, 80 } counter packets 2 bytes 120 accept # handle 11
                tcp dport @allowed_ports counter packets 0 bytes 0 accept # handle 13
        }
}
user1@server:~$ sudo nft delete rule inet fw input handle 11

user1@server:~$ sudo nft -a list chain inet fw input
table inet fw {
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 6828 bytes 497799 accept # handle 4
                ct state invalid counter packets 0 bytes 0 drop # handle 5
                iifname "lo" counter packets 124 bytes 9148 accept # handle 6
                icmp type echo-request counter packets 0 bytes 0 accept # handle 9
                tcp dport @allowed_ports counter packets 0 bytes 0 accept # handle 13
        }
}
```

```
user1@client:~$ curl -m 5 -I http://10.0.2.10
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Fri, 04 Dec 2026 00:02:13 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Mon, 09 Nov 2026 20:59:24 GMT
Connection: keep-alive
ETag: "6af2342c-267"
Accept-Ranges: bytes
```

```
user1@server:~$ sudo nft -a list chain inet fw input
table inet fw {
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related counter packets 6890 bytes 502217 accept # handle 4
                ct state invalid counter packets 0 bytes 0 drop # handle 5
                iifname "lo" counter packets 124 bytes 9148 accept # handle 6
                icmp type echo-request counter packets 0 bytes 0 accept # handle 9
                tcp dport @allowed_ports counter packets 1 bytes 60 accept # handle 13
        }
}
```
