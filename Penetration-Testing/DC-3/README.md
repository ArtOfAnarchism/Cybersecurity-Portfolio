# DC-3 — VulnHub Boot2Root

A boot2root lab covering network reconnaissance, Joomla enumeration, credential discovery with an Nmap NSE script, authenticated Joomla exploitation, and Linux kernel privilege escalation.

> **Lab safety:** This walkthrough documents an intentionally vulnerable VulnHub virtual machine in an isolated lab network. Only use these techniques on systems you own or are explicitly authorized to test.

## Lab details

| Item | Details |
|---|---|
| Platform | VulnHub — DC-3 |
| Target | DC-3 virtual machine |
| Target IP during this reproduction | `172.16.0.14` |
| Attacker IP during this reproduction | `172.16.0.2` |
| Main service | HTTP (80) |
| Web server | Apache 2.4.18 (Ubuntu) |
| Web application | Joomla 3.7.0 |
| Credential discovery | Nmap `http-joomla-brute` NSE script |
| Initial access | Metasploit `joomla_comfields_sqli_rce` |
| Privilege escalation | Linux kernel eBPF mapfd doubleput exploit (Exploit-DB 39772) |

## Attack path

1. Discover the DC-3 host on the isolated lab network.
2. Enumerate open ports and identify the web server.
3. Identify Joomla and determine its version (3.7.0).
4. Use Nmap's `http-joomla-brute` script to discover Joomla administrator credentials.
5. Use the discovered credentials to access the Joomla administrator area.
6. Use Metasploit's `joomla_comfields_sqli_rce` module to obtain an initial shell.
7. Enumerate the compromised system and identify its kernel version and architecture.
8. Research and prepare the eBPF mapfd doubleput local privilege-escalation exploit (Exploit-DB 39772).
9. Compile and execute the exploit to obtain root access and read the final flag.

---

## 1. Reconnaissance

### Host discovery

I scanned the isolated lab subnet to identify active hosts:

```bash
sudo nmap -Pn 172.16.0.0/24
```

The scan identified the DC-3 machine at `172.16.0.14`.

![Network discovery](Screenshots/01-network-discovery.png)

### Port and service enumeration

I performed a full TCP port scan with service and version detection:

```bash
sudo nmap -Pn -T5 -A -p- 172.16.0.14
```

The scan identified HTTP on port 80. The web server was Apache 2.4.18 running on Ubuntu.

![Full port enumeration](Screenshots/02-full-port-enumeration.png.png)

## 2. Web application enumeration

### Inspecting the website

I opened the target in a browser and confirmed that an HTTP website was running.

```text
http://172.16.0.14/
```

![Web server](Screenshots/03-web-server.png)

### Directory enumeration

I enumerated the website's directories and files to identify exposed paths and administrative endpoints.

![Directory enumeration](Screenshots/04-directory-enumeration.png.png)

### Identifying Joomla and its version

The website was running Joomla. I checked Joomla-specific resources and version information and identified the installed release as **Joomla 3.7.0**.

The administrator login was available at:

```text
http://172.16.0.14/administrator/
```

### Discovering Joomla credentials with Nmap

I used Nmap's Joomla brute-force NSE script with service/version detection:

```bash
nmap -sV --script http-joomla-brute 172.16.0.14
```

The script identified the Joomla credentials:

| Username | Password |
|---|---|
| `admin` | `snoopy` |

I then used these discovered credentials to log in to the Joomla administrator dashboard.

![Joomla credential discovery](Screenshots/05-vulnerability-identification.png)

## 3. Initial access — Joomla SQL injection to RCE

After discovering the administrator credentials and accessing the Joomla administrator panel, I used the Metasploit module:

```text
exploit/unix/webapp/joomla_comfields_sqli_rce
```

The module targets the Joomla com_fields SQL injection vulnerability and uses it to achieve remote code execution. I configured the module for the DC-3 target and my attacking machine, then launched the exploit.

![Metasploit module configuration](Screenshots/08_msfconsole_exploit.png)

The exploit established an initial session on the target.

![Initial access](Screenshots/06-initial-access.png)

![Successful entry](Screenshots/09-successful-entry.png)

## 4. Local enumeration

After obtaining access, I enumerated the compromised system to identify the current user, operating system, architecture, and kernel version.

The system information showed:

- Linux kernel: `4.4.0-21-generic`
- Architecture: 32-bit (i686)
- Distribution family: Ubuntu

![System information](Screenshots/07_system_information.png)

I investigated the kernel version for known local privilege-escalation vulnerabilities. The research led to **Exploit-DB 39772**, an eBPF mapfd doubleput vulnerability affecting the running kernel.

![Kernel enumeration](Screenshots/11_kernel_enumation.png)

## 5. Privilege escalation — eBPF mapfd doubleput

### Obtaining and preparing the exploit

I located the exploit associated with Exploit-DB 39772, transferred the source to the target, and prepared it for compilation.

![Exploit preparation](Screenshots/12_importing_exploit.png)

### Compiling the exploit

I compiled the exploit on the target so it could run in the machine's environment.

![Exploit compilation](Screenshots/14_compiling.png)

### Executing the exploit

After compilation, I executed the exploit. It successfully elevated the session to root.

![Privilege escalation and final flag](Screenshots/15-privilege-escalation-theflag.png)

## 6. Final result

The final screenshot shows successful privilege escalation and access to the DC-3 final flag.

---

## Findings and remediation

| Finding | Security impact | Defensive measure |
|---|---|---|
| Vulnerable Joomla 3.7.0 installation | The vulnerable com_fields functionality could be abused to achieve SQL injection and remote code execution | Upgrade Joomla to a supported, patched release and keep extensions updated. |
| Weak Joomla administrator credentials | The Nmap Joomla brute-force script was able to discover the administrator credentials | Use strong, unique passwords, rate-limit authentication attempts, and monitor repeated login failures. |
| Outdated Linux kernel | The kernel was vulnerable to a local privilege-escalation issue | Install supported kernel updates and reboot into the patched kernel. |
| Exploit could be compiled and executed locally | A local user with the required access could exploit the kernel flaw to gain root privileges | Apply security updates, restrict unnecessary local access, and monitor suspicious compilation and execution activity. |

## What I learned

- How to discover hosts and enumerate TCP ports and services with Nmap.
- How to identify Joomla and verify its installed version.
- How to use an Nmap NSE script to test Joomla authentication and discover weak credentials.
- How to use discovered administrator access alongside a vulnerable CMS component to obtain an initial shell.
- How to use a Metasploit module for Joomla exploitation.
- How to enumerate Linux kernel versions and architecture after obtaining a foothold.
- How to research a kernel vulnerability, transfer its source, compile it, and validate the privilege-escalation result.
- Why strong credentials and timely software updates are essential.

## Completion notes

I completed the DC-3 lab by discovering the Joomla administrator credentials with Nmap's `http-joomla-brute` script, obtaining an initial session through the Joomla com_fields exploit module, and escalating privileges using the eBPF mapfd doubleput kernel exploit (Exploit-DB 39772). The screenshots document the reconnaissance, web enumeration, credential discovery, initial shell, kernel research, exploit preparation, compilation, and final root access.

The documented target and attacker addresses reflect the isolated lab network used during this run.
