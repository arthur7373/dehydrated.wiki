Config for Apache:

SSLCertificateFile              /etc/ssl/lecert/star.asnet.am/cert.pem
SSLCertificateChainFile         /etc/ssl/lecert/star.asnet.am/fullchain.pem
SSLCertificateKeyFile           /etc/ssl/lecert/star.asnet.am/privkey.pem

Config for Nginx:

ssl_certificate /etc/ssl/lecert/star.asnet.am/fullchain.pem;
ssl_certificate_key /etc/ssl/lecert/star.asnet.am/privkey.pem;

Config for Dovecot:

ssl_ca = </etc/ssl/lecert/star.sci.am/fullchain.pem
ssl_cert = </etc/ssl/lecert/star.sci.am/cert.pem
ssl_key = </etc/ssl/lecert/star.sci.am/privkey.pem

Config for Postfix:

smtpd_tls_CAfile = /etc/ssl/lecert/star.sci.am/fullchain.pem
smtpd_tls_cert_file = /etc/ssl/lecert/star.sci.am/cert.pem
smtpd_tls_key_file = /etc/ssl/lecert/star.sci.am/privkey.pem

smtp_tls_CAfile = /etc/ssl/lecert/star.asnet.am/fullchain.pem
smtp_tls_cert_file = /etc/ssl/lecert/star.asnet.am/cert.pem
smtp_tls_key_file = /etc/ssl/lecert/star.asnet.am/privkey.pem

