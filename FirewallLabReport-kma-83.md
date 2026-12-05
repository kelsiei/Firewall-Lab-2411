# Firewall Lab Report

Khushi Malik (kma-83)
December 4, 2026

For this lab I used two virtual machines in UTM on my own isolated network. My Kali machine (info2411-kma-83) has the IP 192.168.64.2 and was used for scanning. My Ubuntu server (ubuntu-kma-83) has the IP 192.168.64.3 and runs my LAMP setup. I did not scan anything outside this network.

## Setup

gufw needs a desktop to run so I had to install one on the Ubuntu server first. When I ran apt update it gave errors saying the package lists were "not valid yet". The server clock was still on October 30 so I fixed the time before installing anything.

```bash
sudo timedatectl set-ntp true
sudo date -s "2026-12-04 23:12:00"
sudo apt update
sudo apt install -y xfce4 lightdm gufw
sudo apt install -y xserver-xorg
sudo apt install -y xfce4-terminal
sudo systemctl start lightdm
```

![Xfce desktop on the Ubuntu server](img/setup-desktop.png)

## Step 1: Scan before the firewall (Kali)

Kali could not find the server by its hostname at first so I added it to the hosts file. I scanned ports 0 to 999 plus 3306 for MySQL. I used the same scan again in Step 5 so the two files could be compared.

```bash
ping -c 2 ubuntu-kma-83
echo "192.168.64.3 ubuntu-kma-83" | sudo tee -a /etc/hosts
mkdir -p ~/FirewallLab-kma-83/img && cd ~/FirewallLab-kma-83
nmap -p 0-999,3306 ubuntu-kma-83 > BeforeFirewall-kma-83.txt
cat BeforeFirewall-kma-83.txt
```

```
Not shown: 998 closed tcp ports (reset)
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https
```

SSH and the Apache web server were open. MySQL did not show up because it only listens on the server itself by default.

![Before firewall scan](img/step1-before-scan.png)

## Step 2: Block the LAMP ports with gufw (Ubuntu)

```bash
sudo gufw
```

In gufw I turned the firewall on with incoming set to Deny and outgoing set to Allow. Then I added three simple rules to deny incoming TCP traffic on port 80 (Block HTTP - Apache), port 443 (Block HTTPS - Apache) and port 3306 (Block MySQL).

![gufw with the three rules](img/step2-gufw-rules.png)

Then I saved the firewall status to a file.

```bash
sudo ufw status verbose > BlockLAMPServer-kma-83.txt
cat BlockLAMPServer-kma-83.txt
```

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
80/tcp                     DENY IN     Anywhere
443/tcp                    DENY IN     Anywhere
3306/tcp                   DENY IN     Anywhere
```

![ufw status saved to a file](img/step2-ufw-status.png)

The handout calls this file BlockLAMPServer in the folder layout and BlockLAMPServices in the step. I went with the folder layout name.

## Step 3: Move SSH to port 983 (Ubuntu)

The last three digits of my student number are 983. I changed the line #Port 22 to Port 983 in the SSH config file.

```bash
sudo nano /etc/ssh/sshd_config
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

On this version of Ubuntu SSH is started through a systemd socket. That is why I had to reload systemd and restart ssh.socket for the new port to work.

To check the port without using another computer or a network scan I listed the ports the server is listening on.

```bash
sudo ss -tlnp | grep 983
```

```
LISTEN 0  4096  0.0.0.0:983  0.0.0.0:*  users:(("systemd",pid=1,fd=85))
LISTEN 0  4096     [::]:983     [::]:*  users:(("systemd",pid=1,fd=86))
```

The server is listening on port 983 for both IPv4 and IPv6. It shows systemd as the process because systemd holds the socket and hands connections to sshd.

![SSH listening on port 983](img/step3-ssh-port-983.png)

## Step 4: Open port 983 in the firewall (Ubuntu)

```bash
sudo ufw allow 983/tcp
sudo ufw status numbered
```

```
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 80/tcp                     DENY IN     Anywhere
[ 2] 443/tcp                    DENY IN     Anywhere
[ 3] 3306/tcp                   DENY IN     Anywhere
[ 4] 983/tcp                    ALLOW IN    Anywhere
[ 5] 983/tcp (v6)               ALLOW IN    Anywhere (v6)
```

![Port 983 allowed in ufw](img/step4-allow-983.png)

## Step 5: Scan after the firewall (Kali)

```bash
cd ~/FirewallLab-kma-83
nmap -p 0-999,3306 ubuntu-kma-83 > AfterFirewall-kma-83.txt
cat AfterFirewall-kma-83.txt
```

```
Not shown: 1000 filtered tcp ports (no-response)
PORT    STATE SERVICE
983/tcp open  unknown
```

Only port 983 is open now. Every other port is filtered.

![After firewall scan](img/step5-after-scan.png)

## Step 6: Compare the two scans (Kali)

```bash
diff BeforeFirewall-kma-83.txt AfterFirewall-kma-83.txt
```

