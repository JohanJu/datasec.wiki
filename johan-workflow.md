* openssl x509 -req -days 360 -in client.csr -CA CA.crt -CAkey CA.key -CAcreateserial -out client.crt
* keytool -import -keystore clientkeystore -file client.crt -alias client
* keytool -list -keystore clientkeystore 
* keytool -import -keystore clientkeystore -file CA.crt -alias CA
* keytool -import -keystore clientkeystore -file client.crt -alias client
* git add -A
* git commit -m part6
* keytool -list -keystore clientkeystore 
* keytool -list -v -keystore clientkeystore 
* keytool
* keytool -gencert -help
* git status
* git commit -a -m part8
* git status
* git log
* keytool -import -file CA.crt -alias CA -keystore servertruststore
* keytool -keystore serverkeystore -genkey -alias server
* keytool -keystore serverkeystore -certreq -alias server -keyalg rsa -file server.csr
* openssl x509 -req -days 360 -in server.csr -CA CA.crt -CAkey CA.key -CAcreateserial -out server.crt
* keytool -import -keystore serverkeystore -file CA.crt -alias CA
* keytool -import -keystore serverkeystore -file server.crt -alias server