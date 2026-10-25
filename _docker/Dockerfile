############################################################################################################
# Build Instructions
############################################################################################################
FROM bugfishtm/sf-base:1.6
ENV DEBIAN_FRONTEND=noninteractive

##
## Install Updates
##
RUN apt update -y && apt upgrade -y && apt-get clean

##
## Set Timezone
##
ENV TZ=${sf_timezone}
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo "$TZ" > /etc/timezone

##
## Install MySQL Configuration
##
RUN echo "[mysqld]\n\
skip-networking=0\n\
bind-address=0.0.0.0" > /etc/mysql/mariadb.conf.d/99-custom.cnf

##
## Supervisor Configuration
##
RUN mkdir -p /var/log/supervisor /var/run /etc/supervisor/conf.d \
    && echo "[unix_http_server]\n\
file=/var/run/supervisor.sock\n\
chmod=0700\n\
chown=root:root\n\
\n\
[supervisord]\n\
logfile=/var/log/supervisor/supervisord.log\n\
logfile_maxbytes=50MB\n\
logfile_backups=10\n\
loglevel=info\n\
pidfile=/var/run/supervisord.pid\n\
nodaemon=true\n\
minfds=1024\n\
minprocs=200\n\
user=root\n\
childlogdir=/var/log/supervisor\n\
strip_ansi_escapes=true\n\
environment=ENV=\"production\"\n\
\n\
[supervisorctl]\n\
serverurl=unix:///var/run/supervisor.sock\n\
\n\
[include]\n\
files = /etc/supervisor/conf.d/*.conf" > /etc/supervisor/supervisord.conf

##
## Apache Copy Sites
##
COPY _vsites/ /etc/apache2/sites-available/

##
## Apache Copy Configuration
##
COPY _vhost/ /etc/apache2/conf-available/

##
## Apache Copy Website Content
##
RUN rm -rf /var/www/html/*
COPY _source/ /var/www/html/

##
## Create Folder for Apache Certificate
##
RUN mkdir -p /opt/sf_ssl

##
## Apache Enable Websites
##
RUN a2ensite 000-default && a2ensite default-ssl

##
## Copy Scripts and Cleanup Image
##
COPY ./_script/entrypoint.sh /entrypoint.sh
COPY ./_script/restart_mysql.sh /restart_mysql.sh
RUN chmod u+x /entrypoint.sh && chmod u+x /restart_mysql.sh && apt-get clean && rm -rf /var/lib/apt/lists/*

##
## Add Entrypoint
##
ENTRYPOINT ["/entrypoint.sh"]

##
## Startup Instructions
##
CMD ["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/supervisord.conf", "--silent"]