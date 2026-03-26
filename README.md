
# AWS VPC Peering: Same Region Connectivity

## Project Overview
This project demonstrates the setup of a VPC Peering connection between two Virtual Private Clouds (VPCs) within the same AWS region (ap-south-1/Mumbai). The configuration establishes network connectivity between instances in different VPCs, enabling private communication across the peered networks.

## Architecture Components
- **Region**: ap-south-1 (Mumbai)
- **VPCs**:
  - **kishore-vpc**: Hosts public and private instances.
  - **viki-vpc**: Hosts private instances.
- **Peering Connection**: Established between the two VPCs to allow traffic routing.
- **EC2 Instances**:
  - `kishore_private` (10.0.0.142)
  - `kishore_public` (10.0.0.x)
  - `viki_private` (101.0.0.141)

## Prerequisites
- AWS account with appropriate permissions to create VPCs, EC2 instances, and peering connections.
- Two VPCs with non-overlapping CIDR blocks:
  - `kishore-vpc`: `10.0.0.0/24`
  - `viki-vpc`: `101.0.0.0/24`
- EC2 instances launched in each VPC with proper security group rules allowing ICMP (ping) and SSH.

## Configuration Steps

-  VPC Dashboard overview.

<img width="3730" height="1768" alt="Screenshot 2026-03-26 111442" src="https://github.com/user-attachments/assets/25154c47-1ad0-41ab-986b-2447ac628b16" />

### 1. VPC Peering Connection
A VPC peering connection was established between `kishore-vpc` and `viki-vpc`. The peering request was accepted, and the connection status is `Active`.

### 2. Route Table Updates
Route tables in each VPC were updated to route traffic to the peered VPC.

-  Route table details for `kishore-vpc`.
-
<img width="3723" height="1763" alt="Screenshot 2026-03-26 111503" src="https://github.com/user-attachments/assets/29684bbc-6057-49b4-8de7-c833d9365ae4" />
-
<img width="3718" height="1795" alt="Screenshot 2026-03-26 111525" src="https://github.com/user-attachments/assets/e17bf24d-3cc2-432c-8813-328d70b3d1b1" />
-
<img width="3722" height="1785" alt="Screenshot 2026-03-26 111539" src="https://github.com/user-attachments/assets/8aacc594-7240-4493-837d-7a3524cf5f02" />

#### **kishore-vpc Route Table**
- **Route Table ID**: `rtb-063ebf1b0fb4a1b49`
- **Association**: Subnet `kishore-subnet-private1-ap-south-1a`
- **Route Entry**:
  - **Destination**: `101.0.0.0/24` (viki-vpc CIDR)
  - **Target**: `pcx-0a13111ed63d4af873` (Peering Connection ID)
  - **Status**: Active

#### **viki-vpc Route Table**
- **Route Table ID**: `rtb-0a08aac225aa6c0a6`
- **Association**: Subnet `viki-subnet-private1-ap-south-1a`
- **Route Entry**:
  - **Destination**: `10.0.0.0/24` (kishore-vpc CIDR)
  - **Target**: `pcx-0a13111ed63d4af873` (Peering Connection ID)
  - **Status**: Active

### 3. EC2 Instances
| Name | Instance ID | Private IP | VPC | State |
|------|-------------|------------|-----|-------|
| kishore_private | i-00019757ebb51f06a | 10.0.0.142 | kishore-vpc | Running |
| kishore_public | i-068e594c3140d0e5a | 10.0.0.x | kishore-vpc | Running |
| viki_private | i-072c779095977266f | 101.0.0.141 | viki-vpc | Running |


-<img width="3725" height="1785" alt="Screenshot 2026-03-26 112131" src="https://github.com/user-attachments/assets/d323e9f3-1886-444e-b927-fc69e968912f" />

-<img width="3731" height="1813" alt="Screenshot 2026-03-26 112206" src="https://github.com/user-attachments/assets/35821262-aaa3-412e-928d-fcabcc9fc3c7" />

-<img width="3715" height="1767" alt="Screenshot 2026-03-26 112222" src="https://github.com/user-attachments/assets/58bc668c-169d-4049-8921-60cfa94e9466" />

-<img width="3717" height="1766" alt="Screenshot 2026-03-26 112236" src="https://github.com/user-attachments/assets/ab8b7b4a-4f53-43eb-9ccb-025a0cbe2a80" />


## Connectivity Testing

### Ping Test from `kishore_private` (10.0.0.142) to `viki_private` (101.0.0.141)
The ping test shows successful communication between the private instances across the peered VPCs.
```bash
ubuntu@ip-10-0-0-142:~$ ping 101.0.0.141
PING 101.0.0.141 (101.0.0.141) 56(84) bytes of data.
64 bytes from 101.0.0.141: icmp_seq=1 ttl=64 time=0.190 ms
64 bytes from 101.0.0.141: icmp_seq=2 ttl=64 time=0.204 ms
64 bytes from 101.0.0.141: icmp_seq=3 ttl=64 time=0.202 ms
...
--- 101.0.0.141 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5124ms
```

### SSH Attempt from `kishore_private` to `viki_private`
While ping succeeded, the SSH connection failed due to a public key authentication issue, indicating that the network path is open but the instance lacks the correct SSH key or configuration.
```bash
ubuntu@ip-10-0-0-142:~$ ssh -i "key.pem" ubuntu@101.0.0.141
ubuntu@101.0.0.141: Permission denied (publickey).
```
*Note: This confirms network connectivity (routing works), but access is restricted by instance-level authentication.*

## Key Findings
- **VPC Peering**: Successfully established and active.
- **Route Propagation**: Both route tables have correct entries pointing to the peering connection.
- **Network Connectivity**: Full network reachability confirmed via ICMP (ping) from `kishore_private` to `viki_private`.
- **Security Considerations**: Security groups and network ACLs allow ICMP traffic, but SSH access requires proper key pair configuration.

## Troubleshooting
- **SSH Permission Denied**: Ensure the correct private key file (`key1.pem` or `key.pem`) is used and matches the key pair associated with the target instance.
- **Security Group Rules**: Verify that the security group attached to `viki_private` allows inbound SSH (port 22) from the CIDR of `kishore-vpc` (10.0.0.0/24).

## Conclusion
This setup successfully demonstrates inter-VPC communication using VPC Peering in the same AWS region. The routing configuration is correct, and instances in different VPCs can communicate privately. The next step for full SSH access would be to ensure proper key management and security group rules.

---




