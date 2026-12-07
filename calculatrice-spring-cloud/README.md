# TP5 - Spring Cloud Config : calculatrice (FSS)

Modules : `eureka-service` (8761), `config-service` (9999), `calcul-service` (8081 / 8083),
`historique-service` (8082), `gateway-service` (8888).
Le depot de configuration `calculatrice-config-repo` est un dossier **voisin** de ce projet.

## Avant de lancer
1. Ouvrir `config-service/src/main/resources/application.properties` et mettre dans
   `spring.cloud.config.server.git.uri` le chemin ABSOLU de `calculatrice-config-repo`
   (`file:///C:/...`), ou definir la variable d'environnement `CONFIG_REPO_URI`.
2. Dans IntelliJ : File > Open > pom.xml racine > Open as Project, JDK 21.

## Ordre de lancement
eureka-service -> config-service -> calcul-service -> historique-service -> gateway-service

Instance 2 de calcul-service (partie F) : arguments `--server.port=8083 --spring.profiles.active=prod`
Instance 1 : `--spring.profiles.active=dev`. historique-service : `--spring.profiles.active=dev`.

## Sans IntelliJ
    mvn clean package -DskipTests
    java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
    java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar --spring.cloud.config.server.git.uri=file:///CHEMIN/calculatrice-config-repo
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.profiles.active=prod
    java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
    java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar

## Commits a faire dans calculatrice-config-repo (a rendre : git log --oneline)
E.1 : modifier calcul-service.properties (max-operande=2000, message "Limite relevee a 2000 (modification E.1)")
      git add . && git commit -m "Limite de calcul-service relevee a 2000"
E.3 : historique-service.properties (max-operations=2, message "Limite abaissee a 2 (modification E.3)")
      application.properties (calculatrice.equipe=Equipe Calculatrice - FSS (modification E.3))
      git add . && git commit -m "Limite d'historique-service abaissee a 2, nom d'equipe modifie"

## git log --oneline (a recopier)
...

## Reponses aux questions
...
