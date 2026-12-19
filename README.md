# T'as lu le programme ?

Un quiz gratuit pour tester, en famille ou entre amis, ce que l'on sait vraiment de « L'Avenir en commun », le programme de La France insoumise pour 2027.

**Jouer : https://tasluleprogramme.fr**

Un quiz signé par le collectif **Premières luttes**.

## Pourquoi ce quiz ?

On parle beaucoup des programmes politiques, mais on les lit rarement. L'idée est de donner envie d'ouvrir celui-ci en s'amusant, que l'on soit d'accord avec lui ou non.

Le quiz teste des connaissances, pas des opinions. Il ne dit pas pour qui voter et ne juge pas les mesures.

## Comment ça marche ?

- 322 questions réparties en huit thèmes
- Des parties de 10 ou 20 questions : les mesures phares d'abord, les plus insolites pour les habitués
- Pas de répétition tant que toutes les questions n'ont pas été posées
- Une explication après chaque réponse
- Un corrigé final, avec un lien vers la mesure concernée dans le programme
- Un profil à découvrir selon son score, à partager sur WhatsApp, Instagram, Bluesky, Mastodon, TikTok ou Snapchat, avec un message prêt à envoyer ou une carte image
- Quatre univers au choix dès l'accueil : scolaire, gamer, jeux de société ou influ
- Toutes les questions et leurs réponses sur une page à part : https://tasluleprogramme.fr/mesures.html

## D'où viennent les questions ?

Elles s'appuient sur la 5e édition de « L'Avenir en commun » (novembre 2026), consultable en ligne : https://melenchon2027.fr/programme/livre/

Les questions, les illustrations et le code ont été réalisés avec l'aide d'une intelligence artificielle (Claude, d'Anthropic). Les mesures sont reformulées et simplifiées pour les besoins du jeu : en cas de doute, seul le texte du programme fait foi.

## Une erreur ?

C'est possible, et toute correction est bienvenue. Ouvre un ticket dans l'onglet « Issues » en indiquant la question concernée et, si possible, le passage du programme.

## Indépendance

Ce projet est bénévole et non commercial. Il est porté par le collectif Premières luttes, qui n'est pas une association déclarée et ne milite pour aucun parti. Il n'a aucun lien avec La France insoumise ni avec aucun autre parti, et n'a été ni commandé ni validé par eux.

## Données personnelles

Le quiz lui-même ne collecte aucune donnée personnelle et n'utilise ni publicité ni outil de mesure d'audience. Les réglages et les questions déjà vues restent dans le navigateur du joueur. Les boutons de partage sont de simples liens : rien n'est transmis aux réseaux sociaux tant que le joueur ne clique pas, et la carte image est fabriquée dans son navigateur. Le site est hébergé par Netlify, qui peut enregistrer des données techniques de connexion.

## Technique

Le site est fait de fichiers simples, sans installation ni dépendance :

- `index.html` : le quiz (questions, dessins, sons et code)
- `mesures.html` : la liste des questions et des réponses
- `fonts/` : les polices, que le navigateur ne télécharge que si la page les affiche
- `vignette.jpg` : l'image d'aperçu quand on partage le lien
- `robots.txt` et `sitemap.xml` : pour les moteurs de recherche
- `netlify.toml` : les réglages de l'hébergement

Pour l'essayer hors ligne, il suffit de télécharger le dossier et d'ouvrir `index.html` dans un navigateur.
