# Intelligent Cloud Infrastructure Review with GenAI Assistance (AWS)

## 📌 Overview
This project demonstrates a **GenAI-assisted review of AWS cloud infrastructure** to identify **security risks, misconfigurations, operational issues, and cost inefficiencies**.

Generative AI is used strictly as an **advisory decision-support tool** to analyze infrastructure logs and configurations and provide explainable recommendations.  
No automation, remediation, or direct access to AWS resources is performed by GenAI.

---

## 🎯 Objectives
- Review AWS infrastructure logs and configurations  
- Identify security risks and misconfigurations  
- Detect operational and performance issues  
- Highlight potential cost inefficiencies  
- Use GenAI to summarize findings and suggest improvements  
- Produce a comprehensive technical review report  

---

## 🧩 Architecture Summary
The reviewed AWS environment includes:

- Amazon VPC with public and private subnets  
- Security Groups for network access control  
- EC2 instance (Amazon Linux 2)  
- Docker containers running on EC2  
- AWS CloudWatch for logs and monitoring  
- VPC Flow Logs for network traffic analysis  
- External GenAI system for advisory analysis  

> **Note:** GenAI does not connect directly to AWS. It analyzes exported logs and configuration data only.

---

## 📥 Inputs Used for Analysis
The following inputs are analyzed by the GenAI system:

- EC2 SSH authentication logs  
- Docker container runtime logs  
- AWS Security Group configuration  
- VPC Flow Logs  

⚠️ Some logs are **simulated AWS logs** used for academic purposes due to execution constraints. These closely resemble real AWS-generated logs.

---

## 🔍 Analysis Scope

### 🔐 Security Analysis
- Publicly exposed SSH access  
- Repeated failed authentication attempts  
- Overly permissive security group rules  
- Risky container configurations (e.g., privileged containers)  

### ⚙️ Operational Analysis
- Frequent container restarts  
- Missing CPU and memory limits  
- High resource utilization  

### 💰 Cost Analysis
- Over-provisioned EC2 instances  
- No autoscaling configuration  
- Inefficient container resource usage  

---

## 🤖 Role of GenAI
GenAI is used as a **human-in-the-loop advisory system**:

- Analyzes logs and configurations  
- Detects patterns and anomalies  
- Summarizes risks in natural language  
- Suggests best-practice recommendations  

🚫 GenAI does **not**:
- Perform automation  
- Modify AWS resources  
- Execute remediation actions  

---

## 🛡️ Key Findings (Summary)
- SSH access exposed to the public internet  
- Brute-force login attempts detected  
- Privileged and unstable Docker containers  
- Unrestricted outbound network traffic  
- Inefficient use of compute resources  

---

## ✅ Recommendations (High-Level)
- Restrict SSH access to trusted IP ranges  
- Enforce key-based authentication  
- Apply least-privilege security group rules  
- Remove privileged container execution  
- Enable alerts and continuous monitoring  
- Right-size EC2 instances and containers  

All recommendations are **advisory only** and require human approval.

---

## 📂 Repository Structure
