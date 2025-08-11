# Planificator Wiki

Bienvenue dans le wiki de **Planificator** - Plateforme de gestion de contrat et de planning développée par APEXNovaLabs.

## Table des matières

- [[Accueil](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#accueil)](#accueil)
- [[Installation](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#installation)](#installation)
- [[Configuration](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#configuration)](#configuration)
- [[Guide d'utilisation](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#guide-dutilisation)](#guide-dutilisation)
- [[Structure du projet](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#structure-du-projet)](#structure-du-projet)
- [[Base de données](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#base-de-donn%C3%A9es)](#base-de-données)
- [[Développement](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#d%C3%A9veloppement)](#développement)
- [[Contribution](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#contribution)](#contribution)
- [[FAQ](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#faq)](#faq)
- [[Support](https://claude.ai/chat/42d44744-3c2e-4875-b635-bc33b8b31464#support)](#support)

---

## Accueil

### À propos du projet

**Planificator** est une plateforme complète de gestion de contrats et de planning développée en Python avec KivyMD. Elle permet aux entreprises de gérer efficacement leurs contrats clients, planifier les traitements, suivre les interventions et générer des rapports détaillés.

### Fonctionnalités principales

- ✅ **Gestion des contrats** : Création et renouvellement de contrats existants
- ✅ **Gestion des clients** : Base de données clients complète
- ✅ **Planification des traitements** : Création de planning personnalisé pour chaque traitement client
- ✅ **Suivi des traitements** : Historique détaillé avec remarques et actions entreprises
- ✅ **Gestion de recouvrement** : Facturation pour chaque traitement ou service
- ✅ **Génération de rapports Excel** : Rapports annuels/mensuels et factures par client

### Stack technique

- **Framework UI** : KivyMD
- **Langage** : Python 3.13.x
- **Base de données** : MySQL
- **Rapports** : Génération Excel intégrée

### Équipe de développement

- **Organisation** : APEXNovaLabs
- **Front-end** : Maminirina
- **Back-end** : Josoa

---

## Installation

### Prérequis système

Avant d'installer Planificator, assurez-vous d'avoir :

- **Python 3.13.x** installé sur votre système
- **MySQL** (version 5.7 ou supérieure)
- **Git** pour cloner le repository

### Installation étape par étape

1. **Cloner le repository**
   ```bash
   git clone https://github.com/APEXNovaLabs/Planificator.1.0.git
   cd Planificator.1.0
   ```

2. **Créer un environnement virtuel**
   ```bash
   # Création de l'environnement virtuel
   python -m venv planificator_env
   
   # Activation (Windows)
   planificator_env\Scripts\activate
   
   # Activation (Linux/Mac)
   source planificator_env/bin/activate
   ```

3. **Installer les dépendances**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configuration de la base de données MySQL**
   - Créez une base de données nommée `planificator`
   - Exécutez le script de création : `Planificator's database`

5. **Configuration des paramètres**
   - Modifiez le fichier `setting_bd.py` avec vos paramètres de connexion MySQL

6. **Lancement de l'application**
   ```bash
   python main.py
   ```

---

## Configuration

### Configuration de la base de données

#### Création de la base de données MySQL

```sql
-- Connexion à MySQL
mysql -u root -p

-- Création de la base de données
CREATE DATABASE planificator CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Création d'un utilisateur dédié (optionnel mais recommandé)
CREATE USER 'planificator_user'@'localhost' IDENTIFIED BY 'mot_de_passe_secure';
GRANT ALL PRIVILEGES ON planificator.* TO 'planificator_user'@'localhost';
FLUSH PRIVILEGES;
```

#### Configuration du fichier `setting_bd.py`

Modifiez le fichier `setting_bd.py` avec vos paramètres de connexion :

```python
# Paramètres de connexion MySQL
DB_CONFIG = {
    'host': 'localhost',
    'user': 'planificator_user',  # ou 'root'
    'password': 'votre_mot_de_passe',
    'database': 'planificator',
    'charset': 'utf8mb4',
    'port': 3306
}
```

#### Exécution du script de base de données

1. Localisez le fichier `Planificator's database`
2. Exécutez le script via MySQL :
   ```bash
   mysql -u planificator_user -p planificator < "Planificator's database"
   ```

### Configuration KivyMD

Si vous rencontrez des problèmes avec l'interface KivyMD, vérifiez :

```python
# Dans votre fichier principal
from kivymd.app import MDApp
from kivymd.uix.screen import MDScreen

# Configuration du thème
class PlanificatorApp(MDApp):
    def build(self):
        self.theme_cls.theme_style = "Light"  # ou "Dark"
        self.theme_cls.primary_palette = "Blue"
        return MDScreen()
```

---

## Guide d'utilisation

### Premier démarrage

1. **Lancement de l'application**
   - Exécutez `python main.py`
   - L'interface KivyMD se lance

2. **Configuration initiale**
   - Vérifiez la connexion à la base de données
   - Configurez les paramètres de base

### Gestion des clients

#### Ajouter un nouveau client
1. Accédez au module "Gestion des clients"
2. Cliquez sur "Nouveau client"
3. Remplissez les informations :
   - Nom et prénom/Raison sociale
   - Coordonnées de contact
   - Adresse
   - Informations complémentaires
4. Validez l'enregistrement

#### Rechercher un client
- Utilisez la barre de recherche
- Filtrez par nom, téléphone ou email
- Consultez l'historique des traitements

### Gestion des contrats

#### Créer un nouveau contrat
1. Sélectionnez un client existant
2. Accédez à "Gestion des contrats"
3. Choisissez "Nouveau contrat" ou "Renouvellement"
4. Définissez :
   - Type de contrat
   - Durée et conditions
   - Services inclus
   - Tarification
5. Générez et sauvegardez le contrat

#### Renouvellement de contrat
1. Recherchez le contrat existant
2. Sélectionnez "Renouveler"
3. Modifiez les conditions si nécessaire
4. Validez le renouvellement

### Planification des traitements

#### Créer un planning
1. Accédez à "Planification des traitements"
2. Sélectionnez le client et le contrat
3. Définissez :
   - Type de traitement
   - Fréquence (hebdomadaire, mensuelle, etc.)
   - Dates et heures
   - Technicien assigné
4. Sauvegardez le planning

#### Vue calendrier
- Visualisez tous les traitements planifiés
- Modifiez les créneaux par glisser-déposer
- Gérez les conflits d'horaires

### Suivi des traitements

#### Enregistrer un traitement effectué
1. Accédez au planning du jour
2. Sélectionnez le traitement à traiter
3. Renseignez :
   - Heure de début/fin réelle
   - Actions entreprises
   - Observations et remarques
   - Photos si nécessaire
4. Marquez comme "Terminé"

#### Consulter l'historique
- Accédez à l'historique client
- Filtrez par période
- Consultez les détails de chaque intervention

### Gestion de recouvrement

#### Créer une facture
1. Sélectionnez le traitement ou service
2. Accédez à "Gestion de recouvrement"
3. Générez la facture :
   - Vérifiez les informations client
   - Ajoutez les services/traitements
   - Calculez les montants
   - Ajoutez TVA si applicable
4. Éditez et envoyez la facture

#### Suivi des paiements
- Marquez les factures comme payées
- Gérez les relances
- Consultez les impayés

### Génération de rapports

#### Rapports Excel
1. Accédez au module "Rapports"
2. Choisissez le type de rapport :
   - **Traitements annuels** : Synthèse par année
   - **Traitements mensuels** : Détail par mois
   - **Factures par client** : Historique de facturation
3. Sélectionnez la période
4. Choisissez les clients (ou tous)
5. Générez et exportez en Excel

#### Types de rapports disponibles
- **Rapport d'activité** : Nombre de traitements par période
- **Rapport financier** : Chiffre d'affaires et encaissements
- **Rapport client** : Historique détaillé par client
- **Rapport de performance** : Statistiques des techniciens

---

## Structure du projet

### Architecture des fichiers

```
Planificator.1.0/
├── main.py                 # Point d'entrée de l'application
├── setting_bd.py           # Configuration base de données
├── requirements.txt        # Dépendances Python
├── Planificator's database # Script de création DB
├── modules/
│   ├── clients/           # Gestion des clients
│   ├── contracts/         # Gestion des contrats
│   ├── treatments/        # Planification et suivi
│   ├── billing/          # Facturation et recouvrement
│   └── reports/          # Génération de rapports
├── ui/
│   ├── screens/          # Écrans KivyMD
│   ├── components/       # Composants réutilisables
│   └── assets/           # Images, icônes, styles
├── database/
│   ├── models.py         # Modèles de données
│   ├── connection.py     # Connexion MySQL
│   └── migrations/       # Scripts de migration
└── utils/
    ├── excel_generator.py # Génération Excel
    ├── helpers.py        # Fonctions utilitaires
    └── validators.py     # Validation des données
```

### Modules principaux

#### Module Clients (`modules/clients/`)
- `client_manager.py` : CRUD des clients
- `client_search.py` : Recherche et filtrage
- `client_ui.py` : Interface utilisateur

#### Module Contrats (`modules/contracts/`)
- `contract_manager.py` : Gestion des contrats
- `contract_renewal.py` : Renouvellement automatique
- `contract_templates.py` : Modèles de contrats

#### Module Traitements (`modules/treatments/`)
- `planning.py` : Planification des interventions
- `tracking.py` : Suivi et historique
- `calendar_view.py` : Vue calendrier

#### Module Facturation (`modules/billing/`)
- `invoice_generator.py` : Génération de factures
- `payment_tracking.py` : Suivi des paiements
- `billing_reports.py` : Rapports financiers

---

## Base de données

### Schéma de base de données

#### Table `clients`
```sql
CREATE TABLE clients (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nom VARCHAR(100) NOT NULL,
    prenom VARCHAR(100),
    entreprise VARCHAR(150),
    telephone VARCHAR(20),
    email VARCHAR(100),
    adresse TEXT,
    date_creation TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    statut ENUM('actif', 'inactif') DEFAULT 'actif'
);
```

#### Table `contrats`
```sql
CREATE TABLE contrats (
    id INT PRIMARY KEY AUTO_INCREMENT,
    client_id INT,
    type_contrat VARCHAR(50),
    date_debut DATE,
    date_fin DATE,
    statut ENUM('actif', 'expire', 'resilie') DEFAULT 'actif',
    conditions TEXT,
    tarif DECIMAL(10,2),
    FOREIGN KEY (client_id) REFERENCES clients(id)
);
```

#### Table `traitements`
```sql
CREATE TABLE traitements (
    id INT PRIMARY KEY AUTO_INCREMENT,
    contrat_id INT,
    date_prevue DATETIME,
    date_realisee DATETIME,
    type_traitement VARCHAR(100),
    technicien VARCHAR(100),
    statut ENUM('planifie', 'en_cours', 'termine', 'annule'),
    remarques TEXT,
    FOREIGN KEY (contrat_id) REFERENCES contrats(id)
);
```

#### Table `factures`
```sql
CREATE TABLE factures (
    id INT PRIMARY KEY AUTO_INCREMENT,
    client_id INT,
    traitement_id INT,
    numero_facture VARCHAR(50) UNIQUE,
    montant_ht DECIMAL(10,2),
    tva DECIMAL(5,2),
    montant_ttc DECIMAL(10,2),
    date_emission DATE,
    date_echeance DATE,
    statut_paiement ENUM('en_attente', 'paye', 'en_retard'),
    FOREIGN KEY (client_id) REFERENCES clients(id),
    FOREIGN KEY (traitement_id) REFERENCES traitements(id)
);
```

### Sauvegarde et restauration

#### Sauvegarde automatique
```bash
# Script de sauvegarde quotidienne
mysqldump -u planificator_user -p planificator > backup_$(date +%Y%m%d).sql
```

#### Restauration
```bash
# Restauration d'une sauvegarde
mysql -u planificator_user -p planificator < backup_20241201.sql
```

---

## Développement

### Environnement de développement

#### Configuration IDE recommandée
- **PyCharm** ou **VS Code** avec extensions Python
- **MySQL Workbench** pour la gestion de base de données
- **Git** pour le versioning

#### Structure de développement
```bash
# Installation en mode développement
pip install -r requirements.txt
pip install -r requirements-dev.txt  # Si existe

# Lancement en mode debug
python main.py --debug
```

### Conventions de code

#### Style Python (PEP 8)
```python
# Nommage des variables
nom_variable = "valeur"
CONSTANTE = "VALEUR"

# Nommage des classes
class GestionClient:
    pass

# Nommage des méthodes
def ajouter_client(self, nom, prenom):
    pass
```

#### Structure des commits
```bash
# Format des commits
type(scope): description courte

# Types :
# feat: nouvelle fonctionnalité
# fix: correction de bug
# docs: documentation
# style: formatage
# refactor: refactoring
# test: ajout de tests

# Exemples :
feat(clients): ajout recherche avancée
fix(database): correction connexion MySQL
docs(wiki): mise à jour guide installation
```

### Tests

#### Lancement des tests
```bash
# Tests unitaires
python -m pytest tests/

# Tests avec couverture
python -m pytest --cov=modules tests/

# Tests d'intégration
python -m pytest tests/integration/
```

#### Structure des tests
```
tests/
├── unit/
│   ├── test_clients.py
│   ├── test_contracts.py
│   └── test_treatments.py
├── integration/
│   ├── test_database.py
│   └── test_workflow.py
└── fixtures/
    └── sample_data.py
```

---

## Contribution

### Comment contribuer

1. **Fork** le repository sur GitHub
2. **Clone** votre fork localement
   ```bash
   git clone https://github.com/VOTRE-USERNAME/Planificator.1.0.git
   ```
3. **Créez** une branche pour votre fonctionnalité
   ```bash
   git checkout -b feature/ma-nouvelle-fonctionnalite
   ```
4. **Développez** votre fonctionnalité
5. **Testez** vos modifications
6. **Commitez** avec un message descriptif
   ```bash
   git commit -m "feat(module): description de la fonctionnalité"
   ```
7. **Pushez** vers votre fork
   ```bash
   git push origin feature/ma-nouvelle-fonctionnalite
   ```
8. **Créez** une Pull Request

### Guidelines de contribution

#### Code Review
- Chaque PR doit être reviewée par au moins un membre de l'équipe
- Les tests doivent passer avant le merge
- Le code doit respecter les conventions établies

#### Signalement de bugs
Utilisez le template suivant pour signaler un bug :

```markdown
**Titre :** Description courte du bug

**Description :**
Description détaillée du problème

**Étapes pour reproduire :**
1. Étape 1
2. Étape 2
3. Étape 3

**Résultat attendu :**
Ce qui devrait se passer

**Résultat obtenu :**
Ce qui se passe réellement

**Environnement :**
- OS : Windows/Linux/Mac
- Python : version
- MySQL : version
```

---

## FAQ

### Questions fréquentes

**Q: L'application ne se lance pas, que faire ?**

R: Vérifiez dans l'ordre :
1. Python 3.13.x est installé : `python --version`
2. Toutes les dépendances sont installées : `pip install -r requirements.txt`
3. MySQL est démarré et accessible
4. La base de données `planificator` existe
5. Les paramètres de connexion dans `setting_bd.py` sont corrects

**Q: Erreur de connexion à MySQL**

R: Vérifiez :
1. MySQL est démarré : `sudo systemctl status mysql` (Linux) ou vérifiez les services (Windows)
2. L'utilisateur et mot de passe dans `setting_bd.py` sont corrects
3. La base de données `planificator` existe
4. Les permissions utilisateur sont correctes

**Q: Comment sauvegarder mes données ?**

R: Utilisez mysqldump :
```bash
mysqldump -u planificator_user -p planificator > sauvegarde.sql
```

**Q: Puis-je utiliser une autre base de données que MySQL ?**

R: Actuellement, Planificator est configuré spécifiquement pour MySQL. Une adaptation pour PostgreSQL ou SQLite nécessiterait des modifications dans les modules de connexion.

**Q: Comment personnaliser l'interface ?**

R: L'interface KivyMD peut être personnalisée en modifiant :
- Les thèmes dans l'application principale
- Les fichiers de style dans `ui/assets/`
- Les composants dans `ui/components/`

**Q: Les rapports Excel ne se génèrent pas**

R: Vérifiez que :
1. Le module `openpyxl` ou `xlsxwriter` est installé
2. Vous avez les permissions d'écriture dans le dossier de destination
3. Les données à exporter existent en base

**Q: Comment migrer vers une nouvelle version ?**

R: 
1. Sauvegardez votre base de données
2. Sauvegardez votre fichier `setting_bd.py`
3. Téléchargez la nouvelle version
4. Restaurez vos paramètres
5. Exécutez les scripts de migration si fournis

---

## Support

### Contacts

- **Équipe de développement** : APEXNovaLabs
- **Repository GitHub** : https://github.com/APEXNovaLabs/Planificator.1.0
- **Issues** : Utilisez le système d'issues GitHub pour signaler des bugs ou demander des fonctionnalités

### Ressources utiles

#### Documentation technique
- [[KivyMD Documentation](https://kivymd.readthedocs.io/)](https://kivymd.readthedocs.io/)
- [[Python 3.13 Documentation](https://docs.python.org/3.13/)](https://docs.python.org/3.13/)
- [[MySQL Documentation](https://dev.mysql.com/doc/)](https://dev.mysql.com/doc/)

#### Tutoriels et guides
- Guide d'installation Python sur différents OS
- Configuration MySQL pour développeurs
- Bonnes pratiques KivyMD

### Mises à jour

#### Changelog
Consultez le fichier `CHANGELOG.md` pour suivre les évolutions du projet.

#### Notifications
- **GitHub Watch** : Activez les notifications sur le repository
- **Releases** : Suivez les nouvelles versions via GitHub Releases

### Communauté

#### Discussions
Utilisez les GitHub Discussions pour :
- Poser des questions générales
- Proposer des améliorations
- Partager des retours d'expérience

#### Contribution Open Source
Planificator est un projet open source. Vos contributions sont les bienvenues pour améliorer l'outil et aider la communauté.

---

*Wiki maintenu par l'équipe APEXNovaLabs - Dernière mise à jour : Décembre 2024*