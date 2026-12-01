NETWORK ARCHITECTURE — JonathanAustin
Designed for region: us-east-1
Availability Zones:  us-east-1a, us-east-1b, us-east-1c

VPC
  Name:        jonathan-vpc
  CIDR:        10.177.0.0/16

Public Subnet
A: 10.177.1.0/24
B: 10.177.2.0/24
C: 10.177.3.0/24


Private Subnet 1
A: 10.177.11.0/24
B: 10.177.12.0/24
C: 10.177.13.0/24

Private Subnet 2
A: 10.177.21.0/24
B: 10.177.22.0/24
C: 10.177.23.0/24


WHY I DESIGNED IT THIS WAY
I decided to chose 10.177.0.0/16 CIDR block because this fits the Class A private RFC 1918 structure (10.0.0.0/8) & has 65,536 IP addresses, which allows lots of space for future extention without merging the other class netowrks
The nine subnets I created has /24 abbreviation, which hold a total of 256 IP addresses in the subnet.
I learned that AWS has five reserved IP addresses in each subnet. For example, the network address, VPC router, DNS server, future usage,last address, & broadcast address. Every single subnet has 251 addresses for each resource & instance I've created. 
When you read the third octet of a random IP address in a VPC, I noticed both the Availability zone & network. 
A line of 10 digits represent public subnets which are single digits 1 through 3.
10s are 11 through 13 which represent private subnet 1 for the application layer, & then 20s 21 through 23 are private subnet 2 for the database layer.
The one digit finds the identity of the availiabity zone 1 for us-east-1a, 2 for us-east-1b, & 3 for us-east-1c. 
The process circulates three individual availability zones which assure peak availability that will help the application not get knocked offline if there is a data center failure. 
