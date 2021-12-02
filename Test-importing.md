SE Linux Notes
Skip to end of metadata
Created by Cross, Ray, last modified on 11/19/2021Go to start of metadata
1Basics
1.1Top problem issues:
1.2Is it running 
1.3To see processes running with SELinux attributes
1.4SELinux Alerts
1.5Software 
1.6Reports and error messages:
1.6.1Troubleshooting SELinux AVC Messages on the Command Line
1.7 list all current rules in your filesystem:
1.8List users
1.9List roles:
2Policy
2.1listing policy
2.1.1Installing the SELinux policy
2.1.2ASC build policy:
2.1.3Restore Linux context:
3Reference
Basics


SELinux uses a modular design for its policies, similar as how the Linux kernel uses modules
a policy store is used to keep track of loaded policy modules and settings, and is governed through the SELINUXTYPE setting in /etc/selinux/config
the semodule tool is used to load, unload, ... SELinux policies
labeling
    Have the format Is in the format user:role:type:level 

Looking at type and type enforcement 
ls -Z /var/www/uglabs.cbc.osu.edu/cgi/cgi-test/pymol.pl

unconfined_u:object_r:httpd_sys_script_exec_t:s0 /var/www/uglabs.cbc.osu.edu/cgi/cgi-test/pymol.pl



Top problem issues:
The following sections describe the top three causes of problems: labeling problems, configuring Booleans and ports for services, and evolving SELinux rules.

Is it running 


getenforce
cat /etc/sysconfig/selinux 

To see processes running with SELinux attributes
ps auxZ | grep httpd




SELinux Alerts


/var/log/audit/audit.log



Summary See what is wrong

cat /var/log/audit/audit.log | audit2allow

Detail

cat /var/log/audit/audit.log | audit2allow -w

Software 


yum install setroubleshoot setools


root@cbc-011757557 ~# yum list installed | grep -i selinux

libselinux.x86_64               2.5-12.el7              @anaconda/7.5           

libselinux-devel.x86_64         2.5-12.el7              @anaconda/7.5           

libselinux-python.x86_64        2.5-12.el7              @anaconda/7.5           

libselinux-utils.x86_64         2.5-12.el7              @anaconda/7.5           

pcp-selinux.x86_64              3.12.2-5.el7            @anaconda/7.5           

selinux-policy.noarch           3.13.1-192.el7_5.4      @rhel-7-workstation-rpms

selinux-policy-targeted.noarch  3.13.1-192.el7_5.4      @rhel-7-workstation-rpms



Reports and error messages:


Create a report 

sealert -a /var/log/audit/audit.log




Each report will describe each issue and explain how to resolve them.   Coomands to creates an SELinux policy that will then be applied to the problematic file are provided



We want Apache (httpd) to have getattr access on the index.html file, to allow it to be served to a user when they access our website. The solution presented to us explains that we need to do the following:

Apply the appropriate SELinux file context for Apache (httpd_sys_content_t) to the index.html file by running the following command to create a policy for it:
semanage fcontext -a -t httpd_sys_content_t '/webapps/app1/html/index.html'
With the policy created, we now can apply it to the file anytime by using the restorecon command.
restorecon -v '/mywebapps/app1/html/index.html'




Troubleshooting SELinux AVC Messages on the Command Line
When SELinux denies an action, an Access Vector Cache (AVC) message is logged to the /var/log/audit/audit.log and /var/log/messagesfiles or the journald daemon logs it. If you suspect that SELinux denied an action that you attempted to do, follow these basic troubleshooting steps:



1 - Use the ausearch utility to find any recent AVC messages and confirm that SELinux denies the action:


ausearch -m AVC,USER_AVC -ts recent
# The -m option specifies what kind of information ausearch returns.The -ts option specifies the time stamp. For example -ts recentreturns AVC messages from the last 10 minutes or -ts today returns messages from the whole day.Looking at rules


2 - Use the journalctl utility to view more information about the AVC message:

journalctl -t setroubleshoot --since=14:20


3 - Use the sealert utility to further inspect the AVC message:

3 - sealert -l e9d8fa2e-3608-4ffa-9e72-31a1b85e460b




The Z option is also used with other commands, such as ls, cp, id, and others. For instance, to view your security context:

# id -Z


Looking at contexts 



 list all current rules in your filesystem:


semanage fcontext -l


List all available file contexts (which you may choose from when assigning contexts to your files):

seinfo -t


List users
 seinfo -u



Users: 8

   sysadm_u

   system_u

   xguest_u

   root

   guest_u

   staff_u

   user_u

   unconfined_u



List roles:
seinfo -r



Roles: 14

   auditadm_r

   dbadm_r

   guest_r

   staff_r

   user_r

   logadm_r

   object_r

   secadm_r

   sysadm_r

   system_r

   webadm_r

   xguest_r

   nx_server_r

   unconfined_r

Policy
listing policy
semodu

semodule -l



Find a policy that you loaded locally

semodule -l | grep my

my-geoclue 1.0

my-gnomesessionc 1.0

my-krb5child 1.0

mysql 1.14.1

mythtv 1.0.0



To delete a policy that you loaded locally

semodule -r my-geoclue



The policy store

root@cbc-011757557 ~# sestatus | grep Loaded
Loaded policy name: targeted



root@cbc-011757557 ~# grep ^SELINUXTYPE /etc/selinux/config

SELINUXTYPE=targeted



Installing the SELinux policy
Most binary distributions build the SELinux policy in advance, and provide packages that install the binary modules on the file system. Gentoo of course builds the policy through its package management, but in the end, the binary policy modules will be installed on the file system as well. Installing the files on the file system does not enable the policy. Unlike with Linux kernel modules, which can be automatically loaded (if needed) when they are located in the right directory, SELinux requires policy modules to be explicitly loaded (by the administrator or through its configuration).

On most systems, the policy files are stored in /usr/share/selinux/strict. If you take a look in this directory, you will find lots of files with the .pp suffix:

root@cbc-011757557 ~# ls /usr/share/selinux/targeted

base.lst  modules-base.lst  modules-contrib.lst  nonbasemodules.lst



ASC build policy:


root@cbc-011757557 ~# rpm -ql selinux-policy.noarch 

/etc/selinux

/etc/selinux/config

/etc/sysconfig/selinux

/usr/lib/rpm

/usr/lib/rpm/macros.d

/usr/lib/rpm/macros.d/macros.selinux-policy

/usr/lib/tmpfiles.d/selinux-policy.conf

/usr/share/selinux

/usr/share/selinux/packages



root@cbc-011757557 ~# rpm -ql selinux-policy-targeted.noarch | wc

   1679    1679   88357









Creating policies



semanageto add a new context:

# semanage fcontext -a -t httpd_sys_content_t '/srv/www(/.*)?'
# semanage fcontext -l | grep '/srv/www'
/srv/www(/.*)?                                     all files          system_u:object_r:httpd_sys_content_t:s0
Restore Linux context:
https://www.thegeekstuff.com/2017/05/restorecon-examples/

restorecon tool is used to set default contexts on files and directories, according to policy. 
# restorecon -Rv /srv/www