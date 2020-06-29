Perform the following steps to activate https in Specmate
1. Create a new folder (e.g. specmate-home) copy all files from [here](https://github.com/qualicen/specmate/tree/develop/bundles/specmate-jettystarter/jettyhome/etc) into the folder specmate-home/etc/*
1. Copy the [Keystore file](https://github.com/qualicen/specmate/raw/develop/bundles/specmate-std-env/keystore.p12) into the working directory of Specmate
1. Start specmate with the following options
* -Djetty.ssl.port=8443 
* -Djetty.etc.config.urls='etc/jetty.xml,etc/jetty-ssl-context.xml,etc/jetty-http.xml,etc/jetty-ssl.xml,etc/jetty-https.xml,etc/jetty-deployer.xml,etc/jetty-rewrite.xml'
* -Djetty.home=[path-to-specmate-home]

