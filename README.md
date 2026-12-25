# Writeups Pentest — HackerDNA & Root-Me

Ce dépôt rassemble mes notes et writeups réalisés dans des **environnements d'entraînement autorisés**, avec mes commandes, les indices observés et ce que j'en ai retenu.

Je sépare désormais les deux plateformes : **HackerDNA** et **Root-Me**. Mon objectif est de documenter le raisonnement et la vulnérabilité, sans publier les flags, mots de passe de validation ni autres secrets des challenges.

## 🧬 HackerDNA

| # | Lab | Writeup | Challenge |
|---|---|---|---|
| 01 | Learn 101 | [Lire](./hackerdna/learn-101/README.md) | [Ouvrir](https://hackerdna.com/labs/learn-101) |
| 02 | Secrets in Source | [Lire](./hackerdna/secrets_in_source/README.md) | [Ouvrir](https://hackerdna.com/labs/secrets-in-source) |
| 03 | Secrets in Source 2 | [Lire](./hackerdna/secrets_in_source_2/README.md) | [Ouvrir](https://hackerdna.com/labs/secrets-in-source-2) |
| 04 | Hack the Login | [Lire](./hackerdna/hack_the_login/README.md) | [Ouvrir](https://hackerdna.com/labs/hack-the-login) |
| 05 | Hack the Cookie | [Lire](./hackerdna/hack_the_cookie/README.md) | [Ouvrir](https://hackerdna.com/fr/labs/hack-the-cookie) |

## 🏴 Root-Me

| # | Challenge | Domaine | Writeup |
|---|---|---|---|
| 01 | [Eh oui, parfois](https://www.root-me.org/fr/Challenges/Realiste/Eh-oui-parfois) | Réaliste / Web | [Lire](./root-me/eh-oui-parfois/README.md) |

## Organisation du dépôt

```text
hackerdna/
  learn-101/
  secrets_in_source/
  secrets_in_source_2/
  hack_the_login/
  hack_the_cookie/
root-me/
  eh-oui-parfois/
README.md
```

## Ce que je retiens

Il n'est pas nécessaire de commencer par des outils complexes : lire le HTML, observer les réponses HTTP et vérifier les contrôles d'accès peut suffire. Les protections doivent être appliquées **côté serveur**, notamment sur toutes les méthodes HTTP pertinentes.

---

Les manipulations sont réalisées sur les plateformes de formation [HackerDNA](https://hackerdna.com) et [Root-Me](https://www.root-me.org/) dans leur cadre autorisé. Aucun flag ou secret de validation n'est publié.
