# Hack the Cookie

[Accéder au lab HackerDNA](https://hackerdna.com/fr/labs/hack-the-cookie)

## Mon approche

Le lab commence sur une page de connexion au portail interne de TechCorp. Une fois connecté avec le compte invité, je constate que mon accès est limité aux ressources des employés.

Cette fois, plutôt que de chercher dans le code source, je me suis intéressé à la manière dont le site conserve ma session. J'ai ouvert les outils de développement du navigateur et regardé les cookies dans l'onglet Application.

## Ce que j'ai trouvé

La valeur du cookie de session m'a fait penser à du Base64. J'ai utilisé [CyberChef](https://gchq.github.io/CyberChef/) pour vérifier cette piste. Le contenu décodé était du JSON avec plusieurs informations sur mon compte, dont son rôle.

Je me suis alors demandé si le serveur vérifiait réellement les droits de l'utilisateur ou s'il faisait simplement confiance aux informations présentes dans le cookie.

En testant cette hypothèse dans le lab, j'ai pu accéder à l'espace administrateur alors que j'étais initialement connecté en tant qu'invité. Le message « Administrator access granted » m'a confirmé que le test avait fonctionné.

Je ne publie pas la valeur modifiée du cookie ni le flag pour laisser chacun terminer le challenge.

## Ce que j'en retiens

Le Base64 n'est pas du chiffrement. Il permet de représenter des données autrement, mais ne garantit ni leur confidentialité ni leur intégrité.

Le vrai problème ici est le contrôle des droits : le serveur semble accepter des informations de session modifiables par le navigateur. C'est un exemple d'élévation verticale de privilèges (Broken Access Control).

Pour éviter ce problème, je privilégierais une session gérée côté serveur, avec un identifiant opaque dans le cookie et une vérification des permissions à chaque requête protégée. Une session signée peut aussi être utilisée si son intégrité est correctement vérifiée.

Ce lab m'a surtout rappelé qu'une information stockée côté client ne doit jamais être considérée comme fiable par défaut.
