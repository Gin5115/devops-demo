## Global Infrastructure

|Term|Description|
|---|---|
|Data center|Physical building with servers — you never touch this|
|Availability Zone (AZ)|One or more data centers, physically separate, e.g. ap-south-1a|
|Region|Cluster of 2+ AZs, e.g. ap-south-1 (Mumbai), us-east-1 (N. Virginia)|
|Edge location|CloudFront CDN PoP — 400+ worldwide, closer to users than regions|

### Key regions

|Code|Location|
|---|---|
|us-east-1|N. Virginia (most services launch here first)|
|ap-south-1|Mumbai|
|ap-southeast-1|Singapore|
|eu-west-1|Ireland|

### Cloud models

|Model|Description|
|---|---|
|Public cloud|Everything on AWS|
|On-premise|Your own data center|
|Hybrid|Mix — on-premise + AWS connected via VPN or Direct Connect|

### Pricing models

|Model|Description|Use case|
|---|---|---|
|On-demand|Pay per hour/second|Testing, unpredictable workloads|
|Reserved|1 or 3 year commitment, 72% discount|Steady workloads|
|Spot|Bid for unused capacity, 90% discount|Fault-tolerant batch jobs|
|Free tier|750 hrs/month t2.micro, 12 months|Learning, FAT|

---

## VPC & Networking

### Key components

|Term|Description|
|---|---|
|VPC|Your private isolated network in AWS|
|CIDR block|IP range of VPC e.g. 10.0.0.0/16 = 65,536 IPs|
|Subnet|Subdivision of VPC within one AZ|
|Public subnet|Has route to Internet Gateway — internet accessible|
|Private subnet|No IGW route — internal only|
|Internet Gateway (IGW)|Door between VPC and internet|
|NAT Gateway|Lets private subnet instances reach internet (outbound only)|
|Route table|Rules for where traffic goes|
|Elastic IP (EIP)|Static public IP — doesn't change on stop/start|

### Public IP vs Elastic IP

||Public IP|Elastic IP|
|---|---|---|
|Changes on stop/start|Yes|No|
|Cost|Free|Free when attached, charged when not|

### Route table examples

```
Public subnet:
  10.0.0.0/16  → local
  0.0.0.0/0    → igw-xxx     (internet)

Private subnet:
  10.0.0.0/16  → local
  0.0.0.0/0    → nat-xxx     (outbound only)
```

### Key ports

|Port|Use|
|---|---|
|22|SSH|
|80|HTTP|
|443|HTTPS|
|3306|MySQL|
|8080|Jenkins / alt HTTP|
|5000|Flask|
|50000|Jenkins agents|

### Security Groups vs NACLs

||Security Group|NACL|
|---|---|---|
|Level|Instance|Subnet|
|State|Stateful|Stateless|
|Rules|Allow only|Allow and Deny|
|Default|Deny all inbound|Allow all|

**Stateful** = responses automatically allowed. Only need inbound rule.

---

## IAM

### Components

|Term|Description|
|---|---|
|Root account|Unlimited access — use only for billing, enable MFA|
|IAM user|Identity for a person or app — has only granted permissions|
|IAM group|Collection of users sharing the same policies|
|Policy|JSON document defining allow/deny actions on resources|
|Role|Temporary credentials — for EC2, Lambda, cross-account access|

### Policy structure

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ec2:StartInstances", "ec2:StopInstances"],
    "Resource": "*"
  }]
}
```

**Deny always overrides Allow.**

### Common managed policies

|Policy|Access|
|---|---|
|AdministratorAccess|Full access to everything|
|AmazonEC2FullAccess|Full EC2 control|
|AmazonS3FullAccess|Full S3 control|
|ReadOnlyAccess|View everything, change nothing|

### Attaching role to EC2

```
IAM → Roles → Create role
→ Trusted entity: AWS service → EC2
→ Attach policy: e.g. AmazonS3FullAccess
→ Name: ec2-s3-role → Save

EC2 → Instance → Actions → Security
→ Modify IAM role → select role
```

### IAM best practices

```
Never use root for daily tasks
Enable MFA on root and admin users
Least privilege — only permissions needed
Use groups, not individual user policies
Use roles for EC2/services — never hardcode keys
Rotate access keys regularly
```

### AWS Organizations

```
Management account
├── OU: Production
│   ├── prod-web account
│   └── prod-db account
└── OU: Development
    └── dev account
