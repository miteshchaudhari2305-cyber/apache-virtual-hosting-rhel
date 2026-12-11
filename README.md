# Apache Virtual Hosting on RHEL Linux

## Project Overview
This project demonstrates the installation, configuration, and implementation of Apache Name-Based Virtual Hosting on Red Hat Enterprise Linux (RHEL).

Two independent websites are hosted on a single RHEL server using one IP address. Apache identifies the requested website using the hostname provided by the client.

## Technologies Used
- Red Hat Enterprise Linux (RHEL)
- Apache HTTP Server (httpd)
- HTML
- TCP/IP and HTTP
- Oracle VirtualBox
- Git and GitHub

## Project Architecture

**Server:** RHEL Linux

**Web Server:** Apache HTTP Server

**Hosting Method:** Name-Based Virtual Hosting

**Websites:**
- site1.local
- site2.local

**Network Configuration:** Dynamic server IP address (DHCP or assigned network IP).

Both websites use the same server IP address. The IP address may change depending on the network configuration.

## Directory Structure

```text
apache-project/
├── Config/
│   └── virtual-hosts.conf
├── HTML/
│   ├── website1/
│   │   └── index.html
│   └── website2/
│       └── index.html
├── Commands/
├── Screenshots/
└── README.md
```

## Configuration and Implementation

### 1. Apache Installation

```bash
sudo dnf install httpd -y
```

### 2. Start Apache Service

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

### 3. Website Directories

```text
/var/www/site1/
/var/www/site2/
```

Each directory contains its own independent index.html file.

### 4. Virtual Host Configuration

Configuration file:

```text
/etc/httpd/conf.d/virtual-hosts.conf
```

Apache Virtual Hosts use the ServerName directive to identify the requested website.

### 5. Client-Side Hostname Resolution

To access the websites using custom hostnames, configure the client machine's hosts file.

**Windows hosts file location:**

```text
C:\Windows\System32\drivers\etc\hosts
```

Add the following entries, replacing the placeholder with the current RHEL server IP:

```text
<RHEL_SERVER_IP> site1.local
<RHEL_SERVER_IP> site2.local
```

**Important:** Update the hosts file whenever the RHEL server IP changes.

## Testing

Access the websites from a client browser:

- http://site1.local
- http://site2.local

Both websites should display their respective welcome pages.

## Key Learning Outcomes

- Apache installation and configuration.
- Name-Based Virtual Hosting.
- Hosting multiple websites on a single IP address.
- Linux file and directory management.
- Network configuration and hostname resolution.
- Apache service management and troubleshooting.
- Git and GitHub version control.

## Future Improvements

- Configure HTTPS using SSL/TLS.
- Host additional websites.
- Implement DNS-based hostname resolution.
- Configure access and error log monitoring.
- Implement static IP configuration for server stability.

## Author
B.Tech Student | Aspiring Linux & Cloud Engineer

## Project Status
Completed