```
< Not shown: 998 closed tcp ports (reset)
> Not shown: 1000 filtered tcp ports (no-response)
< 22/tcp  open  ssh
< 80/tcp  open  http
< 443/tcp open  https
> 983/tcp open  unknown
< Nmap done: 1 IP address (1 host up) scanned in 0.11 seconds
> Nmap done: 1 IP address (1 host up) scanned in 19.99 seconds
```

Lines starting with < are from the before scan and lines starting with > are from the after scan.

![diff of the two scans](img/step6-diff.png)

## Extra proof: SSH works on port 983 (Kali)

I copied the BlockLAMPServer file from the server to Kali over SSH on port 983. It worked so the new SSH port gets through the firewall.

```bash
scp -P 983 kmalik@ubuntu-kma-83:~/BlockLAMPServer-kma-83.txt ~/FirewallLab-kma-83/
```

![scp over port 983](img/step7-scp-port-983.png)

## Reflection Questions

### 1. What was the easiest part of this lab?

Taking the screenshots and running sudo ufw allow 983/tcp was pretty straightforward. It only took one command and the status output showed the rule right away.

### 2. What was the most difficult part of this lab?

The most annoying moment was figuring out why there was no terminal on the Ubuntu desktop. For a while I was SSHing into Ubuntu from Kali to install a terminal. That was very silly because there was a terminal and I just didn't know how to open it. Before that the server clock was a month behind and apt update kept failing until I fixed the time. Changing the SSH port was also tricky since newer Ubuntu runs SSH through ssh.socket and I had to restart that instead of just the service.

### 3. List all the different types of nmap scans. Which one seems most interesting to you?

| Scan | Option | What it does |
|---|---|---|
| TCP SYN (stealth) | -sS | Sends a SYN and never finishes the handshake |
| TCP connect | -sT | Finishes the full TCP handshake |
| UDP | -sU | Scans UDP ports |
| TCP ACK | -sA | Checks which ports a firewall filters |
| TCP Window | -sW | Like ACK but looks at the TCP window size |
| TCP Maimon | -sM | Sends FIN/ACK probes |
| TCP NULL | -sN | Sends a packet with no flags |
| TCP FIN | -sF | Sends only the FIN flag |
| Xmas | -sX | Sets the FIN, PSH and URG flags |
| Custom flags | --scanflags | Lets you pick the TCP flags |
| Idle (zombie) | -sI | Scans through a third host |
| SCTP INIT and COOKIE-ECHO | -sY and -sZ | Scans SCTP ports |
| IP protocol | -sO | Finds which IP protocols the host supports |
| FTP bounce | -b | Uses an FTP server as a proxy |
| Ping scan | -sn | Finds live hosts without scanning ports |
| Version detection | -sV | Finds the service and version on open ports |

The idle (zombie) scan is the most interesting to me just because it has the word zombie in it which is funny. I don't see any undead humans sitting idle and not hunting for brains after running this command. The zombie is actually a third computer that isn't doing much. The scan goes through it so the target never sees the real scanner's IP.

### 4. By asking you to output the diff between Before and After, what information does this tell me? Be specific.

There was a clear difference after 983 was opened. The diff shows the firewall changed what another machine can reach and that only the service I wanted is still open.

- **Before** ports 22 (SSH), 80 (HTTP) and 443 (HTTPS) were open and the other 998 ports were closed (reset). The server answered every probe.
- **After** 22, 80 and 443 are gone and the only open port is 983 which is the new SSH port. This shows the LAMP ports are blocked and SSH moved to 983 and is allowed through.
- The other ports went from closed (reset) to filtered (no-response). The firewall now drops the packets without answering so a scanner learns a lot less about the server.
- The scan time went from 0.11 seconds to 19.99 seconds. nmap has to wait for filtered ports to time out which shows the deny-by-default rule is working.

### 5. Why might you have to specify the port range in order for your port to show up?

nmap doesn't scan every port by default. It only checks the 1,000 most common ports from its own list and 983 isn't on that list. So a normal scan just skips it. It's like asking a friend to guess a number from 1 to 100. Most people pick a small number they are used to and almost never pick an unusual one. nmap's default scan works the same way. Giving it a range like -p 0-999 makes it check every port in that range so 983 shows up. It also shows that moving a service to an odd port can hide it from a quick scan but it isn't real security since a full scan still finds it.

## What I Learned

Security is always a give and take. In a high-rise building the parking garage gate stays open long enough for cars to get through. So someone can tailgate in behind a car and then follow another person into the lobby and up to the elevators. If the gate closed faster people would have to keep pressing the button and the gate could even hit a car. That could mean legal damages for the company that manages the building. Too many limits get in the way of the people who are supposed to be there and too few let others slip in. A firewall has the same problem. That is why this lab used filtering. You block everything by default and only allow what is needed like SSH on port 983. Blocking a port and proving it is blocked are two different steps and the before and after diff is the proof.
