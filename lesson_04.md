## Lesson 4: nftables

### Exercise 1: Rebuild the stateful ruleset in nft

#### Step 1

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



