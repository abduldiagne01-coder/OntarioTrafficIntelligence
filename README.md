# Ontario Traffic Intelligence (OTI)

## 1. Présentation du projet

Ontario Traffic Intelligence est un projet de Data Engineering, Business Intelligence et Machine Learning portant sur l'analyse des événements routiers en Ontario, au Canada.

Le projet exploite les données de l'API Ontario 511 afin de construire une plateforme analytique permettant de collecter, historiser, transformer et analyser les événements routiers.

## 2. Objectifs

- Automatiser la collecte des données routières toutes les cinq minutes.
- Constituer un historique des événements routiers.
- Mettre en place une architecture Lakehouse.
- Implémenter une modélisation Data Vault 2.0.
- Assurer la qualité, la traçabilité et l'intégrité des données.
- Développer des tableaux de bord analytiques.
- Explorer des modèles de Machine Learning.
- Mettre en œuvre les bonnes pratiques DevOps et DataOps.

## 3. Source de données

| Paramètre | Description |
|---|---|
| Fournisseur | Ontario 511 |
| Site officiel | https://511on.ca/ |
| Format source | JSON |
| Mode d'accès | API REST |
| Authentification | Clé API |
| Fréquence de collecte | 5 minutes |
| Format de stockage initial | JSON.GZ |
| Horodatage de référence | UTC |

## 4. Architecture des données

Le projet repose sur une architecture Lakehouse combinant l'architecture médaillon et la modélisation Data Vault 2.0.

```text
Ontario 511 API
       |
       v
Collecte Python / Lakeflow Jobs
       |
       v
Landing Zone - Unity Catalog Volume
       |
       v
Bronze - Delta Lake
       |
       v
Silver
  ├── Raw Vault
  └── Business Vault
       |
       v
Gold
       |
       +--> Business Intelligence
       |
       +--> Machine Learning
```

### Description des couches

| Couche | Rôle |
|---|---|
| Landing | Conservation des fichiers sources bruts |
| Bronze | Ingestion et traçabilité des données |
| Raw Vault | Historisation et intégration des données |
| Business Vault | Application des règles de gestion et enrichissement |
| Gold | Préparation des données pour les usages analytiques |

## 5. Technologies

| Technologie | Utilisation |
|---|---|
| Databricks Free Edition | Plateforme Lakehouse |
| Python | Collecte et traitement |
| PySpark | Transformation des données |
| SQL | Requêtes et modélisation |
| Delta Lake | Stockage des tables |
| Unity Catalog | Gouvernance des données |
| Lakeflow Jobs | Orchestration |
| Data Vault 2.0 | Modélisation et historisation |
| GitHub | Versionnement |
| GitHub Actions | CI/CD envisagée |
| WSL Ubuntu | Collecte locale de secours |

## 6. Organisation du dépôt

```text
OntarioTrafficIntelligence/
├── config/
├── docs/
├── local/
├── notebooks/
│   ├── 00_configuration/
│   ├── 01_collecte/
│   ├── 02_bronze/
│   ├── 03_raw_vault/
│   ├── 04_business_vault/
│   ├── 05_gold/
│   ├── 06_machine_learning/
│   └── 07_monitoring/
├── tests/
├── .gitignore
└── README.md
```

## 7. Stratégie de versionnement

- `main` : branche stable contenant le code validé.
- `dev` : branche principale de développement.

Les modifications validées sont intégrées dans `main` au moyen de Pull Requests.

## 8. Sécurité et gouvernance

- Gestion sécurisée des clés API avec Databricks Secrets.
- Gouvernance des données avec Unity Catalog.
- Exclusion des données brutes du dépôt GitHub.
- Exclusion des identifiants confidentiels.
- Traçabilité des traitements.
- Contrôle de la qualité des données.

## 9. État d'avancement

- [x] Collecte locale
- [x] Connexion à l'API Ontario 511
- [x] Configuration Databricks
- [x] Configuration Unity Catalog
- [x] Création de la Landing Zone
- [x] Développement du collecteur
- [x] Automatisation de la collecte
- [ ] Intégration GitHub
- [ ] Monitoring
- [ ] Ingestion Bronze
- [ ] Raw Vault
- [ ] Business Vault
- [ ] Gold
- [ ] Business Intelligence
- [ ] Machine Learning
- [ ] CI/CD

## 10. Contraintes

Le projet est développé avec Databricks Free Edition.

Les choix d'architecture, de traitement et d'orchestration devront tenir compte des quotas et des ressources disponibles.

---

Projet Data Engineering, Analytics et Machine Learning.

Date de démarrage : décembre 2026.
