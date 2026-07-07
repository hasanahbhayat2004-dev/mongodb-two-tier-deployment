# Week 5 - MongoDB Two-Tier Deployment

## Objective

Provision a MongoDB database on a separate AWS EC2 instance using a Bash User Data script.

The aim is to automate the installation of MongoDB so that every new Ubuntu 24.04 EC2 instance is automatically configured during launch.

This forms the database tier of a two-tier Tic Tac Toe application.

---

## Technologies Used

- AWS EC2
- Ubuntu 24.04 LTS
- Bash
- AWS User Data
- MongoDB 8.2.5
- SSH
- Git
- GitHub

## Step 1- Launch Database Server

A new ubuntu 24.04 EC2 instance was launched to act as a dedicated MongoDB database server.
Configuration:
- name: mongodb-db
- os: Ubuntu server 24.04
- instance type: t3 micro
- key pair: existing ssh key

## Step 2- Configure Network

A dedicated securty group creatd for database server. Initially only ssh acess permitted from my IP address (server cannot be securely configured and tested). The MongoDB port will be configured later to allow communication from the application server only.

## Step 3 - User Data Automation

A Bash provisioning script was added to the EC2 User Data section.

This script automatically:

- Updates Ubuntu packages
- Adds the MongoDB GPG key
- Configures the MongoDB repository
- Installs MongoDB 8.2.5
- Starts the MongoDB service
- Enables MongoDB to start automatically after future reboots

Using User Data means the server is configured automatically during its first boot without requiring manual installation.

## Step 4 - Launch the Database Server

After configuring the EC2 instance and adding the MongoDB User Data script, the instance was launched.

AWS automatically executed the Bash script during the first boot, removing the need to manually install MongoDB.

This approach is known as **infrastructure automation**, where a server is provisioned automatically when it is created.

### Benefits

- Consistent server configuration
- Faster deployments
- Reduced manual errors
- Repeatable infrastructure

## Step 5 - Verify the MongoDB Installation

After the instance finished launching, I connected to it using SSH to verify that the User Data script had executed successfully.

The following checks were performed:

- MongoDB service status
- MongoDB startup configuration

## Step 6 - Connect to the EC2 Instance

The MongoDB server was accessed remotely using SSH.

Initially the connection failed because an incorrect private key was used. After identifying the correct `.pem` file associated with the EC2 key pair, a successful SSH connection could be established.

This highlighted the importance of matching the EC2 key pair with the correct private key stored locally.
## Troubleshooting

After the initial deployment, the MongoDB service did not remain running.

The service entered a failed state, so the MongoDB logs were inspected using `journalctl` to identify the cause before continuing with the deployment.
### Resolution

The EC2 instance was relaunched using the correct operating system:

- Ubuntu Server 24.04 LTS (Noble)
- Canonical AMI
- x86_64 architecture

This matched the operating system that the MongoDB provisioning script had been tested against.

## Step 7 - Verify MongoDB

After the EC2 instance completed provisioning, the MongoDB service was verified.

### Commands Used

```bash
sudo systemctl status mongod
```

Result:

- MongoDB service was **active (running)**.

```bash
systemctl is-enabled mongod
```

Result:

- MongoDB was **enabled**, meaning it will automatically start whenever the EC2 instance reboots.

### Evidence

![mongodb-enabled](<Screenshot 2026-07-07 at 01.04.18.png>)

## Conclusion

A dedicated MongoDB EC2 instance was successfully provisioned using AWS User Data.

The provisioning process automated the installation of MongoDB 8.2.5, started the database service, and enabled it to start automatically on future reboots.

This database server now forms the second tier of the Tic Tac Toe application architecture and is ready to be connected to the application server in the next stage of the project.