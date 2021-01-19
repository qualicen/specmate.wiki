Especially for the connectors (e.g. the Jira Connector) it is sometimes needed to install a self-signed ssl certificate in order that Specmate can communicate with the remote host.

1. Obtain the self signed certificate, e.g. by accessing the site with Chrome and exporting the certificate (https://www.wikihow.com/Export-Certificate-Public-Key-from-Chrome)

2. Use keytool to create a java keystore with the certificate (where jira.crt is your certificate): `keytool -importcert -trustcacerts -keystore keystore.p12 -storetype pkcs12 -alias jira -file jira.crt`. It will ask you for a password, that you need in the next step.

3. Run specmate using the following parameters: -Djavax.net.ssl.trustStore=/path/to/keystore.p12 -Djavax.net.ssl.trustStorePassword=[YOUR KEYSTORE PASSWORD] \