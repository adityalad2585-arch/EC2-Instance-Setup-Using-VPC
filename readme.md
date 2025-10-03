## Secure EC2 Setup in VPC with Public and Private Subnets

## 📌 Prerequisites

* AWS Account with necessary permissions

* Key Pair (PEM file) for SSH access

* VPC with public & private subnets

* Internet Gateway attached to VPC

* Route Tables configured (Public & Private)

* Security Groups with required inbound/outbound rules

* Jump Server in Public Subnet with Public IP

* DB Server in Private Subnet without Public IP

* SSH client installed (Windows: PuTTY / Mac & Linux: Terminal)

## 

## step. 1 Create New VPC with Custom IPv4 CIDR Block

##

<img width="1914" height="864" alt="Screenshot 1" src="https://github.com/user-attachments/assets/7583953e-7d58-43cc-afad-4e7197ce7e21" />

##

## Verify Created VPC in VPC Dashboard

<img width="1920" height="869" alt="Screenshot 2" src="https://github.com/user-attachments/assets/9d00cd1d-4e5d-4af2-86db-2842187512d3" />

##

## step.2 Create Public and Private Subnets in VPC

<img width="1718" height="962" alt="Screenshot 3" src="https://github.com/user-attachments/assets/fc3316e3-30ac-4ba5-b80a-5cef8f4c87c1" />

##

## Check Subnet List in VPC Dashboard

<img width="1914" height="868" alt="Screenshot 4 (2)" src="https://github.com/user-attachments/assets/94c92126-5a0f-474d-a4fc-01e4dbc00365" />

## 

## step. 3 Edit Route Table to Add Internet Gateway Route

##

<img width="1911" height="878" alt="Screenshot 5" src="https://github.com/user-attachments/assets/91e56823-825f-41bd-b6f8-50297b958a4c" />

##

Confirm Route Table Updated with Internet Gateway

<img width="1919" height="864" alt="Screenshot 6 (2)" src="https://github.com/user-attachments/assets/8593c0ef-9107-402a-a73c-9e8d1fd137f6" />

## 

## step.4 Edit Route Table to Add NAT Gateway Route

##

<img width="1737" height="856" alt="Screenshot 7 (2)" src="https://github.com/user-attachments/assets/e52951d9-3638-4944-8ebc-00e152d4ee01" />

## 

## confirm route table updated with NAT Gateway Route

##

<img width="1920" height="851" alt="Screenshot 7" src="https://github.com/user-attachments/assets/24618e36-f36c-4070-a853-41ff41640678" />

## 

## confirm route table updated with NAT Gateway Route


<img width="1909" height="851" alt="Screenshot 8 (2)" src="https://github.com/user-attachments/assets/faed10e3-0c97-4315-a53f-03ba2bb026da" />

## 

## step.5 Configure Network and Security Group for EC2 Instance

##

<img width="1854" height="871" alt="Screenshot 9" src="https://github.com/user-attachments/assets/13684e19-5bbe-4dee-ac24-ee20e6b98d5b" />

##

## EC2 Instance Successfully Launched and Running 🚀

<img width="1920" height="866" alt="Screenshot 10" src="https://github.com/user-attachments/assets/d62afca3-329b-4b9f-9db3-9f7a63e28e89" />

##

## step.6 Configure EC2 Instance in Private Subnet without Public IP

##

<img width="1913" height="873" alt="Screenshot 11" src="https://github.com/user-attachments/assets/d0c8b6a9-2180-44e1-bab3-a40c9bedd934" />

## 

## EC2 Instance Successfully Launched and Running 🚀

<img width="1916" height="873" alt="Screenshot 12" src="https://github.com/user-attachments/assets/29ba83a7-a011-44e5-a22b-2d9a2c30160c" />

##

## SSH Access Between Jump Server and DB Server

<img width="1763" height="1024" alt="Screenshot 13" src="https://github.com/user-attachments/assets/dd75a41c-b4a1-461c-8023-3a42470e6f6e" />

##

## Summary 📌

This project sets up a secure AWS environment using a custom VPC.

Public subnet has a Jump Server with internet access.

Private subnet has a DB Server without public IP.

Internet Gateway and Route Tables manage traffic flow.

Security Groups control access.

DB Server is accessed securely via the Jump Server using SSH.

##




