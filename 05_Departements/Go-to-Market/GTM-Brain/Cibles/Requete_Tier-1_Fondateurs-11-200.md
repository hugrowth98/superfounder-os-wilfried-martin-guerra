---
type: requete
statut: a-tester
hub: '[[Requetes-booleennes]]'
source: "10_Skills/construire-requete-salesnav"
maj: '2026-12-22'
outil: sales-navigator
icp: "[[ICP_Tier-1_Fondateurs-11-200]]"
volume:
url: ""
---

# Requête Sales Navigator, Tier 1 Fondateurs 11-200

Recommandation, à tester. Tier : [[ICP_Tier-1_Fondateurs-11-200]].

## Champ Titre (poste actuel)

```
("CEO" OR "Fondateur" OR "Fondatrice" OR "Founder" OR "Co-founder" OR "Cofondateur" OR "CPO" OR "Chief Product Officer" OR "Head of Product" OR "VP Product" OR "CTO" OR "COO") NOT ("Freelance" OR "Consultant" OR "Recruteur" OR "Recruiter" OR "Talent" OR "Coach" OR "Stagiaire" OR "Alternant")
```

## Filtres

- Zone géographique : France.
- Effectif de l'entreprise : 11-50 et 51-200.
- Secteur : Développement de logiciels, Technologies et services de l'information, Services financiers.
- Niveau hiérarchique : Propriétaire, CXO, Vice-président, Directeur.
- Exclure les comptes des listes "Clients Lity" et "Concurrents" (cabinets, ESN, intérim).

## URL et volume

L'URL se génère avec le skill `construire-requete-salesnav` (double encodage du champ Titre). Volume : à relever au premier lancement.

## Utilisée par

[[Poste-Product-ouvert]], [[Levee-de-fonds-premier-Product]]. La requête sert à trouver la personne une fois l'entreprise repérée par le signal.

## Liens

<!-- gtm:liens -->
- **Campagnes** : [[Levee-de-fonds-premier-Product]], [[Poste-Product-ouvert]]
- **ICP (tiers)** : [[ICP_Tier-1_Fondateurs-11-200]]
- **Signaux** : [[Signal_Nouveau-dirigeant-produit-ou-tech]]
<!-- gtm:liens-fin -->
