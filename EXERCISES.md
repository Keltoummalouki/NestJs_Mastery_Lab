# MES - NestJS Avancé
## 10 Exercices Pratiques Couvrant les Concepts Avancés de NestJS 📋

---

## Structure Formelle des Exercices

### Configuration du Projet

Chaque exercice doit respecter la configuration suivante:

#### Stack Technique Requise
- **Node.js**: Version 20+ LTS
- **NestJS**: Version 10+
- **TypeScript**: Version 5+
- **Database**: MongoDB (Atlas ou local)
- **ORM**: TypeORM
- **Package Manager**: npm, yarn ou pnpm

#### Initialisation du Projet

```bash
# Avec NestJS CLI (recommandé)
npm install -g @nestjs/cli
nest new project-name
cd project-name

# Ou avec npm create
npm create nest@latest project-name
```

#### Structure de Dossiers Obligatoire

```
project-name/
├── src/
│   ├── modules/                    # Modules métier (features)
│   │   └── module-name/
│   │       ├── controllers/        # Contrôleurs HTTP
│   │       ├── services/           # Services métier
│   │       ├── entities/           # Entités TypeORM
│   │       ├── dtos/               # Data Transfer Objects
│   │       ├── interfaces/         # Interfaces TypeScript
│   │       ├── guards/             # Gardes (authentification, autorisation)
│   │       ├── decorators/         # Custom decorators
│   │       ├── filters/            # Exception filters
│   │       ├── interceptors/       # Intercepteurs
│   │       ├── pipes/              # Pipes de validation
│   │       └── module-name.module.ts
│   ├── common/                     # Code partagé
│   │   ├── decorators/
│   │   ├── filters/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── pipes/
│   │   └── utils/
│   ├── config/                     # Configuration
│   │   ├── database.config.ts
│   │   └── app.config.ts
│   ├── app.module.ts               # Module racine
│   └── main.ts                     # Point d'entrée
├── test/                           # Tests
│   ├── unit/
│   └── e2e/
├── .env                            # Variables d'environnement
├── .env.example
├── package.json
├── tsconfig.json
├── jest.config.js
└── README.md
```

#### Variables d'Environnement (.env)

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=mongodb://localhost:27017/nestjs-db
JWT_SECRET=your-secret-key
JWT_EXPIRATION=3600
LOG_LEVEL=debug
```

---

## 🔍 Outils de Vérification

Avant de soumettre votre travail, utilisez ces outils:

```bash
# Linting
npm run lint

# Formatage
npm run format

# Tests unitaires
npm run test

# Tests avec couverture
npm run test:cov

# Tests e2e
npm run test:e2e

# Build de production
npm run build

# Démarrage en production
npm run start:prod

# Inspection des dépendances
npm list

