# Gestion des employés

Application web de gestion des employés, des départements et des postes d'une entreprise. Un administrateur s'y connecte pour enregistrer les employés, les affecter à un département et à un poste, les rechercher et suivre les effectifs.

Projet réalisé en binôme dans le cadre du module Architecture JEE (ENSA Agadir, 4ème année Développement Logiciel et Applicatif), pour mettre en pratique Servlets, JSP et Hibernate dans une architecture MVC.

## Pourquoi ce projet ?

Dans une entreprise, les informations sur le personnel sont souvent dispersées entre plusieurs fichiers. Nous avons voulu les regrouper au même endroit : fiche de chaque employé, organisation en départements, postes occupés, avec des recherches rapides et des règles qui évitent les incohérences (doublons, suppression d'un département encore occupé, etc.).

## Fonctionnalités

### Authentification

- Connexion et déconnexion, session de 30 minutes
- Pages protégées côté serveur : un visiteur non connecté est redirigé vers la page de connexion

![Page de connexion](docs/screenshots/login.png)

### Tableau de bord

- Nombre d'employés, de départements et de postes
- Répartition des employés par département (graphique en anneau, avec effectifs et pourcentages)

![Tableau de bord](docs/screenshots/dashboard.png)

### Employés

- Créer, modifier, consulter et supprimer un employé (avec confirmation avant suppression)
- Affecter un employé à un département et à un poste grâce à des listes déroulantes
- Rechercher par matricule, nom ou prénom, et filtrer par département et par poste

![Liste des employés](docs/screenshots/employes-liste.png)

![Formulaire employé](docs/screenshots/employe-formulaire.png)

### Départements et postes

- Créer, modifier et supprimer des départements et des postes
- Consulter le détail d'un département ou d'un poste avec la liste de ses employés

![Liste des départements](docs/screenshots/departements-liste.png)

![Liste des postes](docs/screenshots/postes-liste.png)

### Règles de gestion

- Les champs obligatoires, le format de l'e-mail et celui du téléphone sont vérifiés.
- Le matricule et l'e-mail d'un employé sont uniques.
- Le nom d'un département et l'intitulé d'un poste sont uniques.
- Un employé ne peut être affecté qu'à un département et à un poste existants.
- Un département qui contient des employés ne peut pas être supprimé (RG8).
- Un poste attribué à des employés ne peut pas être supprimé (RG9).
- Toute suppression demande une confirmation (RG12).

## Technologies utilisées

- Java 17
- Servlets et JSP (Jakarta EE 10, Servlet 6.0)
- Hibernate (JPA) pour l'accès aux données
- MySQL 8
- Apache Tomcat 10.1
- Maven

## Organisation du code

Le projet suit une architecture MVC en couches : contrôleur, service, DAO, base de données.

```
src/main/java/com/gestionemployes
├── model/        entités JPA : Employe, Departement, Poste, Utilisateur
├── dao/          accès aux données : BaseDAO, EmployeDAO, DepartementDAO, PosteDAO, UtilisateurDAO
├── service/      règles de gestion et validations : EmployeService, DepartementService, PosteService, AuthService
├── controller/   servlets : Login, Logout, Dashboard, Employe, Departement, Poste
├── filter/       AuthFilter (pages protégées), EncodingFilter (UTF-8)
└── util/         HibernateUtil, PasswordUtil, Html (échappement XSS), AppInitializer

src/main/webapp
├── WEB-INF/views/   pages JSP (auth, dashboard, employes, departements, postes)
└── assets/css/      feuilles de style
```

## Lancer le projet

### Prérequis

| Outil | Version |
|---|---|
| JDK | 17 ou plus |
| Maven | 3.8 ou plus |
| Apache Tomcat | 10.1 ou plus (Tomcat 9 ne convient pas) |
| MySQL | 8.x, démarré sur `localhost:3306` |

### Étapes

1. Démarrer MySQL.

2. Configurer l'accès à la base de données :
   - copier `src/main/resources/hibernate.cfg.xml.example` en `src/main/resources/hibernate.cfg.xml`
   - dans ce nouveau fichier, remplacer `VOTRE_UTILISATEUR_MYSQL` et `VOTRE_MOT_DE_PASSE_MYSQL` par votre utilisateur et votre mot de passe MySQL

   Pour créer un utilisateur dédié, depuis MySQL connecté en root (en remplaçant le mot de passe) :

   ```sql
   CREATE USER IF NOT EXISTS 'admin'@'localhost' IDENTIFIED BY 'VOTRE_MOT_DE_PASSE';
   GRANT ALL PRIVILEGES ON gestion_employes.* TO 'admin'@'localhost';
   FLUSH PRIVILEGES;
   ```

   La base `gestion_employes` et toutes les tables sont créées automatiquement au premier démarrage.

3. Construire le projet :

   ```bash
   mvn clean package
   ```

4. Déployer `target/gestion-employes.war` dans le dossier `webapps` de Tomcat, puis démarrer Tomcat. Le projet peut aussi être lancé depuis VS Code, Eclipse ou IntelliJ avec un serveur Tomcat 10.1.

5. Ouvrir `http://localhost:8080/gestion-employes/`

### Compte de test

| Identifiant | Mot de passe |
|---|---|
| admin | admin123 |

Ce compte est créé au démarrage, avec un mot de passe haché (PBKDF2-HMAC-SHA256). Cinq départements, dix postes et vingt employés d'exemple sont aussi ajoutés si les tables sont vides.

### Repartir de zéro

Si une ancienne version de la table `employes` existe, Hibernate y ajoute les colonnes `id_departement` et `id_poste`, et les anciens employés apparaissent « Non affecté » jusqu'à leur modification. Pour repartir d'une base propre :

```sql
DROP DATABASE gestion_employes;
```

puis relancer l'application.

## Scénario de test

1. Se connecter avec `admin` / `admin123` et consulter le tableau de bord.
2. Créer un département, puis un poste.
3. Créer un employé et l'affecter à ce département et à ce poste.
4. Rechercher l'employé par son nom, puis filtrer la liste par département.
5. Essayer de supprimer le département : la suppression est refusée car il contient un employé.
6. Supprimer l'employé, puis le département et le poste.

## Configuration et Git

`hibernate.cfg.xml` est ignoré par Git, car il contient le mot de passe MySQL. Le fichier `hibernate.cfg.xml.example` sert de modèle : chaque membre du binôme le copie et renseigne ses propres identifiants. Ne jamais publier de mot de passe.

## Réalisé par

- Nouhaila Azendoure
- Asma Bari

ENSA Agadir, module Architecture JEE, année universitaire 2026-2027.