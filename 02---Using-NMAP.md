02 - **Using NMAP**


Basic Linux commands


List Files and Folders : ls

```
root@metasploit-lab-victim:/# ls
bin   cdrom  dev  home    initrd.img  lost+found  mnt        opt   root  srv  tmp  var
boot  core   etc  initrd  lib         media       nohup.out  proc  sbin  sys  usr  vmlinuz
root@metasploit-lab-victim:/#
```

Check Current Working Directory: pwd

```
root@metasploit-lab-victim:/mnt# pwd
/mnt
```

Change Directory: cd

```
root@metasploit-lab-victim:/# cd mnt/
root@metasploit-lab-victim:/mnt# ls
newdisk
```

Write a file: vim

```
vim test.txt
```



Nmap Target Selection

```
Scan a single IP: nmap 167.99.70.44

Scan a host: nmap www.futurex.ph

```


Nmap Port Selection


```
Scan a single Port: nmap -p 22 167.99.70.44

Scan a range of ports: nmap -p 1-100 167.99.70.44
```



Nmap Port Scan types

```
Scan using TCP connect: nmap -sT 167.99.70.44

Scan using TCP SYN scan (default): nmap -sS 167.99.70.44

Scan UDP ports: nmap -sU -p 123,161,162 167.99.70.44
```


Service and OS Detection

```
Detect OS and Services: nmap -A -p 21 167.99.70.44

Standard service detection: nmap -sV 167.99.70.44

More aggressive Service Detection: nmap -sV --version-intensity 5 167.99.70.44

Lighter banner grabbing detection: nmap -sV --version-intensity 0 167.99.70.44
```



Scenario 1: Answer

```
vagrant@ubuntu-bionic:/opt/metasploit-framework$ nmap -sV -p 21 167.99.70.44
Starting Nmap 7.80SVN ( https://nmap.org ) at 2019-11-08 23:20 UTC
Nmap scan report for 167.99.70.44
Host is up (0.093s latency).

PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 2.3.4
Service Info: OS: Unix
```



