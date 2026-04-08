# Compte-Rendu TP1

**Ce que j'ai fait :**
Je me suis occupé de la branche YouTube pour notre outil d'automatisation. En gros, dès qu'on lui donne un lien vidéo, le bot récupère instantanément le titre de la vidéo et le nom de la chaîne. En parallèle, tu t'es chargé de toute la configuration côté Notion (création de la base de données, paramétrage des colonnes et de la page) pour que notre outil puisse venir y ranger les données directement.

**Comment j'ai fait ça :**
1. **L'astuce oEmbed :** Au lieu de lire le code de la page YouTube classique, mon bot utilise une URL spéciale (l'API publique oEmbed de YouTube) qui est faite exprès pour le partage de liens.
2. **Récupération :** On lance une simple requête HTTP `GET` vers cette API avec notre lien. YouTube nous renvoie alors un fichier JSON ultra propre avec toutes les métadonnées de la vidéo prêtes à l'emploi.
3. **Le Mapping :** Ensuite, on connecte ces variables (le titre et l'auteur) directement au nœud Notion pour remplir automatiquement le tableau que tu as préparé.

**Les galères que j'ai dû régler :**
* **Le mur des Cookies Google :** Au début, je voulais faire un scraper javascript maison pour récupérer le fichier XML des sous-titres caché dans le code HTML. Sauf que Google repérait le bot et me bloquait sur la page d'avertissement "Veuillez accepter les cookies". J'ai récupéré du vide !
* **Les API gratuites en carton :** Pour contourner ça et avoir la description complète, j'ai testé des serveurs alternatifs open-source (comme Piped). Le problème, c'est que c'est hyper instable et je me prenais souvent des erreurs "502 Bad Gateway" en plein test car leurs serveurs plantaient. Pour que notre MVP soit incassable pour la démo, j'ai pris la décision technique de sécuriser la branche avec oEmbed, qui marche à 100%.
