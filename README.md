# WordPress Docker Deployment with Ansible

This project automates the deployment of a WordPress application stack using **Ansible** and **Docker Compose**. It provisions multiple servers and sets up a complete web application environment with MariaDB, WordPress, Nginx, and phpMyAdmin.

## 🚀 What is Ansible?

**Ansible** is an open-source automation tool that simplifies IT tasks like:
- Configuration management
- Application deployment  
- Infrastructure provisioning
- Orchestration

### Key Features:
- **Agentless**: No software installation required on target machines
- **Idempotent**: Safe to run multiple times without side effects
- **Human-readable**: Uses YAML syntax for easy understanding
- **Push-based**: Control machine pushes configurations to targets

## 📋 Core Ansible Concepts

### 🏠 Inventory (`hosts.ini`)
The **inventory** is a file that defines which servers Ansible will manage. It contains:
- Server IP addresses or hostnames
- Connection details (users, SSH keys, ports)
- Group classifications

**Example from this project:**
```ini
162.243.187.168   ansible_user=root
157.245.8.51      ansible_user=root
```

### 📚 Playbooks (`playbook.yaml`)
A **playbook** is a YAML file containing a series of tasks to execute on target hosts. It defines:
- Which hosts to target
- What tasks to run
- In what order to execute them

**Our main playbook includes:**
- System setup and package installation
- Docker installation
- Project file deployment
- Service configuration via roles

### 🎭 Roles (`roles/` directory)
**Roles** are reusable units of automation that organize tasks, variables, and files. Each role handles a specific component:

- `mariadb/` - Database server setup
- `wordpress/` - WordPress application deployment  
- `nginx/` - Web server and reverse proxy
- `phpmyadmin/` - Database management interface

### 📖 Tasks (`playbooks/` directory)
**Tasks** are individual units of work that Ansible executes:

- `system-setup.yaml` - Updates packages and installs dependencies
- `docker-install.yaml` - Installs and configures Docker
- `setup.yaml` - Creates necessary directories
- `copy-project.yaml` - Transfers project files to servers

## 🏗️ Project Architecture

```
┌─────────────────┐    ┌─────────────────┐
│   Ansible       │───▶│  Target Server  │
│   Controller    │    │  (162.x.x.x)    │
└─────────────────┘    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │   Docker Compose    │
                    │                     │
                    │  ┌─────┐ ┌────────┐ │
                    │  │Nginx│ │WordPress│ │
                    │  └─────┘ └────────┘ │
                    │  ┌──────────────────┐ │
                    │  │    MariaDB       │ │
                    │  └──────────────────┘ │
                    │  ┌─────────────────┐ │
                    │  │   phpMyAdmin    │ │
                    │  └─────────────────┘ │
                    └─────────────────────┘
```

## 🚀 Getting Started

### Prerequisites
- Ansible installed on control machine
- SSH access to target servers
- Servers running Ubuntu/Debian

### Usage

1. **Update inventory**: Edit `hosts.ini` with your server details
   ```ini
   your.server.ip   ansible_user=your_username
   ```

2. **Run the playbook**: 
   ```bash
   ansible-playbook -i hosts.ini playbook.yaml
   ```

3. **Access your application**:
   - WordPress: `https://your-server-ip`
   - phpMyAdmin: `https://your-server-ip:8080`

## 📁 Project Structure

```
├── hosts.ini              # Server inventory
├── playbook.yaml          # Main orchestration playbook
├── playbooks/             # Individual task files
│   ├── system-setup.yaml  # System preparation
│   ├── docker-install.yaml# Docker installation
│   ├── setup.yaml         # Directory creation
│   └── copy-project.yaml  # File deployment
├── roles/                 # Service-specific configurations
│   ├── mariadb/          # Database setup
│   ├── wordpress/        # WordPress deployment
│   ├── nginx/            # Web server config
│   └── phpmyadmin/       # DB management interface
└── inception/            # Docker application files
    └── srcs/
        ├── docker-compose.yml
        └── requirements/  # Service Dockerfiles & configs
```

## 🔧 Customization

- **Add servers**: Update `hosts.ini` with additional IPs
- **Modify services**: Edit role tasks in `roles/*/tasks/main.yml`
- **Change configurations**: Update files in `inception/srcs/requirements/`
- **Add tasks**: Create new playbooks in `playbooks/` directory

## 🎯 Benefits of This Approach

- **Consistency**: Identical deployments across multiple servers
- **Scalability**: Easy to add more servers to inventory
- **Maintainability**: Organized code structure with roles
- **Repeatability**: Can redeploy or update with single command
- **Version Control**: Entire infrastructure as code

---

*This project demonstrates Infrastructure as Code (IaC) principles using Ansible for automated, reliable, and scalable deployments.*