# Security check
npm audit
```

---

## MES 1: Configuration de Base et Modules

### Objectifs
- Configurer un projet NestJS avec MongoDB et TypeORM
- Comprendre l'architecture modulaire de NestJS
- Créer des modules, contrôleurs et services de base
- Configurer la connexion à la base de données

### Exercice: Créer une API de gestion d'utilisateurs basique

**Fonctionnalités requises:**
- Module User avec contrôleur et service
- Entité User (nom, email, dateCreation)
- Endpoints REST: GET /users, GET /users/:id, POST /users, PUT /users/:id, DELETE /users/:id
- Connexion TypeORM avec MongoDB
- Documentation Swagger/OpenAPI

**Concepts clés:**
- @Module, @Controller, @Injectable
- Services et dépendances
- TypeORM avec MongoDB
- Configuration d'environnement (ConfigModule)
- Documentation automatique (Swagger)

**Packages à installer:**
```bash
npm install @nestjs/config typeorm mongodb @nestjs/swagger swagger-ui-express
```

**Checklist:**
- ✅ Connexion à MongoDB configurée
- ✅ Entité User créée avec décorateurs TypeORM
- ✅ Module User structuré correctement
- ✅ CRUD complet fonctionnel
- ✅ Documentation Swagger accessible
- ✅ Gestion basique des erreurs

---

## MES 2: Validation des Données et Pipes

### Objectifs
- Implémenter la validation des DTOs
- Utiliser class-validator et class-transformer
- Créer des pipes personnalisés
- Gérer les erreurs de validation

### Exercice: Valider les données utilisateur avec pipes et DTOs

**Fonctionnalités requises:**
- DTOs pour Create et Update User
- Validation des emails (format, unicité)
- Validation des mots de passe (longueur, complexité)
- Pipe personnalisé pour parser les IDs MongoDB ObjectId
- Messages d'erreur localisés
- Transformation automatique des données (trim, lowercase)

**Concepts clés:**
- @IsEmail, @MinLength, @MaxLength, @IsStrongPassword
- @Transform, @Exclude
- ValidationPipe global
- Custom pipes (PipeTransform)
- Custom validators avec @Validate

**Packages à installer:**
```bash
npm install class-validator class-transformer
```

**Exemple de DTO:**
```typescript
export class CreateUserDto {
  @IsString()
  @MinLength(3)
  @Transform(({ value }) => value.trim())
  name: string;

  @IsEmail()
  @Transform(({ value }) => value.toLowerCase())
  email: string;

  @IsStrongPassword()
  password: string;
}
```

**Checklist:**
- ✅ DTOs créés avec validation complète
- ✅ Validation personnalisée pour les emails uniques
- ✅ Validation de mot de passe robuste
- ✅ Pipe ObjectId personnalisé
- ✅ Messages d'erreur clairs
- ✅ Tests de validation unitaires

---

## MES 3: Authentification avec JWT

### Objectifs
- Implémenter l'authentification JWT
- Créer des guards pour protéger les routes
- Gérer les tokens refresh
- Implémenter la déconnexion (blacklist de tokens)

### Exercice: Système d'authentification complet avec JWT

**Fonctionnalités requises:**
- Enregistrement (signup) avec hachage de mot de passe (bcrypt)
- Connexion (login) retournant un JWT access + refresh token
- Guard @UseGuards(JwtAuthGuard) pour les routes protégées
- Refresh token endpoint pour obtenir un nouveau access token
- Logout avec blacklist de tokens
- Extrait utilisateur connecté avec @CurrentUser() decorator
- Stratégie Passport JWT

**Concepts clés:**
- JWT (JSON Web Tokens)
- bcrypt pour le hachage
- Guards (GuardTransform interface)
- Stratégies Passport
- @UseGuards, @SetMetadata, @IsPublic decorators
- Tokens refresh

**Packages à installer:**
```bash
npm install @nestjs/jwt @nestjs/passport passport passport-jwt bcrypt
npm install -D @types/passport-jwt
```

**Checklist:**
- ✅ Signup avec validation et hachage
- ✅ Login retournant access et refresh tokens
- ✅ Guard JwtAuthGuard protégeant les routes
- ✅ Endpoint refresh token fonctionnel
- ✅ Logout avec blacklist
- ✅ @CurrentUser decorator personnalisé
- ✅ Tests complets du flux auth

---

## MES 4: Rôles, Permissions et Autorisations

### Objectifs
- Implémenter un système RBAC (Role-Based Access Control)
- Créer des guards personnalisés pour les rôles
- Gérer les permissions granulaires
- Implémenter les decorators d'autorisation

### Exercice: Système de rôles et permissions (Admin, User, Moderator)

**Fonctionnalités requises:**
- Entité User avec rôles (enum: ADMIN, USER, MODERATOR)
- Guard @HasRole('ADMIN') pour les routes admin
- Guard @HasPermission('delete:user') pour les permissions granulaires
- Entité Permission avec actions et ressources
- Entité Role avec permissions associées
- Endpoints admin pour gérer les rôles
- Logging des actions sensibles

**Concepts clés:**
- Enums pour les rôles
- Guards personnalisés pour RBAC
- Decorators @HasRole, @HasPermission
- Relations TypeORM (Many-to-Many)
- Middleware de logging

**Structure d'exemple:**
```typescript
enum Role {
  ADMIN = 'admin',
  USER = 'user',
  MODERATOR = 'moderator'
}

