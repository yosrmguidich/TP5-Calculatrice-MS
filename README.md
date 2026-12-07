# TP5 – Spring Cloud Config : configuration centralisée de la « Calculatrice »

**Étudiant(e) :** Mguidich Yosr  **Filière :** MPSRCC1  **Matière :** Architecture MicroServices

## 1. Présentation
Le TP4 (eureka, passerelle, 2 × calcul-service, historique-service) est complété par un **serveur de configuration** (`config-service`, port 9999) qui lit un **dépôt Git** (`calculatrice-config-repo`) et sert leurs propriétés aux microservices au démarrage. On ajoute les profils `dev` / `prod` et le rechargement à chaud (`POST /actuator/refresh`).

| Programme | Port | Rôle |
|---|---|---|
| eureka-service | 8761 | Annuaire |
| config-service | 9999 | Serveur de configuration (lit le dépôt Git) |
| calcul-service | 8081 / 8083 | Client de configuration, 2 instances |
| historique-service | 8082 | Client de configuration |
| gateway-service | 8888 | Passerelle (inchangée) |

**Ordre de lancement :** eureka → config → calcul (8081, 8083) → historique → gateway.
Seconde instance : `--server.port=8083`. Profils (partie F) : `--spring.profiles.active=dev|prod`.

## 2. Captures des tests
![Eureka + réponse du serveur de config /calcul-service/dev](captures/tp5-1-config-dev.png)
*Capture 1 – tableau de bord Eureka et `http://localhost:9999/calcul-service/dev` (3 sources, `calcul.max-operande` = 100).*

![POST /actuator/refresh](captures/tp5-2-refresh.png)
*Capture 2 – `GET /calcul/config` avant, réponse de `POST /actuator/refresh`, puis `GET /calcul/config` après (1000 → 2000).*

![Passerelle : dev / prod en alternance](captures/tp5-3-profils.png)
*Capture 3 – deux réponses consécutives de `:8888/calcul-service/calcul/config` (profil dev puis prod).*

`git log --oneline` du dépôt de configuration :
```
(à recopier ici : au moins 3 commits – B.2, E.1, E.3)
```

## 3. Réponses aux questions

### Partie A
**A.4.1** `spring.config.import` est lu au tout début du démarrage, avant la création du client Eureka (qui reçoit lui-même ses réglages du serveur de config). Le serveur de configuration ne peut donc pas être découvert via l'annuaire : il faut connaître son adresse d'avance.
**A.4.2** Les calculs continuent : la configuration est lue une seule fois, au démarrage. Si l'on relance calcul-service pendant la panne : avec `optional:` il démarre sans configuration distante et échoue ensuite sur `@Value("${calcul.max-operande}")` (placeholder non résolu) ; sans `optional:` il refuse de démarrer dès le début.
**A.4.3** L'instance 8081 renvoie la nouvelle valeur, la 8083 l'ancienne. Le même appel via la passerelle donne des résultats différents selon l'instance tirée : incohérence. Il faut rafraîchir toutes les instances.

### Partie B
**B.1** Instance 8081 : `calcul-service:8081` ; instance 8083 : `calcul-service:8083`. Le serveur n'évalue pas les `${…}` : chaque instance les résout avec ses propres valeurs locales de `spring.application.name` et `server.port`.

### Partie C
**C.1** Le client retient **100** (fichier `calcul-service-dev.properties`, première source de la liste). C'est la règle 2 du tableau A.2 : service + profil l'emporte sur service seul (règle 3).
**C.2** Avantage : pas d'erreur bloquante. Inconvénient : un `spring.application.name` mal orthographié reçoit seulement les propriétés communes, sans alerte ; l'erreur n'apparaît que plus tard (propriété manquante), difficile à diagnostiquer.

### Partie D
**D.1** `server.port` et `spring.application.name` : les deux viennent de la **source locale** (`application.properties` du module ou ligne de commande), pas du serveur de configuration.
**D.2** <!-- À VÉRIFIER avec votre observation --> Avec `optional:` : le démarrage continue (avertissement « Could not locate PropertySource »), puis échoue à la création du contrôleur : `Could not resolve placeholder 'calcul.max-operande'`. Sans `optional:` : échec immédiat, message explicite (serveur de configuration injoignable), plus clair. Conclusion : le microservice dépend du serveur de config **au démarrage** ; `optional:` ne supprime pas le problème, il le déplace.
**D.3** (1) Ne pas exposer la route `config-service` par la passerelle (désactiver/filtrer la route dynamique) et protéger le serveur (Spring Security). (2) Chiffrer les valeurs sensibles dans le dépôt avec le préfixe `{cipher}`.

### Partie E
**E.1** Le serveur relit le dépôt à chaque requête et ne garde rien en mémoire : il n'a rien à recharger. C'est le client qui a gardé ses valeurs.
**E.2**

