# Noël sur la Riviera

Carte de vœux interactive : la neige tombe sur une ville de bord de mer, et un message au prénom du destinataire (« Joyeux Noël », ou un autre texte) apparaît creusé dans la neige quand la tempête recouvre l'écran.

## Une ville et une fête

Le formulaire propose deux choix, la **fête** (Noël, Nouvel An, 14 juillet) et la **ville** (Nice, Antibes). Ils s'écrivent en clair dans l'adresse. Sans code, tous les liens déjà envoyés ouvrent la même carte qu'avant, toute l'année.

| Fête | Nice | Antibes |
|---|---|---|
| Noël | `…/Christmas-fun/#pour-Marie` | `?antibes&noel#pour-Marie` |
| Nouvel An | `?nouvelan#pour-Marie` | `?antibes#pour-Marie` |
| 14 juillet | `?14juillet#pour-Marie` | `?antibes&14juillet#pour-Marie` |

Tout ce qui est ajouté à une ville existe dans l'autre. Hydravion, poissons et goélands sont dans toutes les cartes. La mer y passe des deux côtés de la presqu'île : devant la ville, et derrière elle jusqu'à la côte d'en face. Les textes par défaut (« Bonne année 2027 »…) ne sont pas écrits dans le lien : ne pas les changer pour une autre année, mais prendre un nouveau code.

## Le vrai ciel

Chaque carte s'ouvre le jour de sa fête, puis chaque jour qui passe est un vrai jour du calendrier qui dure deux minutes, nuit comprise. Le jour et la nuit y ont leur vraie longueur : environ 44 s de jour et 76 s de nuit à Noël, 75 s et 45 s le 14 juillet. L'aube et le crépuscule suivent la hauteur du soleil, et la lumière se dore quand il est bas.

| Carte | Premier jour | Ciel de la première nuit |
|---|---|---|
| Noël | 24 décembre | 2026 : pleine lune, près de son lever et de son coucher ; le Père Noël passe devant |
| Nouvel An | 31 décembre 2026 | feu d'artifice à minuit ; demi-lune, levée vers 2 h |
| 14 juillet | 14 juillet | 2027 : lune gibbeuse visible dès l'après-midi, couchée vers 2 h 40 ; feu d'artifice |

La date est celle de la fête la plus proche : celle qui vient, ou celle qui vient de passer depuis moins de treize jours. La carte du Nouvel An reste au 31 décembre 2026, puisque son texte dit 2027.

Le soleil, la lune (phase, lever, coucher, lune de jour) et les 1 700 étoiles les plus brillantes sont calculés pour la Côte d'Azur. Comparé à PyEphem sur 2026 et 2027 : soleil à 0,02° près, lune à 0,03°, lever du soleil à la minute. Rien n'est écrit d'avance, les années suivantes marchent aussi. Les étoiles viennent de d3-celestial (`LICENCE-etoiles.txt`).

