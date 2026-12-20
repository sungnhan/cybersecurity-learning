**LAB 03**

**Student: Lê Nguyễn Thiện Nhân – IA1802**

Divide the original network, 192.168.1.0/24, into 5 equal subnets.\
With each subnet, write down the full description of:\
\- network address\
\- first usable host\
\- last usable host\
\- broadcast address

Số subnet = 5

=\>\> Số bit mượn = log2(5) = 2,32 = 3 🡺 Số bit còn lại = 8-3=5

- Số host trên mỗi subnet là 2^5-2 = 30 host.

- Các địa chỉ mạng sẽ có octet bị chia cắt (octet thứ 4) là bội số của 2^5 = 32.

- Prefix length /24 -\> /27.

**Subnet 1:**

- Subnet mask: 11111111.11111111.11111111.111<span class="mark">00000</span>

- Network Address: 11000000.101010000.00000001.00000000 =\>192.168.1.0/27

- First usable address: 192.168.1.1/27

- Last usable address: 192.168.1.30/27

- Broadcast: 192.168.1.31/27

**Subnet 2:**

- Subnet mask: 11111111.11111111.11111111.111<span class="mark">00000</span>

- Network Address: 11000000.101010000.00000001.00100000 =\>192.168.1.32/27

- First usable address: 192.168.1.33/27

- Last usable address: 192.168.1.62/27

- Broadcast: 192.168.1.63/27

**Subnet 3:**

- Subnet mask: 11111111.11111111.11111111.111<span class="mark">00000</span>

- Network Address: 11000000.101010000.00000001.01000000 =\>192.168.1.64/27

- First usable address: 192.168.1.65/27

- Last usable address: 192.168.1.94/27

- Broadcast: 192.168.1.95/27

**Subnet 4:**

- Subnet mask: 11111111.11111111.11111111.111<span class="mark">00000</span>

- Network Address: 11000000.101010000.00000001.01100000 =\>192.168.1.96/27

- First usable address: 192.168.1.97/27

- Last usable address: 192.168.1.126/27

- Broadcast: 192.168.1.127/27

**Subnet 5:**

- Subnet mask: 11111111.11111111.11111111.111<span class="mark">00000</span>

- Network Address: 11000000.101010000.00000001.10000000 =\>192.168.1.128/27

- First usable address: 192.168.1.129/27

- Last usable address: 192.168.1.158/27

- Broadcast: 192.168.1.159/27

Divide the original network, 192.168.5.0/24, into 4 subnets.\
Subnet1: 32 hosts\
Subnet2: 45 hosts\
Subnet3: 27 hosts\
Subnet4: 48 hosts\
With each subnet, write down the full description of:\
\- network address\
\- first usable host\
\- last usable host\
\- broadcast address.

Xét các mạng theo thứ tự số host từ cao xuống thấp.

**Subnet 4:** 48 hosts

2^m-2\>=49

m+n=8

- Số bit host = 6, số bit mượn = 2

- Prefix length /24 -\> /26

-Subnet mask: 11111111.11111111.11111111.11<span class="mark">000000</span>

-Network Address: 11000000.101010000.00000101.00000000 =\>192.168.5.0

-First usable address: 192.168.5.1

-Last usable address: 192.168.1.62

-Broadcast: 192.168.5.63

**Subnet 2:** 45 hosts

2^m-2\>=46

m+n=8

- Số bit host = 6, số bit mượn = 2

- Prefix length /24 -\> /26

-Subnet mask: 11111111.11111111.11111111.11<span class="mark">000000</span>

-Network Address: 11000000.101010000.00000101.01000000 =\>192.168.5.64

-First usable address: 192.168.5.65

-Last usable address: 192.168.1.126

-Broadcast: 192.168.5.127

**Subnet 1:** 32 hosts

2^m-2\>=33

m+n=8

- Số bit host = 6, số bit mượn = 2

- Prefix length /24 -\> /26

-Subnet mask: 11111111.11111111.11111111.11<span class="mark">000000</span>

-Network Address: 11000000.101010000.00000101.10000000 =\>192.168.5.128

-First usable address: 192.168.5.129

-Last usable address: 192.168.1.190

-Broadcast: 192.168.5.191

**Subnet 3:** 27 hosts

2^m-2\>=27

m+n=8

- Số bit host = 5, số bit mượn = 3

- Prefix length /24 -\> /27

-Subnet mask: 11111111.11111111.11111111.111<span class="mark">00000</span>

-Network Address: 11000000.101010000.00000101.11000000 =\>192.168.5.192

-First usable address: 192.168.5.193

-Last usable address: 192.168.1.222

-Broadcast: 192.168.5.223

