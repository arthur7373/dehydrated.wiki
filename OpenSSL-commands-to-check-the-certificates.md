openssl x509 -text -noout -in  /etc/dehydrated/certs/.../cert.pem | grep DNS

openssl x509 -issuer -subject -dates -noout -in /etc/dehydrated/certs/.../fullchain.pem




