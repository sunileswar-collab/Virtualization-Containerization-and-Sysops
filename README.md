# Virtualization, Containerization & SysOps

A 10-day hands-on practice covering Virtualization, Docker Containerization, and AWS SysOps — built and documented as part of a Cloud Computing elective.

---

## What's Covered

| Area | Skills Demonstrated |
|------|-------------------|
| Virtualization | Hypervisor setup, VM lifecycle, virtual storage & networking |
| Containerization | Docker images, Dockerfile, Docker Compose, multi-container apps |
| AWS SysOps | EC2, EBS, S3, RDS, ELB, Auto Scaling, CloudWatch, CloudFormation |
| Cloud Security | IAM, VPC, CloudTrail, NACLs, Security Groups |

---

## Tools & Technologies

**Virtualization**
- Oracle VirtualBox
- Ubuntu & Windows ISO
- ping, ipconfig/ifconfig, traceroute

**Containerization**
- Docker Engine & Docker Hub
- Dockerfile
- Docker Compose
- PowerShell / Linux terminal

**AWS SysOps**
- EC2, EBS, S3
- RDS, ELB, Auto Scaling
- CloudWatch, CloudFormation
- IAM, AWS Organizations
- VPC, CloudTrail
- SSH client, Linux terminal

---

## Hands-on Work

### Virtualization
- Installed and configured VMs using VirtualBox with Ubuntu and Windows guest OS
- Performed full VM lifecycle operations — start, stop, pause, reset, snapshot, clone, golden image
- Configured virtual storage (fixed vs dynamic disk) and virtual networking modes (NAT, bridged, host-only)
- Troubleshot VM connectivity issues using ping, traceroute, and network adapter settings

### Docker & Containerization
- Ran and managed containers using Docker CLI — pulled images, mapped ports, inspected logs
- Wrote a custom `Dockerfile` with `FROM`, `RUN`, `COPY`, `WORKDIR`, `EXPOSE`, `CMD`, `ENTRYPOINT`
- Built and served a static web app inside a Docker container ([`day-05/docker-webapp/`](day-05/docker-webapp/))
- Configured Docker volumes and custom bridge networks
- Deployed a multi-container application using Docker Compose ([`day-05/docker-compose-demo/`](day-05/docker-compose-demo/))
- Applied health checks, restart policies, and environment variable configuration

### AWS SysOps
- Launched and configured EC2 instances with AMIs, key pairs, security groups, and bootstrapping scripts
- Attached, resized, and snapshotted EBS volumes; validated persistence across instance stop/start
- Created S3 buckets with versioning, static website hosting, storage class transitions, and bucket policies
- Provisioned RDS instances and connected them to EC2 application servers
- Set up an Elastic Load Balancer with a target group and health checks
- Configured Auto Scaling groups with launch templates and scaling policies
- Created CloudWatch alarms, dashboards, and log metric filters for operational visibility
- Automated infrastructure provisioning using CloudFormation templates

### Cloud Security & Networking
- Created IAM users, groups, roles, and custom policies following least-privilege principles
- Enabled MFA and managed account governance via AWS Organizations
- Designed a VPC with public/private subnets, route tables, internet gateway, and NAT gateway
- Configured NACLs and security groups for layered network security
- Enabled CloudTrail for API auditing and event history tracking

---

## Repository Structure

```
PE5/
├── assets/                    # Course concept diagrams
├── day-01/                    # Cloud Foundations
├── day-02/                    # VM & Hypervisors
├── day-03/                    # Virtual Storage & Networking
├── day-04/                    # Docker Fundamentals
│   └── Docker-help.txt
├── day-05/                    # Dockerfile, Compose & Multi-Container
│   ├── docker-webapp/
│   │   ├── Dockerfile
│   │   └── index.html
│   └── docker-compose-demo/
│       └── docker-compose.yml
├── day-06/                    # IAM & Cloud Security
├── day-07/                    # VPC, CloudTrail & GenAI Security
├── day-08/                    # EC2, EBS & S3
├── day-09/                    # RDS, ELB, Auto Scaling & CloudFormation
├── day-10/                    # Advanced SysOps & Fault Tolerance
└── README.md
```
