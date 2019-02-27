# Virtual Private Cloud:

   Virtual environment in cloud.

   Logically isolated from other VPC's.

   Launch aws resources in virtual network you define with benefits of using scalable infrastructure in AWS.

Each region is split into multiple availability zones.

* VPC is region specific.
* VPC cannot extend beyond a region.
* Each AZ can have multiple subnets.
* Subnets cannot extend beyond a availability zone.
* AWS client has full control over resources in AWS.

   ## #  Components of VPC

 CIDR and IP address range subnets.

 Implied routers. Subnets can communicate with each other using routers within VPC.

 Router table

 Internet gateways.

 Security groups: Virtual firewall protecting your instance(ENI)

 NACL : Subnet level

 Virtual gateway: VPC to connect to headquarters.
    
## Default VPC:

 * Default CIDR block range is assigned.
*  Default subnet in each availabilty zone.
*  Default route table is created.
*  Default internet gateway is created.
*  Default security group is created
*  Default NACL is created.
   
Each VPC is attached to default main route table and network ACL.

Each subnet is associated with default main route table and NACL.

Main route table is associated with main internet gateway.

Default NACL associated with subnet allows all inbound and outbound traffic.

Each security group allows all inbound to the **security group** and all outbound traffic.


## Custom VPC:

 * CIDR block range is selected by user
*  No subnets are created.
*  No internet gateway is created.
*  Default Route table is created.
*  Default NACL is created
*  Default Security group is created.

VPC is attached to custom default main route table and network ACL.

Custom default route table is not attached with any Internet Gateway.

It doesn't have subnet association since it doesn't have subnet created.

Custom default NACL associated with subnet allows all inbound and outbound traffic.

Custom default security group allows **all inbound and outbound traffic**.

So we need to create a subnet and internet gateway is associate with VPC.

## User created subnet:

Once you create a subnet it is associated with custom main route table and NACL.

 IGW:

Once you create a IGW, it is detached. Attach it to custom VPC.

Now you can attach route table to IGW.

 _User created route table:_

   Only local traffic to subnet is allowed.

 _User created security groups._

    No inbound rules enabled

    Only outbound rules enabled

 User created NACL

   Inbound is denied

   Outbound is denied


Route table:
  *  It is the central VPC routing function
*    It connects different AZ together and connects VPC to internet gateway.
*    Each subnet will have route table and router will forward traffic within VPC.
*    Route table will have entries connecting to external destinations.
*    Within VPC you can have 200 route tables.
*    Each route table can have 50 route table entries.
*    Each subnet must be associated with only one route table.
*    If you donot specify subnet to route table destination, subnet will be associated with main route table.
*    You can change subnet association to another route table.
*    You can edit the main route table, but you cannot delete it.
*    Every route table comes with a default rule, that allows all VPC subnets to communicate with each other.
   
IP addressing:
  Once a VPC is created, you cannot change it CIDR block range
  To change CIDR block range, you need to create a new VPC.
  Different subnets within a VPC, cannot overlap.
  AWS reserves 5 IP, first 4 and last 1 in the range
  1-Base network
  2-VPC network
  3-DNS related
  4-Reserved for future
  255- Last IP

## Internet Gateway:

 It is the gateway through which your VPC communicates with the internet and other AWS service

 It is horizontally scaled, redundant and highly available VPC component
 It performs NAT between public and private addresses.

## Security Groups:

 It is a virtual firewall.
 It controls traffic at the virtual server level.

    Specifically at the network interface level.

Stateful,return traffic, of allowed inbound traffic is allowed, even if no rules are configured.

Can have only allow permit rules,cannot configure deny permit rules

Implicit deny rule at the end.

EC2 instance created without specifying security group will be assigned default security group.

Each VPC created will have default security group, you cannot delete a default security group.

Security groups have VPC resources,hence different EC2 instances belonging to different AZ can have same security groups.

Changes to security groups can take immediately.