enum Permission {
  CREATE_USER = 'create:user',
  DELETE_USER = 'delete:user',
  UPDATE_USER = 'update:user',
  READ_USER = 'read:user'
}
```

**Checklist:**
- ✅ Entités Role et Permission créées
- ✅ Relation Many-to-Many User-Role-Permission
- ✅ Guards RBAC fonctionnels
- ✅ Decorators @HasRole et @HasPermission
- ✅ Endpoints de gestion des rôles
- ✅ Tests de contrôle d'accès
- ✅ Logging des actions admin

---

## MES 5: Intercepteurs et Transformations de Réponses

### Objectifs
- Utiliser les intercepteurs pour transformer les réponses
- Implémenter une structure de réponse uniforme
- Gérer le logging des requêtes/réponses
- Mesurer les performances

### Exercice: API avec réponses structurées et logging

**Fonctionnalités requises:**
- Intercepteur global pour formater toutes les réponses
- Structure standardisée: `{ statusCode, message, data, timestamp }`
- Intercepteur de logging (requête, réponse, durée)
- Intercepteur de transformation (serialize, exclude fields)
- Gestion des erreurs cohérente
- Logging en fichier et console
- Métriques de performance

**Structure de réponse:**
```typescript
export class ApiResponse<T> {
  statusCode: number;
  message: string;
  data?: T;
  timestamp: Date;
  path: string;
}
```

**Concepts clés:**
- NestInterceptor interface
- @UseInterceptors decorator
- Logger NestJS
- Winston pour le logging avancé
- Serialize avec @Exclude et @Expose

**Packages à installer:**
```bash
npm install winston winston-daily-rotate-file
```

**Checklist:**
- ✅ Intercepteur global appliqué
- ✅ Réponses structurées uniformes
- ✅ Logging des requêtes complet
- ✅ Timing de performance mesuré
- ✅ Logging en fichier rotatif
- ✅ Exclusion des fields sensibles
- ✅ Tests des intercepteurs

---

## MES 6: Exception Filters et Gestion d'Erreurs Globale

### Objectifs
- Créer des exception filters personnalisés
- Gérer les erreurs de manière centralisée
- Implémenter des exceptions métier
- Mapper les erreurs TypeORM

### Exercice: Système de gestion d'erreurs complet

**Fonctionnalités requises:**
- Exception filter global pour toutes les erreurs
- Exceptions personnalisées (BusinessException, NotFoundError, ValidationError)
- Mapping des erreurs TypeORM (duplicate key, constraints)
- Réponses d'erreur structurées avec codes spécifiques
- Logging des erreurs en fichier
- Distinction dev/prod dans les messages d'erreur

**Types d'exceptions:**
```typescript
export class BusinessException extends HttpException {}
export class ResourceNotFoundException extends NotFoundException {}
export class DuplicateResourceException extends ConflictException {}
export class UnauthorizedException extends UnauthorizedException {}
```

**Concepts clés:**
- ExceptionFilter interface
- @Catch decorator
- HttpException et classes dérivées
- Handling des erreurs TypeORM/MongoDB
- Custom exceptions métier

**Checklist:**
- ✅ Exception filter global créé
- ✅ Exceptions personnalisées définies
- ✅ Mapping des erreurs BD
- ✅ Réponses d'erreur cohérentes
- ✅ Logging des erreurs
- ✅ Tests de tous les types d'erreur

---

## MES 7: Relations TypeORM et Requêtes Complexes

### Objectifs
- Maîtriser les relations TypeORM (One-to-Many, Many-to-Many)
- Créer des requêtes complexes avec QueryBuilder
- Gérer l'eager et lazy loading
- Optimiser les requêtes N+1

### Exercice: Application de blog avec articles, commentaires et tags

**Fonctionnalités requises:**
- Entité Article (title, content, author:User, comments:Comment[], tags:Tag[])
- Entité Comment (content, author:User, article:Article)
- Entité Tag (name, articles:Article[])
- Relations: Author(One-to-Many), Comments(One-to-Many), Tags(Many-to-Many)
- Endpoints:
  - GET /articles (avec pagination, filtrage par tag, recherche)
  - GET /articles/:id (avec commentaires et tags eager loaded)
  - POST /articles (créer article avec tags)
  - PUT /articles/:id (modifier article)
  - DELETE /articles/:id
  - POST /articles/:id/comments
- QueryBuilder pour requêtes optimisées
- Cascade delete/update

**Concepts clés:**
- @OneToMany, @ManyToOne, @ManyToMany
- @JoinTable pour Many-to-Many
- QueryBuilder: select, leftJoinAndSelect, where, orderBy, paginate
- Cascade options
- Relation loading strategies

**Checklist:**
- ✅ Entités avec relations correctes
- ✅ CRUD article, commentaire, tag
- ✅ QueryBuilder optimisé (pas N+1)
- ✅ Pagination avec QueryBuilder
- ✅ Filtrage par relations
- ✅ Cascade delete testé
- ✅ Tests de performance (N+1)

---

## MES 8: Middleware, Décorateurs Personnalisés et Lifecycle Hooks

### Objectifs
- Créer des middlewares personnalisés
- Implémenter des décorateurs réutilisables
- Utiliser les lifecycle hooks de NestJS
- Gérer le contexte applicatif

### Exercice: Décorateurs et middlewares pour audit et throttling

**Fonctionnalités requises:**
- Middleware d'authentification pour vérifier le token
- Middleware de throttling pour limiter les requêtes
- Décorateur @Audit pour tracker les modifications
- Décorateur @RateLimit pour limiter par endpoint
- Décorateur @Public pour les routes publiques
- Hooks OnInit, OnDestroy pour les services
- Table Audit logs enregistrant user, action, timestamp, changes

**Décorateurs créés:**
```typescript
@Audit('CREATE', 'User')
@Post()
create(@Body() dto: CreateUserDto) {}

