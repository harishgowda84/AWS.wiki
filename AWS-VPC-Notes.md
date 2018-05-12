Virtual Private Cloud:
*   Virtual environment in cloud.
*     Logically isolated from other VPC's.
*     launch aws resources in virtual network you define with benefits of using scalable infrastructure in AWS.
*     Each region is split into multiple availability zones.
*     VPC is region specific.
*     VPC cannot extend beyond a region.
*     Each AZ can have multiple subnets.
*     Subnets cannot extend beyond a availability zone.
*     AWS client has full control over resources in AWS.

    **Components of VPC:**

*     CIDR and IP address range subnets.
*     Implied routers. Subnets can communicate with each other using routers within VPC.
*     Router table
*     Internet gateways.
*     Security groups: Virtual firewall protecting your instance(ENI)
*     NACL : Subnet level
*     Virtual gateway: VPC to connect to headquarters.
    
  **Default VPC:**
*   Default CIDR block range is assigned.
*    Default subnet in each availabilty zone.
*    Default route table is created.
*    Default internet gateway is created.
*    Default security group is created
*    Default NACL is created.
   
Each VPC is attached to default main route table and network ACL.
Each subnet is associated with default main route table and NACL.
Main route table is associated with main internet gateway.
Default NACL associated with subnet allows all inbound and outbound traffic.
Each security group allows all inbound and outbound traffic.

* Custom VPC:
*    CIDR block range is selected by user
*    No subnets are created.
*    No internet gateway is created.
*    Default Route table is created.
*    Default NACL is created
*    Default Security group is created.

VPC is attached to custom default main route table and network ACL.
Custom default route table is not attached with any Internet Gateway.
It doesn't have subnet association since it doesn't have subnet created.
Custom default NACL associated with subnet allows all inbound and outbound traffic.
Custom default security group allows all inbound and outbound traffic.

So we need to create a subnet and internet gateway is associate with VPC.

User created subnet:
Once you create a subnet it is associated with custom route table and NACL.

IGW:
Once you create a IGW, it is detached. Attach it to custom VPC.
Now you can attach route table to IGW.

User created route table:
Only local traffic from subnet is allowed.
Associated with default subnets not associated with any route table for VPC. Else nothing is associated.

User created security groups.
 No inbound rules enabled
 Only outbound rules enabled

User created NACL
 Inbound is denied
 Outbound is denied














  
    
    
  