Les deux photos regardent le nord (Nice 8° plus à gauche : prise au large du quai des États-Unis, face à la cathédrale Sainte-Réparate ; son code dans l'adresse est resté `menton`). Les constellations sont celles du nord, à leur place, et tournent autour de la Polaire. Le soleil et la lune suivent leur vraie course : l'objectif couvre 65° de part et d'autre du nord, et quand ils passent au sud, dans notre dos, on ne les voit pas. Le soleil n'entre donc dans le cadre qu'en été, au lever (à droite) et au coucher (à gauche) ; la lune, certains jours du mois, près de son lever et de son coucher. Hors du cadre, ils éclairent toujours la ville. Vus d'ici, ils ont presque la même taille ; ils sont dessinés plus grands que nature, pour qu'on voie la phase. Seul un doigt les écarte de leur course : le soleil reste où on le pose jusqu'au soir, la lune jusqu'au matin.

**Éclipses.** Aucune n'est inscrite d'avance : elles arrivent quand la lune calculée passe devant le soleil ou dans l'ombre de la Terre. Les prochaines vues d'ici : 2 août 2027 (soleil caché à 70 %, vers 11 h), 26 janvier 2028 (au coucher du soleil), 31 décembre 2028 (lune totale, au crépuscule), 26 juin et 20 décembre 2029 (lune totale), 1er juin 2030 (soleil, à l'aube). On ne les voit dans la carte que si l'astre est du côté nord : d'Antibes, le 31 décembre 2028 et le 1er juin 2030. Les autres se passent dans notre dos ; seule la lumière baisse.

**Perséides.** De la mi-juillet à la fin août, surtout la nuit du 12 au 13 août : les étoiles filantes partent toutes du même point, près de Persée, plus nombreuses quand il monte et que la lune est couchée.

## Aujourd'hui, ou un jour précis

- **Aujourd'hui** (`?aujourdhui`) : la carte suit la vraie heure de la Côte d'Azur, toute la journée, avec le temps qu'il y fait. À minuit, elle passe au jour suivant. L'hydravion y passe aussi la nuit, pour qu'on voie toujours le message.
- **Un jour précis** (`?jour=2021-07-03`) : la carte reste sur ce jour-là, qui recommence sans fin, avec le temps qu'il a fait heure par heure. Une fête peut s'y ajouter pour garder son message : `?14juillet&jour=2027-08-02`. Avec `&nuit`, elle s'ouvre au coucher du soleil.
- **L'heure** (`&h1730`) : la carte s'ouvre à cette heure-là (heure de Paris), puis la journée continue. Marche avec toutes les cartes, sauf « Aujourd'hui » qui suit l'heure réelle.

Nuages, pluie, neige, orage, brouillard et vent sont vrais :

- jours passés, depuis 2003 : relevés de l'aéroport de Nice, toutes les demi-heures, gardés par l'[Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu/) ;
- aujourd'hui et les neuf jours suivants : prévision de [MET Norway](https://www.met.no/) (CC BY 4.0) ;
- de 1940 à 2002, du dixième au quinzième jour, ou si une source ne répond pas : [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0).

Plus loin que quinze jours, ou sans réseau, un jour précis garde le temps de la saison ; la carte d'aujourd'hui montre un ciel dégagé et réessaie toutes les cinq minutes. Le téléphone de celui qui ouvre la carte interroge directement ces services ; seules la ville et la date y sont envoyées, jamais le prénom ni le message. La version claude.ai ne peut pas lire la météo : ces deux cartes s'y ouvrent sur le site.

Saisons : neige et gel du 1er décembre au 19 mars, averses du 22 septembre au 30 novembre, un orage tous les six jours l'été.

La neige et la pluie dépendent de l'inclinaison du téléphone. Le feu d'artifice est tiré au milieu de la nuit, sans texte. Hors de sa propre fête, une carte affiche le vœu du moment. Pendant l'orage, l'éclair éclaire la ville et la mer, et le téléphone vibre un peu après, comme le tonnerre. Pour essayer un autre jour : ajouter `n=5` (cinq jours plus tard) dans l'adresse.

## Ce qui se passe

- **Toucher la mer** : un poisson saute hors de l'eau et retombe (la nuit, on n'en voit que l'ombre) ; des ronds s'étalent où il sort et où il replonge. Une fois sur vingt, c'est un dauphin : si on touche encore la mer juste après, il ressaute, deux ou trois fois de suite. On ne voit rien de ce qui est sous la surface, sauf dans la ville engloutie, téléphone à l'envers.
- **Au calme** : un hydravion traverse l'écran en cinq secondes (il ne tire la banderole du message que les jours de Noël, du Nouvel An et du 14 juillet). L'hiver, une mer prise le reste : l'hydravion passe au-dessus sans la dégeler. Des goélands traversent le ciel, chacun de son côté ; quand l'eau monte vers eux, ils prennent de la hauteur et s'éloignent. L'hydravion poursuit sa route, sauf si une vague l'attrape : l'eau l'emporte avec sa banderole, et il redécolle une fois la mer calmée. Toute la mer gèle d'un bloc.
- **Debout, en fin de nuit** : la tempête se lève et la neige envahit l'écran, avec le message creusé dedans. Une secousse la fait tomber, et baisser le téléphone la calme.
- **Secouer le téléphone** (ou glisser la souris sur ordinateur) : la banquise se brise en icebergs 3D de toutes tailles, dont seule la pointe dépasse de l'eau. Au calme, ils fondent peu à peu et la mer reprend.
- **Selon l'inclinaison** : à plat, il ne neige pas ; autour de 45°, en arrière ou de côté, une neige légère sous un ciel ouvert ; debout, une neige forte (`chute9`).
- **Pas de neige sans nuages** : ils arrivent d'abord et la neige suit (`nue`). La lumière, la ville et la mer grisent avec eux. Téléphone debout, tout le ciel est couvert : ni soleil, ni lune, ni Père Noël (`couvert`). Il se rouvre vers 45° : la lune et le Père Noël se voient alors entre les flocons. Sur les cartes au vrai temps, il ne neige que s'il neige vraiment ; seule la tempête de fin de nuit, qui porte le message, reste.
- **Attraper les véhicules** : on peut saisir du doigt l'hydravion et les secours, les déplacer et les lâcher. Lâchés de haut ou sous l'eau, ils coulent et disparaissent sous la surface, qui bouillonne un instant ; posés doucement à la surface, ils repartent. Une forte secousse les jette à l'eau. La nuit, deux projecteurs du quai (du rempart à Antibes) suivent le véhicule tenu en l'air.
- **Les chocs** : les véhicules se heurtent et se poussent s'ils sont à la même distance de nous ; un avion au loin passe derrière une vedette proche sans la toucher. Tenu au-dessus d'un autre, un véhicule vient se placer à sa distance. Lâcher un véhicule sur un autre détruit celui du dessous, qui se brise en deux et coule.
- **Approcher ou éloigner** : comme pour la lune, deux doigts écartés autour d'un véhicule ou d'un morceau de ville le font venir vers nous, resserrés ils l'envoient au loin (à la souris : la molette en le tenant). Il garde ensuite cette distance.
- **Des trajets naturels** : l'hydravion et les secours suivent une ligne droite en perspective, le nez dans le sens de leur marche : ils arrivent de loin, presque de face, puis passent devant nous.
- **Raz-de-marée** : secouée, la mer se retire d'abord et découvre le fond. Puis la vague arrive (du large, à droite, à Antibes ; de face à Nice), se dresse là où le fond remonte, déferle, franchit le quai ou le rempart si elle est assez haute, court devant et derrière les maisons, noie les lampes basses, puis redescend en laissant les murs mouillés. Les rafales d'une grosse vague rabattent peu à peu l'hydravion, que la mer attrape ; il flotte d'un seul bloc, amorti, sa banderole couchée derrière lui sur l'eau (`flotte9`, `etoffe9`), puis redécolle tout droit quand la mer s'apaise.
- **Vibrations** : le téléphone vibre quand l'eau remue et à chaque choc (Android seulement, et après avoir touché l'écran une fois).
- **Cinq grands va-et-vient de gauche à droite**, d'affilée, et la Terre est jetée hors de l'écran dans le sens du geste. Les petites secousses et celles de haut en bas n'y suffisent jamais ; une pause d'une seconde et demie remet le compte à zéro. Il ne reste que les étoiles, puis la caméra se tourne vers la Terre et la Lune, qui s'éloignent jusqu'à disparaître. Restent un satellite et un cosmonaute ; un ovni vient le chercher, écrit le message dans le ciel et repart. Touché, il file en hypervitesse, et le message finit de se déposer dans son sillage. Un grand éclair emplit alors l'écran et remet tout en place ; l'ovni s'envole ensuite au-dessus de la ville intacte.
- **Ville détruite** : il ne reste qu'un terrain plat et de petits tas de gravats. Dix secondes après le départ du dernier immeuble, l'ovni vient. Il écrit le message dans le ciel, et son éclair rend la ville, les montagnes, la lune et la mer.
- **La mer** : en relief tant que le téléphone est debout ou penché. Elle coule sur un vrai relief (fond, plage ou rempart, rues, colline, baie derrière Antibes) avec les équations des ondes longues, celles des tsunamis (`coule9`), et n'avance jamais plus vite que l'onde de cette profondeur : une lame trop raide déferle. Elle est dessinée en 3D depuis la hauteur de l'œil ; chaque rangée de maisons cache ce qui est derrière elle (`masque9`). La finesse du dessin baisse seule si le téléphone peine.
- **Jeter** : lancé d'un geste vif, un véhicule sort de l'écran pour de bon.
- **Le Père Noël** ne passe que la nuit de Noël, devant la lune si elle est dans le cadre, sinon parmi les étoiles. Sa route est droite et fixée au départ, vers l'endroit où sera la lune (`croise58`). Si la ville est en alerte, les projecteurs du quai le suivent.
- **Horizon droit** : Père Noël, oiseaux, hydravion et secours n'arrivent que si la mer est dans sa position normale.
- **Le pointu** : le bateau de pêche est un pointu niçois à voile latine. Il arrive de la droite en fin d'après-midi, pêche toute la nuit à sa place, lanterne allumée, loin du rivage (la pêche est réglementée dans la bande des 300 mètres), et rentre à l'aube : vers la droite à Nice, où se trouve le port ; en doublant la pointe et en passant derrière les remparts à Antibes. L'hiver, la mer prise s'ouvre pour lui quand il navigue.
- **Les secours** : dès qu'un véhicule est à terre, le semi-rigide de la gendarmerie maritime et l'hélicoptère jaune et rouge de la Sécurité civile accourent et cherchent. S'il est posé sur la glace, l'hélicoptère le trouve, la mer s'ouvre et il repart. Si on tient un véhicule en l'air plus de trois secondes, c'est la grande vedette P620 et l'hélicoptère gris de la Marine qui viennent (les deux équipes peuvent être là ensemble) : l'hélicoptère tourne autour, la vedette patrouille dessous. Ne trouvant rien en surface, ils repartent, et un autre véhicule passera plus tard. La nuit, tous deux allument leurs projecteurs. Eux aussi peuvent couler, et d'autres viennent alors les chercher. Après cinq naufrages dans la même journée, plus aucun véhicule ne vient avant le lendemain matin.
- **Le jour et la nuit** se succèdent en deux minutes, à leur vraie longueur, quels que soient la neige et les mouvements du téléphone. La nuit, la neige des toits et des collines brille sous la lune, qui se lève, monte et se couche, avec sa vraie phase du jour. Les fenêtres s'éteignent peu à peu, les étoiles sortent. L'hiver, en fin de nuit, la neige couvre l'écran et le message s'y creuse ; le ciel se dégage avant l'aube.
- **Personnaliser** : le texte, le prénom et la signature (« De la part de ») sont facultatifs. Tout est écrit dans le lien : chaque lien garde son propre message. La signature apparaît dans la neige et sur la banderole de l'hydravion.
- **De la 3D à la 2D et retour** (`passe9`) : quand on penche le téléphone, la mer en relief s'amasse contre le bord et tient dans une pose fixe (`POSE9`, 57°). Vers 75° (`CEDE9`), l'eau du bocal, tenue dans la même pose, la remplace en une demi-seconde, puis cède. Elle reste seule jusqu'à redevenir calme et plate ; la mer en relief repart alors de ce plan d'eau.
- **À l'envers** : l'eau retombe vers le vrai sol, en haut de l'écran, puis monte jusqu'à tout remplir ; elle se vide quand on le redresse. Aucun flocon sous l'eau. La ville engloutie se dévoile à mesure que l'eau monte, au fond d'une eau sombre, fixe sur l'écran. Des poissons en 3D y nagent, en bancs ou seuls (`bancs9`) ; la nuit, ce sont des ombres ; un doigt posé près d'eux les fait filer.
- **Le pencher ou le tourner** : l'eau coule, déferle et se mélange comme dans un verre (simulation de fluide FLIP). Abaissé d'un coup, le téléphone laisse l'eau en l'air : elle décolle du fond, puis retombe en gerbe.

Le capteur demande une page en HTTPS, ouverte dans un navigateur comme Chrome ou Safari.

## Utilisation

Ouvrir `index.html`, choisir si on veut le texte, le prénom et la signature, puis toucher « Copier le lien » (ou « Partager » sur téléphone). Tout est contenu dans le lien (`#pour-Marie`, `#pour-Marie_Bonne-fete` avec un autre texte, `#pour-Marie__Paul` avec une signature, `#carte` sans rien).

Tous les objets animés (hydravion, secours, poissons, dauphin, mouettes, ovni, cosmonaute, satellite) sont de vrais modèles 3D faits avec Blender, rendus en direct en WebGL : ils tournent, s'approchent de l'écran et s'éloignent. Les modèles sont dans `modeles.js`, chargé après la photo ; sans WebGL, la carte reprend les images fixes de `img/`. La vedette vient du rivage jusque tout près de l'écran.

La nuit, on déplace la lune avec un doigt et on l'agrandit en écartant deux doigts : trop grosse, elle emporte tout, dans cet ordre (`mar.st`) : une marée haute qui recouvre le quai, puis l'eau qui file vers elle en grosses masses, puis l'hydravion, les bateaux et les poissons, enfin la ville. La nuit ralentit le temps que cela dure. Si on la rapetisse avant la fin, la mer remonte et ce qui flotte retombe. À une taille intermédiaire (environ 4 à 6 fois la normale), les immeubles se détachent et planent environ 25 secondes comme des îles, fenêtres allumées, puis partent à leur tour. Plus grosse encore, elle arrache toute la ville d'un coup. Immeubles et gravats rapetissent jusqu'à se perdre dans la lune ; les montagnes, elles, s'émiettent en grains qui se perdent dans le ciel. On ne l'agrandit qu'en la pinçant elle-même, à toute heure de la nuit. Là où on l'a mise, elle reste jusqu'au matin et pâlit dans le jour ; laissée à elle-même, elle suit sa course. Ce sont des morceaux 3D découpés dans la photo (`ville.js`, `ville-antibes.js`) ; il ne reste que la terre nue (un rendu Blender) et le ciel, dans `img/creux.webp` (et `img/creux-neige.webp` pour la neige ; `-antibes` pour Antibes). On les saisit et on les jette au doigt ; ce qui est arraché est détruit, jusqu'à ce que l'ovni vienne tout réparer. La lune garde la taille qu'on lui a donnée, toutes les nuits suivantes ; jetée hors de l'écran, elle ne revient plus, sauf si l'ovni répare le monde.

Tant qu'elle est grosse, il ne neige pas, et l'eau s'en va lentement vers elle, paquet par paquet, sans revenir : la rapetisser fait retomber ce qui reste. Sous 60 % de la mer, plus aucun véhicule ne vient. Si on retourne le téléphone pendant que tout flotte, l'eau, les véhicules et les immeubles sortent par le haut de l'écran, pour de bon. Sur la mer gelée, un véhicule lâché se pose et y reste, tant que la glace ne casse pas. Le téléphone vibre quand on la touche.

Aucune installation : une page HTML et quinze images dans `img/` (hydravion, vedette, hélicoptère, poissons, mouettes et lune sont des rendus 3D faits avec Blender, réunis dans `objets6.webp` ; ovni, cosmonaute et satellite dans `espace.webp`).

La Terre (`terre.webp`, `terre-nuit.webp`) est calculée à partir des cartes de la NASA (Blue Marble, lumières nocturnes) fournies avec [three-globe](https://github.com/vasturiano/three-globe).
