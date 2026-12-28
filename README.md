# Noël sur la Riviera

Carte de vœux interactive : la neige tombe sur une ville de bord de mer, et un message au prénom du destinataire (« Joyeux Noël », ou un autre texte) apparaît creusé dans la neige quand la tempête recouvre l'écran.

## Une ville et une fête

Le formulaire propose deux choix, la **fête** (Noël, Nouvel An, 14 juillet) et la **ville** (Nice, Antibes). Ils s'écrivent en clair dans l'adresse. Sans code, tous les liens déjà envoyés ouvrent la même carte qu'avant, toute l'année.

| Fête | Nice | Antibes |
|---|---|---|
| Noël | `…/Christmas-fun/#pour-Marie` | `?antibes&noel#pour-Marie` |
| Nouvel An | `?nouvelan#pour-Marie` | `?antibes#pour-Marie` |
| 14 juillet | `?14juillet#pour-Marie` | `?antibes&14juillet#pour-Marie` |

Tout ce qui est ajouté à une ville existe dans l'autre. Hydravion, bateaux, poissons et goélands sont dans toutes les cartes. À Antibes, un yacht alterne avec la barque de pêche. La mer y passe des deux côtés de la presqu'île : devant la ville, et derrière elle jusqu'à la côte d'en face. Les textes par défaut (« Bonne année 2027 »…) ne sont pas écrits dans le lien : ne pas les changer pour une autre année, mais prendre un nouveau code.

## Le vrai ciel

Chaque carte s'ouvre le jour de sa fête, puis chaque jour qui passe est un vrai jour du calendrier qui dure une minute, nuit comprise. Le jour et la nuit y ont leur vraie longueur : environ 22 s de jour et 38 s de nuit à Noël, 37 s et 23 s le 14 juillet. L'aube et le crépuscule suivent la hauteur du soleil, et la lumière se dore quand il est bas.

| Carte | Premier jour | Ciel de la première nuit |
|---|---|---|
| Noël | 24 décembre | 2026 : pleine lune levée au crépuscule, le Père Noël passe devant |
| Nouvel An | 31 décembre 2026 | feu d'artifice à minuit ; demi-lune, levée vers 2 h |
| 14 juillet | 14 juillet | 2027 : lune gibbeuse visible dès l'après-midi, couchée vers 2 h 40 ; feu d'artifice |

La date est celle de la fête la plus proche : celle qui vient, ou celle qui vient de passer depuis moins de treize jours. La carte du Nouvel An reste au 31 décembre 2026, puisque son texte dit 2027.

Le soleil, la lune (phase, lever, coucher, lune de jour) et les 1 700 étoiles les plus brillantes sont calculés pour la Côte d'Azur. Comparé à PyEphem sur 2026 et 2027 : soleil à 0,02° près, lune à 0,2°, lever du soleil à la minute. Rien n'est écrit d'avance, les années suivantes marchent aussi. Les étoiles viennent de d3-celestial (`LICENCE-etoiles.txt`).

