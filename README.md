# Noël sur la Riviera

Carte de vœux interactive : la neige tombe sur une ville de bord de mer, et un message au prénom du destinataire (« Joyeux Noël », ou un autre texte) apparaît creusé dans la neige quand la tempête recouvre l'écran.

- **Au calme** : des poissons nagent, et fuient si on touche l'eau près d'eux. Au bout de 25 secondes, un hydravion traverse l'écran en cinq secondes avec le message sur une banderole, puis une barque de pêche avec le message peint sur la coque (la mer dégèle pour elle). Quelques mouettes traversent le ciel. Si on secoue, la barque et le sous-marin ballottent sur place, puis s'échappent dès que c'est assez calme. L'hydravion poursuit sa route, sauf si une vague l'attrape : l'eau l'emporte avec sa banderole, et il redécolle une fois la mer calmée. Toute la mer gèle d'un bloc.
- **Debout, en fin de nuit** : la tempête se lève et la neige envahit l'écran, avec le message creusé dedans. Une secousse la fait tomber, et baisser le téléphone la calme.
- **Secouer le téléphone** (ou glisser la souris sur ordinateur) : la banquise se brise en glaçons. Au calme, les glaçons fondent et la mer reprend.
- **Selon l'inclinaison** : à plat, il ne neige pas ; un peu relevé, une neige douce ; debout, une neige forte.
- **Attraper les véhicules** : on peut saisir du doigt l'hydravion, la barque, le sous-marin et les secours, les déplacer et les lâcher. Lâchés de haut ou sous l'eau, ils coulent ; posés doucement à la surface, ils repartent. Une forte secousse les jette à l'eau. La nuit, deux projecteurs du quai suivent le véhicule tenu en l'air.
- **Les chocs** : les véhicules se heurtent et se poussent. Lâcher un véhicule sur un autre détruit celui du dessous, qui se brise en deux et coule.
- **Vibrations** : le téléphone vibre quand l'eau remue et à chaque choc (Android seulement, et après avoir touché l'écran une fois).
- **Secouée trop longtemps** (environ 8 secondes), la Terre est jetée hors de l'écran dans le sens du geste. Il ne reste que les étoiles, puis la caméra se tourne vers la Terre et la Lune, qui s'éloignent jusqu'à disparaître. Restent un satellite et un cosmonaute ; un ovni vient le chercher, écrit le message dans le ciel et repart. Touché, il file en hypervitesse, et le message finit de se déposer dans son sillage. La ville revient ensuite en fondu (ou d'un toucher, une fois l'ovni parti).
- **Jeter** : lancé d'un geste vif, un véhicule sort de l'écran pour de bon.
- **Le lendemain d'un sauvetage** : si on tient un véhicule en l'air alors qu'il reste des épaves, plusieurs sous-marins viennent les remorquer toutes ensemble.
- **Le Père Noël** ne passe que les nuits de pleine lune (la première, puis une sur sept). Si la ville est en alerte, les projecteurs du quai le suivent.
- **Horizon droit** : Père Noël, oiseaux, hydravion, bateaux et secours n'arrivent que si la mer est dans sa position normale.
- **Les secours** : quand un véhicule a coulé et que l'eau est calme, une vedette arrive, puis un hélicoptère qui examine la zone, puis un sous-marin qui remorque l'épave hors de l'écran. La nuit, tous trois allument leurs projecteurs. Eux aussi peuvent couler, et d'autres viennent alors les chercher. Après cinq naufrages dans la même journée, plus aucun véhicule ne vient avant le lendemain matin.
- **Le jour et la nuit** se relaient toutes les minutes, quels que soient la neige et les mouvements du téléphone. La nuit, la neige des toits et des collines brille sous la lune, qui se lève, monte et se couche, avec une nouvelle phase à chaque passage. Les fenêtres s'éteignent peu à peu, les étoiles sortent, et l'ombre du Père Noël passe devant la lune. En fin de nuit, la neige couvre l'écran et le message s'y creuse ; le ciel se dégage avant l'aube.
- **Personnaliser** : le texte, le prénom et la signature (« De la part de ») sont facultatifs. Tout est écrit dans le lien : chaque lien garde son propre message. La signature apparaît dans la neige et sur la coque de la barque.
- **À l'envers** : l'eau coule d'en haut en continu jusqu'à remplir l'écran, et s'écoule quand on le redresse. La ville apparaît alors engloutie, au fond d'une eau sombre, fixe sur l'écran, tandis que poissons et sous-marin gardent le vrai haut. Quelques poissons d'abord, puis des bancs entiers si on attend ; au bout d'une minute, un petit sous-marin tire la banderole.
- **Le pencher ou le tourner** : l'eau coule, déferle et se mélange comme dans un verre (simulation de fluide FLIP). Abaissé d'un coup, le téléphone laisse l'eau en l'air : elle décolle du fond, puis retombe en gerbe.

