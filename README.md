# Création d'une base de données immobilière (DVF)

Modélisation d'une base de données relationnelle à partir des données DVF (Demandes de Valeurs Foncières). Schéma normalisé en 5 tables, clés primaires/étrangères, dictionnaire de données complet.

<img width="642" height="375" alt="p3" src="https://github.com/user-attachments/assets/4d98e317-02c2-4c22-987f-d37b528d343e" />


## Contexte

Les données DVF (open data gouvernemental) contiennent l'ensemble des transactions immobilières en France. Le fichier brut est un CSV massif et dénormalisé — tout est dans une seule table. L'objectif est de concevoir un schéma relationnel propre et normalisé pour exploiter ces données efficacement.

## Modèle de données

5 tables avec relations hiérarchiques :

```
Region (1) ──── (N) Departement (1) ──── (N) Commune (1) ──── (N) Bien (1) ──── (N) Vente
```

### Region
| Colonne | Type | Contrainte | Description |
|---------|------|------------|-------------|
| id_region | VARCHAR(3) | PK | Code unique de la région |
| nom_region | VARCHAR(100) | NOT NULL | Nom de la région |

### Departement
| Colonne | Type | Contrainte | Description |
|---------|------|------------|-------------|
| id_departement | VARCHAR(3) | PK | Code unique du département |
| nom_departement | VARCHAR(100) | NOT NULL | Nom du département |
| id_region | VARCHAR(3) | FK → Region | Clé étrangère vers Region |

### Commune
| Colonne | Type | Contrainte | Description |
|---------|------|------------|-------------|
| id_depcommune | VARCHAR(6) | PK | Code de la commune |
| id_departement | VARCHAR(3) | FK → Departement | Clé étrangère vers Departement |
| nom_commune | VARCHAR(100) | NOT NULL | Nom de la commune |
| population_totale | INTEGER | NULLABLE | Population totale |

### Bien
| Colonne | Type | Contrainte | Description |
|---------|------|------------|-------------|
| id_bien | INTEGER | PK | Identifiant unique (auto-incrément) |
| id_depcommune | VARCHAR(6) | FK → Commune | Commune où est situé le bien |
| no_voie | INTEGER | NULLABLE | Numéro de voie |
| type_voie | VARCHAR(4) | NULLABLE | Type de voie (rue, av, bd...) |
| voie | VARCHAR(100) | NULLABLE | Nom de la voie |
| type_local | VARCHAR(50) | NOT NULL | Type du bien (maison, appartement...) |
| code_postal | VARCHAR(6) | NULLABLE | Code postal |
| surface_carrez | DECIMAL(10,2) | NULLABLE | Surface Carrez en m² |
| nombre_pieces_principales | INTEGER | NULLABLE | Nombre de pièces |

### Vente
| Colonne | Type | Contrainte | Description |
|---------|------|------------|-------------|
| id_vente | INTEGER | PK | Identifiant unique (auto-incrément) |
| id_bien | INTEGER | FK → Bien | Bien vendu |
| date_vente | DATE | NOT NULL | Date de la transaction |
| valeur_fonciere | DECIMAL(12,2) | NOT NULL | Valeur de la transaction en € |

## Sources de données

| Fichier source | Tables alimentées |
|---------------|-------------------|
| referentiel-geographique.xlsx | Region, Departement, Commune |
| donnees_communes.xlsx | Commune (population) |
| Valeurs-foncières.xlsx | Bien, Vente |

## Stack

- **SQL** — modélisation, création des tables, contraintes
- **MySQL Workbench** — environnement de travail
- **LibreOffice Calc** — exploration des données sources

## Livrables

- Schéma relationnel (MCD/MLD)
- Dictionnaire de données complet
- Scripts SQL de création des tables
- Présentation de restitution
