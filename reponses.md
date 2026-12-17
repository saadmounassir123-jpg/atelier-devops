# Réponses – Atelier DevOps CI/CD

Dépôt : https://github.com/<utilisateur>/atelier-devops
Site en ligne : https://<utilisateur>.github.io/atelier-devops/

## Exercice 1
**a)** Un test automatisé vérifie, sans intervention humaine, que le code produit le résultat attendu. Il détecte les régressions à chaque modification. Le test « mentions » vérifie que `mention()` renvoie la bonne mention aux seuils : 16.5 → « Très bien », 12 → « Assez bien », 9.99 → « Non validé ».

**b)** `dist/` est généré par le build : on peut le recréer à tout moment. Le versionner alourdirait l'historique et provoquerait des conflits inutiles.

**c)** `npm run build` exécute `scripts/build.js` : il supprime puis recrée `dist/` et y copie `index.html` et `src/notes.js`. Ce dossier est prêt à être publié.

## Exercice 2
**a)** Les tests tournent sur une machine virtuelle Ubuntu hébergée par GitHub (`ubuntu-latest`). Mon PC peut être éteint.

**b)** Un `push` sur `main` et l'ouverture/mise à jour d'une `pull_request` vers `main`.

**c)** Durée du pipeline : **___ secondes** (à remplir). Un pipeline court donne un retour rapide : on corrige quand le code est encore frais en tête, et personne n'est tenté de le contourner.

## Exercice 3
**a)** Le test « mentions » a échoué : `mention(12)` renvoyait « Passable » au lieu de « Assez bien » (valeur attendue : `"Assez bien"`).

**b)** Le code cassé est sur `main`, la branche de référence : tous les membres qui font `pull` récupèrent le bug, et un déploiement automatique pourrait le mettre en production. Rien n'a empêché l'envoi (réponse à l'exercice 4).

**c)** `git revert` ajoute un nouveau commit qui annule l'ancien : l'historique reste intact et les copies locales des collègues restent cohérentes. `git reset --hard` réécrit l'historique, impose un push forcé et casse le travail des autres.

## Exercice 4
**a)** Une quality gate est un contrôle automatique qui bloque toute modification ne respectant pas les critères de qualité. Les deux conditions de la mienne : (1) Pull Request approuvée par 1 relecteur, (2) check `tests` au vert.

**b)** Elle garantit que `main` reste toujours stable et livrable. Le chef de projet réduit les risques, les retards et les coûts de correction, sans contrôle manuel.

**c)** Sans test, la fonctionnalité n'est pas protégée contre les régressions futures. Le code et son test sont relus et validés ensemble.

## Exercice 5
**a)** `pages: write` autorise le workflow à publier sur GitHub Pages. `id-token: write` permet d'obtenir un jeton OIDC que `deploy-pages` utilise pour prouver l'identité du workflow.

**b)** Pour ne jamais déployer du code qui échoue aux tests, même si le workflow part sans passer par une PR.

**c)** `ci.yml` vérifie le code (tests + build) sur les push et les PR. `deploy.yml` vérifie aussi, mais publie en plus le site sur GitHub Pages après fusion dans `main`.

**Question 6 :** délai observé entre la fusion et le changement en ligne : **___ minutes** (à remplir).

## Exercice 6
**a)** Livraison continue : tout est automatisé jusqu'à une version prête, mais un humain décide de la mise en production. Déploiement continu : chaque changement qui passe les tests part en production automatiquement.

**b)** (1) Application bancaire ou médicale : risque critique et conformité réglementaire. (2) Lancement coordonné avec une campagne marketing ou une date précise.

## Exercice 7 (à compléter avec l'énoncé)
Kanban : lien du tableau : ___
Issues fermées par les PR (`Closes #N`) : ___

### Tableau DORA (mes données réelles)
| Métrique | Valeur |
|---|---|
| Fréquence de déploiement | ___ déploiements pendant la séance |
| Délai de livraison (commit → en ligne) | ___ minutes |
| Taux d'échec des changements | ___ pipeline(s) rouge(s) sur ___ push |
| Temps de rétablissement | ___ minutes (bug de l'ex. 3 → retour au vert) |

## Note
(À adapter) Travail réalisé seul : le compte B est un second compte / les approbations ont été ___.
