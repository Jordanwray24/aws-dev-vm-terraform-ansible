\# AWS Dev VM Automation (Terraform + Ansible)



Provision an AWS “developer VM” sandbox with Terraform, then configure it with Ansible to install Java and Maven.



This project is based on a real-world scenario: quickly spinning up pre-configured developer servers on demand.



\## Tech Used

\- AWS (EC2 + VPC networking)

\- Terraform (Infrastructure as Code)

\- Ansible (Configuration Management)

\- SSH key authentication

\- Ubuntu Linux



\## What Terraform Provisions

\- VPC

\- Public Subnet

\- Internet Gateway + Route Table

\- Security Group (SSH 22, HTTP 80)

\- EC2 Ubuntu instance

\- AWS Key Pair (from local SSH public key)



\## What Ansible Configures

\- Updates apt cache

\- Installs OpenJDK 17

\- Installs Apache Maven

\- Verifies installation by printing versions



\## Repo Structure