@RateLimit(10) // 10 requêtes par minute
@Get()
findAll() {}

@Public()
@Post('login')
login(@Body() dto: LoginDto) {}
```

**Concepts clés:**
- NestMiddleware interface
- app.use() et apply()
- Custom decorators avec @SetMetadata
- ExecutionContext pour extraire requête/réponse
- OnInit, OnDestroy lifecycle
- Appenders pour les logs

**Checklist:**
- ✅ Middleware d'authentification
- ✅ Middleware de throttling
- ✅ Décorateurs @Audit, @RateLimit, @Public
- ✅ Table AuditLog fonctionnelle
- ✅ Hooks lifecycle implémentés
- ✅ Tests des middlewares
- ✅ Logs audit visibles

---

## MES 9: Tests Unitaires et Tests E2E

### Objectifs
- Écrire des tests unitaires complets
- Créer des tests e2e pour les endpoints
- Utiliser Jest et Supertest
- Mocker les dépendances
- Mesurer la couverture de code

### Exercice: Suite de tests complète pour module User

**Fonctionnalités requises:**
- Tests unitaires pour UserService (create, update, delete, findById)
- Tests du UserController avec dépendances mockées
- Tests e2e pour tous les endpoints API
- Mocking de TypeORM repository
- Mocking de services externes (email, SMS)
- Test d'authentification et autorisation
- Fixtures/seeders pour les données de test
- Couverture > 80%

**Structure:**
```bash
test/
├── unit/
│   ├── user.service.spec.ts
│   └── user.controller.spec.ts
├── e2e/
│   └── user.e2e-spec.ts
└── fixtures/
    └── user.fixtures.ts
