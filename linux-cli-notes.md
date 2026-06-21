# Linux CLI Reference

A quick reference for essential Linux command-line tools learned through TryHackMe.

---

## Navigation and File Management

| Command | Description | Example |
|---------|-------------|---------|
| pwd | Print working directory | pwd |
| ls | List directory contents | ls -la |
| cd | Change directory | cd /home/user |
| mkdir | Create a directory | mkdir notes |
| touch | Create an empty file | touch file.txt |
| cp | Copy a file or folder | cp file.txt backup/ |
| mv | Move or rename a file/folder | mv old.txt new.txt |
| rm | Remove a file or folder | rm -r folder/ |
| find | Search for files | find / -name "*.log" |
| file | Determine file type | file image.png |

---

## Reading and Searching Files

| Command | Description | Example |
|---------|-------------|---------|
| cat | Display file contents | cat /etc/passwd |
| less | Page through file contents | less /var/log/syslog |
| head | Show first N lines | head -20 file.txt |
| tail | Show last N lines | tail -f /var/log/auth.log |
| grep | Search file contents | grep "error" /var/log/syslog |
| wc | Count lines, words, chars | wc -l file.txt |

---

## Users and Permissions

| Command | Description | Example |
|---------|-------------|---------|
| whoami | Show current user | whoami |
| id | Show user and group IDs | id |
| su | Switch user | su root |
| sudo | Run as superuser | sudo apt update |
| chmod | Change file permissions | chmod 755 script.sh |
| chown | Change file owner | chown user:group file |
| passwd | Change user password | passwd |
| /etc/passwd | User account info file | cat /etc/passwd |
| /etc/shadow | Password hash file | sudo cat /etc/shadow |

---

## Processes and System

| Command | Description | Example |
|---------|-------------|---------|
| ps | Show running processes | ps aux |
| top | Live process monitor | top |
| kill | Kill a process | kill -9 PID |
| uname | System information | uname -a |
| df | Disk space usage | df -h |
| free | Memory usage | free -h |

---

## Networking

| Command | Description | Example |
|---------|-------------|---------|
| ifconfig | Show network interfaces | ifconfig |
| ip | Show/manage IP addresses | ip a |
| ping | Test connectivity | ping google.com |
| netstat | Network connections | netstat -tuln |
| ssh | Secure shell remote login | ssh user@host |
| scp | Secure copy over SSH | scp file.txt user@host:/path |
| curl | Transfer data from URLs | curl https://example.com |
| wget | Download files | wget https://example.com/file |

---

## Operators and Redirection

| Operator | Description | Example |
|----------|-------------|---------|
| > | Redirect output (overwrite) | echo "hello" > file.txt |
| >> | Redirect output (append) | echo "world" >> file.txt |
| & | Run command in background | ping google.com & |
| && | Chain commands (run if previous succeeds) | cd /tmp && ls |
| pipe | | Pass output to next command | cat file.txt | grep "error" |

---

## Logs for SOC Analysis

| Log File | Purpose |
|----------|---------|
| /var/log/syslog | General system events |
| /var/log/auth.log | Authentication and login events |
| /var/log/kern.log | Kernel messages |
| /var/log/apache2/access.log | Web server access log |
| /var/log/apache2/error.log | Web server error log |

---

## Tips

- Use **Tab** to autocomplete commands and file paths.
- Use **Ctrl+C** to cancel a running command.
- Use **Ctrl+Z** to pause a process (resume with `fg`).
- Use **history** to see previous commands.
- Use **man command** to see the manual page for any command.
# Linux CLI Notes
