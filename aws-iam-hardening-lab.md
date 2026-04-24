# **IAM Hardening Lab (AWS)**

## **Overview**

This project demonstrates how to secure identities and access in **Amazon Web Services (AWS)** using best practices such as least privilege, MFA, and role-based access control.

The lab focuses on hardening IAM configurations to reduce security risks and align with **Zero Trust principles**.

---

## **Services Used**

* AWS Identity and Access Management (IAM)  
* Amazon EC2 (for role testing)  
* Amazon S3 (for access control testing)

---

## **Objectives**

* Create IAM users with least privilege permissions  
* Build and attach a custom IAM policy (S3 read-only)  
* Enable Multi-Factor Authentication (MFA)  
* Enforce a strong account password policy  
* Create and assign an IAM role for EC2

---

## **Lab Steps**

### **1\. Create IAM User (Least Privilege)**

* Created a user with limited permissions  
* Avoided using administrative access  
* Attached only required policies

---

### **2\. Create Custom S3 Read-Only Policy**

{  
  "Version": "2012-10-17",  
  "Statement": \[  
    {  
      "Effect": "Allow",  
      "Action": \[  
        "s3:Get\*",  
        "s3:List\*"  
      \],  
      "Resource": "\*"  
    }  
  \]  
}

* Attached the policy to the IAM user  
* Verified read-only access to S3

---

### **3\. Enable Multi-Factor Authentication (MFA)**

* Configured MFA using an authenticator app  
* Enforced secure login with two-step verification

---

### **4\. Configure Password Policy**

* Minimum length: 12 characters  
* Required complexity (uppercase, lowercase, numbers, symbols)  
* Enabled password expiration and reuse prevention

---

### **5\. Create IAM Role for EC2**

* Created a role with S3 read-only access  
* Attached the role to an EC2 instance  
* Eliminated the need for hardcoded credentials

---

## **Key Security Concepts**

### **Least Privilege**

Users and services are granted only the permissions they need.

### **Role-Based Access Control (RBAC)**

Access is assigned through roles instead of directly to users.

### **IAM Policies (JSON)**

Permissions are defined using structured JSON documents.

### **Zero Trust Security**

No user or system is trusted by default—verification is always required.

---

## **Results**

* Secured IAM users with minimal permissions  
* Enforced MFA and strong password policies  
* Implemented role-based access for EC2  
* Reduced risk of credential exposure

