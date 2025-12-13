*This project has been created as part of the 42 curriculum by **yikoubaz**.*

---

# Born2BeRoot

## Description

**Born2BeRoot** is a foundational system administration project focused on **virtualization** and **Linux server management**.

The objective is to help you **discover and understand the world of system administration** by building and configuring your own server inside a **Virtual Machine (VM)**.

In simple terms, this project teaches you how to:

* Run **multiple operating systems** on a **single physical computer**
* Configure a Linux system as a **secure and functional server**
* Understand the core responsibilities of a **system administrator**

All of this is achieved **without buying additional hardware**. Virtualization makes it possible to simulate an entire machine (CPU, memory, disk, network) inside your existing computer.

---

## Project Goals

Through this project, you will learn how to:

* Understand virtualization concepts and tools
* Install and configure a Linux operating system (Debian or Rocky Linux)
* Manage users, groups, and permissions
* Secure a system using best practices
* Configure essential services (SSH, firewall, sudo, etc.)
* Apply system hardening concepts
* Think like a system administrator

---

## Instructions

> **Nothing to clone here.**

This repository serves as **documentation and learning material** related to the Born2BeRoot project. The actual work is performed inside a **Virtual Machine**, not in source code.

You are expected to:

1. Create a Virtual Machine using a hypervisor (VirtualBox or UTM)
2. Install the required Linux distribution
3. Configure the system according to the project specifications
4. Understand and explain each configuration choice during evaluation

---

## Important Concepts & Resources

To go deeper into this amazing world, you must **learn and understand several key concepts**. Below are essential topics, explanations, and learning resources.

---

### 1. What is a Virtual Machine (VM)?

```txt
A Virtual Machine (VM) is a software-based computer that runs inside a physical machine.
It has its own CPU, memory, storage, and operating system, but it shares the physical
hardware with the host machine.
```

A VM allows you to run an operating system **as if it were a real computer**, while being completely isolated from your main system.

**Resources:**

* [https://www.redhat.com/en/topics/virtualization/what-is-a-virtual-machine](https://www.redhat.com/en/topics/virtualization/what-is-a-virtual-machine)
* [https://www.vmware.com/topics/glossary/content/virtual-machine.html](https://www.vmware.com/topics/glossary/content/virtual-machine.html)

---

### 2. What is Virtualization?

```txt
Virtualization is the process of creating virtual versions of computing resources
such as servers, operating systems, storage, or networks.
```

Virtualization enables:

* Better hardware utilization
* Isolation between systems
* Safe testing environments
* Cost reduction

**Resources:**

* [https://www.redhat.com/en/topics/virtualization](https://www.redhat.com/en/topics/virtualization)
* [https://www.ibm.com/topics/virtualization](https://www.ibm.com/topics/virtualization)

---

### 3. What is a Hypervisor?

```txt
A hypervisor is a software layer that creates and manages virtual machines
by allocating physical hardware resources to them.
```

There are two main types:

* **Type 1 (Bare-metal):** Runs directly on hardware
* **Type 2 (Hosted):** Runs on top of an existing OS (e.g., VirtualBox)

**Resources:**

* [https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor](https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor)
* [https://www.techtarget.com/searchitoperations/definition/hypervisor](https://www.techtarget.com/searchitoperations/definition/hypervisor)

---

### 4. What is a Server?

```txt
A server is a computer system that provides services, resources, or data to other
computers (clients) over a network.
```

In this project, your VM acts as a **Linux server**, providing services such as:

* Secure remote access (SSH)
* User management
* System monitoring

**Resources:**

* [https://www.cloudflare.com/learning/serverless/what-is-a-server/](https://www.cloudflare.com/learning/serverless/what-is-a-server/)
* [https://www.redhat.com/en/topics/linux/what-is-a-linux-server](https://www.redhat.com/en/topics/linux/what-is-a-linux-server)

---

### 5. What is SSH?

```txt
SSH (Secure Shell) is a protocol used to securely connect to a remote machine
over a network.
```

SSH is essential for server administration and allows you to manage your VM without a graphical interface.

**Resources:**

* [https://www.ssh.com/academy/ssh](https://www.ssh.com/academy/ssh)
* [https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys)

---

### 6. What is a Firewall?

```txt
A firewall is a security system that controls incoming and outgoing network traffic
based on predefined rules.
```

Firewalls help protect your server from unauthorized access.

**Resources:**

* [https://www.redhat.com/en/topics/security/what-is-a-firewall](https://www.redhat.com/en/topics/security/what-is-a-firewall)
* [https://help.ubuntu.com/community/UFW](https://help.ubuntu.com/community/UFW)

---

## Conclusion

**Born2BeRoot** is not just about following instructions — it is about **understanding**.

If you can:

* Explain what you configured
* Justify your security choices
* Understand how your system works

Then you are truly learning system administration.

---

Good luck, and welcome to the world of **servers, security, and system administration
