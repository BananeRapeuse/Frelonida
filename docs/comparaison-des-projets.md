# Comparaison des forks et stratégie de fusion

Date de l'analyse : 28 novembre 2026. Cette comparaison porte sur les cinq snapshots présents dans le dossier parent, leurs README, leurs notes de mesure et les fichiers sources disponibles.

## Conclusion exécutive

Le meilleur point de départ est **Victory-Nvidia-optimized**, car il réunit déjà le travail de fxceless, trustno1, foxhound et du runtime VIctory, puis ajoute des optimisations de préparation CPU, de copies et d'attentes de pipelines. Il ne faut toutefois pas en faire le résultat final sans adaptation : ses mesures de référence sont surtout faites sur une carte 16 Go, alors que le besoin critique ici est le PC courant avec GPU dédié à 8 Go.

La fusion recommandée est donc une base unique avec des modules sélectionnés et des profils matériels, pas la juxtaposition de cinq arbres de code. Les apports propres de VI-BR-PORT sont prioritaires pour la mémoire 8 Go; ceux de Hydra sont des candidats mesurables pour le CPU, le nombre de dessins et les shaders; le ray tracing de fxceless/victory-fork doit rester une option de qualité.

## État des sources comparées

Les dossiers locaux ne contiennent pas de répertoire `.git`. On peut comparer les fichiers, mais pas vérifier les branches d'origine, les commits, ni attribuer chaque ligne à son auteur avec la certitude d'un historique Git. Comparaison des fichiers source, documentation, commandes et configurations présents dans les snapshots, Victory-Nvidia-optimized pris comme référence :

| Snapshot comparé | Fichiers communs identiques | Fichiers communs différents | Fichiers propres au snapshot | Lecture |
|---|---:|---:|---:|---|
| `victory-fork-main` | 220 | 51 | 1 | Snapshot très proche d'une version NVIDIA, auquel il ajoute notamment le ray tracing par défaut et des correctifs d'eau. |
| `VIctory-NVIDIA-main` | 190 | 86 | 10 | Base fonctionnelle de lancement NVIDIA, DLSS/Frame Generation, F1/F3 et nombreuses corrections de rendu. |
| `VI-BR-PORT-main` | 129 | 111 | 23 | Branche ciblée sur les GPU NVIDIA à 8 Go, avec des changements profonds du chemin mémoire et des soumissions. |
| `VIctory-Hydra-main` | 128 | 132 | 42 | Branche plus indépendante, avec de nombreux ajouts de rendu, de shader, de profilage et d'outillage. |

Ces nombres mesurent des différences de snapshots, pas le volume de code « meilleur », ni une différence d'ancêtre vérifiée. Ils comprennent aussi la documentation et les fichiers de configuration.

## Comparaison par projet

### 1. `victory-fork-main` — rendu ray-tracé et eau

Le README indique que ce dépôt a remplacé sa propre ligne par l'arbre de VIctory-NVIDIA (`959dcaf`), puis a conservé des différences locales, principalement le ray tracing activé par défaut et l'éclairage de l'eau. Ce dépôt et VIctory-NVIDIA ne sont donc pas deux systèmes indépendants à fusionner.

**À reprendre :** les corrections d'eau sur cartes à vagues 32 lanes et le profil ray tracing comme voie visuelle optionnelle, après vérification de leurs équivalents dans la base retenue.

**À ne pas reprendre en double :** le menu F1, le panneau F3, DLSS/Frame Generation et le runtime NVIDIA, qui sont déjà présents dans la lignée VIctory-NVIDIA.

### 2. `VIctory-NVIDIA-main` — intégration NVIDIA et expérience utilisateur

Cette branche rassemble une base foxhound, des correctifs de rendu et un parcours d'utilisation cohérent : lanceur, cache et préchauffage des pipelines, réglages F1, statistiques F3, DLSS et génération d'images. Son panneau de diagnostic distingue notamment fps rendus et images générées et expose charge GPU, copies et mémoire.

Le README attribue aussi à cette lignée le passage de comparaisons mémoire coûteuses vers le GPU, le support Streamline, et des corrections du ray tracing et des effets d'eau. C'est une base utile pour la fonctionnalité et l'observabilité, mais ses propres notes signalent que la génération d'images a besoin d'une part de VRAM disponible. Elle ne résout donc pas automatiquement la pression mémoire d'une carte 8 Go.

