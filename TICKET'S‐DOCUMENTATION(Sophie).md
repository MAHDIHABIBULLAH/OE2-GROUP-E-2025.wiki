# TICKETS
# #116 Set Up GitHub OE2 Repository for Your Team and Maintain Comprehensive Documentation
* Ticket link: https://rt.dataraster.com/Ticket/Display.html?id=116 
* I have created a github Repository 

![image](https://github.com/user-attachments/assets/9898d77a-14de-406f-946a-cf390f3e4cdc)

* I have created a wiki 

![dae5b3d2-8015-43fa-8d49-3d16e6b9637b](https://github.com/user-attachments/assets/2d527efd-fbda-4423-b002-4f2fee52f0fc)

# #136 Introduction to Systemd and Lab 2.1 Tasks
* Ticket link: https://rt.dataraster.com/Ticket/Display.html?id=136 
## New password for Db server

![{3ED46ED6-EFF2-4731-A449-0D01C2D78072}](https://github.com/user-attachments/assets/1b0e9c18-a326-4058-b528-18667985ff2f)
 
## Changed db hostname 
* used command:
```
sudo hostnamectl set-hostname db-e
```
* restarted the server with :
```
 sudo systemctl reboot
```

![{095C34D2-CA95-4F87-AF46-9D09761498AA}](https://github.com/user-attachments/assets/2cf2a407-c9ed-4a8b-9ff7-37f22c7b7f30)

## New password for shared backup server

![{E7F736D9-B226-4744-BBC4-49009CFD08E8}](https://github.com/user-attachments/assets/84885a72-b05b-4e3d-b2a6-2d4fc1cf5510)

## Changed Shared backup server hostname 

![{8B8E4BC0-C5EF-4013-B57A-A0149A293116}](https://github.com/user-attachments/assets/1e7c3c92-566e-42bd-9a92-88dadc417a5c)

* used command:
```
sudo hostnamectl set-hostname backup-e
```
* restarted the server with :
```
sudo systemctl reboot
```
![{EE796132-6D3E-4DE7-933B-8F541FE0F698}](https://github.com/user-attachments/assets/1f928ec7-3ac2-446f-84da-7124ad976e19)

## Add host entries to /etc/hosts on all servers
* on the db server

![{BC6551E6-15D4-4E35-A420-95FCF1E54AB3}](https://github.com/user-attachments/assets/a97b138b-7b38-41f9-b696-4854a5a26fe8)

*on backup server

![{9764D5CB-4B10-4058-89CD-473079430C79}](https://github.com/user-attachments/assets/56d67a46-464c-4dc1-9517-2f7e17fa4559)

## Installing puppet agent on db server
* adding puppet repository

![{7B87FFE5-4ABF-45B0-BD7C-0EF01E5472CF}](https://github.com/user-attachments/assets/0c108b5b-7d27-47f3-85c1-a615c633674b)

* Install the Puppet agent package

![{EDCA36C7-8B40-4E28-8CCA-034967A0E2D2}](https://github.com/user-attachments/assets/7ee38966-7046-4f06-9ccb-0294288d5130)

* Configure the Puppet agent

![{3D98829B-A87D-46BF-AB34-8B5B11A7FDE7}](https://github.com/user-attachments/assets/4f0494f5-911c-41c4-a35b-497b30e22146)

* Start and enable the Puppet agent

![{A3EFAFAD-20D5-4248-8614-0642D224E46A}](https://github.com/user-attachments/assets/3cb20f61-e9e0-4dfd-8380-765869683dd4)

## Connect your agent to the puppet server
![{EC413E73-2003-4106-A866-AC5E0B2C1CF8}](https://github.com/user-attachments/assets/39ecd4e8-b040-4e50-a760-bbe2be18344a)

## Installing puppet agent on backup server
* adding puppet repository
```
wget https://apt.puppet.com/puppet7-release-jammy.deb
sudo dpkg -i puppet7-release-jammy.deb
sudo apt update
```

![{BF380DB0-FD91-4EA5-BAC0-82D2FB130B84}](https://github.com/user-attachments/assets/8d0ae737-53b5-476c-9e28-8d90a7a7d8d0)


* Install the Puppet agent package
```
sudo apt install puppet-agent -y 
```

![{A786589A-5989-48F4-9A3F-DEA16B719F20}](https://github.com/user-attachments/assets/dc09d892-c106-4cbb-a148-a4b79117d394)

![{5FD51766-A982-46DF-8B82-8C8851BC2D59}](https://github.com/user-attachments/assets/434127d7-229e-4fdb-b02e-550f8868678c)


* Configure the Puppet agent
```
sudo nano /etc/puppetlabs/puppet/puppet.conf
```

![{11478F94-AF83-4A3B-91C0-BB27F34D13F3}](https://github.com/user-attachments/assets/f1a69437-4a46-4e12-bfb3-b69d820fbfff)



* Start and enable the Puppet agent
```
sudo systemctl start puppet
sudo systemctl enable puppet
sudo systemctl status puppet
```

![{B809FDE1-5763-4A87-9B49-F70A1CE58DDA}](https://github.com/user-attachments/assets/382f12d5-9928-49ff-82fd-b81e29a60928)

## Connect your agent to the puppet server
```
 sudo /opt/puppetlabs/bin/puppet agent --server=mgmt-e --no-daemonize --verbose --onetime
```
![{DF7CF0F1-D126-48DD-8284-A693C93F54D0}](https://github.com/user-attachments/assets/6cdb36b1-5fca-4274-84de-635d70177394)



# #186 Create Node Resources and Develop Basic Module
* Ticket link: https://rt.dataraster.com/Ticket/Display.html?id=186
* created the directories using mkdir
 
![image](https://github.com/user-attachments/assets/f9521025-a97d-48b4-a6c0-43f92cfdc9c6)

![image](https://github.com/user-attachments/assets/e3c12817-dd05-45dc-a4b7-792b284745bb)

* created init.pp and added the text 

![image](https://github.com/user-attachments/assets/453901a1-7a8b-46f4-ae76-13371cea85a6)

# #198 Configure Time Synchronization Across Servers Using Puppet
* Ticket link: https://rt.dataraster.com/Ticket/Display.html?id=198
## Here is the ntp running 

![51534a0f-902b-4cfc-b203-22db2d524ea8](https://github.com/user-attachments/assets/0dd6c793-d5c5-41a3-8ec7-17413f37483f)

## ntpq -p to show what the synchronization on the servers

* db-e server

![cec558cf-fd17-4a26-80da-e6071a99c141](https://github.com/user-attachments/assets/28534821-14e8-4bd4-91db-2cf3f15aa905)

* mgmt-e server

![17c5b55e-cf70-4b0e-9059-f187892279d9](https://github.com/user-attachments/assets/595ee2cf-33a2-454e-8b28-c4dc7f71eefd)

* backup-e server

![17ebc29b-3cb2-4a17-a221-1ae1daf653a1](https://github.com/user-attachments/assets/98e0e664-0aac-463f-9ae2-66eab1c9f0ba)

* apps-e server

![c105e5fb-54e6-4f58-b4f4-062e85f3695e](https://github.com/user-attachments/assets/2f316c15-0ffa-45a4-a367-c483d3eb09e0)

## synchronization across servers
* The next screenshots show the synchronization of date between 2 servers. the command ```date``` was run at the exact same time and printing the same date and time (done recently as relised i did not prove this in my documentation.)

![9d0a9b55-55ca-4aa9-bae4-1b5053d14364](https://github.com/user-attachments/assets/ebd7a71d-0b3a-4535-bcba-576cff786ae6)

![7607497c-5197-4dba-98f9-4d2b345e5a3e](https://github.com/user-attachments/assets/a67f0dce-e771-41a1-8f39-c2f2445ca575)

# #206 Create and Apply Puppet Module for MariaDB on DB Server 
* Ticket Link: https://rt.dataraster.com/Ticket/Display.html?id=206
* The mariadb::config class manages the configuration of MariaDB. I added the following code to the config.pp file.

![a436bc92-70d6-413d-a03e-dab2241e1d58](https://github.com/user-attachments/assets/4d6cd591-53b3-4d5d-beba-ad2142fdd2bf)

* The mariadb::service class ensures that the MariaDB service is running and enabled to start on boot. I added the following
code in the service.pp file

![dad0a68a-ffe4-4a37-a1d2-ea285a94e4f7](https://github.com/user-attachments/assets/699e2973-74d2-4a6f-bb8f-f679c272519d)

* I then combined the above classes in the init.pp file to create the main mariadb class

![771d3c16-9701-4db1-85fc-95b7bfb79310](https://github.com/user-attachments/assets/c5e9c657-fa36-45b1-9b05-04ad8d5c78a6)

* To apply the module to a node, I included the mariadb class in the node definition for our database server
```
{
include mariadb
}
```

![06f963c9-8210-4058-b89b-e929e626494a](https://github.com/user-attachments/assets/cbec17f5-0ab3-44d1-8318-8b937a381b99)

# #213 Set Up Nagios Monitoring Using Puppet Module 
* Ticket Link: https://rt.dataraster.com/Ticket/Display.html?id=213
* This was a shared lab, I worked on this with Mahdi 
### Module Structure

![{35EF481D-4F6F-40C8-B30C-F41F3C8706D0}](https://github.com/user-attachments/assets/a02f4866-48d9-43f1-8789-72dc43e8d1c4)

![371bd7db-0516-46bc-84a1-d78f58415a0a](https://github.com/user-attachments/assets/1948a69d-b399-4738-95fd-9147490f0764)

### Install class
```
nagios/manifests/install.pp
class nagios::install {
  # Ensure the Nagios group and user exist
  group { 'nagios':
    ensure => present,
  }
 
  user { 'nagios':
    ensure  => present,
    gid     => 'nagios',
    home    => '/var/lib/nagios',
    managehome => true,
 }
 
  # Install Nagios and the Puppet Nagios Plugin
  package { ['nagios4', 'puppetlabs-nagios_core']:
    ensure => installed,
  }
}

```
### Service class
```
nagios/manifests/service.pp
class nagios::service {
  service { 'nagios4':
    ensure     => running,
    enable     => true,
    hasstatus  => true,
    hasrestart => true,
  }
}
```

### config class
```
nagios/manifests/config.pp
class nagios::config {
  # Manage main Nagios configuration file
  file { '/etc/nagios4/nagios.cfg':
    ensure  => file,
    source  => 'puppet:///modules/nagios/nagios.cfg',
    owner   => 'nagios',
    group   => 'nagios',
    mode    => '0644',
    require => Package['nagios4'],
  }
 
  #Manage htpasswd file for Nagios web login
  file { '/etc/nagios4/htpasswd.users':
    ensure  => file,
    content => template('nagios/htpasswd.users.erb'),
    owner   => 'nagios',
    group   => 'nagios',
    mode    => '0640',
  }
 
  #Ensure the conf.d directory exists
  file { '/etc/nagios4/conf.d':
    ensure  => directory,
    owner   => 'nagios',
    group   => 'puppet',
    mode    => '0775',
  }
 
  #Define a Nagios host to monitor the database server
  nagios_host { 'db-e.oe2.org.nz':
    target                => '/etc/nagios4/conf.d/ppt_hosts.cfg',
    alias                 => 'db',
    check_period          => '24x7',
    max_check_attempts    => 3,
    check_command         => 'check-host-alive',
    notification_interval => 30,
    notification_period   => '24x7',
    notification_options  => 'd,u,r',
    mode                  => '0444',
  }
}
```



### Init.pp
```
class nagios {
  include nagios::install
  include nagios::config
  include nagios::service
}
```
* The above are the code that we came up with for complete this ticket to install nagios in our management server (mgmt-e) and we have tested it with the command: 
sudo puppet agent --test

![80c8c557-a9ce-4112-bf63-beb1d9298bec](https://github.com/user-attachments/assets/59be8653-2920-4d49-97ad-2fdce9ed8f49)

### Test we did 

![image](https://github.com/user-attachments/assets/49701391-0a6d-4d01-8643-a3e131fa55af)

![image](https://github.com/user-attachments/assets/5c9a00f5-c27b-435a-8b3d-204557f040d6)

# #231 Expand Nagios Monitoring with Puppet
* Ticket Link: https://rt.dataraster.com/Ticket/Display.html?id=231
### Create host groups

![2890fb33-3df3-425a-b7ac-196fb4674fba](https://github.com/user-attachments/assets/fd95c05c-5546-4469-a26d-6696f79d54a9)

### SSH Servers

![5d22b691-e241-4819-93eb-1580b1cbc1f7](https://github.com/user-attachments/assets/3e6d692b-c8b5-45d2-ad53-9572511f2f41)

![80c8c557-a9ce-4112-bf63-beb1d9298bec](https://github.com/user-attachments/assets/7391c57f-d3eb-47fe-95b6-91152d542333)

### Nagios Web

![image](https://github.com/user-attachments/assets/939b4a88-6d80-41e7-bfa5-84aa28581f35)

![image](https://github.com/user-attachments/assets/0c1a4dcb-bc51-4aaa-83a8-1e62330059ed)

# #249 Configure NRPE for Remote Server Monitoring
* To complete this task I Have taken the following steps: I created a directory named nrpe and add the following line of code in it:
```
allowed_hosts=mgmt-e

command[check_root_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /
```
![image](https://github.com/user-attachments/assets/aca322ce-a504-413d-b144-1d4ab530a5f0)

![image](https://github.com/user-attachments/assets/1b6ec95c-b8d5-45b1-a476-bcbd380f20dc)

* I then created a file named nrpe.cfg in the file's directory 

![image](https://github.com/user-attachments/assets/83892015-911e-4987-81a1-ba91f5203656)

* In the manifest directory I created a file called init.pp and added the following code in it:
```
class nrpe {
    package { 'nagios-nrpe-server':
        ensure => installed,
    }

    service { 'nagios-nrpe-server':
        ensure     => running,
        enable     => true,
        subscribe  => File['/etc/nagios/nrpe.cfg'],
    }

    file { '/etc/nagios/nrpe.cfg':
        ensure => file,
        owner  => 'root',
        group  => 'root',
        mode   => '0644',
        source => 'puppet:///modules/nrpe/nrpe.cfg',
    }
}
```

![image](https://github.com/user-attachments/assets/d212b482-9b57-4604-b901-310b8685f00a)

![image](https://github.com/user-attachments/assets/ccf2c85e-7bb7-4950-8743-f11b35bc0110)

# #260 Implement Slack Alert Notifications for Nagios Monitoring
* Ticket Link: https://rt.dataraster.com/Ticket/Display.html?id=260
## Set up the Slack plugin for Nagios
### Install the Perl modules libwww-perl libcrypt-ssleay-perl liblwp-protocolhttps-perl
* first update 
``` sudo apt update ```
* Then install the perl modules
``` sudo apt-get install libwww-perl libcrypt-ssleay-perl liblwp-protocolhttps-perl```

![2e416cfa-8763-4a52-ae6d-750d5187d6d6](https://github.com/user-attachments/assets/d33eabf8-ce6d-495f-8204-c299022202eb)

### Download the plugin file from https://raw.github.com/tinyspeck/services-examples/master/nagios.pl. 
``` wget https://raw.github.com/tinyspeck/services-examples/master/nagios.pl ```

### Edit the file to set the values of $opt domain and $opt token as directed by the lecturer.
* $opt domain ``` operationseng-rck5174.slack.com ```
* $opt token ``` j1nIe77sGiGKvdsQOP12IwMn ``` 

![40c1f018-0687-444d-ab49-4b7687fa77f5](https://github.com/user-attachments/assets/7670a80e-1db1-454a-b711-aee6da6ce391)

### Copy the file to /usr/lib/nagios/plugins and set its permissions to 0755.

![32200cb6-4208-4931-b341-df8124aadd21](https://github.com/user-attachments/assets/d374eccb-ef56-434e-b813-6760d1c19f54)

### New Directories in /etc/puppetlabs/code/modules 

```
/nagios_slack_alet
/manifests/install.pp
/manifests/config.pp
/manifests/init.pp
/templates/slack.cfg.erb
```

* In the install.pp

```
class nagios_slack_alert::install {
 package { ['libwww-perl', 'libcrypt-ssleay-perl', 'liblwp-protocol-https-perl']:
  ensure => installed,
 }
 file {'/user/lib/nagios/plugins/nagios.pl':
  ensure  => file,
  mode    => '0755'
  source  => 'puppet:///modules/nagios_slack_alert/nagios.pl',
  require => Package['libwww'-perl'],
 }
 file { '/etc/nagios-plugins/config/slack.cfg':
  ensure  => file,
  content => template('nagios_slack_alert/slack.cfg.erb'),
  require => File['/usr/lib/nagios/plugins/nagios.pl'],
 }
}
```

![04290d9f-e1d0-4ef7-8635-1d8924e4846e](https://github.com/user-attachments/assets/4c77c797-fb69-45f4-a17b-b1cd2116276a)

* in the config.pp

```
nagios_contact { ’slack’:
target => ’/etc/nagios4/conf.d/ppt_contacts.cfg’,
alias => ’Slack’,
service_notification_period => ’24x7’,
host_notification_period => ’24x7’,
service_notification_options => ’w,u,c,r’,
host_notification_options => ’d,r’,
service_notification_commands => ’notify-service-by-slack’,
host_notification_commands => ’notify-host-by-slack’,
email => ’root@localhost’,
}
```

![86ecc67b-5ae6-4e9b-ad9f-533e737996d4](https://github.com/user-attachments/assets/830be676-4b52-49c9-a8d4-aa4c2158b6f7)

* in the init.pp

```
class nagios_slack_alert {
 include nagios_slack_alert::install
 insclude nagios_slack_alert::config
}
```

![3adaf226-0f36-4538-b06a-391f47fc416e](https://github.com/user-attachments/assets/ddf270f6-890a-4fa6-9345-a1a48170352e)

* in the slack.cfg.erb
### Create a file /etc/nagios-plugins/config/slack.cfg with the following contents: 

```
define command {
command_name notify-service-by-slack
command_line /usr/lib/nagios/plugins/nagios.pl -field slack_channel=#group-e -field \
HOSTALIAS="$HOSTNAME$" -field SERVICEDESC="$SERVICEDESC$" \
1
-field SERVICESTATE="$SERVICESTATE$" -field SERVICEOUTPUT="$SERVICEOUTPUT$" \
-field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}
```

```
define command {
command_name notify-host-by-slack
command_line /usr/lib/nagios/plugins/nagios.pl -field slack_channel=#group-e -field \
HOSTALIAS="$HOSTNAME$" -field HOSTSTATE="$HOSTSTATE$" \
-field HOSTOUTPUT="$HOSTOUTPUT$" \
-field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}
```

![f0566b7c-e328-4365-a556-f529f5781e68](https://github.com/user-attachments/assets/2a257350-f55f-440b-8b7a-13bd462844bc)

### create a new file in /ect/nagios4/conf.d called ppt_contacts.cfg
* Add

![137fe7c6-361c-41de-9aeb-7b75c6d7027a](https://github.com/user-attachments/assets/b394288e-11b3-4806-a91d-975ccb6ce1f0)

### create a new file in /ect/nagios4/conf.d called ppt_contactgroups.cfg
* Add

![a28710ef-4eaa-446b-b813-a2757d325777](https://github.com/user-attachments/assets/a0db31b0-fbe7-494e-861f-b4d48d3d65e1)

### Include nagois_slack_alert in node
* Go to your site.pp and add ``` include nagios_slack_alert``` to your mgmt node.

![00a96f5e-fed9-4d85-85c5-23db34694880](https://github.com/user-attachments/assets/c9775dd7-5e8f-4766-ab0a-8505cc6645bd)

### Test alert
* Here is a screen of a test alert in our slack group

![27daf965-fcb6-4840-b522-75af303e0c5b](https://github.com/user-attachments/assets/30488072-df8f-40ac-a456-08ac8ba8eb45)

