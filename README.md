# Maquette : site Diagnostics Habitat (projet étudiant)

Proposition de refonte du site de Diagnostics Habitat (Bayonne), avec un espace experte qui contient un CRM de démonstration. Projet e-CRM, ESSCA, décembre 2026.

- **Ce n'est pas le site officiel** : https://diagnostics-habitat.fr
- Données fictives. Aucun formulaire n'envoie de données : tout reste dans le navigateur et revient à zéro au rechargement.
- Voir la maquette : https://ewannhardy.github.io/maquette-diagnostics-habitat/

## Liens à partager

- Le site : https://ewannhardy.github.io/maquette-diagnostics-habitat/
- Le CRM (espace experte) : https://ewannhardy.github.io/maquette-diagnostics-habitat/#/admin puis « Ouvrir l'espace experte (démonstration) », sans mot de passe.
- Télécharger les fichiers : https://github.com/ewannhardy/maquette-diagnostics-habitat/archive/refs/heads/main.zip

## Modifier la maquette

Tout tient dans un seul fichier, `index.html`, qui s'ouvre d'un double-clic, sans internet. Ouvrir le fichier dans un éditeur de texte (VS Code, Sublime…), modifier, enregistrer, recharger la page.

| Pour changer… | Où chercher dans `index.html` |
|---|---|
| Les couleurs | bloc `:root{` en haut du `<style>` (`--navy` bleu nuit, `--gold` doré, `--soft` blanc cassé) |
| Les styles d'une zone | commentaires `/* ---------- Héros ---------- */`, `Sections du site`, `Espace experte`, et le bloc `Charte Diagnostics Habitat` (il passe après les autres) |
| Le logo | fonctions `wordmark()` et `mono()` |
| Les textes du site | fonction `siteShell()` et les sections `Pages d'information`, `Guide gratuit`, `Contact`, `Suivi du dossier` |
| Les écrans du CRM | fonctions `aToday` (aujourd'hui), `aPipeline` (dossiers), `aContacts`, `aContact` (fiche), `aSegments`, `aAutos`, `aLoi`, `aKpi`, `aParcours`, `aReglages` |
| Les contacts et dossiers fictifs | fonction `seed()` |
| Les trois versions selon la loi | constante `VERS` |

Règles de la charte : police Josefin Sans pour les titres, boutons à coins de 4 px, pas de rose, pas de dégradé, pas d'icône inventée, pas de letter-spacing exagéré. Les animations sont coupées si l'ordinateur demande « réduire les animations ».

Pour proposer une modification : renvoyer le fichier modifié à Ewann, ou, avec un accès au dépôt GitHub, modifier `index.html` sur une branche et ouvrir une demande de fusion. La page en ligne se met à jour environ une minute après chaque envoi sur `main`.
