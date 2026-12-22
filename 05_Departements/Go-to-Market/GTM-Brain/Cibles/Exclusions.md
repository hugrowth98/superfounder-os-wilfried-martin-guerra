---
type: exclusions
hub: '[[Cibles]]'
source: 'recommandation du 2026-12-22, à confirmer'
maj: '2026-12-22'
---

# Qui on ne cible pas, et comment filtrer

Recommandation. Aucune règle d'exclusion n'est publique : ce tableau est une proposition de départ.

## 1. Exclus de la cible

| Exclu | Comment le repérer dans les données | Appliqué par |
|---|---|---|
| Concurrents | secteur LinkedIn "Recrutement et placement de personnel", mots "cabinet", "chasse", "intérim", "ESN" dans la description | filtre Sales Navigator, puis relecture |
| B2C | non exclu : Lacoste, Chanel, Valrhona et Typology sont des clients cités | sans objet |
| Pas décisionnaire | titres "Assistant", "Stagiaire", "Alternant", "Chargé de" | NOT du champ Titre |
| Trop grande | plus de 1 000 salariés hors campagne dédiée au Tier 3 | filtre effectif |
| Trop petite | moins de 11 salariés, sauf levée de fonds de moins de 60 jours | filtre effectif |
| Freelances et indépendants | titres "Freelance", "Consultant indépendant" | NOT du champ Titre |

## 2. Exclus de la liste, même s'ils sont dans la cible

| Exclu | Comment le repérer | Appliqué par |
|---|---|---|
| Clients en cours | mission ouverte dans HubSpot | liste HubSpot croisée avant envoi ; ils ont leur campagne, [[Reactivation-clients]] |
| Déjà en discussion | deal ouvert dans HubSpot | idem |
| Ne plus contacter | [à valider : où tenez-vous cette liste aujourd'hui ?] | à croiser avant chaque vague |
| Doublons | même profil LinkedIn ou même domaine | dédoublonnage HubSpot |
| Comptes d'un autre consultant Lity | propriétaire du compte dans HubSpot | [à valider : quelle règle d'attribution entre les pôles ?] |

## 3. Comment trier une liste, dans l'ordre

1. Garder les décideurs de la cible.
2. Retirer les exclus de la cible.
3. Dédoublonner contre le CRM.
4. Donner un tier et trier par date du dernier signal.

## Liens

<!-- gtm:liens -->
- **Campagnes** : [[Poste-Product-ouvert]], [[Reactivation-clients]]
<!-- gtm:liens-fin -->