```

SCPs (Service Control Policies) — set maximum permissions across accounts, override IAM.

---

## EC2

### Key terms

|Term|Description|
|---|---|
|AMI|Template — OS + software. e.g. Ubuntu 22.04 LTS|
|Instance type|Hardware spec — CPU, RAM|
|Key pair|SSH credentials — download .pem once, don't lose it|
|Security group|Virtual firewall for the instance|
|EBS|Hard drive attached to instance|
|User data|Script that runs automatically on first boot|

### Instance type naming

```
t  2  .  micro
↑  ↑     ↑
│  │     Size: nano/micro/small/medium/large/xlarge
│  └──── Generation (higher = newer)
└─────── Family: t=burstable, m=general, c=compute, r=memory
```

t2.micro = 1 vCPU, 1GB RAM — **free tier eligible**

### Launch steps

```
EC2 → Instances → Launch instances

1. Name: my-web-server
2. AMI: Ubuntu 22.04 LTS (free tier)
3. Instance type: t2.micro
4. Key pair: Create new → download .pem
5. Network: VPC + subnet + security group
   Inbound: SSH port 22 My IP
            HTTP port 80 0.0.0.0/0
            HTTPS port 443 0.0.0.0/0
6. Storage: 8GB gp3 (default)
7. User data (optional): paste bash script
8. Launch instance
```

### SSH into instance

```bash
chmod 400 mykey.pem
ssh -i mykey.pem ubuntu@<public-ip>

# Default users:
# ubuntu      → Ubuntu AMI
# ec2-user    → Amazon Linux
# admin       → Debian
```

### User data — auto-run on first boot

```bash
#!/bin/bash
apt update -y
apt install -y apache2
systemctl start apache2
systemctl enable apache2
echo "<h1>Hello from EC2</h1>" > /var/www/html/index.html
```

Paste in: Advanced details → User data when launching.

### Instance states

|State|Meaning|
|---|---|
|Pending|Starting up|
|Running|Active — billed|
|Stopped|Off — billed for EBS only|
|Terminated|Deleted permanently — unrecoverable|

**Stop ≠ Terminate. Stop = shut down. Terminate = delete forever.**

### Instance metadata (from inside EC2)

```bash
curl http://169.254.169.254/latest/meta-data/public-ipv4
curl http://169.254.169.254/latest/meta-data/instance-id
curl http://169.254.169.254/latest/meta-data/instance-type
```

---

## Security Groups

### Creating a security group

```
EC2 → Security Groups → Create security group
Name: my-web-sg
VPC: select VPC

Inbound rules:
  SSH      TCP  22    My IP       SSH access
  HTTP     TCP  80    0.0.0.0/0   Web traffic
  HTTPS    TCP  443   0.0.0.0/0   HTTPS
  Custom   TCP  8080  0.0.0.0/0   Jenkins (if needed)

Outbound rules:
  All traffic  All  All  0.0.0.0/0   (default)
```

### Source options

```
0.0.0.0/0         → entire internet
203.45.67.89/32   → single IP
10.0.0.0/16       → IP range
sg-xxxxxxxx       → another security group
My IP             → your current public IP
```

### Attach to instance

```
During launch: Network settings → select security group
After launch:  Instance → Actions → Security → Change security groups
```

Multiple security groups per instance — rules combined (union).

### Common setups

**Web server:**

```
22   My IP      SSH
80   0.0.0.0/0  HTTP
443  0.0.0.0/0  HTTPS
```

**Jenkins:**

```
22    My IP      SSH
8080  0.0.0.0/0  Jenkins UI
50000 0.0.0.0/0  Agent port
```

**Database (private — never public):**

```
3306  sg-web-server  MySQL from web servers only
```

### Connectivity troubleshooting

```
1. Instance running?          → EC2 console check state
2. Port open in SG?           → check inbound rules
3. Subnet public?             → route table has 0.0.0.0/0 → IGW
4. Instance has public IP?    → check Public IPv4
5. OS firewall blocking?      → sudo ufw status
6. App running?               → ssh in, systemctl status
```

---

## EBS — Elastic Block Store

### What is EBS?

Persistent block storage (hard drive) attached to EC2. Data survives instance stop/start. Does not survive termination by default unless "Delete on termination" is unchecked.

### EBS volume types

|Type|Use case|
|---|---|
|gp3|General purpose SSD — default, good for most workloads|
|gp2|Older general purpose SSD|
|io2|High performance SSD — databases needing high IOPS|
|st1|Throughput HDD — big data, log processing|
|sc1|Cold HDD — infrequent access, lowest cost|

### Creating and attaching a volume

```
EC2 → Elastic Block Store → Volumes → Create volume

Volume type: gp3
Size: 10 GiB
Availability Zone: MUST match your instance's AZ (e.g. ap-south-1a)
→ Create volume

