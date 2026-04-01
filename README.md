# AWS Assignment 1 – VPC & Networking

A custom AWS network built from scratch, demonstrating core cloud networking concepts including VPC design, subnet segmentation, routing, and secure EC2 access via a Bastion Host.

---

## Architecture Overview

```
Internet
    │
    ▼
Internet Gateway (Assignment1igw)
    │
    ▼
┌─────────────────────────────────────────┐
│         Custom-VPC (10.0.0.0/16)        │
│                                         │
│  ┌──────────────────┐  ┌─────────────┐  │
│  │  PublicSubnetA   │  │PrivateSubnet│  │
│  │  10.0.0.0/24     │  │10.0.16.0/20 │  │
│  │                  │  │             │  │
│  │  Assignment1EC2  │  │PrivateEC2   │  │
│  │  (Bastion Host)  │  │             │  │
│  │  18.170.97.72    │  │ 10.0.27.67  │  │
│  └──────────────────┘  └─────────────┘  │
│           │                    ▲        │
│           ▼                    │        │
│      NAT Gateway          SSH via       │
│      (assignment1-ngw)    Bastion       │
└─────────────────────────────────────────┘
```

---

## Structure

### 1 – `feat: create custom VPC`

Set up the foundational VPC with a custom CIDR block.

**Screenshot:** `Custom_VPC_showing_the_CIDR_block.png`

![Custom VPC](./Screenshots/Assignment_1/VPC_Networking_Setup/Custom_VPC_showing_the_CIDR_block.png)

- Created `Custom-VPC` with CIDR block `10.0.0.0/16`
- State: Available

---

### 2 – `feat: create public and private subnets`

Created two subnets with non-overlapping CIDR ranges within the VPC.

**Screenshots:**

- `Pubilc_subnet_with_CIDR_block.png`
- `Private_subnet_with_CIDR_block.png`

![Public Subnet](./Screenshots/Assignment_1/VPC_Networking_Setup/Pubilc_subnet_with_CIDR_block.png)
![Private Subnet](./Screenshots/Assignment_1/VPC_Networking_Setup/Private_subnet_with_CIDR_block.png)

| Subnet         | CIDR         | Route Table       |
| -------------- | ------------ | ----------------- |
| PublicSubnetA  | 10.0.0.0/24  | PublicRouteTable  |
| PrivateSubnetA | 10.0.16.0/20 | PrivateRouteTable |

---

### 3 – `feat: attach internet gateway to VPC`

Created and attached an Internet Gateway to enable outbound internet access from the public subnet.

**Screenshot:** `IGW_with_VPC_attcached.png`

![IGW](./Screenshots/Assignment_1/VPC_Networking_Setup/IGW_with_VPC_attcached.png)

- Created `Assignment1igw`
- State: **Attached** to `Custom-VPC`

---

### 4 – `feat: create NAT gateway with elastic IP`

Deployed a NAT Gateway to allow the private subnet to initiate outbound internet connections without exposing it directly.

**Screenshot:** `NAT_gateway_with_elastic_IP.png`

![NAT Gateway](./Screenshots/Assignment_1/VPC_Networking_Setup/NAT_gateway_with_elastic_IP.png)

- NAT Gateway: `assignment1-ngw`
- Elastic IP: `18.132.216.210`
- Connectivity type: Public
- State: Available

---

### 5 – `feat: configure route tables`

Created separate route tables for public and private subnets, and associated each subnet correctly.

**Screenshots:**

- `Public_Route_table.png`
- `Public_Route_Subnet_associations.png`
- `Private_Route_table.png`
- `Private_Route_Subnet_associations.png`

#### Public Route Table

Routes all outbound traffic through the Internet Gateway.

![Public Route Table](./Screenshots/Assignment_1/Route_Tables/Public_Route_table.png)
![Public Subnet Association](./Screenshots/Assignment_1/Route_Tables/Public_Route_Subnet_associations.png)

| Destination | Target                | Purpose              |
| ----------- | --------------------- | -------------------- |
| 10.0.0.0/16 | local                 | Internal VPC traffic |
| 0.0.0.0/0   | igw-02beda150c4c92774 | Internet access      |

#### Private Route Table

Routes all outbound traffic through the NAT Gateway.

![Private Route Table](./Screenshots/Assignment_1/Route_Tables/Private_Route_table.png)
![Private Subnet Association](./Screenshots/Assignment_1/Route_Tables/Private_Route_Subnet_associations.png)

| Destination | Target                | Purpose              |
| ----------- | --------------------- | -------------------- |
| 10.0.0.0/16 | local                 | Internal VPC traffic |
| 0.0.0.0/0   | nat-17947efcf6540b0ee | Outbound via NAT     |

---

### 6 – `feat: configure security groups`

Created two security groups with least-privilege inbound rules.

**Screenshots:**

- `Public_EC2_SG_inbound_rules.png`
- `Private_EC2_SG_inbound_rules.png`

