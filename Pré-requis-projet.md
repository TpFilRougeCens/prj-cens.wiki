## Configuration Projet
1. Download Wildfly V10.0.0 : http://download.jboss.org/wildfly/10.0.0.Final/wildfly-10.0.0.Final.zip
2. Unzip
3. Ouvrir IntelliJ V64bits : "C:\Program Files (x86)\JetBrains\IntelliJ IDEA 15.0.3\bin\idea64.exe"
4. Dans intelliJ : "Run/Debug Configuration" -> "Add" -> "Jboss server" -> "Local" -> Ajouter le seveur /!\ JDK : 1.8_73
5. Démarrer Serveur (Attention Nvidia utilise le port 9990)
5. access : http://127.0.0.1:9990/console
6. Menu "Deployement" -> "Add" -> "Upload a new deployment" --> Upload JDBC driver.jar (voir dossier "lib")
7. Menu "Configuration" -> "SubSystems" -> "Datasource" -> "Non-XA" -> "Add"
-> PostgreSQL Datasource<br>
-> Name : cens<br>
   JNDI : java:/cens<br>
-> "Dected Driver" -> postgresql<br>
-> Connection url : jdbc:postgresql://127.0.0.1:5432/cens<br>
   username : postgres<br>
   Password : P@ssword<br>
   Security domain : ""<br>
-> "Test Connection" -> "Finish"