Select the new volume → Actions → Attach volume
→ Instance: select your EC2 → Device: /dev/xvdf
→ Attach
```

### Mount the volume on Ubuntu (after attaching)

```bash
# 1. Check it appeared
lsblk
# Shows xvdf as unformatted disk

# 2. Format it (first time only — WIPES existing data)
sudo mkfs -t ext4 /dev/xvdf

# 3. Create mount point
sudo mkdir /mydata

# 4. Mount it
sudo mount /dev/xvdf /mydata

# 5. Verify
df -h

# 6. Auto-mount on reboot (add to /etc/fstab)
echo "/dev/xvdf  /mydata  ext4  defaults,nofail  0  2" | sudo tee -a /etc/fstab
```

### Detach a volume

```bash
# Unmount first
sudo umount /mydata

# Then in console:
EC2 → Volumes → select volume → Actions → Detach volume
```

### EBS Snapshots — backups

```
Volumes → select volume → Actions → Create snapshot
→ Give it a description → Create snapshot

Restore:
Snapshots → select → Actions → Create volume from snapshot
```

---

## Hosting a website with Apache on EC2

### Complete setup from scratch

```bash
# 1. SSH into instance
ssh -i mykey.pem ubuntu@<public-ip>

# 2. Update and install Apache
sudo apt update -y
sudo apt install apache2 -y

# 3. Start and enable Apache
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2        # confirm running

# 4. Check default page works
# Open browser → http://<public-ip>
# Should see "Apache2 Ubuntu Default Page"

# 5. Deploy your website
sudo rm /var/www/html/index.html     # remove default page
sudo nano /var/www/html/index.html   # create your page

# Or copy files
sudo cp -r /home/ubuntu/mysite/* /var/www/html/

# 6. Set correct permissions
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

### Security group needed

```
Port 80   TCP   0.0.0.0/0   HTTP — must be open
Port 443  TCP   0.0.0.0/0   HTTPS (if using SSL)
Port 22   TCP   My IP       SSH
```

### Apache useful commands

```bash
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl reload apache2        # reload config without downtime
sudo systemctl status apache2

# Config file
sudo nano /etc/apache2/apache2.conf

# Virtual host config
sudo nano /etc/apache2/sites-available/000-default.conf

# Logs
sudo tail -f /var/log/apache2/access.log
sudo tail -f /var/log/apache2/error.log
```

### Apache virtual host — serve multiple sites

```apache
<VirtualHost *:80>
    ServerName mysite.com
    DocumentRoot /var/www/mysite
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

---

## AWS Load Balancing (ALB)

### Types of load balancers

|Type|Use case|
|---|---|
|ALB (Application)|HTTP/HTTPS — routes by path, host, headers|
|NLB (Network)|TCP/UDP — extreme performance, static IP|
|CLB (Classic)|Legacy — avoid for new setups|

ALB is what you use for web apps.

### Key components

|Term|Description|
|---|---|
|Load balancer|Entry point — receives traffic and distributes|
|Listener|Rules on a port (e.g. port 80 HTTP)|
|Target group|Pool of EC2 instances that receive traffic|
|Health check|ALB pings instances — removes unhealthy ones automatically|

### Creating an ALB

```
EC2 → Load Balancers → Create load balancer → Application Load Balancer

Name: my-alb
Scheme: Internet-facing
IP type: IPv4
VPC: select VPC
Subnets: select at least 2 public subnets in different AZs

Security group: allow port 80 and 443 inbound

Listener: HTTP port 80 → forward to target group

Target group:
  Type: Instances
  Protocol: HTTP
  Port: 80
  Health check path: /
  → Register targets: select your EC2 instances

→ Create load balancer
```

### After creation

```
DNS name: my-alb-123456789.ap-south-1.elb.amazonaws.com
Use this instead of individual EC2 IPs
Point your domain CNAME to this DNS name
```

### Health checks

```
Protocol: HTTP
Path: /                     # ALB hits this URL on each instance
Healthy threshold: 2        # 2 consecutive successes = healthy
Unhealthy threshold: 3      # 3 consecutive failures = removed from rotation
Timeout: 5 seconds
Interval: 30 seconds
```

---

## Connectivity checklist for FAT

```
Can't SSH?
  → Port 22 open in security group? Source = My IP
  → chmod 400 mykey.pem done?
  → Correct username? (ubuntu for Ubuntu)
  → Instance running?

Can't reach website?
  → Port 80 open in security group? Source = 0.0.0.0/0
  → Apache running? sudo systemctl status apache2
  → Public IP correct?
  → Using http:// not https:// ?

Volume not showing?
  → Same AZ as instance?
  → lsblk to confirm attached
  → Formatted and mounted?
  → /etc/fstab for persistence?
```