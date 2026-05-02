# AWS FortiGate Deployment – Implementation & Troubleshooting Guide

## 📌 Overview
This document summarizes the implementation of FortiGate VM in AWS for:
- Routing outbound traffic from private subnet via FortiGate (instead of NAT Gateway)
- Securing inbound RDP access to a Windows Bastion host through FortiGate

It also captures key issues faced and how they were resolved.

---

## 🏗️ Architecture Summary

### Components:
- VPC CIDR: 172.18.0.0/20
- Public Subnet: 172.18.0.0/24
- Private Subnet: 172.18.8.0/24

### FortiGate Interfaces:
- **port1 (WAN)**
  - IP: 172.18.0.50
  - Secondary IP: 172.18.0.51 (mapped to EIP 52.66.83.146)
  - Connected to Internet Gateway

- **port2 (LAN)**
  - IP: 172.18.8.16
  - Connected to Private Subnet

### Bastion Host:
- Private IP: 172.18.0.31
- No Public IP (secured behind FortiGate)

---

## 🔄 Traffic Flow

### Outbound (Private → Internet)
Private EC2 → Route Table → FortiGate (port2) → NAT → port1 → IGW → Internet

### Inbound (RDP)
User → EIP (52.66.83.146) → FortiGate (port1) → VIP → Bastion (172.18.0.31)

---

## 🔧 Configuration Steps

### 1. Route Table
- Private subnet route:
  - 0.0.0.0/0 → FortiGate ENI (port2)

### 2. FortiGate Policies
- Outbound:
  - port2 → port1
  - NAT Enabled

- Inbound (RDP):
  - port1 → port1
  - NAT Disabled
  - Uses VIP

### 3. VIP Configuration
- External IP: 172.18.0.51
- Mapped IP: 172.18.0.31
- Port: 3389

---

## 🚨 Issues Faced & Resolutions

### Issue 1: No Internet from Private Subnet
**Cause:**
- Route table not properly associated
- port2 subnet misconfigured (/32 instead of /24)

**Fix:**
- Correct route table association
- Changed port2 subnet to /24

---

### Issue 2: Traffic Not Reaching FortiGate
**Cause:**
- Security Group blocking traffic
- Source/Destination check enabled

**Fix:**
- Allowed traffic in SG
- Disabled Source/Destination check

---

### Issue 3: No Return Traffic (SYN only)
**Cause:**
- NAT misconfiguration

**Fix:**
- Enabled NAT in port2 → port1 policy

---

### Issue 4: RDP Not Working via FortiGate
**Cause:**
- VIP configured using Elastic IP instead of private IP

**Fix:**
- Changed:
  - ❌ External IP = 52.66.83.146
  - ✅ External IP = 172.18.0.51

**Explanation:**
- AWS handles EIP mapping
- FortiGate must use private IP

---

### Issue 5: Secondary IP Not Configurable via CLI
**Cause:**
- AWS DHCP interface limitation

**Fix:**
- No CLI config required
- AWS ENI handles secondary IP

---

## 🧠 Interface Explanation

### 🔹 port1 (WAN Interface)
- Connected to Public Subnet
- Handles:
  - Internet access
  - Inbound traffic (RDP)
- Uses AWS EIP mapping
- Acts as:
  - External-facing interface

---

### 🔹 port2 (LAN Interface)
- Connected to Private Subnet
- Handles:
  - Internal traffic
  - Outbound traffic forwarding
- Key role:
  - Entry point for private subnet traffic

---

## 🔐 Security Considerations
- Bastion host has no public IP
- Access only via FortiGate
- Security Groups restrict direct access
- Centralized inspection via firewall

---

## ✅ Final Outcome
- NAT Gateway successfully replaced
- Secure RDP access via FortiGate
- Full traffic inspection enabled
- Controlled ingress and egress

---

## 💡 Key Learnings
- Always use private IP in FortiGate VIP (AWS handles EIP)
- Route tables must be associated correctly
- Interface subnet mask must match subnet
- Security Groups play critical role