```

**Concepts clés:**
- Jest et Test decorators
- Mocking avec jest.mock()
- Testing module de NestJS
- Supertest pour tests HTTP
- Test fixtures et seeders
- Coverage reports

**Packages:**
```bash
npm install --save-dev @nestjs/testing jest supertest @types/jest
```

**Checklist:**
- ✅ Tests unitaires UserService
- ✅ Tests unitaires UserController
- ✅ Tests e2e pour tous endpoints
- ✅ Mocking des dépendances
- ✅ Tests de validations
- ✅ Tests auth et permissions
- ✅ Couverture > 80%

---

## MES 10: Microservices, Queues et Event-Driven Architecture

### Objectifs
- Implémenter une architecture basée sur les événements
- Utiliser les queues asynchrones (Bull)
- Créer des microservices avec NestJS
- Implémenter le pattern CQRS (optionnel avancé)

### Exercice: Système d'email/notifications avec queues et événements

**Fonctionnalités requises:**
- Événements métier (UserCreated, PasswordReset, ArticlePublished)
- Event emitter pour publier les événements
- Queue Bull pour les tâches asynchrones (envoi email)
- Worker qui traite les jobs de queue
- Retry automatique en cas d'erreur
- Dashboard BullBoard pour monitorer les queues
- Service d'email mockée (simuler envoi)
- Logging des jobs

**Flow:**
```
User créé → Event UserCreated émis
→ Listener ajoute job à queue
→ Worker traite le job
→ Email envoyé ou erreur with retry
```

**Concepts clés:**
- EventEmitter2
- @EventEmitter, @OnEvent
- BullQueue, BullWorker
- Job processing, retry, backoff
- Dead letter queues
- Monitoring des queues

**Packages:**
```bash
npm install @nestjs/event-emitter bull @nestjs/bull
npm install bull-board
```

**Checklist:**
- ✅ Events créés et émis
- ✅ Listeners qui ajoutent jobs
- ✅ Queue Bull configurée
- ✅ Worker qui traite les jobs
- ✅ Retry avec backoff
- ✅ BullBoard pour monitoring
- ✅ Tests des events et queues
- ✅ Gestion des erreurs

---

## 🎯 Projet Final Intégré (Bonus)

### Objectif
Combiner tous les concepts dans une API complète et production-ready.

### Exercice: API de gestion de projets collaboratifs (Trello/Asana simplifié)

#### Fonctionnalités complètes:

**Authentification & Sécurité**
- ✅ Signup/Login avec JWT
- ✅ Refresh tokens
- ✅ Logout avec blacklist
- ✅ Validation des données stricte

**Gestion d'accès**
- ✅ Rôles et permissions (Admin, Owner, Member)
- ✅ RBAC sur les endpoints
- ✅ Audit logs de toutes les actions

**Ressources métier**
- ✅ Utilisateurs (CRUD complet)
- ✅ Espaces de travail (Workspace)
- ✅ Projets avec descriptions
- ✅ Listes (Columns) dans les projets
- ✅ Cartes (Cards) dans les listes
- ✅ Commentaires sur les cartes
- ✅ Assignations de cartes

**Fonctionnalités avancées**
- ✅ Relations complexes (Many-to-Many)
- ✅ Pagination et filtrage
- ✅ Recherche full-text
- ✅ Tri personnalisé
- ✅ Soft delete pour les cartes archivées

**Temps réel (Optionnel)**
- ✅ WebSockets pour synchronisation live
- ✅ Notifications en temps réel
- ✅ Présence utilisateurs

**Asynchrone**
- ✅ Notifications par email quand assigné
- ✅ Digests quotidiens
- ✅ Webhooks pour intégrations

**Infrastructure**
- ✅ Logging structuré (Winston)
- ✅ Exception handling global
- ✅ Response formatting uniforme
- ✅ Monitoring des queues (BullBoard)
- ✅ Swagger documentation complète

**Tests**
- ✅ Tests unitaires > 70%
- ✅ Tests e2e critiques
- ✅ Fixtures pour données
- ✅ Performance tests

#### Entités principales:
```
User (email, name, password, roles)
  ↓