**À reprendre :** interface de réglages et de télémétrie, DLSS/FSR selon le matériel, préchauffage des pipelines, ainsi que les corrections shader/rendu déjà confirmées.

**À adapter :** budgets de VRAM, chemins Frame Generation et choix de profil, en fonction du budget réellement communiqué par Windows et de la mémoire consommée par les render targets.

### 3. `VIctory-Hydra-main` — optimisations de rendu et boîte à outils

Hydra est la branche la plus différente dans les snapshots. Elle propose notamment réduction des draw calls via des réglages RAGE/LOD/culling, barrières D3D12 améliorées, VRS, éclairage indirect SH tuilé, profilage GPU par passe, detiling par calcul GPU, comparaisons mémoire allégées, DLSS et FSR 3. Elle fournit également des tests de parité, un panneau de contrôle et une procédure de configuration plus automatisée.

Ses résultats publiés sont prometteurs, mais le README ne donne pas une seule référence homogène : le tableau Stage 14 annonce 21,67 fps médians sur RTX 3060 12 Go + Ryzen 5 5600X; une autre section affiche 18,3 fps pour le découpage de sous-systèmes; les anciens `docs/findings.md` portent sur une RX 7900 XTX et des mesures de novembre 23–25. Les scènes et versions ne sont pas identiques. Le README qualifie en outre la branche d'expérimentale, avec saccades de streaming, artefacts et jeu pas encore prêt pour une partie complète.

**À évaluer en premier :** réduction des draw calls, optimisations de préparation CPU, detiling GPU, profilage par passe et améliorations de shader qui ont un test de parité.

**À reprendre seulement après A/B et validation image :** VRS, éclairage indirect, barrières améliorées et paramètres propriétaires du moteur. Leur disponibilité matérielle et leurs effets sur l'image doivent rester vérifiables et pouvoir être désactivés.

### 4. `VI-BR-PORT-main` — meilleure piste pour 8 Go dédiés

Cette branche a une cible clairement définie : NVIDIA à 8 Go, écran 1080p, profil Series S. Son README rapporte le 27 novembre 2026 jusqu'à 26,6–27,9 fps dans la marche de la prison et 28,7–29,1 fps sur le bateau avec une RTX 4060 Ti 8 Go, dans des parcours scriptés. Ce sont des chiffres utiles mais propres à ce matériel, ces scènes et ces réglages.

Son propre relevé sur RTX 4060 Laptop 8 Go révèle toutefois le problème à résoudre avant d'appeler le résultat « ultime » : sur cette machine, le budget D3D12 n'est que d'environ 6,5 Go; l'usage monte de 7 342 à 7 921 MiB en un peu plus de six minutes, puis les textures se brouillent et les images tombent à 3–4 fps. Le document estime la session pratique à 20–30 minutes. Le réglage de copie de carte de 1 024 à 2 048 MiB fait passer certaines scènes de 1–3 à 13–17 fps, mais ne règle pas la croissance mémoire au fil du temps. L'option `VICTORY_ASYNC_SUBMIT=1` baisse même les résultats sur ce portable : l'optimisation n'est pas universelle.

Ses changements marquants portent sur la différence entre mémoire du titre et mémoire de la carte : heap graphique du titre utilisé en place, copies réservées dans la mémoire de la carte selon le volume réellement utile, liste des plages modifiées, comparaison mémoire périodique sur GPU, budget render targets dynamique, envoi asynchrone de commandes, traduction de listes en parallèle, et ordre strict des uploads de textures/décorations.

Le tableau `docs/BENCHMARKS.md` donne des avant/après concrets : le heap graphique utilisé en place passe de 18,2 à 21,6 fps (une autre exécution à 24,4); le budget render targets adapté à leur usage réduit fortement les refus de textures; les listes allégées améliorent les scènes mesurées. Il note aussi les optimisations essayées sans gain, ce qui est précieux pour éviter de répéter des pistes négatives.

**À reprendre en priorité :** gestion dynamique de la marge mémoire, copies touchées seulement, mécanismes anti-données périmées, tests de pression VRAM, mesures scriptées et résultats négatifs documentés. Le rapport de 6 minutes devient un cas de non-régression obligatoire : réduire la consommation soutenue et éviter l'effondrement après épuisement du budget.

