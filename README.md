# Cadrage d'un projet IA — Fashion-Insta

Projet 10 — Formation Data Scientist, OpenClassrooms

---

## Contexte métier

Fashion-Insta est une startup qui souhaite lancer une application mobile de recommandation vestimentaire basée sur l'IA. Le principe : l'utilisateur prend des photos de sa garde-robe, et l'application lui recommande des vêtements adaptés à son style en utilisant un modèle de vision par ordinateur.

Ce projet de cadrage a pour objectif de structurer le lancement du projet IA de bout en bout : définition du produit, planification agile, analyse des risques, conformité RGPD et chiffrage.

---

## Livrables

Ce projet ne contient pas de code. Il regroupe cinq livrables documentaires produits dans le cadre du cadrage :

| Livrable | Format | Contenu |
|---|---|---|
| Présentation de cadrage | PPTX (43 slides) | Vision produit, architecture IA, roadmap, recommandations |
| Backlog produit | Excel | User stories priorisées MoSCoW, story points, données nécessaires |
| Analyse des risques | Excel | Matrice de risques selon la méthode Spectre 7D |
| Registre CNIL | Excel | Registre des traitements de données personnelles (RGPD) |
| Chiffrage | Numbers | Estimation des coûts et ressources du projet |

---

## Contenu des livrables

**Backlog produit**

User stories structurées en format "En tant que / Je veux / Afin de", couvrant :
- Connexion et gestion de compte
- Prise de photo et gestion de la collection
- Recommandation par IA (superposition visuelle, filtres style/couleur)
- Achat intégré (connexion catalogue, paiement)
Priorisation MoSCoW + estimation en story points.

**Analyse des risques — méthode Spectre 7D**

Risques identifiés et traités sur 7 dimensions :
- Délais, Demande, Données, Développement, Déploiement, Différenciation, Durabilité

Pour chaque risque : événement redouté, impact, probabilité, criticité, actions de prévention et de correction.

Exemples de risques couverts : surcharge équipe dev, scope creep, fuite de données personnelles (sanction CNIL jusqu'à 4% du CA mondial), biais discriminatoires du modèle IA.

**Registre CNIL**

Registre des traitements de données personnelles conforme au RGPD : finalités, bases légales, durées de conservation, sous-traitants (Azure, Stripe), mesures de sécurité.

---

## Compétences mobilisées

- Cadrage et structuration d'un projet IA (MVP, roadmap, architecture)
- Gestion de projet agile (backlog, MoSCoW, story points)
- Analyse de risques projet et IA (biais, sécurité, conformité)
- Conformité RGPD et éthique de l'IA (Privacy by Design, Security by Design)
- Communication avec des parties prenantes non-techniques (COMEX, DPO, Marketing)

---

## Structure du projet

```
p10-cadrage-projet-ia/
├── livrables/
│   ├── Fashion-Insta — Application mobile IA de recommandation.pptx
│   ├── Backlog_Fashion_Insta.xlsx
│   ├── Analyse_Risques_Fashion_Insta.xlsx
│   ├── Registre_CNIL_Fashion_Insta.xlsx
│   └── Chiffrage_Fashion_Insta.numbers
└── README.md
```
