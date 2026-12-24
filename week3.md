The three most important functions of the cloud:

Calculation (EC2)
Storage (S3 Bucket)
Virtual PC (VPC)
EC2 (for computing): Features Auto Scaling (automatically expands and shrinks when less data is used to avoid waste) (Regional)
Available Zone (AZ): Availability Zones with different geographical locations to diversify risk.
Virtual Private Computing (VPC): Virtual network; allows setting up different regional networks and can utilize AZs and subnets to diversify risk (Regional)

For a VPC network architecture
to connect to the Internet from an EC2 in a Private Subnet, it needs to go through the NAT gateway of the Public Subnet (a one-way operation, allowing the private network to connect to the Internet but the Internet cannot connect to the private network).

Network Access Controller List (NACL): For subnet traffic control, stateless protection, checks both incoming and outgoing traffic, but does not log (for VPC: network).
SG (Security Group): Stateful, checks incoming traffic but not outgoing traffic, and logs outgoing traffic (for EC2: virtual machines).

In the amazon cloud， part EC2 we need to add setting security to open for ssh，icmp， and http so we can open it or do porting from our own local desktop（only local）
how to setting：
－ go to instance， launch instance