# 🐧 Interview Ready Linux Cheatsheet

A quick Linux & DevOps revision guide with examples and real-world use cases.

---

# 📌 System Information Commands

## uname

### Purpose

Displays operating system information.

### Command

```bash
uname
```

### Example Output

```text
Linux
```

### Use Case

Check whether the server is Linux or macOS (Darwin).

---

## uptime

### Purpose

Shows how long the system has been running.

### Command

```bash
uptime
```

### Example Output

```text
10:30:00 up 5 days, 2 users, load average: 0.25, 0.15, 0.10
```

### Use Case

Useful during production troubleshooting and server health checks.

---

## who

### Purpose

Shows currently logged-in users.

### Command

```bash
who
```

### Example Output

```text
ubuntu pts/0
devops pts/1
```

---

## whoami

### Purpose

Shows current logged-in user.

### Command

```bash
whoami
```

### Example Output

```text
ubuntu
```

---

## id

### Purpose

Displays User ID (UID) and Group ID (GID).

### Command

```bash
id
```

### Example Output

```text
uid=1000(ubuntu) gid=1000(ubuntu)
```

---

## which

### Purpose

Finds the location of an executable.

### Command

```bash
which java
```

### Example Output

```text
/usr/bin/java
```

### Use Case

Verify installation path of software.

---

# 💾 Disk Commands

## du

### Purpose

Shows directory size.

### Command

```bash
du -sh logs
```

### Example Output

```text
150M logs
```

### Use Case

Find directories consuming disk space.

---

## lsblk

### Purpose

Lists available storage devices.

### Command

```bash
lsblk
```

### Example Output

```text
xvda
xvdf
xvdg
```

### Use Case

Verify attached AWS EBS volumes.

---

# 🔐 SSH Commands

## ssh-keygen

### Purpose

Generate SSH key pair.

### Command

```bash
ssh-keygen
```

### Generated Files

```text
id_rsa
id_rsa.pub
```

### Use Case

Passwordless authentication to Linux servers.

---

# ⚙️ Process Management

## fuser

### Purpose

Shows which process is using a file or port.

### Command

```bash
fuser app.log
```

### Use Case

Identify processes locking files.

---

## vmstat

### Purpose

Displays CPU, memory, and I/O statistics.

### Command

```bash
vmstat
```

### Use Case

Performance troubleshooting.

---

# 👤 User Management

## su

### Purpose

Switch user.

### Command

```bash
su - devuser
```

### Use Case

Login as another user without logging out.

---

## exit

### Purpose

Return to previous shell/session.

### Command

```bash
exit
```

---

# 📦 Package Managers

## Ubuntu

```bash
sudo apt install nginx
```

## CentOS

```bash
sudo yum install nginx
```

## Fedora

```bash
sudo dnf install nginx
```

---

# 🔑 Permission Commands

## umask

### Purpose

Shows default permissions.

### Command

```bash
umask
```

### Example Output

```text
0022
```

---

# 🗜️ Compression Commands

## zip

### Compress Files

```bash
zip -r backup.zip project/
```

---

## unzip

### Extract Files

```bash
unzip backup.zip
```

---

# 🌐 Networking Commands

## netstat

### Purpose

Shows active network connections.

### Command

```bash
netstat -tulpn
```

### Use Case

Identify which process is using a port.

---

## ifconfig

### Purpose

Displays network interfaces.

### Command

```bash
ifconfig
```

---

## traceroute

### Purpose

Shows route packets take to destination.

### Command

```bash
traceroute google.com
```

---

## tracepath

### Purpose

Shows route and latency.

### Command

```bash
tracepath google.com
```

---

## mtr

### Purpose

Combination of ping and traceroute.

### Command

```bash
mtr google.com
```

---

## telnet

### Purpose

Test connectivity to a port.

### Command

```bash
telnet google.com 80
```

### Use Case

Verify port accessibility.

---

## hostname

### Purpose

Displays system hostname.

### Command

```bash
hostname
```

---

## dig

### Purpose

DNS lookup tool.

### Command

```bash
dig google.com
```

### Use Case

Find domain IP address.

---

## whois

### Purpose

Displays domain registration information.

### Command

```bash
whois google.com
```

---

## arp

### Purpose

Displays MAC address mappings.

### Command

```bash
arp -a
```

---

## iwconfig

### Purpose

Displays wireless network information.

### Command

```bash
iwconfig
```

---

## nmap

### Purpose

Port scanner.

### Command

```bash
nmap 192.168.1.10
```

### Use Case

Security assessment and port discovery.

---

## route

### Purpose

Displays routing table.

### Command

```bash
route -n
```

---

## watch

### Purpose

Runs command repeatedly.

### Command

```bash
watch df -h
```

### Use Case

Monitor disk space continuously.

---

## iptables

### Purpose

View firewall rules.

### Command

```bash
sudo iptables --list-rules
```

---

# ✍️ Vim Commands

| Command | Description |
| ------- | ----------- |
| :w      | Save        |
| :q      | Quit        |
| :wq     | Save & Quit |
| dd      | Delete Line |
| yy      | Copy Line   |
| p       | Paste       |
| u       | Undo        |
| /word   | Search      |

---

# 🖥️ Shell Scripting

## Arithmetic

```bash
echo $((5+3))
```

Output:

```text
8
```

---

## Read User Input

```bash
read -p "Enter Name: " name
```

---

## For Loop

```bash
for i in {1..5}
do
  echo $i
done
```

---

## While Loop

```bash
while [ $i -le 5 ]
do
  echo $i
done
```

---

## Case Statement

```bash
case $choice in
1) date ;;
2) df -h ;;
3) exit ;;
esac
```

---

# ⏰ Cron Jobs

## Edit Cron

```bash
crontab -e
```

## View Cron

```bash
crontab -l
```

## Check Cron Service

```bash
systemctl status crond
```

---

# 💽 LVM Commands

## Create Physical Volume

```bash
pvcreate /dev/xvdf
```

## Create Volume Group

```bash
vgcreate my_vg /dev/xvdf
```

## View Volume Groups

```bash
vgs
```

## Create Logical Volume

```bash
lvcreate -L 10G -n my_lv my_vg
```

## Extend Logical Volume

```bash
lvextend -L +5G /dev/my_vg/my_lv
```

## Mount Volume

```bash
mount /dev/my_vg/my_lv /mnt/storage
```

---

# 🚀 DevOps Top 50 Commands

```text
pwd
ls
ls -l
ls -a
cd
mkdir
touch
cat
head
tail
tail -f
rm
mv
cp
grep
awk
sed
sort
cut
tee
wc
chmod
chown
chgrp
umask
df -h
du -sh
free -h
top
ps
kill
vmstat
ssh
ssh-keygen
scp
rsync
ping
traceroute
dig
nslookup
curl
wget
netstat
ss
systemctl
journalctl
crontab
nohup
zip
unzip
```

---

# 🎯 Interview Tip

For every Linux command, remember:

1. What it does
2. Syntax
3. Real-world example
4. Expected output
5. Production use case

This approach is commonly expected in Linux, DevOps, Cloud, and SRE interviews.
