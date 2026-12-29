Born2beRoot: my study notes
Notes for xsvnth, 29 December 2026
The big picture
I built a small server inside a virtual machine (a computer simulated by software). My real computer (the host) runs Ubuntu. VirtualBox runs the guest: Debian 13, with no graphical interface. Then I secured it and wrote a script that reports its health.
Item	Value
VM name	Born2beRoot-VM-clean
Hostname	ahmelamr42
User	xsvnth (groups sudo and user42)
OS / kernel	Debian 13 Trixie, 6.12.122, x86_64
SSH	host port 2222 forwards to VM port 4242
Connect from the Ubuntu terminal with ssh -p 2222 xsvnth@localhost.
Concepts in plain words
• Hypervisor: the program that runs virtual machines (VirtualBox).
• Partition: a slice of a disk.
• LUKS: disk encryption. Without the passphrase the data is unreadable.
• LVM: flexible partitions. A physical volume goes into a volume group, which is cut into logical volumes that can be resized.
• SSH: an encrypted way to control a machine remotely.
• Firewall (UFW): decides which network ports accept connections.
• AppArmor: limits what each program may access, using per-program profiles.
• sudo: lets an allowed user run one command with root rights, and logs it.
• root: the administrator account with full power.
• cron: runs commands on a schedule.
• apt vs aptitude: both manage packages. apt is the standard command-line tool. aptitude also has a text menu and is better at proposing solutions to dependency conflicts.
Disk layout
• sda1: /boot, not encrypted (needed to start the system)
• sda5: encrypted with LUKS (sda5_crypt), holding volume group xsvnth42-vg
• Logical volumes: root, var, swap_1, tmp, home
Check with lsblk.
Configuration and why
What	Where	Check
SSH on 4242, root login disabled	/etc/ssh/sshd_config (Port 4242, PermitRootLogin no)	sudo systemctl status ssh
Firewall, only 4242 open	UFW	sudo ufw status numbered
AppArmor on at startup	system service	sudo aa-status
Password aging: max 30, min 2, warn 7 days	/etc/login.defs, applied to existing users with chage	sudo chage -l xsvnth
Password strength	/etc/security/pwquality.conf	cat the file
sudo rules	/etc/sudoers	sudo visudo
sudo logs	/var/log/sudo/	sudo ls /var/log/sudo
Password rules: minlen 10, at least one uppercase, lowercase and digit (the -1 credits), maxrepeat 3, usercheck (no username inside), difok 7 (7 new characters, not applied to root), enforce_for_root. ocredit = -1 also demands a special character, which the subject does not ask for.
Sudo rules: 3 tries, custom wrong-password message, input and output logging, requiretty (only from a real terminal), secure_path (only trusted folders are searched for commands).
monitoring.sh
Location: /usr/local/bin/monitoring.sh. It collects values into variables, builds one message and sends it.
Value	Command	Meaning
Architecture	uname -a	system and kernel
Physical CPU	lscpu	number of sockets
vCPU	nproc	processing units available
Memory	free -m	used, total, percentage
Disk	df -h --total	used and total of real filesystems
CPU load	vmstat 1 2	100 minus the idle column
Last boot	uptime -s	start date and time
LVM	lsblk with grep lvm	yes or no
TCP	ss -Htn state established	open connections
Users	who, sort -u	unique logged-in users
Network	hostname -I, ip link	IPv4 and MAC address
Sudo	grep -c COMMAND= on sudo.log	commands run with sudo
Schedule (root crontab, sudo crontab -l): @reboot runs it at startup. */10 * * * * means every 10 minutes (fields: minute, hour, day of month, month, day of week).
Stop it without editing: sudo systemctl stop cron (start again with sudo systemctl start cron).
The problem we solved
wall showed the report on the console but not in SSH sessions. loginctl listed no terminal for the SSH sessions, so our likely explanation is that wall on Debian 13 does not find them. The fix: keep wall for the console, then loop over the pts/ terminals from who and write the message into /dev/pts/N. \r\n keeps the lines aligned.
Defense practice
• Create a user: sudo adduser newname
• Create a group and add the user: sudo groupadd evaluating, then sudo usermod -aG evaluating newname
• Check: id newname and sudo chage -l newname
• Change hostname: sudo hostnamectl set-hostname newname42, then update /etc/hosts
• Open or close a port: sudo ufw allow 8080, sudo ufw delete allow 8080
Still to do
[ ] See the report appear by itself in session 1, session 2 and the console
[ ] Confirm both passwords (xsvnth and root) were changed after the policy was written
[ ] Decide on removing ocredit
[ ] Write README.md in my own words
[ ] Last: shut down, run sha1sum on the .vdi, put it in signature.txt, keep an untouched clone for evaluations, no snapshots
Done and checked: password aging, sudo rules, disk layout, no graphical packages, duplicate UFW rules removed, no snapshots, cron running every 10 minutes.