#### Public EC2 Security Group (`ssh-http-sg`)

Only allows traffic from a specific trusted IP address.

![Public SG](./Screenshots/Assignment_1/SG_rules/Public_EC2_SG_inbound_rules.png)

| Type | Protocol | Port | Source     |
| ---- | -------- | ---- | ---------- |
| HTTP | TCP      | 80   | My IP only |
| SSH  | TCP      | 22   | My IP only |

#### Private EC2 Security Group (`private-ec2-sg`)

Only allows SSH from the public EC2's security group (Bastion), not from the internet.

![Private SG](./Screenshots/Assignment_1/SG_rules/Private_EC2_SG_inbound_rules.png)

| Type | Protocol | Port | Source                               |
| ---- | -------- | ---- | ------------------------------------ |
| SSH  | TCP      | 22   | sg-08e26f88960929ebe (Public EC2 SG) |

---

### 7 – `feat: launch EC2 instances in public and private subnets`

Deployed two EC2 instances, one in each subnet.

**Screenshots:**

- `EC2_instances_running.png`
- `Public_instance_with_Public_IP.png`
- `First_instance_with_public_subnet.png`
- `Second_Private_instance_with_private_subnet.png`

![EC2 Instances](./Screenshots/Assignment_1/EC2_instances/EC2_instances_running.png)

#### Public EC2 (Assignment1EC2 – Bastion Host)

![Public EC2 Details](./Screenshots/Assignment_1/EC2_instances/Public_instance_with_Public_IP.png)
![Public EC2 Subnet](./Screenshots/Assignment_1/EC2_instances/First_instance_with_public_subnet.png)

- Public IP: `18.170.97.72`
- Private IP: `10.0.0.252`
- Subnet: `PublicSubnetA`

#### Private EC2 (PrivateEc2assignment1)

![Private EC2 Subnet](./Screenshots/Assignment_1/EC2_instances/Second_Private_instance_with_private_subnet.png)

- Private IP: `10.0.27.67`
- Subnet: `PrivateSubnetA`
- No public IP assigned

---

### 8 – `feat: verify SSH access and bastion hop`

Confirmed connectivity by SSHing into the public EC2 directly, then using it as a Bastion Host to SSH into the private EC2.

**Screenshots:**

- `ssh_first_instance_result.png`
- `ssh_second_instance_using_first_as_bastion.png`
- `google_ping_through_bastion.png`

#### Step 1 – SSH into Public EC2 (Bastion)

```bash
chmod 400 CoderCoFirstInstanceKey.pem
ssh -i CoderCoFirstInstanceKey.pem ec2-user@18.170.97.72
```

![SSH First Instance](./Screenshots/Assignment_1/Connectivity_proof/ssh_first_instance_result.png)

#### Step 2 – SSH from Bastion into Private EC2

```bash
# From inside the public EC2:
ssh -i assignment1key.pem ec2-user@10.0.27.67
```

![SSH via Bastion](./Screenshots/Assignment_1/Connectivity_proof/ssh_second_instance_using_first_as_bastion.png)

#### Step 3 – Verify outbound internet from private EC2 via NAT

```bash
ping google.com
```

![Ping Google](./Screenshots/Assignment_1/Connectivity_proof/google_ping_through_bastion.png)

Successfully reached `google.com` from the private EC2, confirming the NAT Gateway is routing outbound traffic correctly.

---

## Summary

| Component        | Value                                |
| ---------------- | ------------------------------------ |
| VPC              | Custom-VPC – 10.0.0.0/16             |
| Public Subnet    | PublicSubnetA – 10.0.0.0/24          |
| Private Subnet   | PrivateSubnetA – 10.0.16.0/20        |
| Internet Gateway | Assignment1igw – Attached            |
| NAT Gateway      | assignment1-ngw – EIP 18.132.216.210 |
| Public EC2       | 18.170.97.72 (Bastion Host)          |
| Private EC2      | 10.0.27.67 (no public IP)            |

> **Note:** The private EC2 currently shows a public IP in the AWS console. In a production setup this would be removed to fully restrict external access. The security group already prevents any inbound connections from outside the VPC.

# AWS Assignment 2 – Application Load Balancer

Two EC2 instances deployed behind an Application Load Balancer (ALB), demonstrating load balancing, health checks, and proper security group isolation. EC2 instances are not directly accessible from the internet — all traffic is routed through the ALB.

---

## Architecture Overview

```
Internet
    │
    ▼
Application Load Balancer (Assingment2EC2ALB)
ALB SG: HTTP port 80 from 0.0.0.0/0
    │
    ├──────────────────────────────┐
    ▼                              ▼
Assignment2EC21                Assignment2EC22
eu-west-2a                     eu-west-2b
172.31.43.100                  172.31.29.134
EC2 SG: HTTP port 80           EC2 SG: HTTP port 80
from ALB SG only               from ALB SG only
```