| Cas | Relu après refresh ? |
|---|---|
| `@Value` dans un bean `@RefreshScope` | Oui (bean recréé à l'usage suivant) |
| `@Value` dans un bean ordinaire | Non (valeur du démarrage) |
| Attribut d'un bean `@ConfigurationProperties` | Oui (re-lié par les setters, même objet) |

Règle : pour une configuration modifiable à chaud, utiliser `@ConfigurationProperties` (ou `@RefreshScope`), jamais un `@Value` dans un bean ordinaire.
**E.3** <!-- À VÉRIFIER avec votre observation --> Avec un dépôt local `file:///`, le serveur lit les fichiers du dépôt mais la valeur `version` (identifiant du commit) ne change pas : la configuration servie ne correspond à aucun commit, donc elle n'est ni traçable ni reproductible, et le refresh (qui s'appuie sur `config.client.version`) ne la détecte pas fiablement. Le commit donne l'identité et l'historique de la configuration. Un serveur qui clone un dépôt distant ne voit que ce qui est **commité et poussé**.

### Partie F
**F.1** `calculatrice.equipe` vient de `application.properties` du dépôt et les `eureka.instance.*` aussi : le serveur envoie toutes les sources applicables (prod + service + commun). Il ne fallait pas les recopier (duplication).
**F.2** Créer `application-prod.properties` dans le dépôt avec `eureka.instance.lease-renewal-interval-in-seconds=30` (et, au besoin, `lease-expiration-duration-in-seconds=90`) : servi à tout service lancé en profil prod.

### Questions de synthèse
1. Tableau A.3 → étapes : programmes C.5 et D.6 ; dépendances C.2 et D.1 ; emplacement des propriétés B.1 et D.2 ; réglages communs B.1 et D.2 ; changer une valeur E.1–E.2 ; environnements F.1–F.2 ; historique des modifications B.2 et C.5 (champ `version`) ; lecture en Java D.3 et D.5 ; Actuator D.4 et E.2 ; ordre de lancement C.5.
2. Démarrage d'historique-service en `dev` : lit son `application.properties` local (nom, port 8082, import, URL Eureka) → `GET :9999/historique-service/dev` → config-service lit `historique-service-dev`, `historique-service`, `application` dans le dépôt et renvoie le JSON → l'environnement obtient `historique.max-operations=3` (source `-dev`) → inscription dans Eureka → Tomcat sur 8082.
3. Restent locales : `spring.application.name` (nom envoyé au serveur), `spring.config.import` (adresse du serveur, nécessaire pour le joindre), `server.port` (propre à chaque instance).
4. `optional:` — avantage : démarrage possible sans serveur (dev, résilience) ; inconvénient : démarrage avec une configuration incomplète et échec tardif. En production : sans `optional:` (échec rapide) avec réessais et un serveur de config redondant.
5. Spring Cloud Bus : ajoute un **broker de messages** (RabbitMQ ou Kafka) ; `POST /actuator/busrefresh` remplace `/actuator/refresh` et propage le rechargement à toutes les instances.
6. `@Value` + `@RefreshScope` : une annotation par propriété, simple, bean recréé au refresh. `@ConfigurationProperties` : classe regroupant un préfixe, conversion de types, re-liage automatique sans recréer le bean. Le premier convient pour 1–2 valeurs, le second pour un groupe de propriétés.
7. `{cipher}valeur` dans le dépôt ; la clé (symétrique ou paire de clés) est détenue par le **serveur de configuration**, qui expose `/encrypt` et `/decrypt` et déchiffre par défaut **avant l'envoi** au client.
8. Pour la passerelle : dépendances `spring-cloud-starter-config` + Actuator, `spring.config.import=optional:configserver:…` dans son `application.yml`, un fichier `gateway-service.properties` dans le dépôt ; on y gagne les réglages communs et le rechargement centralisés. L'annuaire pourrait techniquement l'être (adresse du serveur connue), mais il est lancé en premier et n'a pas besoin de configuration partagée.
9. `git revert <commit>` crée un commit inverse, puis un `POST /actuator/refresh` sur **chaque** instance (N opérations, aucune recompilation).
10. Le mode `native` perd l'historique, la traçabilité (`version`), le retour en arrière et les branches/tags. Suffisant pour un poste de développement ou une configuration statique.
11. Sans IntelliJ : `mvn clean package -DskipTests` à la racine, puis dans l'ordre : `java -jar eureka-service/target/*.jar` ; `java -jar config-service/target/*.jar --spring.cloud.config.server.git.uri=file:///CHEMIN/calculatrice-config-repo` ; `java -jar calcul-service/target/*.jar --spring.profiles.active=dev` ; `java -jar calcul-service/target/*.jar --server.port=8083 --spring.profiles.active=prod` ; `java -jar historique-service/target/*.jar --spring.profiles.active=dev` ; `java -jar gateway-service/target/*.jar`.
