These are the general copy and paste instructions if you are using Debian or Ubuntu as opposed to WSL or Mac (Note, sh:[user@computer]directory/subdirectory/etc$ refers to the current working shell and directory])
### First Time Build

 
Current shell:computer@user:/home\$

0.0:sudo apt install krb5-user

0.1:wget -O /etc/krb5.conf https://web.stanford.edu/dept/its/support/kerberos/dist/krb5.conf

1.1:kinit username@FNAL.GOV

1.1:ssh -K -Y username@emphaticgpvm0X.fnal.gov

Current shell:[username@emphaticgpvm0X]$

2.1:mkdir -p /exp/emph/app/users/[username]

2.2:cd /exp/emph/app/users/[username]/customdir

3.1:git clone https://github.com/EmphaticSoft/emphaticsoft

4.1:source /exp/emph/app/users/[username]/<directory-you-chose>/emphaticsoft/setup/setup_emphatic.sh

4.2:sl7-emph

4.3:cd /exp/emph/app/users/[username]/<directory-you-chose>/

4.4:

5.1:cd /exp/emph/app/users/[username]/<directory-you-chose>/build

5.2:source /exp/emph/app/users/[username]/<directory-you-chose>/emphaticsoft/ups/setup_for_development 

6.1: 

6.2:
### Recurring Initialization

Step 0) 

computer@user:/home\$kinit username@FNAL.GOV

computer@user:/home\$klist

computer@user:/home\$ssh -Y username@emphaticgpvm0X.fnal.gov

Step 1) 

[username@emphaticgpvm0X]$source /exp/emph/app/users/[username]/customdirectory/emphaticsoft/setup/setup_emphatic.sh

[username@emphaticgpvm0X]$sl7-emph

[username@emphaticgpvm0X]$cd /exp/emph/app/users/[username]/customdirectory/


2) 


