# TP4 - CampusTasks+ (liste de taches interactive)

Application React Native (Expo + TypeScript) realisee dans le cadre du TP4 du chapitre 4
« Evenements, etat et formulaires » - Developpement mobile avec React Native, IAIL S5.

## Lancer le projet

```bash
npm install
npx expo start
```

Tout le code est dans **`App.tsx`** : aucune dependance supplementaire, aucune API, les donnees
restent en memoire pendant l'execution.

## Fonctionnalites

- champ de saisie controle avec `useState` et bouton « Ajouter la tache » ;
- validation : une saisie vide ou faite seulement d'espaces affiche un message et n'ajoute rien ;
- identifiant unique calcule avec `reduce` sur le tableau courant ;
- statut « A faire » / « Terminee » change avec `map` (mise a jour immutable) ;
- suppression avec `filter` ;
- compteur « Taches restantes : X / Y » recalcule a chaque rendu ;
- `FlatList` avec un en-tete (formulaire) et un message quand la liste est vide.

## Auteur

Oufella Mohamed
