# Enable SSL
Rhasspy Mobile uses KTOR for the internal webserver, therefore an JKS certificate needs to be created.

## Create JKS File
1. you need oracle keytool installed
2. execute `keytool -keystore keystore.jks -alias sampleAlias -genkeypair -keyalg RSA -keysize 4096 -validity 3 -dname 'CN=localhost, OU=ktor, O=ktor, L=Unspecified, ST=Unspecified, C=US'`
3. Enter the password twice
4. Donwload keystore explorer http://keystore-explorer.org/downloads.html
5. open the gnerated keystore in keystore explorer and enter password
6. click on tools -> change KeyStore type -> bks-v1 and enter password
7. DONT FORGET TO CLICK SAVE
8. upload jks to android device


## Convert PEM to JKS

more information: https://ktor.io/docs/ssl.html#self-signed-code