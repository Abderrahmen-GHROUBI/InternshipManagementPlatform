# Plateforme de Gestion des Stages - InternshipManagementPlatform

Application web pour la gestion des stages universitaires, avec backend Spring Boot (Java 17) et frontend Angular, couvrant les offres, candidatures, affectations, encadrement et évaluations.

## Objectif

Digitaliser et automatiser la gestion des stages universitaires : offres, candidatures, affectations, encadrement et évaluations.

## Architecture

### Stack Technique
**Backend :**
- **Spring Boot 3.2.3** avec Java 17
- **Spring Security** + JWT pour l'authentification
- **Spring Data JPA** + MySQL pour la persistance
- **Spring Mail** pour les notifications
- **Log4j** pour le logging

**Frontend :**
- **Angular 16.2** avec TypeScript
- **Bootstrap 5.3** pour l'UI
- **Google Maps** pour la géolocalisation
- **RxJS** pour la programmation réactive

### Architecture Modulaire
```
Backend (Port 8090)     Frontend (Port 4200)
├── Controllers         ├── Components
├── Services           ├── Services  
├── Entities           ├── Guards
├── Repositories       └── Interceptors
└── Security
```

## Structure du Projet

```
InternshipManagementPlatform/
├── backend Stage1.0/              # API Spring Boot
│   ├── src/main/java/com/springers/
│   │   ├── CONTROLLERS/           # REST Controllers
│   │   ├── SERVICES/              # Business Logic
│   │   ├── ENTITIES/              # JPA Entities
│   │   ├── REPOSITORIES/          # Data Access
│   │   ├── SECURITY/              # JWT & Auth
│   │   └── ASPECTS/               # AOP Logging
│   ├── src/main/resources/
│   │   └── application.properties # Configuration
│   └── pom.xml                    # Dependencies Maven
│
└── frontend_Stage1.0/             # Interface Angular
    ├── src/app/
    │   ├── components/            # UI Components
    │   ├── services/              # HTTP Services
    ├── src/assets/                # Resources
    ├── package.json               # Dependencies npm
    └── angular.json               # Configuration Angular
```

## Acteurs du Système

### Rôles Utilisateurs
- **Admin** : Gestion globale (ROLE_ADMIN) avec privilèges
- **Student** : Consultation et candidature aux offres (ROLE_STUDENT)
- **Professor** : Encadrement pédagogique des stages (ROLE_PROFESSOR)
- **Encadreur** : Supervision en entreprise
- **Société** : Publication d'offres de stage

### Fonctionnalités par Rôle

#### Admin
- Gestion des utilisateurs (CRUD)
- Validation des offres de stage
- Supervision des candidatures
- Génération de rapports
- Configuration système

#### Student (ROLE_STUDENT)
- Consultation des offres disponibles
- Candidature aux stages (OfferApplication)
- Suivi du statut des candidatures
- Gestion du profil personnel
- Évaluation des stages et entreprises

#### Professor (ROLE_PROFESSOR)
- Encadrement pédagogique des étudiants
- Évaluation des stages
- Suivi des rapports de stage
- Gestion des sessions de présentation (Poster)

## Installation et Déploiement

### Prérequis
- **Java JDK 17+**
- **Node.js 18+** et **npm**
- **MySQL 8.0+**
- **Maven 3.6+**
- **Angular CLI 16+**

### Configuration Base de Données
```sql
CREATE DATABASE springstage1.0;
CREATE USER 'springer'@'localhost' IDENTIFIED BY 'P@ssw0rd!';
GRANT ALL PRIVILEGES ON springstage1.0.* TO 'springer'@'localhost';
```

### Déploiement Backend
```bash
cd "backend Stage1.0"

# Configuration email dans application.properties
spring.mail.username=votre-email@gmail.com
spring.mail.password=votre-mot-de-passe-app

# Compilation et lancement
mvn clean install
mvn spring-boot:run

# API disponible sur http://localhost:8090
```

### Déploiement Frontend
```bash
cd frontend_Stage1.0

# Installation des dépendances
npm install

# Lancement en développement
ng serve

# Application disponible sur http://localhost:4200
```

## Configuration

### Backend (application.properties)
```properties
# Base de données
spring.datasource.url=jdbc:mysql://localhost:3306/springstage1.0
spring.datasource.username=springer
spring.datasource.password=P@ssw0rd!

# JPA/Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Email SMTP
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=Abderrahmenghroubi@gmail.com
spring.mail.properties.mail.smtp.auth=true
```

### Frontend (CORS)
```typescript
// Configuration CORS dans Application.java
config.addAllowedOrigin("http://localhost:4200");
config.addAllowedHeader("*");
config.addAllowedMethod("*");
```

## Modèle de Données

