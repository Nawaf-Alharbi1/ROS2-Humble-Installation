# ROS 2 Humble Installation on Ubuntu 22.04

![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)
![ROS](https://img.shields.io/badge/ROS2-Humble-22314E?logo=ros&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-yellow)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Overview

This repository documents the installation process of **ROS 2 Humble Hawksbill** on **Ubuntu 22.04 (Jammy Jellyfish)**.

It includes:

- Installation commands
- Screenshots for each step
- Environment setup
- Installation verification
- Troubleshooting

---

# Prerequisites

- Ubuntu 22.04
- Internet connection
- Terminal access
- sudo privileges

---

# Installation Steps

## 1. Update the System

Update package lists and upgrade installed packages.

```bash
sudo apt update && sudo apt upgrade
```

**Screenshot**

![Upgrade](Downloading%20ROS/upgrade.png)

---

## 2. Install Required Packages

Install the required utilities.

```bash
sudo apt install software-properties-common curl
```

Packages installed:

- curl
- software-properties-common

**Screenshot**

![Install Curl](Downloading%20ROS/install%20curl.png)

---

## 3. Download the ROS Repository Key

Download the official ROS GPG key.

```bash
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
-o /usr/share/keyrings/ros-archive-keyring.gpg
```

Add the ROS 2 Repository

```bash
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu jammy main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

**Screenshot**

![Curl](Downloading%20ROS/curl.png)

---

## 4. Update package lists.

```bash
sudo apt update
```

**Screenshot**

![Update](Downloading%20ROS/update.png)

---

## 5. Install ROS 2 Humble Desktop

Install the desktop version of ROS 2.

```bash
sudo apt install ros-humble-desktop
```

**Screenshot**

![Install ROS](Downloading%20ROS/install%20ros.png)

---

## 6. Configure the Environment

Add the ROS environment setup to `.bashrc`.

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

Apply the changes.

```bash
source ~/.bashrc
```

**Screenshot**

![Setup](Downloading%20ROS/setup%20%26%20source.png)

---

## 7. Verify the Installation

Check that the ROS environment is loaded.

```bash
echo $ROS_DISTRO
```

Expected output:

```text
humble
```

**Screenshot**

![Check Setup](Downloading%20ROS/check%20setup%26source.png)

Verify that ROS packages are installed.

```bash
apt list --installed | grep ros-humble-ros2cli
```

**Screenshot**

![Check Installation](Downloading%20ROS/check%20installation.png)

---

# Troubleshooting

## Problem

After completing the installation, the following command was used:

```bash
ros2 --version
```

It returned an error because the `ros2` command-line tool does not support the `-version` & `--version` option in ROS 2 Humble.

**Screenshot**

![Version Problem](Downloading%20ROS/version%20problem.png)

## Solution

Instead of checking the version using `--version`, the installation was verified by checking the active ROS distribution:

```bash
echo $ROS_DISTRO
```

which returned:

```text
humble
```

Additionally, the installed ROS packages were verified using:

```bash
apt list --installed | grep ros-humble-ros2cli
```

**Screenshot**

![Solution](Downloading%20ROS/solution%20of%20version.png)

---

# Result

ROS 2 Humble was successfully installed and configured on Ubuntu 22.04.

The ROS environment was added to the shell configuration, required packages were installed successfully, and the installation was verified using the ROS environment variable and installed package list.

---

# Technologies

- Ubuntu 22.04
- ROS 2 Humble
- APT Package Manager
- Bash
- Linux Terminal
