These are the general copy and paste instructions if you are using Debian or Ubuntu as opposed to WSL or Mac (Note, sh:[user@computer]directory/subdirectory/etc refers to the current working shell and directory])
### First Time Build
Step 0)  

computer@user:/home\$sudo apt install krb5-user

Step 1) 

computer@user:/home\$wget -O /etc/krb5.conf https://web.stanford.edu/dept/its/support/kerberos/dist/krb5.conf

Step 2) 

sh: 

computer@user:/home\$kinit username@FNAL.GOV


computer@user:/home\$ssh -K -Y username@emphaticgpvm0X.fnal.gov

Step 3) 
sh: 

[username@emphaticgpvm0X]$ -p /exp/emph/app/users/[username]

[username@emphaticgpvm0X]$cd /exp/emph/app/users/[username]

Step 4) 

[username@emphaticgpvm0X]$git clone https://github.com/EmphaticSoft/emphaticsoft

Step 5) 

[username@emphaticgpvm0X]$

[username@emphaticgpvm0X]$

[username@emphaticgpvm0X]$


Step 6) 

cd /exp/emph/app/users/[username]/<directory-you-chose>/build
source /exp/emph/app/users/[username]/<directory-you-chose>/emphaticsoft/ups/setup_for_development -p

Note: You must run this "source" command within the build directory

### Recurring Initialization

Step 0) 

computer@user:/home\$kinit username@FNAL.GOV

computer@user:/home\$klist

computer@user:/home\$ssh -Y username@emphaticgpvm0X.fnal.gov

Step 1) 

[username@emphaticgpvm0X]$source /exp/emph/app/users/[username]/<directory-you-chose>/emphaticsoft/setup/setup_emphatic.sh

[username@emphaticgpvm0X]$sl7-emph

[username@emphaticgpvm0X]$cd /exp/emph/app/users/[username]/<directory-you-chose>/


2) 