Les deux photos regardent le nord (Nice 8° plus à gauche : prise au large du quai des États-Unis, face à la cathédrale Sainte-Réparate ; son code dans l'adresse est resté `menton`). Les constellations sont celles du nord, à leur place, et tournent autour de la Polaire. Le soleil et la lune, eux, passent au sud, dans notre dos : leur course est rabattue dans le ciel visible, lever à droite, coucher à gauche. L'heure et la hauteur sont vraies.

Saisons : neige et gel du 1er décembre au 19 mars, averses du 22 septembre au 30 novembre, un orage tous les six jours l'été.

La neige et la pluie dépendent de l'inclinaison du téléphone. Le feu d'artifice est tiré au milieu de la nuit, sans texte. Hors de sa propre fête, une carte affiche le vœu du moment. Pendant l'orage, l'éclair éclaire la ville et la mer, et le téléphone vibre un peu après, comme le tonnerre. Pour essayer un autre jour : ajouter `n=5` (cinq jours plus tard) dans l'adresse.

## Ce qui se passe

- **Toucher la mer** : un poisson saute hors de l'eau et retombe ; des ronds s'étalent où il sort et où il replonge. Une fois sur vingt, c'est un dauphin : si on touche encore la mer juste après, il ressaute, deux ou trois fois de suite. On ne voit rien de ce qui est sous la surface.
- **Au calme** : une barque de pêche ou, à Antibes, un yacht passe au large ; un hydravion traverse l'écran en cinq secondes (il ne tire la banderole du message que les jours de Noël, du Nouvel An et du 14 juillet). L'hiver, une mer prise le reste : l'hydravion passe au-dessus sans la dégeler, et les bateaux ne reviennent que si on secoue pour casser la glace. Des goélands traversent le ciel, chacun de son côté. Si on secoue, le bateau ballotte sur place, puis s'échappe dès que c'est assez calme. L'hydravion poursuit sa route, sauf si une vague l'attrape : l'eau l'emporte avec sa banderole, et il redécolle une fois la mer calmée. Toute la mer gèle d'un bloc.
- **Debout, en fin de nuit** : la tempête se lève et la neige envahit l'écran, avec le message creusé dedans. Une secousse la fait tomber, et baisser le téléphone la calme.
- **Secouer le téléphone** (ou glisser la souris sur ordinateur) : la banquise se brise en icebergs 3D de toutes tailles, dont seule la pointe dépasse de l'eau. Au calme, ils fondent peu à peu et la mer reprend.
- **Selon l'inclinaison** : à plat, il ne neige pas ; un peu relevé, une neige douce ; debout, une neige forte.
- **Attraper les véhicules** : on peut saisir du doigt l'hydravion, les bateaux et les secours, les déplacer et les lâcher. Lâchés de haut ou sous l'eau, ils coulent et disparaissent sous la surface, qui bouillonne un instant ; posés doucement à la surface, ils repartent. Une forte secousse les jette à l'eau. La nuit, deux projecteurs du quai (du rempart à Antibes) suivent le véhicule tenu en l'air.
- **Les chocs** : les véhicules se heurtent et se poussent s'ils sont à la même distance de nous ; un avion au loin passe derrière une barque proche sans la toucher. Tenu au-dessus d'un autre, un véhicule vient se placer à sa distance. Lâcher un véhicule sur un autre détruit celui du dessous, qui se brise en deux et coule.
- **Approcher ou éloigner** : comme pour la lune, deux doigts écartés autour d'un véhicule ou d'un morceau de ville le font venir vers nous, resserrés ils l'envoient au loin (à la souris : la molette en le tenant). Il garde ensuite cette distance.
- **Des trajets naturels** : hydravion et bateaux suivent une ligne droite en perspective, le nez dans le sens de leur marche : ils arrivent de loin, presque de face, puis passent devant nous.
- **Raz-de-marée** : quand la mer est bien secouée, des vagues de plus en plus hautes filent vers la ville, passent la plage et la promenade et se brisent sur les façades, en gerbes d'écume. L'eau monte, noie les lampes basses, puis se retire en laissant les murs mouillés.
- **Vibrations** : le téléphone vibre quand l'eau remue et à chaque choc (Android seulement, et après avoir touché l'écran une fois).
- **Secouée trop longtemps** (environ 8 secondes), la Terre est jetée hors de l'écran dans le sens du geste. Il ne reste que les étoiles, puis la caméra se tourne vers la Terre et la Lune, qui s'éloignent jusqu'à disparaître. Restent un satellite et un cosmonaute ; un ovni vient le chercher, écrit le message dans le ciel et repart. Touché, il file en hypervitesse, et le message finit de se déposer dans son sillage. Un grand éclair emplit alors l'écran et remet tout en place ; l'ovni s'envole ensuite au-dessus de la ville intacte.
- **Ville détruite** : il ne reste qu'un terrain plat et de petits tas de gravats. L'ovni vient alors aussi. Il écrit le message dans le ciel, et son éclair rend la ville, les montagnes, la lune et la mer.
- **La mer** : une houle qui roule vers la plage, de l'écume qui vient y mourir, les reflets du ciel et de la lune (un dessin WebGL, qui suit la forme donnée par le fluide).
- **Jeter** : lancé d'un geste vif, un véhicule sort de l'écran pour de bon.
- **Le Père Noël** ne passe que la nuit de Noël. Si la ville est en alerte, les projecteurs du quai le suivent.
- **Horizon droit** : Père Noël, oiseaux, hydravion, bateaux et secours n'arrivent que si la mer est dans sa position normale.
- **Les secours** : dès qu'un véhicule est à terre, une vedette et un hélicoptère accourent et cherchent. S'il est posé sur la glace, l'hélicoptère le trouve, la mer s'ouvre et il repart. Si on tient un véhicule en l'air plus de trois secondes, ils viennent aussi : l'hélicoptère tourne autour, la vedette patrouille dessous. Ne trouvant rien en surface, ils repartent, et un autre véhicule passera plus tard. La nuit, tous deux allument leurs projecteurs. Eux aussi peuvent couler, et d'autres viennent alors les chercher. Après cinq naufrages dans la même journée, plus aucun véhicule ne vient avant le lendemain matin.
- **Le jour et la nuit** se succèdent en une minute, à leur vraie longueur, quels que soient la neige et les mouvements du téléphone. La nuit, la neige des toits et des collines brille sous la lune, qui se lève, monte et se couche, avec sa vraie phase du jour. Les fenêtres s'éteignent peu à peu, les étoiles sortent. L'hiver, en fin de nuit, la neige couvre l'écran et le message s'y creuse ; le ciel se dégage avant l'aube.
- **Personnaliser** : le texte, le prénom et la signature (« De la part de ») sont facultatifs. Tout est écrit dans le lien : chaque lien garde son propre message. La signature apparaît dans la neige et sur la banderole de l'hydravion.
- **À l'envers** : l'eau coule d'en haut en continu jusqu'à remplir l'écran, et s'écoule quand on le redresse. La ville apparaît alors engloutie, au fond d'une eau sombre, fixe sur l'écran.
- **Le pencher ou le tourner** : l'eau coule, déferle et se mélange comme dans un verre (simulation de fluide FLIP). Abaissé d'un coup, le téléphone laisse l'eau en l'air : elle décolle du fond, puis retombe en gerbe.

