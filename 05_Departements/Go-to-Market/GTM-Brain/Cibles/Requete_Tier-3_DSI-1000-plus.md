---
type: requete
statut: a-tester
hub: '[[Requetes-booleennes]]'
source: "10_Skills/construire-requete-salesnav"
maj: '2026-12-22'
outil: sales-navigator
icp: "[[ICP_Tier-3_DSI-1000-plus]]"
volume:
url: ""
---

# Requête Sales Navigator, Tier 3 DSI 1000-plus

Recommandation, à tester. Tier : [[ICP_Tier-3_DSI-1000-plus]].

## Champ Titre (poste actuel)

```
("DSI" OR "Directeur des Systèmes d'Information" OR "Directrice des Systèmes d'Information" OR "CIO" OR "Head of IT" OR "IT Director" OR "Head of Digital Factory" OR "Directeur Digital" OR "Chief Digital Officer" OR "RSSI" OR "CISO") NOT ("Adjoint" OR "Assistant" OR "Freelance" OR "Consultant" OR "Stagiaire" OR "Alternant")
```

## Filtres

- Zone géographique : France.
- Effectif de l'entreprise : 1 001-5 000, 5 001-10 000, 10 001 et plus.
- Secteur : Assurance, Commerce de détail, Articles de luxe, Fabrication de produits alimentaires.
- Filtre "A changé de poste au cours des 90 derniers jours" pour retrouver d'anciens contacts.

## URL et volume

L'URL se génère avec le skill `construire-requete-salesnav` (double encodage du champ Titre). Volume : à relever au premier lancement.

## Utilisée par

[[Reactivation-clients]], pour retrouver les anciens interlocuteurs qui ont changé d'entreprise.

## Liens

<!-- gtm:liens -->
- **Campagnes** : [[Reactivation-clients]]
- **ICP (tiers)** : [[ICP_Tier-3_DSI-1000-plus]]
<!-- gtm:liens-fin -->
