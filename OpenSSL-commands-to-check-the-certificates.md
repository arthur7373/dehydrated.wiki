`openssl x509 -text -noout -in  /etc/dehydrated/certs/.../cert.pem | grep DNS`

`openssl x509 -issuer -subject -dates -noout -in /etc/dehydrated/certs/.../fullchain.pem`


Check the cert at IMAP server

`openssl s_client -showcerts -connect <mailserver>:993`

Check the cert at SMTP server

`openssl s_client -showcerts -connect <mailserver>:465`

`openssl s_client -connect <mailserver>:465`

`openssl s_client -connect <mailserver>:25 -starttls smtp`









