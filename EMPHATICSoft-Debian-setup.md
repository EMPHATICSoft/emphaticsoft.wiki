These are the general copy and paste instructions if you are using Debian or Ubuntu as opposed to WSL or Mac (Note, home is represented as a tilde in the terminal).
### First Time Build
Step 0)  

computer@user:/home\$sudo apt install krb5-user

Step 1) 

computer@user:/home\$wget -O /etc/krb5.conf https://web.stanford.edu/dept/its/support/kerberos/dist/krb5.conf

Step 2) 

computer@user:/home\$kinit username@FNAL.GOV
computer@user:/home\$klist
computer@user:/home\$ssh -Y username@emphaticgpvm0X.fnal.gov

Step 3) 



Step 4) 



Step 5) 


Step 6) 


Step 7)



Step 8) 



Step 9) 



Step 10) 

### Recurring Initialization