# TICKET Id:111 [Verify SSH Access and Update Passwords](https://rt.dataraster.com/Ticket/Display.html?id=111) 
* I have connected to the server through ssh using the public IP assigned to the vm SSH access confirmed and documented.
![image](https://github.com/user-attachments/assets/87d29933-64e5-4a25-9c4c-99f9718ca893)


* Default passwords updated on all servers. and here is a screenshot of it.
![image](https://github.com/user-attachments/assets/b91f2571-ff79-4069-914c-be10431995af)



# TICKET Id:126  [Update Server Hostnames and Prompts](https://rt.dataraster.com/Ticket/Display.html?id=126)

Based on the server information provided to use during the class I have changed the name of the servers and here are the screenshot and documentation for it:

* To achieve this we will run the following command to rename the servers:
```
sudo hostnamectl set-hostname mgmt-e
sudo hostnamectl set-hostname db-e
sudo hostnamectl set-hostname backup-e
sudo hostnamectl set-hostname apps-e
```

Database servers: Prompt = Db
Backup servers: Prompt = Backup
Management servers: Prompt = Mgmt
![{BE14C6D5-88E5-4C98-8442-081B6C0B5723}](https://github.com/user-attachments/assets/0354a44e-e9f2-46f1-b962-6c422ff10099)
![{A4832657-58E0-4DDC-86D3-1D45D8751383}](https://github.com/user-attachments/assets/c45a3213-605c-4b00-aef0-a2fc1de8fc85)

Application servers: Prompt = Apps
You can use abbreviations for example if you are in group-e, use hostnames like apps-e, backup-e, db-e, mgmt-e.
here are the screenshot of the results:
![image](https://github.com/user-attachments/assets/9b17aa86-d6e0-43cd-a6dc-79152e3629db)
![image](https://github.com/user-attachments/assets/0abacb8d-30dd-425f-acd3-0c0c3cd3cc43)
![image](https://github.com/user-attachments/assets/b331ffd6-ac89-45eb-9ffb-00f180f60d49)
![image](https://github.com/user-attachments/assets/96582460-6113-4c28-92f9-057cdaee3fec)

# TICKET ID:142  [Set Up Configuration Management System with Puppet](https://rt.dataraster.com/Ticket/Display.html?id=142)

 Set Up Puppet Master:
o Configure the management server as the Puppet master.
o Install and configure Puppet server software.


I have setup puppet master in the mgmt-e server which is the management server and have configured it to be able to connect to the puppet client (backup-e, db-e and app-e)servers here are the screenshot and steps of what I have done:
* I have prepared the server by updating it first using the following command:
```
sudo apt update && sudo apt upgrade
```
* added the hosts entries in the /etc/hosts:
![image](https://github.com/user-attachments/assets/b35b17dd-eb6f-46e4-b9be-6aeb402fbff8)
* I have pinged the hosts to check if its functioning properly as is able to reach the client servers
 
![image](https://github.com/user-attachments/assets/41c1cec0-cfbf-4f84-9668-c18ab09445c3)
![image](https://github.com/user-attachments/assets/e876f68c-781b-41a4-8962-df6276c88335)
![image](https://github.com/user-attachments/assets/07de993e-07b9-4eb0-b561-a99a359d1599)

* Added the puppet repository using the following command:
```
wget https://apt.puppetlabs.com/puppet7-release-jammy.deb
sudo dpkg -i puppet7-release-jammy.deb
sudo apt update
```
![image](https://github.com/user-attachments/assets/af258ee7-e85f-4ddb-894b-ea923ea54df7)
![image](https://github.com/user-attachments/assets/12ddae4c-0998-4e3c-9517-a16303f7d7f7)
![image](https://github.com/user-attachments/assets/602bc78e-bf63-4d4f-8b63-dee484ce37d0)

*Edit the puppet config file:

![image](https://github.com/user-attachments/assets/1ad22308-380a-4d10-9ce7-3554e82a5331)

* Restart the puppet master with the following command:
```
sudo systemctl start puppetserver
sudo systemctl enable puppetserver
```
* Check is puppet is running in the mgmt-e server with the following command:
```
sudo /opt/puppetlabs/bin/puppet agent --test
```
![{C2C01ECC-8748-491C-8DA1-FF0FDBDE5195}](https://github.com/user-attachments/assets/1e80032b-a034-4fc9-8fb0-9f176c3e1ddd)

![image](https://github.com/user-attachments/assets/0c3d95e4-c31a-4bd6-9176-fcd1a88c5a12)

# TICKER ID : 173  [Expand Puppet Configuration Management System](https://rt.dataraster.com/Ticket/Display.html?id=173)
* In this ticket I have to make sure that puppet is configured in the rest of the server and I have done the testing part for ** backup-e ** server to do this I have to add the following line of code in the mgmt-e server in the site.pp:
![image](https://github.com/user-attachments/assets/ca4ba9c7-27d1-41ff-b6ac-91e3e7776e48)
* Now I have to test the ssl certificate if its working for the mgmt-e server:
![image](https://github.com/user-attachments/assets/2fc3e6ce-ffd3-4120-bc40-5157fd565449)
* As we can see the ssl certificate has been assigned to the mgmt-e server which is the puppet client we will now test the backup-e server:
![image](https://github.com/user-attachments/assets/3a832358-eb3d-42b0-aad1-1889661a7a11)
![image](https://github.com/user-attachments/assets/a617d284-93b4-44f1-9f5a-567acf5bc940)

# TICKET ID:196  [Configure Time Synchronization Across Servers Using Puppet](https://rt.dataraster.com/Ticket/Display.html?id=196)
 To resolve this ticket I have taken the following measures ands steps:
* I created the module directory structure using the following command:
```
sudo mkdir -p /etc/puppetlabs/code/modules/ntp_service/{manifests,files,templates}
```
* Created the init.pp file using the following command:
```
sudo touch /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp
```
* Edit the init.pp file and entered the following block of code: 
```
class ntp_service {
include ntp_service::install, ntp_service::config, ntp_service::service
}
class ntp_service::install {
package { "ntp":
ensure => present,
}
}
class ntp_service::config {
if $hostname == "mgmt-x" {
$restrict = "restrict 10.25.0.0 mask 255.255.0.0 nomodify notrap"
$server = "server 127.127.1.0"
$fudge = "127.127.1.0 stratum 10"
} else {
$restrict = ""
$server = "server mgmt-x prefer"
$fudge = ""
}
file { "/etc/ntp.conf":
ensure => present,
owner => "root",
group => "root",
mode => "0444",
content => template("ntp_service/ntp.conf.erb"),
}
}
class ntp_service::service {
service { "ntp":
ensure => running,
enable => true,
}
}
```
![image](https://github.com/user-attachments/assets/ad47351e-a3aa-487c-ae53-53c0b92ceadb)

* Now to apply the module we have to add the following line of code in our /etc/puppetlabs/code/manifests/site.pp :
```
include ntp_services
```

# TICKET ID: 207 [Create and Apply Puppet Module for MariaDB on DB Server](https://rt.dataraster.com/Ticket/Display.html?id=207)

* For this ticket I have done the verification part if mysql is running in my db-e server:
![image](https://github.com/user-attachments/assets/6799a863-a051-4fd8-8d52-e21afe9b2e05)
![image](https://github.com/user-attachments/assets/00248425-7e47-4ad7-831c-d03c23aecc4b)
![image](https://github.com/user-attachments/assets/7f35dad2-fda0-4752-aea0-852761f9ee62)
![image](https://github.com/user-attachments/assets/7f645cf7-3f70-4d27-ad6a-cc09ab524264)

# TICKET ID: 214 (MAHDI & SOPHIE) [Set Up Nagios Monitoring Using Puppet Module](https://rt.dataraster.com/Ticket/Display.html?id=214)

For this ticket me and Sophie collaborated together to get our scripts working properly and efficiently

### nagios/manifests/init.pp
```
class nagios {
  include nagios::install
  include nagios::config
  include nagios::service
}
```
### nagios/manifests/install.pp
```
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
### nagios/manifests/service.pp
```
class nagios::service {
  service { 'nagios4':
    ensure     => running,
    enable     => true,
    hasstatus  => true,
    hasrestart => true,
  }
}
``` 
### nagios/manifests/config.pp
```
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
 
  # Manage htpasswd file for Nagios web login
  file { '/etc/nagios4/htpasswd.users':
    ensure  => file,
    content => template('nagios/htpasswd.users.erb'),
    owner   => 'nagios',
    group   => 'nagios',
    mode    => '0640',
  }
 
  # Ensure the conf.d directory exists
  file { '/etc/nagios4/conf.d':
    ensure  => directory,
    owner   => 'nagios',
    group   => 'puppet',
    mode    => '0775',
  }
 
  # Define a Nagios host to monitor the database server
  nagios_host { 'db-e':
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
* The above are the code that we came up with for complete this ticket to install nagios in our management server (mgmt-e) and we have tested it with the command:
```
sudo puppet agent --test
```
![5f02f74e-f17f-4174-a839-19fec9ae6629](https://github.com/user-attachments/assets/38e83c9d-2315-41af-bd09-14ecd553aa56)

* below are few tests Sophie has done:
![7235b206-c784-4342-81f0-27586ca1256a](https://github.com/user-attachments/assets/6ec526fd-4ee9-451d-b83b-9e72d6db5149)
![e01a8975-f967-47ca-a09f-00069c77eefe](https://github.com/user-attachments/assets/a84e9981-7e05-4e4f-bba1-1369b9f86ce7)

# TICKET ID: 214 [Set Up Nagios Monitoring Using Puppet Module](https://rt.dataraster.com/Ticket/Display.html?id=214)

For this ticket I have to configure Nagios monitoring by doing the following tasks:


Set up nagios.cfg and define hosts to monitor
![{42269E63-0B70-4DA3-BD84-D4869F8450E0}](https://github.com/user-attachments/assets/a7443542-7315-492d-9349-e6fb8a298c2d)

* Ensure Puppet manages Nagios configuration files
Monitor the database server

* Add configuration for monitoring the database server
![{41176685-FA9C-4A75-85F8-A2CD8C00D31D}](https://github.com/user-attachments/assets/f003d817-7286-416d-8535-7ba8943137e7)

* Ensure Puppet applies configurations
![image](https://github.com/user-attachments/assets/68e4b28f-43d7-49d8-a531-de87972fef2d)

* Validate that Puppet applies changes without issues
Restart the Nagios service after configuration updates
![{EEC68281-F814-468E-9655-4C7C51F60C8B}](https://github.com/user-attachments/assets/39f8751c-7c27-4b03-a005-76509f89f603)

* Test Monitoring
To test if the configuration has been applied we can view it in the hosted site of nagios4 

![{77B0303B-4CB5-4100-AD86-5FFA3EFD2BF9}](https://github.com/user-attachments/assets/fb713c8a-e0ba-40e6-9b1e-57b8bc432781)

# TICKET ID: 230 [Expand Nagios Monitoring with Puppet](https://rt.dataraster.com/Ticket/Display.html?id=230)

For this ticket I have been assigned to carry out the following tasks:
Tasks Summary:

- Define Nagios Hosts:
* Add nagios_host resources for all servers (app-e, backup-e, and mgmt-e).
* Ensure all host configurations are written to /etc/nagios4/conf.d/ppt_hosts.cfg.

To achieve this task we have to go to the following directory **"/etc/puppetlabs/code/modules/nagios/manifests"** and add the following line of code:

```
nagios_host { "mgmt-e":
target => "/etc/nagios4/conf.d/ppt_hosts.cfg",
alias => "mgmt",
check_period => "24x7",
max_check_attempts => 3,
check_command => "check-host-alive",
notification_interval => 30,
notification_period => "24x7",
notification_options => "d,u,r",
mode => "0444",
}

nagios_host { "apps-e":
target => "/etc/nagios4/conf.d/ppt_hosts.cfg",
alias => "apps-e",
check_period => "24x7",
max_check_attempts => 3,
check_command => "check-host-alive",
notification_interval => 30,
notification_period => "24x7",
notification_options => "d,u,r",
mode => "0444",
}

nagios_host { "backup-e":
target => "/etc/nagios4/conf.d/ppt_hosts.cfg",
alias => "backup-e",
check_period => "24x7",
max_check_attempts => 3,
check_command => "check-host-alive",
notification_interval => 30,
notification_period => "24x7",
notification_options => "d,u,r",
mode => "0444",
}

```

![{937A479C-84C3-41F6-9654-8490DED1A42A}](https://github.com/user-attachments/assets/e3129c38-07f3-431e-847f-5b425bab1463)

* After the following step we will save the file and run the following command and restart the services as well
```
sudo /opt/puppetlabs/bin/puppet agent --test
sudo systemctl restart nagios4.service
sudo systemctl restart apache2.service
```
* Here is the results of our configuration:

![{48AB60C4-5BFB-4E3E-AC0E-EF7C59A7B768}](https://github.com/user-attachments/assets/a0ff73e6-e252-4b00-8499-e254973cba2b)

# TICKET ID: 239 [Resolve MariaDB Service Check Failures in Nagios](https://rt.dataraster.com/Ticket/Display.html?id=239)
Tasks Summary:

- Diagnose Monitoring Failure:
• Review current Nagios MariaDB check configuration
• Examine service check logs and error messages
• Verify MariaDB server accessibility and credentials

To achieve this tasks lets do the following steps:

* First of all lets go and look into the mariadb files in the following directory **"/etc/puppetlabs/code/modules/mariadb/files"** and we can see that there is a file name **"50-server.cnf"** Created by **sophie** lets review this and see will find a line where it says **bind address** we need it to change it to:
```
bind-address    = 0.0.0.0

```
![{529A9C1F-42B3-4DC6-994A-7CAEF9D923C7}](https://github.com/user-attachments/assets/aa32f7d4-6188-4f14-9077-154ceeec16fa)
![{F8B9987E-2E02-4F75-9862-AA36A220A7DC}](https://github.com/user-attachments/assets/dba5426c-1e1d-4be4-90c7-2efb41009d51)

* Now we close and save the files and run the puppet test command in **mgmt-e** and **db-e**
```
sudo /opt/puppetlabs/bin/puppet agent --test
```
![{9C2B5CF0-6546-4FCC-9CFA-7FFA53EEA840}](https://github.com/user-attachments/assets/3c1b5b81-17a3-4d71-82a6-9637765fc53d)
![{C1DC33B3-8F28-4072-8338-84CD3A262F60}](https://github.com/user-attachments/assets/2c6cf741-b147-49ad-9797-df02b32488f6)

* Now lets test and see by restarting mariadb and checking its status:
```
sudo systemctl restart mariadb 
sudo systemctl status mariadb
```
![{FFDE56B3-7362-453D-A6DF-BA7714DB05EA}](https://github.com/user-attachments/assets/ed7ea18b-4294-47b3-a179-4cebf7052bf8)

- Testing & Validation:
• Verify successful checks in Nagios web interface.
• Confirm alerting works as expected.

![{BCA5A14B-66D8-4B56-8938-CC1DFB05CFCD}](https://github.com/user-attachments/assets/f90e1c7d-405a-40e3-8a41-db840ab8af0a)

# TICKET ID: 248 [Configure NRPE for Remote Server Monitoring](https://rt.dataraster.com/Ticket/Display.html?id=248) (Mahdi & Sophie)

* To complete this task I Have taken the following steps:
I created a directory named nrpe and add the following line of code in it:
```
allowed_hosts=mgmt-e

command[check_root_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /

```
![{E4522B69-A5D8-4B9C-8836-8ACBC643B7B8}](https://github.com/user-attachments/assets/345301ae-a37c-4683-b3d5-b7ed50414a38)
![{ADECAC92-0517-4E8E-8F0E-4A3002F7F673}](https://github.com/user-attachments/assets/d4a2446e-9dab-4ef9-a75d-f67d8cde1b0c)

* I then created a file named nrpe.cfg in the file's directory
![{2412CF0A-01F3-467A-96A3-94C0F5630D32}](https://github.com/user-attachments/assets/a9d95ea1-81e8-4c98-b057-552b7d34397d)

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
![{7F171DB1-88B1-4255-A9F8-0A0051C79F70}](https://github.com/user-attachments/assets/fc0a0a5a-cc6f-4a67-8b17-dc2d97b5b414)

![{D61AB1FB-EC8F-4ADE-837C-C95415B19AD2}](https://github.com/user-attachments/assets/b86df184-8d43-4d18-b9fc-4a965ac288cc)

# TICKET ID:259 [Implement Slack Alert Notifications for Nagios Monitoring](https://rt.dataraster.com/Ticket/Display.html?id=259)

* To complete this task I done the test for the slack alert system and its working, here are the screenshot of my tasks accomplised:
![image](https://github.com/user-attachments/assets/c447e02e-32ae-4bba-982f-e6f0f5cf8766)
![image](https://github.com/user-attachments/assets/a10e8040-d9a6-4245-a0e9-4416707edba9)
![image](https://github.com/user-attachments/assets/2d6a5397-ab69-4caf-8862-3aeb5060b6f8)


