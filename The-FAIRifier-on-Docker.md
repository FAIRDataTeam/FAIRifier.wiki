If you want to run the FAIRifier without bothering about whats under the hood we recommend you use the docker builds on docker hub (this list might grow):

* [dtlfair/fairifier:latest](https://hub.docker.com/r/dtlfair/fairifier/)

This docker image runs the fairifier on port 80 of the docker assigned ip.
To add configuration for virtuoso or FTP resources create the following file:
```
<xml>
<pushToFtp>
<enabled>true</enabled>
<username>myftpusername</username>
<password>myftppassword</password>
<host>ftp://127.0.0.1</host>
<directory>/</directory>
</pushToFtp>
<pushToVirtuoso>
<enabled>true</enabled>
<username>myvirtuosousername</username>
<password>myvirtuosopassword</password>
<host>http://127.0.0.1:8890/</host>
<directory>/DAV/home/dba/rdf_sink/</directory>
</pushToVirtuoso>
</xml>
```
Put this file in a local directory called configuration.
you can use this file with the following command:
```
docker run -P --network=host -v <path to configuration folder>/configuration:/configuration -d dtlfair/fairifier:latest
```
