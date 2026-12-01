# TP-JDBC-réponse


## Q1 - Coordonnées Maven
- groupId : `sn.isep.dbe`
- artifactId : `isepcash-jdbc`
- version : `1.0-SNAPSHOT`

Rôle : C'est l'identité unique du projet. Maven l'utilise pour nommer le jar et pour le retrouver dans le dépôt local / distant. Sans ces 3 coordonnées, Maven ne peut pas identifier le projet.

## Q2 - Où Maven a stocké le driver MySQL ?
Chemin local (Windows) :C:\Users\pc\.m2\repository\com\mysql\mysql-connector-j\9.1.0\mysql-connector-j-9.1.0.jar

Maven télécharge toutes les dépendances dans le dépôt local `~/.m2/repository` et les réutilise pour tous les projets, pas besoin de les re-télécharger.

## Q3 - Résultat de `mvn dependency:tree`
sn.isep.dbe:isepcash-jdbc:jar:1.0-SNAPSHOT
+- com.mysql:mysql-connector-j:jar:9.1.0:compile
\- com.google.protobuf:protobuf-java:jar:4.26.1:compile

Dépendance apparue sans l'avoir écrite : `com.google.protobuf:protobuf-java:4.26.1`
C'est une dépendance transitive : elle est nécessaire au driver MySQL pour fonctionner, donc Maven la télécharge automatiquement même si on ne l'a pas déclarée dans le pom.xml.

## Q4 - Contenu de `target/` et pourquoi ne pas le pousser ?
`target/` contient :
- `target/classes/sn/isep/isepcash/Main.class` (le code compilé)
- `target/generated-sources/`
- `target/maven-status/` et `maven-archiver/`

On ne le pousse pas sur GitHub car ce sont des fichiers générés. Ils sont lourds, inutiles à versionner, et peuvent être régénérés à tout moment avec `mvn compile`. C'est pour ça qu'on a mis `target/` dans le `.gitignore`.
