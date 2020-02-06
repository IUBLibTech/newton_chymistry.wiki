The newton_chymistry web application is an XProc pipeline, which is hosted by a Java web Servlet called XProc-Z, which in turn is hosted in Apache Tomcat. The web application also uses an instance of Apache Solr as a search engine. 

# Install and configure Solr

Solr should be installed as a single server (i.e. not the cloud configuration) and configured to have a single database ("core") for each distinct instance of the chymistry web application. In this document the core is called "chymistry", though you can use a different name if you wish.

Download Solr 7 from https://lucene.apache.org/solr/downloads.html

Extract the install script from the tarball, and run it. This installs Solr as a service.

```bash
tar -xvf solr-7.6.0.tgz 
solr-7.6.0/bin/install_solr_service.sh --strip-components=2
solr-7.6.0/bin/install_solr_service.sh 
tar xzf solr-7.6.0.tgz solr-7.6.0/bin/install_solr_service.sh --strip-components=2
./install_solr_service.sh solr-7.6.0.tgz
```

Then create the Solr "core" (database), here called "chymistry"

```bash
cd /opt/solr/
bin/solr create -c chymistry
```

= Install and configure XProc-Z =

Configure the XProc-Z servlet with Solr base URI parameter which it will make available to newton_chymistry web app, so that it can talk to Solr. Note that the final component of the Solr base URI is the name of the Solr core, as defined above.

solr-base-uri