**À ne pas recopier en valeur fixe :** taille de réserve render targets, pourcentage de VRAM, profil Series S, nombre de threads ou fréquence de comparaison. Ces valeurs doivent être choisies selon l'adaptateur et les mesures.

### 5. `Victory-Nvidia-optimized-main` — meilleure base de travail actuelle

Cette branche se présente comme une synthèse de fxceless, trustno1, foxhound et VIctory, puis ajoute des réductions de coût CPU/mémoire dans `shadow.rs`, `host/send.rs`, `host.rs`, `descriptor.rs` et `watch.rs`. Elle réduit aussi des attentes de compilation de pipelines, propose des réglages VRAM pour 16 Go et garde les corrections d'éclairage/eau ainsi que les outils DLSS/Frame Generation.

Son README rapporte environ 20 fps rendus sur une RTX 4070 Ti SUPER 16 Go, et l'élimination de longs blocages de compilation lorsque les pipelines sont en cache. Les mesures de performance CPU sont pertinentes, mais le réglage 16 Go ne convient pas tel quel à une carte 8 Go. Il indique lui-même de laisser les tailles de fenêtres et buffers par défaut sur les GPU 8–12 Go.

**À prendre comme base du dépôt final**, sous réserve d'un profil mémoire 8 Go rigoureusement validé et du maintien de chemins compatibles avec d'autres adaptateurs.

## Réussites à combiner

| Domaine | Meilleure contribution candidate | Décision pour Frelonida |
|---|---|---|
| Base et intégration | Victory-Nvidia-optimized | Base de comparaison initiale; conserver crédits et licence GPL-3.0-or-later. |
| CPU / préparation des commandes | Hydra et optimized; VI-BR-PORT pour les listes minces | Porter morceau par morceau; mesurer temps de préparation, allocations, contention et fps bas. |
| VRAM 8 Go / mémoire titre-console | VI-BR-PORT | Priorité numéro un : budgets réels, copies minimales, flux de textures et récupération des ressources. |
| Compilation et saccades | Optimized et préchauffage VIctory-NVIDIA | Garder l'attente bornée et la compilation asynchrone sans bloquer les passes critiques d'écran. |
| Qualité ray tracing | fxceless / victory-fork et VIctory-NVIDIA | Option activable; profil rapide par défaut; mesurer coût et fidélité séparément. |
| Eau / éclairage | correctifs d'eau de la lignée fork et calculs de lumière des branches | Retenir seulement si le rendu reste correct sur profils de carte différents. |
| Culling / nombre de dessins / VRS | Hydra | Candidats expérimentaux; comparer captures d'image et temps GPU dans les mêmes scènes. |
| DLSS / FSR / Frame Generation | VIctory-NVIDIA, Hydra | Fonctionnalités optionnelles après stabilisation des budgets; publier fps rendus et affichés séparément. |
| Tests et télémétrie | Hydra, VI-BR-PORT, VIctory-NVIDIA | Construire un petit protocole reproductible et afficher RAM, VRAM/budget, copies, évictions, CPU/GPU, p95/p99. |

## Contraintes d'architecture mémoire du projet final

1. Détecter si l'adaptateur est UMA ou discret et interroger les budgets mémoire locaux/non locaux du système.
2. Distinguer les ressources lues surtout par le GPU, les uploads CPU→GPU et les lectures retour GPU→CPU; éviter une copie générale permanente lorsque le titre peut utiliser un heap en place de manière sûre.
3. Suivre les plages modifiées côté CPU et GPU; transférer et comparer uniquement les données nécessaires, avec fences et ordre d'upload explicites.
4. Garder de la marge pour render targets, affichage, caches et génération d'images. Si le budget baisse, réduire ou streamer les textures avant de provoquer évictions répétées ou dépassement du budget.
5. Ne jamais confondre mémoire système accessible au GPU avec VRAM à bande passante locale. Le fallback en mémoire non locale doit être contrôlé et mesuré.
6. Offrir des profils dynamiques au minimum pour 8 Go, 12–16 Go et UMA, tout en autorisant les réglages manuels avancés.

## Ordre d'intégration proposé

