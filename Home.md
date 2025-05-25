Welcome to the amcloud-notification wiki!
# Documentation Complète — amcloud-notification

Ce document décrit l’architecture, la structure, la configuration et les bonnes pratiques pour le service **amcloud-notification** de la plateforme amcloud-platform.

---

## 1. Présentation générale

`amcloud-notification` est un microservice Java Spring Boot dédié à la gestion des notifications au sein de la plateforme amcloud.  
Il permet d’envoyer, d’enregistrer et de distribuer des notifications (email, SMS, push, etc.) aux utilisateurs ou à d’autres microservices.
---

## 2. Structure du projet

```
amcloud-notification/
├── backend/
│   ├── .mvn/wrapper/
│   │   └── maven-wrapper.properties
│   ├── src/
│   │   ├── main/java/cm/amcloud/platform/notification/
│   │   │   ├── config/
│   │   │   │   ├── NotificationConfig.java
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   └── NotificationController.java
│   │   │   ├── dto/
│   │   │   │   └── NotificationDTO.java
│   │   │   ├── model/
│   │   │   │   └── Notification.java
│   │   │   ├── repository/
│   │   │   │   └── NotificationRepository.java
│   │   │   ├── service/
│   │   │   │   └── NotificationService.java
│   │   │   ├── integration/
│   │   │   │   └── EmailSender.java
│   │   │   │   └── SmsSender.java
│   │   │   │   └── PushSender.java
│   │   │   └── NotificationApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application.yml
│   │       ├── data.sql
│   │       └── schema.sql
│   └── test/
│       └── java/cm/amcloud/platform/notification/
│           └── NotificationApplicationTests.java
├── frontend/   # <--- Frontend (ex. React/Angular) à venir
│   ├── (à créer : package.json, src/, public/, etc.)
└── README.md
```

---

## 3. Description des principaux dossiers/fichiers

- **backend/** : Service Spring Boot pour la gestion des notifications.
- **frontend/** : Dossier prévu pour l’application web de gestion/consultation des notifications.
- **config/** : Configuration globale et sécurité.
- **controller/** : Endpoints REST pour envoyer et consulter les notifications.
- **dto/** : Objets de transfert pour les échanges API.
- **model/** : Entité de persistance Notification.
- **repository/** : Interface Spring Data JPA pour l’accès aux notifications.
- **service/** : Logique métier (création, envoi, archivage…).
- **integration/** : Connecteurs pour l’envoi effectif des notifications (email, SMS, push, etc.).
- **resources/** : Fichiers de configuration Spring Boot, schéma et données SQL.
- **NotificationApplication.java** : Point d’entrée du backend.

---

## 4. Lancement local du Backend

1. **Base de données**
   ```bash
   docker run --name amcloud-notif-postgres -e POSTGRES_DB=amcloud-notification -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=admin -p 5434:5432 -d postgres:15
   ```

2. **Configurer le backend**
   - Modifier `application.properties` ou `application.yml` selon l’environnement (connexion DB, outils d’envoi, etc.).

3. **Compiler et démarrer**
   ```bash
   cd backend
   mvn clean install //Ne marche pas lorsque les depenses spring-boot ne sont pas à jours  
   mvn spring-boot:run
   ```
   - L’API est accessible sur [http://localhost:8085](http://localhost:8085) par défaut.

---

## 5. Points clés et sécurité

- **API REST sécurisée** (JWT recommandé si accès direct par utilisateurs)
- **Gestion multi-canal** : email, SMS, notifications push (via `integration/`)
- **Archivage et consultation** des notifications envoyées
- **Configuration des providers** (SMTP, SMS gateway, etc.) dans `application.yml`

---

## 6. Exemples d’API

**Envoyer une notification**
```http
POST /api/notifications
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "type": "EMAIL",
  "recipient": "user@example.com",
  "subject": "Bienvenue sur la plateforme",
  "message": "Votre inscription a bien été prise en compte."
}
```

**Consulter les notifications**
```http
GET /api/notifications?recipient=user@example.com
Authorization: Bearer <JWT>
```

---

## 7. Lancement des tests backend

```bash
mvn test
```

---

## 8. Construction Docker du backend (optionnel)

```bash
./mvnw clean package
docker build -t amcloud-notification-backend .
```

---

## 9. Pour le frontend (à venir)

- Le dossier `frontend/` est prévu pour accueillir une application web de gestion et consultation des notifications.
- Il pourra inclure :
  - Visualisation des notifications reçues/envoyées
  - Interfaces d’envoi manuel, filtres, recherche, etc.
- Voir le README du frontend dès qu’il sera créé.

---

## 10. Bonnes pratiques

- Factorisez les canaux d’envoi dans `integration/` pour simplifier l’ajout de nouveaux moyens de notification.
- Documentez et testez chaque nouvel endpoint.
- Séparez bien logique métier et intégration technique (service vs integration).
- Utilisez les variables d’environnement pour toute information sensible.

---

## 11. Ressources complémentaires

- [Guide de Démarrage Rapide](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Guide-de-D%C3%A9marrage-Rapide)
- [Architecture générale plateforme](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Architecture-G%C3%A9n%C3%A9rale)
- [Spring Boot](https://spring.io/projects/spring-boot)

---

_N’hésitez pas à enrichir cette documentation ou à ajouter des instructions spécifiques dès la création du frontend._