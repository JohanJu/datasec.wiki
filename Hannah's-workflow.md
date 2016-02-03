**create self-signed certificate (can be used to sign other certificates)**

openssl req -x509 -new -out MYCERT.crt -keyout MYKEY.key -days 365

**Truststore:**

keytool -import -file C:\cascerts\firstCA.cert -alias firstCA -keystore myTrustStore

**Keystore:**

keytool -keystore clientkeystore -genkey -alias client

> Enter keystore password: password

> What is your first and last name?

> [Unknown]: Hanna Lindblad (elt13hli)/ Johan Ju (elt12jju)/ Otto Nilsson (ael09oni9)/ Dwight Lidman dat13 dli

> What is the name of your organizational unit?
> [Unknown]: 

> what is the name of your organization?
> [Unknown]:

> What is the name of your City or Locality?
> [Unknown]: 

> What is the name of your State or Province?
> [Unknown]: 

> What is the two-letter country code for this unit?
> [Unknown]: 

> Is<CN=development.sun.com, OU=Development, O=Sun, L=Monrovia, ST=California, 
> C=US> correct?

> [no]: yes

> Enter key password for <client>
>     (RETURN if same as keystore password):

keytool -keystore clientkeystore -certreq -alias client -keyalg rsa -file client.csr

**Sign a Certificate Signing Request**

openssl x509 -req -in MYCSR.csr -CA MY-CA-CERT.crt -CAkey MY-CA-KEY.key -CAcreateserial -out MYCERT.crt -days 365

**Import certificates to keystore:**

keytool -import -keystore clientkeystore -file CARoot.cer -alias theCARoot

keytool -import -keystore clientkeystore -file client.cer -alias client

https://docs.oracle.com/cd/E19509-01/820-3503/ggfgo/index.html
https://shib.kuleuven.be/docs/ssl_commands.shtml#keytool