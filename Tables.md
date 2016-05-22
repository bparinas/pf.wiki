**Tables**

_-Used to hold a group of IPv4 and/or IPv6 addresses._

_-Lookups against a table are very fast and consume less memory and processor time than lists._

**Use cases:**

_-source and/or destination address in rules._

_-translation and redirection addresses nat-to and rdr-to rule options, respectively._

_-destination address in route-to, reply-to, and dup-to rule options._


**Configuration**

In pf.conf, tables are created using the table directive:

  _const - the contents of the table cannot be changed once the table is created._

  _persist - causes the kernel to keep the table in memory even when no rules refer to it. Without this attribute, the kernel will automatically remove the table when the last rule referencing it is flushed._

**Ex1:**

    table <goodguys> { 192.0.2.0/24 }
    table <rfc1918> const { 192.168.0.0/16, 172.16.0.0/12, \
     10.0.0.0/8 }
    table <spammers> persist

    block in on fxp0 from { <rfc1918>, <spammers> } to any
    pass  in on fxp0 from <goodguys> to any


**Ex2: The goodguys table will now match all addresses in the 192.0.2.0/24 network except for 192.0.2.5**

    table <goodguys> { 192.0.2.0/24, !192.0.2.5 }

Note that table names are always enclosed in < > angled brackets.


**Ex3: Tables can also be populated from text files containing a list of IP addresses and networks:**

    table <spammers> persist file "/etc/spammers"
    block in on fxp0 from <spammers> to any


The file /etc/spammers would contain a list of IP addresses and/or CIDR network blocks, one per line. Any line beginning with # is treated as a comment and ignored.


**Manipulating table with pfctl**


Tables can be manipulated **ON-THE-FLY** by using pfctl. For instance, to add entries to the <spammers> table created above:

    # pfctl -t spammers -T add 203.0.113.0/24


This will also create the <spammers> table if it doesn't already exist. To list the addresses in a table:

    # pfctl -t spammers -T show


To remove addresses from a table:
    
    # pfctl -t spammers -T delete 203.0.113.0/24


One limitation when specifying addresses is that 0.0.0.0/0 and 0/0 will not work in tables. The alternative is to hard code that address or use a macro.


**Address Matching**


An address lookup against a table will return the most narrowly matching entry. This allows for the creation of tables such as:
    table <goodguys> { 172.16.0.0/16, !172.16.1.0/24, 172.16.1.100 }

    block in on dc0
    pass  in on dc0 from <goodguys>

Any packet coming in through dc0 will have its source address matched against the table <goodguys>:

172.16.50.5 - narrowest match is 172.16.0.0/16; packet matches the table and will be passed
172.16.1.25 - narrowest match is !172.16.1.0/24; packet matches an entry in the table but that entry is negated (uses the "!" modifier); packet does not match the table and will be blocked
172.16.1.100 - exactly matches 172.16.1.100; packet matches the table and will be passed
10.1.4.55 - does not match the table and will be blocked
