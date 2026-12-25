# SOC Home Lab: SSH Brute-Force Detection & Automated Mitigation

A hands-on Blue Team lab built on **VMware Workstation** simulating a full incident lifecycle—from an SSH brute-force attack to real-time log detection and automated IP containment using **Fail2Ban**.

## Architecture
- **Attacker:** Kali Linux (`192.168.107.129`)
- **Target:** Ubuntu Server (`192.168.107.134`, host `adhm-VMware-Virtual-Platform`) running OpenSSH and Fail2Ban

## Incident Lifecycle
1. **Attack Simulation:** Executed repeated failed SSH authentication attempts against `root@192.168.107.134` from Kali Linux.
2. **Real-Time Detection:** Monitored authentication logs live using `sudo journalctl -u ssh -n 0 -f` to identify `Failed password for root` events and extract the source IP (`192.168.107.129`).
3. **Automated Mitigation:** Installed Fail2Ban (`sudo apt update && sudo apt install fail2ban -y`), copied `/etc/fail2ban/jail.conf` to `/etc/fail2ban/jail.local` with `maxretry = 3`, and restarted the service.
4. **Verification:** Confirmed active containment via `sudo fail2ban-client status sshd` (`Total failed: 5`, `Currently banned: 1`, `Banned IP list: 192.168.107.129`).

## Key Commands
```bash
sudo journalctl -u ssh -n 0 -f
sudo apt update && sudo apt install fail2ban -y
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