Le capteur demande une page en HTTPS, ouverte dans un navigateur comme Chrome ou Safari.

## Utilisation

Ouvrir `index.html`, choisir si on veut le texte, le prénom et la signature, puis toucher « Copier le lien » (ou « Partager » sur téléphone). Tout est contenu dans le lien (`#pour-Marie`, `#pour-Marie_Bonne-fete` avec un autre texte, `#pour-Marie__Paul` avec une signature, `#carte` sans rien).

Tous les objets animés (hydravion, barque, sous-marin, secours, poissons, mouettes, ovni, cosmonaute, satellite) sont de vrais modèles 3D faits avec Blender, rendus en direct en WebGL : ils tournent, s'approchent de l'écran et s'éloignent. Les modèles sont dans `modeles.js`, chargé après la photo ; sans WebGL, la carte reprend les images fixes de `img/`. La barque et la vedette viennent du rivage jusque tout près de l'écran.

La nuit, on déplace la lune avec un doigt et on l'agrandit en écartant deux doigts : trop grosse, elle allège tout, la mer entière quitte son lit et flotte en grosses masses, avec les bateaux. À une taille intermédiaire (environ 4 à 6 fois la normale), les immeubles se détachent et planent comme des îles, fenêtres allumées ; à l'aube ils se reposent intacts à leur place, et repartent chaque nuit. Plus grosse encore, elle arrache toute la ville : le rang de derrière et les clochers, puis le front de mer jusqu'à la rue avec ses arcades et ses palmiers, enfin les montagnes et leurs maisons. Ce sont des morceaux 3D découpés dans la photo (`ville.js`) ; il ne reste que la terre nue (un rendu Blender) et le ciel, dans `img/creux.webp` (et `img/creux-neige.webp` pour la neige). On les saisit et on les jette au doigt ; ce qui est arraché est détruit pour de bon, jusqu'au prochain chargement de la page. La lune garde la taille qu'on lui a donnée, toutes les nuits suivantes ; jetée hors de l'écran, elle ne revient plus.

Tant qu'elle est grosse, il ne neige pas, et l'eau s'en va lentement vers elle, paquet par paquet, sans revenir : la rapetisser fait retomber ce qui reste. Sous 60 % de la mer, plus aucun véhicule ne vient. Si on retourne le téléphone pendant que tout flotte, l'eau, les véhicules et les immeubles sortent par le haut de l'écran, pour de bon. Sur la mer gelée, un véhicule lâché se pose et y reste, tant que la glace ne casse pas. Le téléphone vibre quand on la touche.

Aucune installation : une page HTML et dix images dans `img/` (hydravion, barque, sous-marin, vedette, hélicoptère, poissons, mouettes et lune sont des rendus 3D faits avec Blender, réunis dans `objets4.webp` ; ovni, cosmonaute et satellite dans `espace.webp`).

La Terre (`terre.webp`, `terre-nuit.webp`) est calculée à partir des cartes de la NASA (Blue Marble, lumières nocturnes) fournies avec [three-globe](https://github.com/vasturiano/three-globe).
