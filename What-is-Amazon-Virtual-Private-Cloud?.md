#### VPCs and Subnets

A virtual private cloud (VPC) is a virtual network dedicated to your AWS account. It is logically isolated from other virtual networks in the AWS cloud. 
You can launch your AWS resources, such as Amazon EC2 instances, into your VPC. You can configure your VPC; you can select its IP address range, create subnets, and configure route tables, network gateways, and security settings.

#### Subnet

A subnet is a range of IP addresses in your VPC. You can launch AWS resources into a subnet that you select. Use a public subnet for resources that must be connected to the Internet, and a private subnet for resources that won't be connected to the Internet.

#### Default and non default VPCs

If your account supports the EC2-VPC platform only, it comes with a default VPC that has a default subnet in each Availability Zone. 
If you have a default VPC and don't specify a subnet when you launch an instance, the instance is launched into your default VPC

#### Accessing the Internet

##### default subnet
- You control how the instances that you launch into a VPC access resources outside the VPC.
- Your default VPC includes an Internet gateway, and each default subnet is a public subnet.
- Each instance that you launch into a default subnet has a private IP address and a public IP address. 
- These instances can communicate with the Internet through the Internet gateway.
- An Internet gateway enables your instances to connect to the Internet through the Amazon EC2 network edge.

Working with default subnet. Your default VPC **includes an Internet gateway**

![](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/images/default-vpc-diagram.png)

##### nondefault subnet

By default, each instance that you launch into a nondefault subnet has a private IP address, but no public IP address, unless you specifically assign one at launch, or you modify the subnet's public IP address attribute. These instances can communicate with each other, **but can't access the Internet**.

![](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/images/nondefault-vpc-diagram.png)

You can enable Internet access for an instance launched into a nondefault subnet by attaching an Internet gateway to its VPC (if its VPC is not a default VPC) and associating an Elastic IP address with the instance.

![](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/images/internet-gateway-diagram.png)

#### Accessing a Corporate or Home Network

A VPN connection consists of a virtual private gateway attached to your VPC and a customer gateway located in your data center. A virtual private gateway is the VPN concentrator on the Amazon side of the VPN connection. A customer gateway is a physical device or software appliance on your side of the VPN connection.

![](https://amazingaws.files.wordpress.com/2015/04/vpc_with_vpn.png)