Workspace (owner, members)
  ↓
Project (name, description, workspace)
  ↓
List (name, project, position)
  ↓
Card (title, description, list, assignee, comments)
  ↓
Comment (content, author, card)
```

#### Endpoints minimums:
```
AUTH
POST   /auth/signup
POST   /auth/login
POST   /auth/refresh
POST   /auth/logout

USERS
GET    /users
GET    /users/:id
PUT    /users/:id
DELETE /users/:id

WORKSPACES
GET    /workspaces
POST   /workspaces
GET    /workspaces/:id
PUT    /workspaces/:id
DELETE /workspaces/:id
POST   /workspaces/:id/members

PROJECTS
GET    /workspaces/:id/projects
POST   /workspaces/:id/projects
GET    /projects/:id
PUT    /projects/:id
DELETE /projects/:id

LISTS
GET    /projects/:id/lists
POST   /projects/:id/lists
PUT    /lists/:id

CARDS
GET    /lists/:id/cards
POST   /lists/:id/cards
GET    /cards/:id
PUT    /cards/:id
DELETE /cards/:id
POST   /cards/:id/assign
POST   /cards/:id/comments
```

#### Structure finale:
```
src/
├── modules/
│   ├── auth/
│   ├── user/
│   ├── workspace/
│   ├── project/
│   ├── list/
│   ├── card/
│   ├── comment/
│   ├── notification/
│   └── audit/
├── common/
│   ├── decorators/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   ├── pipes/
│   └── utils/
├── config/
├── app.module.ts
└── main.ts
```

**Checklist finale:**
- ✅ Tous les endpoints fonctionnels
- ✅ Validation complète
- ✅ Authentification et autorisation
- ✅ Audit logs
- ✅ Gestion d'erreurs cohérente
- ✅ Logging structuré
- ✅ Responses formattées
- ✅ Tests > 70%
- ✅ Swagger documentation
- ✅ Queues email fonctionnelles
- ✅ README détaillé avec setup

---

## 📚 Ressources Complémentaires

### Documentation Officielle
- [NestJS Documentation](https://docs.nestjs.com)
- [TypeORM Documentation](https://typeorm.io)
- [Passport.js](https://www.passportjs.org)
- [Bull (Redis Queues)](https://docs.bullmq.io)
- [Jest Documentation](https://jestjs.io)

### Packages Essentiels
```json
{
  "dependencies": {
    "@nestjs/common": "^10",
    "@nestjs/core": "^10",
    "@nestjs/jwt": "^11",
    "@nestjs/passport": "^10",
    "@nestjs/config": "^3",
    "@nestjs/swagger": "^7",
    "@nestjs/event-emitter": "^2",
    "@nestjs/bull": "^10",
    "typeorm": "^0.3",
    "mongodb": "^6",
    "bcrypt": "^5",
    "passport": "^0.7",
    "passport-jwt": "^4",
    "class-validator": "^0.14",
    "class-transformer": "^0.5",
    "winston": "^3",
    "bull": "^4"
  }
}
```

### Best Practices
- Utiliser les modules pour organiser le code
- Valider toutes les données entrantes
- Implémenter la gestion d'erreurs globale
- Logger les actions importantes
- Tester les fonctionnalités critiques
- Documenter l'API avec Swagger
- Utiliser les variables d'environnement
- Implémenter le rate limiting
- Sécuriser les passwords (bcrypt)
- Gérer les secrets avec .env

---

## 🚀 Bonne pratique !

Bon apprentissage et bon coding! N'hésitez pas à explorer la documentation officielle et à expérimenter avec les concepts présentés. 💪