1. Garder une copie de référence immutable de Victory-Nvidia-optimized dans les dépôts sources et établir une base Frelonida propre avec crédits.
2. Mettre en place des scènes/parcours scriptés et relever fps rendus, temps CPU/GPU, p95/p99, copies, budget local/non local, évictions, défauts visuels et stabilité.
3. Porter le chemin mémoire 8 Go de VI-BR-PORT : heap en place quand valide, budgets de ressources adaptés au budget du système, transferts/rereads minimisés, upload ordonné.
4. Porter les gains CPU de optimized et Hydra un par un, avec un indicateur qui explique le gain; écarter les optimisations neutres ou régressives.
5. Tester les changements Hydra de culling, detiling, VRS et shader avec captures de référence et parité, en gardant chaque voie désactivable.
6. Ajouter les options de qualité (ray tracing) et de génération d'images en dernier, quand la gestion mémoire et les longues sessions sont stables.

## État concret de la fusion dans Frelonida

Le code de Victory-Nvidia-optimized est maintenant copié dans le dossier du projet. Les fonctions suivantes sont déjà présentes dans ce socle et ne doivent pas être recopiées depuis les forks : heaps du titre en place (`port.rs`), budgets de fenêtres/buffers et render targets (`shadow.rs`, `resource.rs`), liste des copies CPU modifiées (`shadow::card_dirty`), listes allégées (`list/thin.rs`), soumissions asynchrones, DLSS/Frame Generation, F1/F3, estimations de lumière/eau et préchauffage de pipelines. `cargo check --locked -p victory` passe après l'ajout du nouveau comparateur.

La comparaison périodique de VI-BR-PORT/Hydra (`VICTORY_CARD_COMPARE_EVERY`) est maintenant portée dans `host/lean.rs` et branchée dans `host.rs`. Elle est optionnelle, demande le relay, apparaît dans F1 (redémarrage requis) et passe la vérification de compilation. Le test de rendu et le A/B sur le portable 8 Go restent à faire; le réglage reste désactivé par défaut.

Une famille distinctive importante de Hydra reste candidate à une intégration ultérieure :

- **Hydra — culling RAGE/LOD, VRS, éclairage indirect SH tuilé, Enhanced Barriers et detiling GPU par lots.** Les gains déclarés doivent être vérifiés contre la branche de base et parité visuelle; ils ne sont pas des correctifs mémoire génériques.

Le relevé RTX 4060 Laptop de VI-BR-PORT devient le scénario de référence négatif : usage VRAM croissant sur une session de six minutes et effondrement près du budget. Les prochaines modifications mémoire doivent améliorer ce cas sans réintroduire les pertes observées sur d'autres profils (par exemple l'envoi asynchrone sur ce portable).

## Niveau de confiance des preuves

- **Témoignage RTX 4070 Laptop 8 Go :** trustno1 19,5 fps, optimized 18,9 fps, Hydra récente 15,2 fps avec cheveux activés, fxceless environ 10 fps avec RT. C'est le meilleur indice comparatif sur un même portable, mais les sessions et réglages ne sont pas identiques; ces chiffres indiquent des compromis, pas un classement définitif.
- **Plus solides pour une fusion :** mesures avant/après de VI-BR-PORT sur une même configuration/scène, accompagnées de notes sur le bruit et les essais sans gain; le relevé laptop de VI-BR-PORT est particulièrement utile comme preuve du défaut longue durée à corriger; mesures de compilation/pipelines et changements de fichiers ciblés de optimized.
- **À confirmer :** résultats Hydra, car les passages du README et les notes historiques n'ont pas tous la même machine, la même version ou la même scène.
- **Comparaisons globales à éviter :** les fps de forks testés sur RTX 4070 Laptop, RTX 4060 Ti bureau, RTX 3060, RTX 4070 Ti SUPER et RX 7900 XTX; ou avec profils Series S/X, résolutions, RT et Frame Generation différents.

## Sources locales

- `../Temoignages et tests.txt`
- `../../VI-BR-PORT-main/README.md`, `../../VI-BR-PORT-main/docs/BENCHMARKS.md`, `../../VI-BR-PORT-main/docs/benchmarks-4060-laptop-8gb.md`
- `../../victory-fork-main/README.md`
- `../../VIctory-Hydra-main/README.md`, `../../VIctory-Hydra-main/docs/findings.md`, `../../VIctory-Hydra-main/docs/architecture.md`
- `../../VIctory-NVIDIA-main/README.md`, `../../VIctory-NVIDIA-main/docs/windows-memory.md`
- `../../Victory-Nvidia-optimized-main/README.md`, `../../Victory-Nvidia-optimized-main/docs/findings.md`
