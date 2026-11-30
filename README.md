Config fragments for sshd, installed under /etc/ssh/sshd_config.d/ on Debian-family systems.
Key-only logins, no root password access, and a short idle timeout.
Client side keeps per-host blocks in ~/.ssh/config with hostname aliases.
Test a change with sshd -t before restarting the service.