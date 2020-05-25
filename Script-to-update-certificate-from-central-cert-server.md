
### #!/bin/bash
### #
### # Script to update certificate from central cert server /by Arthur Petrosyan (arthur@sci.am)/
### #
### # Version 2.1 - for multiple services - defined by 3rd positional parameter set to ${SERVICE2RELOAD}
### #
### # Requirements:
### # 1. Install "rsync" & "openssl"  packages
### # 2. Optionally install "mailutils" package to send report to "MAIL2" address.
### #    NOTE! Since possibly 'postfix' will be installed, you might want to confgure it for local use only
### #     by changing interfaces line to look this way: "inet_interfaces = loopback-only"
### #     in "/etc/postfix/main.cf" and running "/etc/init.d/postfix reload"
### #    Also make sure to uncomment appropriate 2 lines below, where "MAIL2" appears
### # 3. Generate Keypair in "${LECERT_KEYPATH}" directory
### #     mkdir -p /etc/ssl/lecert/.ssh
### #     chmod 700 /etc/ssl/lecert/.ssh
### #     ssh-keygen -t rsa -b 4096 -f /etc/ssl/lecert/.ssh/id_rsa
### #
### # 4. Provide "/etc/ssl/lecert/.ssh/id_rsa.pub" public key to "${LECERT_SERVER}"
### #    to be installed for user "${LECERT_SSH_USR}" in  "~/.ssh/authorized_keys"
### #
### # 5. Add cron job to update certificate:
### #    #Check Wildcard Certificate Update each Monday at 3:20
### #    20 3 * * 1 /usr/local/bin/rsync-lecert-cl <domain_name> <client_name> [service_to_reload]
### #
### #
### # First we check if positional parameters are present
### # ${1} should be the domain we want wildcard cert to be rsynced
### if [[ $# = 0 ]]
### then
### echo
### echo "Script to update given certificate from central LECERT server (Client version)"
### echo "    Usage:  <domain_name>" "<client_name>" "[service_to_reload:service_to_reload:service_to_reload]"
### echo "           2nd parameter - is LECERT client name suffix provided to client"
### echo "           3rd parameter - [service_to_reload] can be given as several services separated by :"
### echo "                           valid [service_to_reload] - apache2, nginx, dovecot, postfix"
### exit
### fi

### # Define some variables
### LECERT_KEYPATH=/etc/ssl/lecert/.ssh/id_rsa
### LECERT_SSH_USR="lec-cl-"${2}
### LECERT_SSH_PORT=22022
### LECERT_SERVER=lecert.asnet.am
### LECERT_CERTDIR=./star.${1}
### SERVICE2RELOAD=${3}
### MAIL2=arthur@sci.am
### LOCAL_CERTPATH=/etc/ssl/lecert
### REPFILE=/tmp/rsrep2send.${1}
### RSYNCTMPFILE=/tmp/rsync-tmp.${1}

### echo "" > $REPFILE
### echo "************************************************************" >> $REPFILE
### echo "Check for Wildcard Certificate Updates" >> $REPFILE
### echo "************************************************************" >> $REPFILE
### echo "Running rsync..." >> $REPFILE
### echo "Below any local changes will appear:" >> $REPFILE
### /usr/bin/rsync -a  --log-file=$RSYNCTMPFILE --delete -e "ssh -p $LECERT_SSH_PORT -i $LECERT_KEYPATH -l $LECERT_SSH_USR" \
### "$LECERT_SERVER:$LECERT_CERTDIR" $LOCAL_CERTPATH

### cat $RSYNCTMPFILE >> $REPFILE

### echo "" >> $REPFILE

### echo "************************************************************" >> $REPFILE
### echo "Checking Certificate Validity Locally on cert file:" >> $REPFILE
### echo "************************************************************" >> $REPFILE
### openssl x509 -issuer -subject -dates -noout -in $LOCAL_CERTPATH/star.${1}/cert.pem  >> $REPFILE
### echo "************************************************************" >> $REPFILE
### echo "" >> $REPFILE

### IFS=':'                               # hyphen (:) is set as delimiter
### read -ra SRV2R <<< "$SERVICE2RELOAD" # $SERVICE2RELOAD is read into an array as tokens separated by IFS
### for SRVN in "${SRV2R[@]}"; do         # access each element of array
### case $SRVN in
###   apache2|nginx)
###         SRVPORT=443
###         echo "Reloading Service: $SERVICE2RELOAD"                           >> $REPFILE
###         /usr/sbin/service $SERVICE2RELOAD reload                            >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "" >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "Now Checking Certificate Validity Locally per service port:" >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "Checking $SERVICE2RELOAD service cert date at port $SRVPORT"          >> $REPFILE
###         openssl s_client -connect localhost:$SRVPORT < /dev/null 2> /dev/null | openssl x509 -text | grep "After" >>$REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "" >> $REPFILE
###         ;;
###   dovecot)
###         SRVPORT=993
###         echo "Reloading Service: $SERVICE2RELOAD"                           >> $REPFILE
###         /usr/sbin/service $SERVICE2RELOAD reload                            >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "" >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "Now Checking Certificate Validity Locally per service port:" >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "Checking $SERVICE2RELOAD service cert date at port $SRVPORT"          >> $REPFILE
###         openssl s_client -connect localhost:$SRVPORT < /dev/null 2> /dev/null | openssl x509 -text | grep "After" >>$REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "" >> $REPFILE
###         ;;
###   postfix)
###         SRVPORT=465
###         SRVPORT=993
###         echo "Reloading Service: $SERVICE2RELOAD"                           >> $REPFILE
###         /usr/sbin/service $SERVICE2RELOAD reload                            >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "" >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "Now Checking Certificate Validity Locally per service port:"  >> $REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "Checking $SERVICE2RELOAD service cert date at port $SRVPORT"          >> $REPFILE
###         openssl s_client -connect localhost:$SRVPORT < /dev/null 2> /dev/null | openssl x509 -text | grep "After" >>$REPFILE
###         echo "************************************************************" >> $REPFILE
###         echo "" >> $REPFILE
###         ;;
### esac

### done
### # end of for cycle
### IFS=' ' # reset to default value after usage

### #Send report by mail
### cat $REPFILE | mail -s "LECERT: ${1} Wildcard Certificate Update report on $(hostname) - $(date)" $MAIL2

### rm -f $RSYNCTMPFILE
### rm -f $REPFILE
