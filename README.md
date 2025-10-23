# AWS-VPC-project
Creating and configuring a virtual private cloud (VPC) with public and private subnets using AWS.

# AWS Project – Task 3: Create and Configure a Virtual Private Cloud (VPC) with Subnets

## Objective
To learn how cloud networking works by creating a **Virtual Private Cloud (VPC)** with **public and private subnets**, enabling controlled internet access.

This project helps to understand:
- Cloud network segmentation  
- Internet gateways & route tables  
- CIDR blocks and isolation

---

## Tools Used
- **Platform:** AWS Free Tier  
- **Services:** VPC, Subnets, Route Tables, Internet Gateway, Security Groups  
- **Region:** Asia Pacific (Mumbai) – `ap-south-1`

---

## Step-by-Step Implementation

### 1️.Create a VPC
- **VPC Name:** `MyVPC`
- **IPv4 CIDR Block:** `10.0.0.0/16`

 *VPC Created Successfully!*

---

### 2️. Create Subnets
| Subnet Name | CIDR Block | Availability Zone | Auto-Assign IP | Purpose |
|--------------|-------------|-------------------|----------------|----------|
| Public-Subnet | 10.0.1.0/24 | ap-south-1a | ✅ Enabled | For internet-facing resources |
| Private-Subnet | 10.0.2.0/24 | ap-south-1b | ❌ Disabled | For internal resources |

---

### 3️. Create and Attach Internet Gateway
- **Name:** `MyIGW`
- Attached to: `MyVPC`
- Enables internet connectivity for the **public subnet**

---

### 4️. Configure Route Tables
#### Public Route Table
- **Name:** `Public-RT`
- Route: `0.0.0.0/0 → MyIGW`
- Associated Subnet: `Public-Subnet`

#### Private Route Table
- **Name:** `Private-RT`
- No internet route added
- Associated Subnet: `Private-Subnet`

---

### 5️.Configure Security Groups
- **Public-SG**
  - Inbound: SSH (22), HTTP (80)
  - Outbound: All traffic allowed

- **Private-SG**
  - Inbound: Allow only internal traffic from `10.0.0.0/16`
  - Outbound: All traffic allowed

---

## Screenshots

### 📸 1. VPC Dashboard
*(Attach your screenshot of VPC dashboard here)*

### 📸 2. Subnets
*(Attach screenshot showing Public and Private subnets)*

### 📸 3. Route Table
*(Attach screenshot showing 0.0.0.0/0 → IGW route)*

### 📸 4. Public Subnet Details
*(Attach your screenshot — like the one you sent showing auto-assign IP)*

---

## Summary

| Parameter | Details |
|------------|----------|
| **VPC Name** | MyVPC |
| **CIDR Block** | 10.0.0.0/16 |
| **Subnets** | Public (10.0.1.0/24), Private (10.0.2.0/24) |
| **Internet Gateway** | MyIGW |
| **Route Tables** | Public-RT (connected to IGW), Private-RT (isolated) |
| **Internet Access** | Public Subnet ✅, Private Subnet ❌ |

---

## Outcome
- Learned how to build a **secure cloud network architecture**.  
- Understood **VPC, Subnet, Route Table, IGW, Security Group concepts**.  
- Verified connectivity and isolation between public and private subnets.

---

👩‍💻 **Created by:** Banupriya P  
🕓 *Project Duration:* ~2 hours
