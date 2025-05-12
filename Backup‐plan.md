<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📦 Backup and Recovery Plan for Azure Environment</h1>
<h2>🔐 Threat Modeling &amp; Data Identification</h2>
<h3>Critical Data Catalog</h3>

Server | Data Type | Storage Format | Location
-- | -- | -- | --
app-x | ownCloud files, configs | Filesystem, PHP configs | /var/www/html/owncloud
  | SSL certs, Apache configs | .crt, .conf | /etc/ssl, /etc/apache2
db-x | ownCloud DB | MariaDB SQL database | /var/lib/mysql
  | DB configs | .cnf | /etc/mysql
backup-x | Backup archives | .tar.gz, .sql, .zip | /srv/backups
mgmt-x | Puppet configs, scripts | .pp, .sh, .yaml | /etc/puppet, /opt/scripts


<hr>
<blockquote>
<p>📌 <strong>Due Date:</strong> 7th May, 2025</p>
<p><strong>Priority:</strong> High</p>
</blockquote>
<blockquote>
<p><strong>Lab Reference:</strong> Lab 10.2 – MS Teams</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>