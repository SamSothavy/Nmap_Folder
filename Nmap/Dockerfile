FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    openssh-server \
    vsftpd \
    samba \
    apache2 \
    php \
    libapache2-mod-php \
    mysql-server \
    mysql-client \
    net-tools \
    supervisor \
    python3 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Weak accounts
RUN useradd -m -s /bin/bash vulnuser && echo "vulnuser:password123" | chpasswd \
    && echo "root:toor" | chpasswd

# vsftpd
RUN mkdir -p /var/ftp && echo -e "anonymous_enable=YES\nlocal_enable=YES\nwrite_enable=YES\nlisten=YES" > /etc/vsftpd.conf

# Samba
RUN mkdir -p /shared && \
    echo "[global]\n   workgroup = WORKGROUP\n   map to guest = Bad User\n   guest account = nobody\n   bind interfaces only = no" > /etc/samba/smb.conf && \
    echo "[shared]\n   path = /shared\n   browsable = yes\n   writable = yes\n   guest ok = yes\n   read only = no\n   create mask = 0777\n   directory mask = 0777" >> /etc/samba/smb.conf

# Web + Command Injection
COPY index.html /var/www/html/index.html
RUN echo '<?php system($_GET["cmd"] ?? "echo Vulnerable shell ready"); ?>' > /var/www/html/shell.php

# MySQL weak config
RUN mkdir -p /var/run/mysqld && chown mysql:mysql /var/run/mysqld && \
    service mysql start 2>/dev/null || true && \
    mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root123';" 2>/dev/null || true && \
    mysql -e "CREATE USER IF NOT EXISTS 'root'@'%' IDENTIFIED BY 'root123'; GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION; FLUSH PRIVILEGES;" 2>/dev/null || true && \
    echo "[mysqld]\nbind-address = 0.0.0.0" > /etc/mysql/conf.d/docker.cnf

# Copy the backdoor script
COPY ssh-backdoor.py /usr/local/bin/ssh-backdoor.py
RUN chmod +x /usr/local/bin/ssh-backdoor.py

# SSH config
RUN mkdir -p /var/run/sshd && \
    echo "PermitRootLogin yes\nPasswordAuthentication yes\nAllowAgentForwarding yes" > /etc/ssh/sshd_config

# Supervisor
COPY <<EOF /etc/supervisor/conf.d/services.conf
[supervisord]
nodaemon=true

[program:sshd]
command=/usr/sbin/sshd -D

[program:vsftpd]
command=/usr/sbin/vsftpd /etc/vsftpd.conf

[program:smbd]
command=/usr/sbin/smbd -F --no-process-group

[program:nmbd]
command=/usr/sbin/nmbd -F --no-process-group

[program:apache2]
command=/usr/sbin/apache2ctl -D FOREGROUND

[program:mysqld]
command=/usr/sbin/mysqld

[program:ssh-backdoor]
command=python3 /usr/local/bin/ssh-backdoor.py
autostart=true
autorestart=true
EOF

EXPOSE 21 22 80 139 445 3306 2222

COPY <<'EOT' /start.sh
#!/bin/bash
mkdir -p /var/run/sshd /var/run/samba /var/run/mysqld
chown mysql:mysql /var/run/mysqld
service ssh start || true
service vsftpd start || true
service smbd start || true
service nmbd start || true
service apache2 start || true
service mysql start || true
tail -f /dev/null
EOT

RUN chmod +x /start.sh
CMD ["/start.sh"]