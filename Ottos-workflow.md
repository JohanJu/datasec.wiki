# Ottos work (windows machine)

## 2.1 - Certificates, keystores and truststores
Creating private key:  
`C:\OpenSSL-Win32\bin\openssl genrsa -out ca.key 1024`  
Saved as: _ca.key_

Creating certificate:  
`C:\OpenSSL-Win32\bin\openssl req -new -x509 -key ca.key -out ca.crt -subj “/C=SE/L=Lund/O=LTH/CN=CA”`  
Saved as: _ca.crt_

**Answer to Question A**  
“-CAcreateserial” is a signing option that can be used the first time a CA is used to sign a certificate. It creates a serial number file (.srl, if it doesn’t already exist) containing a serial number.
The next time the CA is used to sign a certificate “-CAserial” is used instead to add information to the serial number file.


Creating a truststore using keytool:  
`C:\”Program Files (x86)”\Java\jre1.8.0_71\bin\keytool -import -file .\cacerts\ca.crt -keystore clienttruststore -storepass password`
