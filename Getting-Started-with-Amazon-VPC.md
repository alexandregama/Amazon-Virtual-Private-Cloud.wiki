#### Goals

- Create a nondefault VPC with a single public subnet. Subnets enable you to group instances based on your security and operational needs. A public subnet is a subnet that has access to the Internet through an Internet gateway.
- Create a security group for your instance that allows traffic only through specific ports.
- Launch an Amazon EC2 instance into your subnet.
- Associate an Elastic IP address with your instance. This allows your instance to access the Internet.

#### Step 1: Create the VPC

- Creates a VPC with a /16 CIDR block 
- Attaches an Internet gateway to the VPC
- Creates a size /24 subnet
- Creates a custom route table, and associates it with your subnet, so that traffic can flow between the subnet and the Internet gateway

Architecture of your VPC 
![](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/images/getting-started-1-diagram.png)

After you've created the VPC, you can view information about the subnet, the Internet gateway, and the route tables. The VPC that you created has two route tables: 
— A **main route table** that all VPCs have by default.
- A **custom route table** that was created by the wizard. The custom route table is associated with your subnet, which means that the routes in that table determine how the traffic for the subnet flows. 
Obs: If you add a new subnet to your VPC, it uses the main route table by default.

#### Route Tables
- The first row in the table is the local route, which enables instances within the VPC to communicate. This route is present in every route table by default, and you can't remove it.

- The second row shows the route that the Amazon VPC wizard added to enable traffic destined for an IP address outside the VPC (0.0.0.0/0) to flow from the subnet to the Internet gateway.

#### Step 2: Create a Security Group

- A security group acts as a virtual firewall to control the traffic for its associated instances.
- To associate a security group with an instance, you specify the security group when you launch the instance
- Your VPC comes with a default security group

#### Step 3: Launch an Instance into Your VPC

![](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/images/getting-started-1-diagram.png)

#### Step 4: Assign an Elastic IP Address to Your Instance

![](http://docs.aws.amazon.com/AmazonVPC/latest/GettingStartedGuide/images/getting-started-3-diagram.png)

- By default, an instance in a nondefault VPC is not assigned a public IP address.
- In this step, you'll allocate an Elastic IP address to your account, and then associate it with your instance
- Your instance is now accessible from the Internet.