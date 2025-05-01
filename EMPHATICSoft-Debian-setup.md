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

4.1:source /exp/emph/app/users/[username]/customdir/emphaticsoft/setup/setup_emphatic.sh

4.2:sl7-emph

current shell:Apptainer>

4.3:cd /exp/emph/app/users/[username]/customdir

4.4:mkdir /exp/emph/app/users/[username]/customdir/build

5.1:cd /exp/emph/app/users/[username]/customdir/build

5.2:source /exp/emph/app/users/[username]/customdir/emphaticsoft/ups/setup_for_development -p

6.1: buildtool --generator=ninja

### Reenter Apptainer Mode

0.0: computer@user:/home\$kinit username@FNAL.GOV


0.1:computer@user:/home\$ssh -Y username@emphaticgpvm0X.fnal.gov

1.1:[username@emphaticgpvm0X]$source /exp/emph/app/users/[username]/customdirectory/emphaticsoft/setup/setup_emphatic.sh

1.2:[username@emphaticgpvm0X]$sl7-emph
