# 🚀 Create a vitual LAN with two subnets ( Public and Private ) 

## 🎯 Aim
Designing and Configuring a Virtual LAN with Public and Private Subnets using AWS

<h3> 🎥 Lab Demonstration Video: <a href="https://youtu.be/wbMdIYtivfI" target="_blank">Watch on YouTube</a></h3>

## ⚙️ Steps
1. Open AWS Console → VPC.
2. Create VPC
   - Name: MyVPC
   - IPv4 CIDR: 10.0.0.0/16
3. Create Public Subnet
   - Name: Public-Subnet
   - CIDR: 10.0.1.0/24
4. Create Private Subnet
   - Name: Private-Subnet
   - CIDIDR: 10.0.2.0/24
5. Create Internet Gateway
   - Name: MyIGW
   - Attach to: MyVPC
6. Public Route Table
   - Name: Public-RT
   - Route: 0.0.0.0/0 → MyIGW
   - Associate: Public-Subnet
7. Private Route Table
   - Name: Private-RT
   - No IGW route
   - Associate: Private-Subnet
8. Verify
   - Public subnet supports internet access.
   - Private subnet remains isolated.

## 👩‍💻 Observation
We created a custom VPC with two subnets. The public subnet gained internet access through an attached Internet Gateway and public route table. The private subnet, using a separate route table without IGW routing, remained isolated from direct internet access.
