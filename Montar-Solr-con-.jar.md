1. Descargamos http://archive.apache.org/dist/lucene/solr/3.6.1/apache-solr-3.6.1.tgz
2. Descomprimimos `tar xzvf apache-solr-3.6.1.tgz`
3. Creamos carpeta `sudo mkdir /opt/solr`
4. Añadimos permisos para nuestro usuario `sudo chown nombreusuario:nombreusuario /opt/solr`
5. Instalamos openjdk8 `sudo apt-get -y install openjdk-8-jdk`
6. Copiamos la carpeta example al directorio creado antes `cp -R apache-solr-3.6.1/example /opt/solr`
7. Descargamos el último backup del solr de bit y lo descomprimimos
8. Borramos todo el contenido de la carpeta /opt/solr/example/solr/data `sudo rm -r /opt/solr/example/solr/data/*`
9. Copiamos los siguientes directorios del backup a la carpeta de datos del solr
   * `cp home/bit/solr_data_clon_2017_03_28/bit/index/* /opt/solr/example/solr/data/index/.`
   * `cp home/bit/solr_data_clon_2017_03_28/bit/spellchecker/* /opt/solr/example/solr/data/spellchecker/.`
10. Nos descargamos el schema.xml del solr de bit `scp bit@bit.bufetedemarketing.com:/home/bit/sites/bit/current/solr/conf/schema.xml /opt/solr/example/solr/conf/schema.xml`
11. Creamos el usuario de solr en nuestro sistema `sudo useradd -d /opt/solr -s /sbin/false solr
&& sudo chown solr:solr -R /opt/solr`
12. Vamos a la carpeta y levantamos el solr `cd /opt/solr && java -jar start.jar`