Le capteur demande une page en HTTPS, ouverte dans un navigateur comme Chrome ou Safari.

## Utilisation

Ouvrir `index.html`, choisir si on veut le texte, le prénom et la signature, puis toucher « Copier le lien » (ou « Partager » sur téléphone). Tout est contenu dans le lien (`#pour-Marie`, `#pour-Marie_Bonne-fete` avec un autre texte, `#pour-Marie__Paul` avec une signature, `#carte` sans rien).

Tous les objets animés (hydravion, barque, yacht, secours, poissons, dauphin, mouettes, ovni, cosmonaute, satellite) sont de vrais modèles 3D faits avec Blender, rendus en direct en WebGL : ils tournent, s'approchent de l'écran et s'éloignent. Les modèles sont dans `modeles.js`, chargé après la photo ; sans WebGL, la carte reprend les images fixes de `img/`. La barque et la vedette viennent du rivage jusque tout près de l'écran.

La nuit, on déplace la lune avec un doigt et on l'agrandit en écartant deux doigts : trop grosse, elle allège tout, la mer entière quitte son lit et flotte en grosses masses, avec les bateaux. À une taille intermédiaire (environ 4 à 6 fois la normale), les immeubles se détachent et planent comme des îles, fenêtres allumées ; à l'aube ils se reposent intacts à leur place, et repartent chaque nuit. Plus grosse encore, elle arrache toute la ville, et immeubles et gravats partent dans l'espace jusqu'à quitter l'écran ; les montagnes, elles, s'émiettent en grains qui se perdent dans le ciel. On ne l'agrandit qu'en la pinçant elle-même, à toute heure de la nuit. Là où on l'a mise, elle reste jusqu'au matin et pâlit dans le jour ; laissée à elle-même, elle suit sa course. Ce sont des morceaux 3D découpés dans la photo (`ville.js`, `ville-antibes.js`) ; il ne reste que la terre nue (un rendu Blender) et le ciel, dans `img/creux.webp` (et `img/creux-neige.webp` pour la neige ; `-antibes` pour Antibes). On les saisit et on les jette au doigt ; ce qui est arraché est détruit, jusqu'à ce que l'ovni vienne tout réparer. La lune garde la taille qu'on lui a donnée, toutes les nuits suivantes ; jetée hors de l'écran, elle ne revient plus, sauf si l'ovni répare le monde.

Tant qu'elle est grosse, il ne neige pas, et l'eau s'en va lentement vers elle, paquet par paquet, sans revenir : la rapetisser fait retomber ce qui reste. Sous 60 % de la mer, plus aucun véhicule ne vient. Si on retourne le téléphone pendant que tout flotte, l'eau, les véhicules et les immeubles sortent par le haut de l'écran, pour de bon. Sur la mer gelée, un véhicule lâché se pose et y reste, tant que la glace ne casse pas. Le téléphone vibre quand on la touche.

Aucune installation : une page HTML et quinze images dans `img/` (hydravion, barque, vedette, hélicoptère, poissons, mouettes et lune sont des rendus 3D faits avec Blender, réunis dans `objets4.webp` ; ovni, cosmonaute et satellite dans `espace.webp`).

La Terre (`terre.webp`, `terre-nuit.webp`) est calculée à partir des cartes de la NASA (Blue Marble, lumières nocturnes) fournies avec [three-globe](https://github.com/vasturiano/three-globe).