---

## User Data Script

The following script was used on both instances to install and start a web server, serving a page that displays the instance hostname:

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello CoderCo from $(hostname -f)</h1>" > /var/www/html/index.html
```

---

## Commit Structure

### Commit 1 – `feat: create ALB and EC2 security groups`

Created two security groups in the correct order before launching any instances.

**Screenshots:**

- `Screenshots/Assignment_2/ALB_sg.png`
- `Screenshots/Assignment_2/EC2_sg.png`

#### ALB Security Group (`ALB-sg`)

Allows HTTP traffic from anywhere so the ALB is publicly accessible.

![ALB SG](Screenshots/Assignment_2/ALB_sg.png)

| Type | Protocol | Port | Source    |
| ---- | -------- | ---- | --------- |
| HTTP | TCP      | 80   | 0.0.0.0/0 |

#### EC2 Security Group (`EC2-sg`)

Only allows HTTP traffic from the ALB security group, blocking all direct public access.

![EC2 SG](Screenshots/Assignment_2/EC2_sg.png)

| Type | Protocol | Port | Source                        |
| ---- | -------- | ---- | ----------------------------- |
| HTTP | TCP      | 80   | sg-0eab6628986a99f9e (ALB SG) |

---

### Commit 2 – `feat: launch EC2 instances in different availability zones`

Launched two EC2 instances in separate availability zones using the user data script above.

**Screenshots:**

- `Screenshots/Assignment_2/First_Instance_In_eu-west-2a.png`
- `Screenshots/Assignment_2/Second_Instance_In_eu-west-2b.png`

#### Instance 1 – eu-west-2a

![Instance 1](Screenshots/Assignment_2/First_Instance_In_eu-west-2a.png)

#### Instance 2 – eu-west-2b

![Instance 2](Screenshots/Assignment_2/Second_Instance_In_eu-west-2b.png)

| Instance        | ID                  | Availability Zone |
| --------------- | ------------------- | ----------------- |
| Assignment2EC21 | i-05b3b2429edbf8ee7 | eu-west-2a        |
| Assignment2EC22 | i-057f7f64486e1d597 | eu-west-2b        |

---

### Commit 3 – `feat: create target group and register instances`

Created a target group with a health check on `/` and registered both EC2 instances.

**Screenshot:** `Screenshots/Assignment_2/Target_group_healthchecks.png`

![Target Group](Screenshots/Assignment_2/Target_group_healthchecks.png)

- Both instances registered on port 80 ✅
- Both instances showing **Healthy** status ✅
- One instance per availability zone ✅

---

### Commit 4 – `feat: create application load balancer`

Created an internet-facing ALB across both availability zones with an HTTP listener on port 80 forwarding to the target group.

**Screenshots:**

- `Screenshots/Assignment_2/ALB_details.png`
- `Screenshots/Assignment_2/ALB_listener_Port_80.png`

![ALB Details](Screenshots/Assignment_2/ALB_details.png)
![ALB Listener](Screenshots/Assignment_2/ALB_listener_Port_80.png)

| Property           | Value                            |
| ------------------ | -------------------------------- |
| Name               | Assingment2EC2ALB                |
| Type               | Application                      |
| Scheme             | Internet-facing                  |
| Status             | Active                           |
| Availability Zones | eu-west-2a, eu-west-2b           |
| Listener           | HTTP:80 → Assignment2TargetGroup |

---

### Commit 5 – `feat: verify load balancing via ALB DNS name`

Visited the ALB DNS name in the browser and refreshed to confirm traffic alternates between both instances, proving the load balancer is distributing requests correctly.

**Screenshots:**

- `Screenshots/Assignment_2/Alb_dns_with_hostname1.png`
- `Screenshots/Assignment_2/Alb_dns_with_hostname2.png`

#### Request served by Instance 1

![Hostname 1](Screenshots/Assignment_2/Alb_dns_with_hostname1.png)

#### Request served by Instance 2

![Hostname 2](Screenshots/Assignment_2/Alb_dns_with_hostname2.png)

Refreshing the ALB DNS name alternates between `ip-172-31-43-100` and `ip-172-31-29-134`, confirming the ALB is successfully load balancing between both instances.

---

## Summary

| Component    | Value                                |
| ------------ | ------------------------------------ |
| VPC          | Default VPC                          |
| Instance 1   | eu-west-2a – 172.31.43.100           |
| Instance 2   | eu-west-2b – 172.31.29.134           |
| ALB          | Assingment2EC2ALB – Active           |
| Target Group | Assignment2TargetGroup – 2/2 Healthy |
| ALB SG       | HTTP from anywhere                   |
| EC2 SG       | HTTP from ALB SG only                |

> **Key concept demonstrated:** EC2 instances are not directly accessible from the internet. The EC2 security group only accepts traffic from the ALB security group, meaning all public access is forced through the load balancer.
