# 🏗️ Terraform AWS VPC Setup

This project demonstrates how to use **Terraform** to provision a complete **AWS network infrastructure** — including a **VPC**, **public and private subnets**, **internet and NAT gateways**, **route tables**, **security groups**, and **EC2 instances**.

It’s a great example of **Infrastructure as Code (IaC)** using Terraform to manage AWS resources consistently and automatically.

---

## 🚀 What This Terraform Script Does

The configuration creates:

1. **VPC**

   * CIDR block: `172.16.0.0/16`
   * DNS support and hostnames enabled

2. **Subnets**

   * Public Subnet: `172.16.2.0/24` (maps public IPs automatically)
   * Private Subnet: `172.16.1.0/24`

3. **Internet Gateway (IGW)**

   * Enables internet access for the public subnet.

4. **NAT Gateway**

   * Allows private subnet instances to access the internet securely.

5. **Route Tables**

   * Public route table routes `0.0.0.0/0` through IGW.
   * Private route table routes `0.0.0.0/0` through the NAT gateway.

6. **Security Group**

   * Allows **SSH (22)** and **ICMP (ping)** inbound traffic.
   * Allows all outbound traffic.

7. **EC2 Instances**

   * One **public instance** (accessible via public IP).
   * One **private instance** (internet access via NAT gateway).

---

## 🧰 Requirements

* **Terraform** ≥ 1.13.3
* **AWS Account**
* **AWS CLI** configured with credentials (`aws configure`)

---

## ⚙️ How to Use

1. **Clone this repo:**

   ```bash
   git clone https://github.com/<your-username>/terraform-aws-vpc.git
   cd terraform-aws-vpc
   ```

2. **Initialize Terraform:**

   ```bash
   terraform init
   ```

3. **Preview the infrastructure:**

   ```bash
   terraform plan
   ```

4. **Apply the configuration:**

   ```bash
   terraform apply
   ```

   Type `yes` when prompted.

5. **To destroy the infrastructure:**

   ```bash
   terraform destroy
   ```

---

## 🏷️ Variables (Optional)

Currently, all values are **hardcoded** (for learning simplicity).
You can easily refactor them into a `variables.tf` file for flexibility (like AMI IDs, subnet CIDRs, or instance types).

---

## 💡 Notes

* Replace the **AMI ID** (`ami-0360c520857e3138f`) with one available in your region.
* The private EC2 has `associate_public_ip_address = true` for testing;
  in a real setup, you’d likely disable that.
* Terraform isn’t limited to AWS — it supports **Azure, GCP, and even on-prem infrastructure**.

---

## 📸 Architecture Diagram (Conceptual)

```
                    +-------------------+
                    |    Internet       |
                    +---------+---------+
                              |
                    +---------v---------+
                    | Internet Gateway  |
                    +---------+---------+
                              |
                   +----------v----------+
                   |      VPC (172.16.0.0/16)
                   |--------------------------|
                   |                          |
         +---------v---------+      +---------v---------+
         | Public Subnet     |      | Private Subnet    |
         | (172.16.2.0/24)   |      | (172.16.1.0/24)   |
         |  EC2 (public)     |      |  EC2 (private)    |
         |  NAT Gateway       <------+                  |
         +--------------------+      +------------------+
```

---
