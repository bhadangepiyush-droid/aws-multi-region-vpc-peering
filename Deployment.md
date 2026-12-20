# AWS Multi-Region Portfolio Infrastructure

**VPC · EC2 · Nginx · MariaDB · Cross-Region VPC Peering**

A secure multi-region AWS deployment built for the *AWS Practical Assessment – VPC, EC2, Database & VPC Peering*.

A portfolio website runs on a public **Nginx** server in **N. Virginia**. A **MariaDB** database runs on a private server in the same VPC. A second VPC in **Mumbai** holds a private server, and the two VPCs are connected through **cross-region VPC peering**.

---

## Table of Contents

1. [Architecture](#architecture)
2. [Part 1 – VPC and Networking (Virginia)](#part-1--vpc-and-networking-virginia)
3. [Part 2 – EC2 Deployment](#part-2--ec2-deployment)
4. [Part 3 – Portfolio Website (Nginx)](#part-3--portfolio-website-nginx)
5. [Part 4 – Database Configuration (MariaDB)](#part-4--database-configuration-mariadb)
6. [Part 5 – Second VPC in Mumbai](#part-5--second-vpc-in-mumbai)
7. [Part 6 – Cross-Region VPC Peering](#part-6--cross-region-vpc-peering)
8. [Verification Checklist](#verification-checklist)
9. [Challenges Faced](#challenges-faced)
10. [Security Notes and Cleanup](#security-notes-and-cleanup)

---

## Architecture

```mermaid
flowchart LR
    Internet(("Internet"))

    subgraph VA["us-east-1 · Portfolio-VPC-Virginia · 10.0.0.0/24"]
        IGW["Internet Gateway<br/>my-gateway"]
        subgraph PUB["Public Subnet · 10.0.0.0/28 · us-east-1a"]
            WEB["Public-Server<br/>Nginx · 10.0.0.6"]
            NAT["NAT Gateway<br/>My-Nat"]
        end
        subgraph PRIV["Private Subnet · 10.0.0.16/28 · us-east-1b"]
            DB["DB-Server<br/>MariaDB · 10.0.0.21"]
        end
    end

    subgraph MU["ap-south-1 · Portfolio-VPC-Mumbai · 10.1.0.0/16"]
        subgraph MPRIV["Private Subnet · 10.1.1.0/24 · ap-south-1a"]
            MSRV["Mumbai-Private-Server<br/>10.1.1.250"]
        end
    end

    Internet <--> IGW
    IGW <--> WEB
    WEB -- "SSH hop" --> DB
    DB -- "outbound only" --> NAT
    NAT --> IGW
    DB <== "VPC Peering<br/>(cross-region)" ==> MSRV
```

| Region | VPC | VPC CIDR | Subnet | Subnet CIDR | AZ |
|---|---|---|---|---|---|
| N. Virginia (`us-east-1`) | Portfolio-VPC-Virginia | `10.0.0.0/24` | Public Subnet | `10.0.0.0/28` | us-east-1a |
| N. Virginia (`us-east-1`) | Portfolio-VPC-Virginia | `10.0.0.0/24` | Private Subnet | `10.0.0.16/28` | us-east-1b |
| Mumbai (`ap-south-1`) | Portfolio-VPC-Mumbai | `10.1.0.0/16` | Private Subnet | `10.1.1.0/24` | ap-south-1a |

> The two VPC CIDRs must **not overlap**. That is why Mumbai uses `10.1.0.0/16` while Virginia uses `10.0.0.0/24`.

### Resources

| Resource | Details |
|---|---|
| Public-Server | `t3.micro`, Amazon Linux 2023, public subnet, auto-assign public IP **enabled** |
| DB-Server | `t3.micro`, Amazon Linux 2023, private subnet, auto-assign public IP **disabled** |
| Mumbai-Private-Server | `t3.micro`, private subnet in Mumbai, no public IP |
| Key pair | `demo.pem` |
| Internet Gateway | `my-gateway`, attached to the Virginia VPC |
| NAT Gateway | `My-Nat`, zonal, placed in the public subnet with an Elastic IP |
| Peering connection | `Communication` (Virginia requester, Mumbai accepter) |

---

## Part 1 – VPC and Networking (Virginia)

**Region:** US East (N. Virginia)

### Steps

1. **VPC → Create VPC**
   - Name: `Portfolio-VPC-Virginia`
   - IPv4 CIDR: `10.0.0.0/24`
   - Tenancy: Default
2. **Subnets → Create subnet** (select the VPC)
   - `Public Subnet`: `10.0.0.0/28`, `us-east-1a`
   - `Private Subnet`: `10.0.0.16/28`, `us-east-1b`
3. **Internet gateways → Create** `my-gateway`, then **Attach to a VPC** and select the Virginia VPC.
4. **NAT gateways → Create** `My-Nat`
   - Availability mode: Zonal
   - Subnet: **Public Subnet**
   - Allocate an Elastic IP
5. **Route tables**
   - `Public Route`: add `0.0.0.0/0` → **Internet Gateway**, then associate the **Public Subnet**.
   - `Private Route`: add `0.0.0.0/0` → **NAT Gateway**, then associate the **Private Subnet**.

**Result:**
- The public subnet reaches the internet directly through the IGW.
- The private subnet has outbound-only access through the NAT Gateway (used for package installs) and cannot be reached from the internet.

### Screenshots

![VPC – Virginia](images/screenshots/01-vpc-virginia.png)
*Portfolio VPC in us-east-1*

![Subnets – Virginia](images/screenshots/02-subnets-virginia.png)
*Public and Private subnets*

![Internet Gateway](images/screenshots/03-internet-gateway.png)
*Internet gateway `my-gateway` attached to the VPC*

![NAT Gateway](images/screenshots/04-nat-gateway.png)
*NAT gateway `My-Nat` (captured while still in the Pending state)*

![Route tables – Virginia](images/screenshots/05-route-tables-virginia.png)
*Public Route and Private Route tables with their subnet associations*

---

## Part 2 – EC2 Deployment

| Instance | Subnet | Public IP | Type | AMI | Key pair |
|---|---|---|---|---|---|
| Public-Server | Public Subnet | Auto-assign **enabled** | t3.micro | Amazon Linux 2023 | `demo.pem` |
| DB-Server | Private Subnet | Auto-assign **disabled** | t3.micro | Amazon Linux 2023 | `demo.pem` |

### Verification

- **Public instance is reachable over SSH.** From a local terminal:

  ```bash
  ssh -i "demo.pem" ec2-user@<PUBLIC-IP>
  ```

- **The private instance is not directly reachable from the internet.** It has no public IPv4 address (the Public IPv4 column shows `-`), so it can only be reached by hopping through the Public-Server.

### Screenshots

![EC2 instances – Virginia](images/screenshots/06-ec2-instances-virginia.png)
*Public-server (public IP assigned) and DB-Server (no public IP)*

![SSH into the public server](images/screenshots/07-ssh-public-server.png)
*SSH session on the Public-Server*

> 📸 **TODO – Security Groups:** add a screenshot of the inbound rules for the Public-Server and DB-Server security groups.

---

## Part 3 – Portfolio Website (Nginx)

On the **Public-Server**:

```bash
sudo dnf update
sudo dnf install nginx -y
cd /usr/share/nginx/html
sudo nano index.html          # paste the portfolio HTML
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

The site is then available at `http://<PUBLIC-IP>`.

### Screenshots

![Install nginx](images/screenshots/08-nginx-install.png)
*Installing Nginx with `dnf`*

![Nginx web root](images/screenshots/09-nginx-web-root.png)
*Web root at `/usr/share/nginx/html`*

![Editing index.html](images/screenshots/10-index-html-nano.png)
*Editing `index.html` with nano*

![Nginx status](images/screenshots/11-nginx-status.png)
*Nginx enabled and `active (running)`*

![Portfolio website](images/screenshots/12-portfolio-website.png)
*Portfolio website served from the public IP*

---

## Part 4 – Database Configuration (MariaDB)

The DB-Server has no public IP, so access goes through the Public-Server (a jump host).

### 1. Copy the key to the Public-Server (from the local machine)

```bash
cd Downloads
scp -i "demo.pem" demo.pem ec2-user@<PUBLIC-IP>:.
```

### 2. SSH from the Public-Server to the DB-Server

```bash
ls                                        # confirm demo.pem is present
ssh -i "demo.pem" ec2-user@10.0.0.21
```

### 3. Install and start MariaDB (on the DB-Server)

```bash
sudo dnf update
sudo dnf install mariadb105-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb
sudo mariadb
```

> The install works from a private subnet because of the NAT Gateway.

### 4. Create the database, table and records

```sql
CREATE DATABASE Portfolio_db;
SHOW DATABASES;
USE Portfolio_db;

CREATE TABLE users (
    id INT PRIMARY KEY,
    username VARCHAR(100),
    email VARCHAR(150),
    Phone_number VARCHAR(20)
);

SHOW TABLES;

INSERT INTO users (id, username, email, phone_number) VALUES
(1, 'Rahul', 'rahul@gmail.com', '9876543210'),
(2, 'Amit',  'amit@gmail.com',  '9876543211'),
(3, 'Priya', 'priya@gmail.com', '9876543212');

SELECT * FROM users;
```

### Screenshots

![scp key copy](images/screenshots/13-scp-key-copy.png)
*Copying `demo.pem` to the Public-Server with `scp`*

![Key on public server](images/screenshots/14-key-on-public-server.png)
*`demo.pem` present on the Public-Server*

![SSH to DB-Server](images/screenshots/15-ssh-to-db-server.png)
*SSH hop from the Public-Server to the DB-Server (`10.0.0.21`)*

![MariaDB install](images/screenshots/16-mariadb-install.png)
*Installing `mariadb105-server`*

![Database creation](images/screenshots/17-create-database.png)
*`Portfolio_db` created*

![Table creation](images/screenshots/18-create-table.png)
*`users` table created*

![Inserted records](images/screenshots/19-insert-records.png)
*Records inserted and verified with `SELECT`*

---

## Part 5 – Second VPC in Mumbai

**Region:** Asia Pacific (Mumbai)

### Steps

1. **VPC → Create VPC**: `Portfolio-VPC-Mumbai`, IPv4 CIDR `10.1.0.0/16`
2. **Subnets → Create subnet**: `Private Subnet`, `10.1.1.0/24`, `ap-south-1a`
3. **EC2 → Launch instance**: `Mumbai-Private-Server` in the private subnet (`t3.micro`, no public IP)

### Screenshots

![VPC – Mumbai](images/screenshots/20-vpc-mumbai.png)
*Mumbai VPC*

![Subnet – Mumbai](images/screenshots/21-subnet-mumbai.png)
*Mumbai private subnet created successfully*

![EC2 – Mumbai](images/screenshots/23-ec2-mumbai.png)
*Private EC2 instance running in Mumbai*

---

## Part 6 – Cross-Region VPC Peering

### Steps

1. **Create the peering connection** in Virginia (**VPC → Peering connections → Create**):
   - Name: `Communication`
   - Requester VPC: the Virginia VPC
   - Account: My account, Region: **Another Region → Asia Pacific (Mumbai)**
   - Accepter VPC ID: paste the Mumbai VPC ID
2. **Accept the request** in Mumbai: **Peering connections → select it → Actions → Accept request**.
3. **Update the route tables** (both sides must route to each other):

   | Region | Route table | Destination | Target |
   |---|---|---|---|
   | Virginia | Private Route | `10.1.0.0/16` (Mumbai VPC) | Peering connection |
   | Mumbai | Private Route | `10.0.0.0/24` (Virginia VPC) | Peering connection |

4. **Configure the security groups** so ICMP (ping) is allowed from the peer VPC's CIDR on both instances.
5. **Test connectivity** from the DB-Server:

   ```bash
   ping 10.1.1.250
   ```

   Result: replies from the Mumbai private instance with about 184 ms round-trip latency, which is typical for Virginia ↔ Mumbai traffic.

### Screenshots

![Peering – Mumbai side](images/screenshots/24-peering-mumbai-side.png)
*Peering connection `Communication` – Active (Mumbai console)*

![Peering – Virginia side](images/screenshots/25-peering-virginia-side.png)
*Peering connection `Communication` – Active (Virginia console)*

![Mumbai route table](images/screenshots/22-route-table-mumbai.png)
*Mumbai private route table*

![Ping test](images/screenshots/26-ping-test.png)
*Successful ping from the Virginia DB-Server to the Mumbai private server*

> 📸 **TODO – Reverse direction:** add a ping from the Mumbai private server back to the Virginia DB-Server (`ping 10.0.0.21`), since the assessment expects both directions.

---

## Verification Checklist

| Requirement | Status |
|---|---|
| VPC, subnets, IGW, route tables, associations | ✅ |
| Public subnet has internet access; private subnet has no direct internet access | ✅ |
| Public-Server reachable by SSH | ✅ |
| DB-Server not reachable from the internet (no public IP) | ✅ |
| Portfolio website reachable at `http://<PUBLIC-IP>` | ✅ |
| MariaDB installed, database and `users` table created, 3+ records inserted | ✅ |
| Mumbai VPC, private subnet, private EC2 | ✅ |
| Cross-region peering Active and routes updated | ✅ |
| Ping Virginia → Mumbai | ✅ |
| Ping Mumbai → Virginia | ⬜ screenshot needed |
| Security Groups screenshot | ⬜ screenshot needed |

---

## Challenges Faced

| Problem | Cause | Fix |
|---|---|---|
| `ERROR 1364: Field 'id' doesn't have a default value` | `id` was `INT PRIMARY KEY` without `AUTO_INCREMENT`, and the insert omitted `id` | Supply `id` explicitly, or declare it `AUTO_INCREMENT` |
| `ERROR 1136: Column count doesn't match value count` | 3 columns listed but 4 values given | Include `id` in the column list |
| `ERROR 1050: Table 'users' already exists` | Re-ran `CREATE TABLE` for an existing table | Drop or alter the table; an `AUTO_INCREMENT` variant was created as `users1` while experimenting |
| `ERROR 1064` on `select * from users` | The first statement had no `;`, so the client treated the next line as a continuation | End every statement with `;` |
| Cannot SSH straight to the DB-Server | It has no public IP, by design | Copy the key to the Public-Server with `scp`, then SSH from there |
| Installing MariaDB on a private instance | The private subnet has no direct internet access | Route `0.0.0.0/0` through the NAT Gateway (it shows *Pending* for a few minutes after creation) |
| Cross-region peering did not carry traffic at first | The request must be accepted in the accepter's region, and both route tables need a route to the other CIDR | Accept the request in Mumbai and add routes on both sides |

---

## Security Notes and Cleanup

- **Key handling:** `demo.pem` was copied onto the Public-Server only for this lab. For real setups use SSH agent forwarding (`ssh -A`), `ProxyJump`, or **AWS Systems Manager Session Manager**. Delete the copied key from the server when done, and run `chmod 400 demo.pem` instead of using `sudo ssh`.
- **Never commit key files.** Add `*.pem` to `.gitignore`.
- **Least privilege:** open SSH only to the addresses that need it, and open ICMP only to the peer VPC's CIDR, not `0.0.0.0/0`.
- **Redact before publishing:** console screenshots can show the AWS account ID and public IPs.
- **Cost:** NAT Gateways (hourly plus data) and inter-region data transfer are billed.

**Cleanup order:** terminate the EC2 instances → delete the peering connection → delete the NAT Gateway and release its Elastic IP → detach and delete the Internet Gateway → delete the subnets and route tables → delete the VPCs (both regions).

---

## Author

**Piyush Bhadange**
GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid) · LinkedIn: [piyush-bhadange](https://www.linkedin.com/in/piyush-bhadange-a8a01328b)