### Entités Principales
- **User, Admin, Student, Professor** : Hiérarchie des utilisateurs
- **Offer** : Offres de stage avec spécialisations
- **OfferApplication** : Candidatures étudiants (clé composite)
- **Stage** : Stages avec encadrement et évaluation
- **Societe** : Entreprises partenaires
- **Departement** : Départements universitaires
- **Specialization** : Enum des spécialisations (INFORMATIQUE, etc.)
- **Poster, SessionPoster** : Présentations et sessions
- **Rating** : Évaluations des stages

### Relations Clés
- User ↔ Role (Many-to-Many)
- Student ↔ OfferApplication ↔ Offer
- Stage ↔ Student ↔ Professor (Encadrement)
- Company ↔ Offer (One-to-Many)

## Sécurité

### Authentification JWT
- **Login** : Génération token JWT (durée 10h)
- **Filter** : JwtAuthentification intercepte toutes les requêtes
- **Interceptor Angular** : Injection automatique du token Bearer
- **Roles** : Contrôle d'accès basé sur @Secured

### Endpoints Sécurisés
```java
@Secured("ROLE_ADMIN")                    // Admin seulement
@Secured({"ROLE_ADMIN","ROLE_STUDENT"})   // Multi-rôles
@Secured({"ROLE_ADMIN","ROLE_PROFESSOR"}) // Admin + Professeur
```

### Configuration Sécurité
- **CSRF** : Désactivé (API REST)
- **Sessions** : Stateless (JWT)
- **CORS** : Configuré pour Angular (localhost:4200)
- **Encryption** : BCrypt pour les mots de passe

## API REST

### Endpoints Principaux
```
POST /api/auth/login                    # Authentification JWT
GET  /api/auth/user/{userId}/type       # Type d'utilisateur

# Gestion Étudiants (Admin)
GET  /api/students/all                  # Liste étudiants @Secured("ROLE_ADMIN")
POST /api/students/add                  # Ajouter étudiant @Secured("ROLE_ADMIN")
PUT  /api/students/suspend/{id}         # Suspendre compte @Secured("ROLE_ADMIN")

# Gestion Stages
GET  /api/stages/all                    # Tous les stages @Secured("ROLE_ADMIN")
POST /api/stages/add                    # Ajouter stage @Secured({"ROLE_ADMIN","ROLE_STUDENT"})
GET  /api/stages/filter                 # Filtrer stages @Secured("ROLE_ADMIN")

# Candidatures
POST /api/students/offre/add            # Candidater @Secured({"ROLE_ADMIN","ROLE_STUDENT"})
GET  /api/students/offre/rank           # Rang candidature @Secured({"ROLE_ADMIN","ROLE_STUDENT"})
```

### Réponses API
```json
// Login Response
{
  "user": {
    "id": 1,
    "username": "admin",
    "role": "ADMIN",
    "accountStatus": "ACTIVE"
  },
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}

// Standard Response
{
  "message": "Student added successfully",
  "status": "success"
}
```

## Interface Utilisateur

### Composants Angular
- **LoginComponent** : Authentification
- **AdminMainComponent** : Dashboard admin
- **UserManagementComponent** : Gestion utilisateurs
- **OffersStudentComponent** : Offres pour étudiants
- **SidebarComponent** : Navigation latérale

### Features UI
- **Responsive Design** avec Bootstrap
- **Google Maps** pour localisation des entreprises
- **Formulaires réactifs** avec validation
- **Intercepteurs HTTP** pour gestion des erreurs
- **Guards** pour protection des routes

## Workflow des Stages

1. **Publication** : Entreprise publie une offre
2. **Validation** : Admin valide l'offre
3. **Candidature** : Étudiant postule
4. **Sélection** : Entreprise sélectionne
5. **Affectation** : Admin confirme l'affectation
6. **Encadrement** : Professeur supervise
7. **Évaluation** : Notes et rapports
8. **Clôture** : Fin du stage

## Développement

### Commandes Utiles
```bash
# Backend - Tests
mvn test

# Frontend - Build production
ng build --prod

# Frontend - Tests
ng test

# Génération composant
ng generate component nom-composant
```

### Logging
- **Log4j** configuré pour le backend
- **Console logs** pour le frontend
- **Fichiers** : `MyLog.log`, `DebugLog.log`

## Développé par

**Abderrahmen Ghroubi**

---

## Fonctionnalités Avancées

- **Authentification JWT** sécurisée
- **Gestion multi-rôles** (Admin, Student, Professor)
- **Notifications email** automatiques
- **Géolocalisation** des entreprises
- **Interface responsive** Bootstrap
- **API REST** complète
- **Logging** et monitoring
- **Validation** des formulaires
- **CORS** configuré pour Angular

Cette plateforme offre une solution complète pour digitaliser la gestion des stages universitaires avec une architecture moderne et scalable.