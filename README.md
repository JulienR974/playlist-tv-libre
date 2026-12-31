# Playlist TV libre

Liste M3U de chaînes TV, films, séries et documentaires accessibles gratuitement et sans abonnement, en **français, anglais, espagnol et arabe**.

*[English](#english) · [Español](#español) · [العربية](#العربية)*

## Adresse à ajouter dans votre lecteur

```
https://raw.githubusercontent.com/JulienR974/playlist-tv-libre/main/playlist.m3u
```

| Liste | Contenu |
|---|---|
| [`playlist.m3u`](playlist.m3u) | Tout |
| [`listes/tv.m3u`](listes/tv.m3u) | 334 chaînes en direct |
| [`listes/films.m3u`](listes/films.m3u) | 1 195 films |
| [`listes/series.m3u`](listes/series.m3u) | 188 épisodes de séries et d'émissions |
| [`listes/documentaires.m3u`](listes/documentaires.m3u) | 71 documentaires et programmes |
| [`fr`](listes/fr.m3u) · [`en`](listes/en.m3u) · [`es`](listes/es.m3u) · [`ar`](listes/ar.m3u) | Par langue |

| | Français | Anglais | Espagnol | Arabe |
|---|---|---|---|---|
| Chaînes | 39 | 88 | 160 | 47 |
| Films | 98 | 1 071 | 23 | 3 |
| Épisodes | 48 | 29 | 111 | 0 |
| Documentaires | 21 | 18 | 10 | 22 |

Beaucoup de films anciens sont muets : la langue indique alors leur pays d'origine.

## Comment les contenus ont été choisis

**Chaînes.** Le point de départ est la base publique [iptv-org](https://github.com/iptv-org/iptv). Y figurer ne suffit pas. Chaque chaîne est justifiée dans [`verification/chaines.csv`](verification/chaines.csv) :

- **A (215 chaînes)** : le flux a été trouvé sur le site du diffuseur ou dans le lecteur vidéo que ce site affiche.
- **B (60 chaînes)** : le flux est servi par le domaine du diffuseur.
- **C (59 chaînes)** : le flux est servi par un hébergement attribué au diffuseur. C'est un jugement éditorial, plus faible que A et B.

**Films, séries et documentaires.** Le motif, l'auteur, la licence et la page d'origine de chaque titre sont dans [`verification/films-series-documentaires.csv`](verification/films-series-documentaires.csv). Sources :

- [Wikimedia Commons](https://commons.wikimedia.org) : films du domaine public et œuvres sous licence libre. Pour les films américains de 1931 à 1977, Commons doit préciser pourquoi le film est libre.
- Canal 22 (Mexique) et l'agence Algérie Presse Service : programmes publiés par ces éditeurs sous licence Creative Commons, copiés sur Commons.
- Des sites PeerTube, dont [Horscine](https://horscine.org) : seulement les œuvres sous licence CC BY ou CC BY-SA. Les licences « pas d'usage commercial » ou « pas de modification » sont écartées.

**Écartés :** chaînes payantes, flux avec identifiants ou jeton, reprises par des tiers, extractions d'applications (Pluto TV, Samsung TV Plus…), films récents déposés par des tiers avec une fausse mention « domaine public », médias visés par des sanctions européennes, chaînes de cinéma, de musique ou religieuses dont les droits n'ont pas pu être vérifiés.

## Limites

- Cette sélection est un contrôle sérieux, **pas un avis juridique ni une garantie**. Le domaine public varie selon les pays : vérifiez la règle du vôtre, surtout avant une projection publique ou une rediffusion.
- **France et Union européenne :** un film libre aux États-Unis peut y rester protégé si un de ses auteurs est européen ([article L123-12](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006278954)). Les films américains dont un réalisateur, scénariste ou compositeur connu est européen (Royaume-Uni compris) et mort après 1955 ont été retirés, y compris ceux de Charlie Chaplin. Ce tri dépend des données de Wikidata, qui peuvent être incomplètes.
- **Musique :** certaines copies de films muets ont une bande-son ajoutée, dont les droits n'ont pas été vérifiés séparément. La colonne `piste_son` les signale.
- Les flux ont été testés le 31 décembre 2026 depuis La Réunion. Certains peuvent être limités à un pays ou s'arrêter. Arte est réservée à la France et à l'Allemagne.
- Ce dépôt n'héberge aucune vidéo. Les noms et logos appartiennent à leurs propriétaires. Aucun diffuseur cité ne parraine ce projet.

## Demande de retrait

Vous êtes ayant droit ? [Ouvrez un ticket](https://github.com/JulienR974/playlist-tv-libre/issues) avec le nom du contenu : il sera retiré.

## English

Free, no-subscription M3U playlist in French, English, Spanish and Arabic: 334 live channels, 1 195 films, 188 episodes and 71 documentaries. Channels are backed by the broadcaster's own site or domain (levels A and B) or by hosting attributed to the broadcaster (level C, an editorial judgement). Films, series and documentaries are public domain or openly licensed; reasons and licences are listed in [`verification/`](verification). This is not legal advice: public domain rules vary by country. Rights holders can request removal through an issue.

## Español

Lista M3U gratuita y sin suscripción en francés, inglés, español y árabe: 334 canales, 1 195 películas, 188 episodios y 71 documentales. La justificación de cada contenido está en [`verification/`](verification). No es asesoramiento jurídico: el dominio público varía según el país. Los titulares de derechos pueden pedir la retirada abriendo una incidencia.

## العربية

قائمة M3U مجانية ودون اشتراك بالفرنسية والإنجليزية والإسبانية والعربية: 334 قناة و1195 فيلماً و188 حلقة و71 برنامجاً وثائقياً. مبرر إدراج كل محتوى موجود في مجلد [`verification`](verification). هذه القائمة ليست استشارة قانونية، فقواعد الملكية العامة تختلف من بلد إلى آخر. يمكن لأصحاب الحقوق طلب الحذف بفتح تذكرة.

## Licence

La compilation est placée sous [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.fr). Cela ne couvre ni les programmes, ni les marques, ni les logos : les films sous licence Creative Commons gardent leur propre licence, indiquée dans le fichier de vérification.
