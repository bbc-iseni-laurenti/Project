# Bio-informatique structurale - les défis, alphafold, révolution de l’IA

*Au début du cours, on va juste introduire le concept de bio-informatique structurale.*

## Qu'est-ce que la bio-informatique structurale ?

La bio-informatique structurale est une branche de la bio-informatique qui associe la biologie, la chimie et l'informatique, et qui se concentre sur l'analyse et la prédiction des structures tridimensionnelles des macromolécules biologiques, telles que les protéines, l'ARN et l'ADN.

La bio-informatique structurale joue par exemple un rôle essentiel dans la conception de médicaments en permettant l'identification de cibles thérapeutiques potentielles et de molécules capables d'interagir spécifiquement avec ces cibles. Elle peut également aider à identifier des anomalies structurelles dans les protéines pouvant être liées à des maladies, ce qui permet d'élaborer de meilleures stratégies diagnostiques et thérapeutiques.
 
Dans ce cours, nous nous concentrerons en particulier sur la prédiction des structures protéiques.

Source : 
[Structural bioinformatics - Wikipedia](https://en.wikipedia.org/wiki/Structural_bioinformatics)

---

*Après on se lance sur une petite révision de la structure des protéines, pour pouvoir comprendre plus tard les enjeux dont on va parler.*

## La structure des protéines

Les protéines représentent l’aboutissement du processus de décodage de l’information génétique contenue dans l’ADN cellulaire. Véritables moteurs du fonctionnement cellulaire, elles assurent à la fois des rôles structuraux et mécaniques, et agissent comme catalyseurs dans la quasi‑totalité des réactions biochimiques essentielles à la vie.

Elles sont constituées d’acides aminés, de petites molécules organiques formées d’un atome de carbone alpha (central) lié à un groupe amino, un groupe carboxyle, un atome d’hydrogène et une chaîne latérale variable. C’est cette chaîne latérale qui confère à chaque acide aminé, et donc à chaque protéine, ses propriétés particulières.

![[Pasted image 20260513161547.png]]

À l’intérieur d’une protéine, plusieurs acides aminés sont liés entre eux par des **liaisons peptidiques**, formant ainsi une longue chaîne. Les liaisons peptidiques se forment par une réaction biochimique qui extrait une molécule d’eau lorsqu’elle unit le groupe amine d’un acide aminé au groupe carboxyle d’un acide aminé voisin. La séquence linéaire des acides aminés d’une protéine constitue sa **structure primaire**.

Les chaînes latérales des acides aminés possèdent des propriétés chimiques différentes. La chimie de ces chaînes latérales est essentielle à la structure des protéines, car elles peuvent interagir entre elles pour maintenir un segment de protéine dans une certaine conformation. En raison de ces interactions, la séquence et la position des acides aminés dans une protéine déterminent où se produisent les plis et les courbures.

La structure primaire d’une protéine (sa séquence d’acides aminés) guide le repliement et les liaisons intramoléculaires de la chaîne linéaire, ce qui détermine finalement la forme tridimensionnelle unique de la protéine.

Les liaisons hydrogène entre les groupes amine et carboxyle de régions voisines de la chaîne peuvent parfois provoquer des motifs de repliement caractéristiques. Appelés **hélices alpha** et **feuillets bêta**, ces motifs stables constituent la **structure secondaire** d’une protéine.

L’ensemble des formations et des plis d’une seule chaîne linéaire d’acides aminés, parfois appelée **polypeptide**, constitue la **structure tertiaire** d’une protéine. Enfin, la **structure quaternaire** désigne les macromolécules composées de plusieurs chaînes polypeptidiques ou sous-unités.

Lors du repliement, les protéines explorent différentes conformations avant d’atteindre leur forme finale, unique et compacte. Les protéines repliées sont stabilisées par des milliers de liaisons non covalentes entre acides aminés. De plus, les interactions chimiques entre une protéine et son environnement immédiat contribuent à sa forme et à sa stabilité.

Par exemple, les protéines dissoutes dans le cytoplasme cellulaire présentent des groupes chimiques hydrophiles (qui « aiment » l’eau) à leur surface, tandis que leurs éléments hydrophobes (qui « craignent » l’eau) ont tendance à être enfouis à l’intérieur. À l’inverse, les protéines insérées dans les membranes cellulaires exposent certains groupes hydrophobes à leur surface, notamment dans les régions en contact avec les lipides membranaires.

Comme le cytoplasme est un milieu très encombré, rempli d’autres macromolécules capables d’interagir avec une protéine partiellement repliée, des associations inappropriées peuvent perturber le repliement correct et entraîner la formation d’agrégats protéiques. Les cellules s’appuient donc sur des **protéines chaperonnes** pour empêcher ces interactions indésirables. Les chaperonnes entourent la protéine en cours de repliement et la séquestrent jusqu’à ce que le processus soit terminé.

Il est toutefois important de noter que les protéines complètement repliées **ne sont pas figées**. Les atomes qui les composent conservent une certaine mobilité.

Les chaperonnes participent également au repliement **réparateur** des protéines dans la cellule. Les protéines repliées sont en réalité des structures fragiles, susceptibles de se dénaturer ou de se déplier. Bien que des milliers de liaisons maintiennent les protéines, la plupart sont non covalentes et relativement faibles. Même dans des conditions normales, une fraction des protéines cellulaires est dépliée. Une augmentation de la température corporelle de seulement quelques degrés peut accélérer fortement ce phénomène. Dans ce cas, réparer les protéines existantes grâce aux chaperonnes est bien plus efficace que d’en synthétiser de nouvelles. Fait intéressant, les cellules produisent davantage de chaperonnes en réponse au « choc thermique ».

Toutes les protéines se lient à d’autres molécules pour accomplir leurs fonctions, et la fonction précise d’une protéine dépend de la manière dont ses surfaces exposées interagissent avec ces molécules. Il existe donc un lien étroit entre la structure et la fonction des protéines. La forme 3D d’une protéine détermine les actions qu’elle peut accomplir. Les protéines ayant des formes similaires ont tendance à interagir de manière comparable avec certains types de molécules ; elles constituent alors une **famille de protéines**. Les protéines d’une même famille remplissent généralement des fonctions similaires dans la cellule.

Connaître la forme 3D exacte d’une protéine permet aux scientifiques de comprendre comment certaines maladies apparaissent et de concevoir des médicaments ou des vaccins très ciblés, adaptés à ces formes moléculaires spécifiques.

Bien que les protéines soient considérées comme des macromolécules, elles sont trop petites pour être visualisées, même au microscope. Les scientifiques doivent donc utiliser des méthodes indirectes pour déterminer leur apparence et leur mode de repliement.

Source:
https://www.nature.com/scitable/topicpage/protein-structure-14122136/


*Ici on introduit simplement la base de donnée principale pour le stockage de structures des protéines, qui sera aussi utile plus tard.*

## PDB

La **Protein Data Bank (PDB)** est l’archive numérique mondiale, librement accessible, qui stocke les données tridimensionnelles (3D) des grandes molécules biologiques, telles que les protéines, l’ADN et l’ARN. Elle a été fondée dans les années 1970 et constitue depuis une ressource fondamentale pour la biologie, la médecine et la découverte de médicaments, en permettant aux chercheurs de visualiser précisément la forme de ces molécules essentielles et de comprendre leur fonctionnement.

Chaque entrée de la PDB correspond à une structure moléculaire spécifique. Elle fournit des coordonnées 3D exactes, décrivant l’agencement spatial de chaque atome d’une macromolécule. Ces structures sont déterminées expérimentalement par des scientifiques du monde entier grâce à des techniques telles que la cristallographie aux rayons X, la spectroscopie par résonance magnétique nucléaire (RMN) et la cryo‑microscopie électronique (Cryo‑EM).

L’archive est gérée par le **wwPDB** (Worldwide Protein Data Bank), un partenariat international réunissant plusieurs organisations régionales : le RCSB aux États‑Unis, le PDBe en Europe, le PDBj au Japon, ainsi que la Biological Magnetic Resonance Data Bank.

Sources:
https://www.nsf.gov/impacts/protein-data-bank
https://pdb101.rcsb.org/learn/paper-models

---

*On a estimé important parler des méthodes classiques expérimentales utilisées pour la prédiction de la structure des protéines, sachant aussi qu'elles sont toujours utilisées (AlphaFold en dépend aussi).*

## Quelques méthodes utilisées pour étudier les structures protéiques

#### Cristallographie aux rayons X

La **cristallographie aux rayons X** est une technique classique utilisée pour déterminer la structure atomique 3D des protéines et d’autres biomolécules. Avant l’avènement de la cryo‑EM (dont nous parlerons ensuite) cette méthode a produit une immense partie des structures présentes dans la Protein Data Bank.

La cristallographie aux rayons X a été appliquée pour la première fois à la résolution de structures protéiques en **trois dimensions à la fin des années 1950**. Avant cela, la technique ne permettait de déterminer que des molécules plus petites, non protéiques, comme les acides aminés ou la pénicilline.

L’idée centrale consiste à faire passer des rayons X à travers un cristal constitué de nombreuses copies identiques d’une même protéine. Les rayons X se diffusent selon des motifs qui contiennent l’information sur la structure 3D de la protéine.

La première étape consiste à purifier la protéine, afin d’obtenir une grande quantité de la même molécule, extrêmement pure, stable et concentrée, car toutes les molécules du cristal doivent s’aligner de manière cohérente.

Ensuite, il faut faire croître un cristal, car une seule protéine diffuse trop faiblement les rayons X. La cristallisation est l’une des étapes les plus difficiles, souvent le véritable goulot d’étranglement de la méthode. Le principe consiste à prendre une solution très concentrée de la protéine et à l’amener à sortir de solution : dans les bonnes conditions, des cristaux se forment. Durant ce processus, les molécules de protéine sont amenées à s’organiser en une structure ordonnée où elles sont toutes alignées de manière similaire. Un cristal contient des milliards de copies identiques, arrangées périodiquement. Cette répétition amplifie énormément le signal de diffraction.

Une fois le cristal obtenu, on le bombarde de rayons X. Lorsque les rayons X frappent les électrons des atomes, les ondes se diffusent et interfèrent entre elles, produisant un motif de diffraction. L’image de diffraction est une sorte de codage mathématique brouillé de la molécule.

La cristallographie utilise ensuite des méthodes mathématiques pour reconstruire la molécule à partir de ce motif.

Après avoir estimé les phases des ondes diffusées, les chercheurs utilisent des transformées de Fourier pour convertir les données de diffraction en une carte de densité électronique. Il s’agit d’un nuage 3D flou, indiquant où les électrons sont probablement situés, et donc où les atomes se trouvent. Les mathématiques sous‑jacentes reposent fondamentalement sur l’analyse de Fourier.

Les chercheurs tracent ensuite l’ossature protéique, assignent les acides aminés, placent les chaînes latérales et affinent les positions par calcul. Au début, le modèle peut être approximatif, mais un raffinement itératif l’améliore : le modèle est ajusté jusqu’à ce que les motifs de diffraction prédits correspondent aux motifs observés expérimentalement. Le résultat final est un modèle atomique 3D de la protéine.

La cristallographie protéique est difficile :

- la cristallisation est complexe, et de nombreuses protéines refusent de cristalliser (protéines membranaires, protéines flexibles, grands complexes)
- les rayons X endommagent progressivement les cristaux

Source:
https://pmc.ncbi.nlm.nih.gov/articles/PMC1186895/

#### Spectroscopie par résonance magnétique nucléaire (RMN)

La spectroscopie par **résonance magnétique nucléaire (RMN)** est une méthode apparue dès les années 1950, mais qui n’a été appliquée pour déterminer une structure protéique 3D qu’en **1984**.

L’idée clé est que certains noyaux atomiques se comportent comme de minuscules aimants : placés dans un champ magnétique puissant puis excités par des ondes radio, ils absorbent et réémettent de l’énergie d’une manière qui dépend de leur environnement chimique.

La RMN utilise donc un aimant très puissant pour aligner les noyaux atomiques, qui sont ensuite perturbés par des ondes radio. Ils émettent alors des signaux révélant la composition chimique de la molécule.

En mesurant ces signaux, on peut déduire quels atomes sont présents, comment ils sont connectés, comment la molécule est repliée et même comment elle se déplace.

La RMN détecte l’environnement exact de chaque atome dans une molécule, révélant la structure, les liaisons et le comportement des échantillons.

Contrairement à la cristallographie, la RMN permet souvent d’étudier des molécules dans des conditions proches de leur environnement biologique réel.

La RMN a transformé la chimie car elle a permis de déterminer des structures moléculaires de manière non destructive, sans cristallisation, souvent en solution liquide ordinaire.

La RMN est particulièrement puissante pour les protéines petites à moyennes.

Source:
https://www.sciencedirect.com/topics/materials-science/nuclear-magnetic-resonance-spectroscopy

#### Cryo‑microscopie électronique (cryo‑EM)

La **cryo‑microscopie électronique (cryo‑EM)** est la technique qui a révolutionné la biologie structurale au cours de la dernière décennie. Bien que les bases mathématiques et informatiques permettant de reconstruire des modèles 3D à partir d’images de microscopie électronique aient été développées entre 1968 et 1990, c’est seulement entre 2012 et 2015 que la « révolution de la résolution » a eu lieu, amenant la technologie à une résolution quasi atomique.

La cryo‑EM est aujourd’hui l’une des principales méthodes utilisées pour déterminer les structures 3D des protéines, ribosomes, virus, complexes membranaires et gigantesques machines moléculaires.

Elle est devenue célèbre car elle a permis de résoudre des structures extrêmement difficiles pour la cristallographie aux rayons X, et parfois impossibles pour la RMN.

La cryo‑EM a résolu l’un des plus grands problèmes de la biologie structurale : il n’est plus nécessaire de cristalliser les molécules.

L’idée centrale de la cryo‑EM est de geler très rapidement les molécules dans une fine couche de glace, puis d’imager directement de nombreuses particules individuelles au microscope électronique. Ensuite, des algorithmes combinent des milliers ou des millions d’images 2D bruitées pour reconstruire une structure 3D haute résolution. La cryo‑EM est donc essentiellement une reconstruction 3D computationnelle à partir d’images issues de la diffusion d’électrons.

D’abord, les chercheurs purifient la molécule d’intérêt, par exemple un complexe protéique : une minuscule goutte est déposée sur une grille microscopique.

Ensuite vient la **vitrification**, le gel ultra‑rapide. L’échantillon est plongé dans de l’éthane liquide à très basse température. L’eau gèle si vite qu’elle forme de la **glace vitreuse**, qui préserve les molécules dans un état proche de leur état naturel. Ce type de glace, contrairement à la glace ordinaire, piège les molécules sans former de cristaux qui diffuseraient les électrons de manière chaotique et dégraderaient les images.

Puis l’échantillon est analysé : au lieu de lumière, le microscope utilise un faisceau d’électrons. Les électrons ont une longueur d’onde extrêmement petite, permettant une imagerie proche de la résolution atomique. En traversant l’échantillon gelé, ils se diffusent sur les atomes et le détecteur enregistre l’image résultante. Les chercheurs utilisent des doses d’électrons très faibles pour éviter d’endommager l’échantillon. La cryo‑EM repose sur un équilibre délicat entre collecte d’information et destruction du signal : ce compromis est central dans la technique.

L’effet secondaire de ces faibles doses est que les images obtenues sont extrêmement bruitées et floues : une seule image ressemble à peine à une molécule. La cryo‑EM utilise donc des centaines de milliers ou des millions de particules identiques, figées dans différentes orientations. Leur moyenne améliore drastiquement le rapport signal‑bruit.

La reconstruction repose fortement sur les transformées de Fourier et l’agrégation statistique. Chaque image 2D est traitée comme une projection de l’objet 3D selon un angle particulier. En combinant suffisamment de projections, les algorithmes infèrent la structure 3D et produisent une carte de densité électronique.

Enfin, les chercheurs ajustent les chaînes protéiques dans la carte de densité, assignent les acides aminés et affinent les positions atomiques pour obtenir la structure finale.

Pendant des décennies, la cristallographie aux rayons X a dominé la biologie structurale. La cryo‑EM avait initialement une résolution médiocre, mais plusieurs percées (détecteurs d’électrons directs améliorant la qualité des images, algorithmes de traitement plus performants, puissance de calcul accrue permettant des moyennes massives) ont tout changé. La cryo‑EM a finalement atteint une résolution quasi atomique pour de nombreux complexes, devenant révolutionnaire.

Cependant, malgré les progrès des techniques expérimentales, déterminer une structure protéique reste intrinsèquement long, exigeant et rempli d’étapes de dépannage. Par conséquent, le nombre de séquences protéiques connues a toujours largement dépassé le nombre de structures disponibles. En janvier 2024, un peu plus de 215 000 structures expérimentales étaient disponibles dans la PDB, contre environ **250 millions** de séquences protéiques répertoriées dans UniProt.

AlphaFold, comme expliqué dans les sections suivantes, a révolutionné le domaine en offrant un moyen efficace de prédire des structures protéiques très précises.

Source:
https://pmc.ncbi.nlm.nih.gov/articles/PMC3537914/

---

*De suite on introduit le problème centrale que AlphaFold essaye de résoudre, pour pouvoir prédire la structure d'une protéine quelquonque seulement en connaissant sa séquence d'acides aminés.*

## Le problème du repliement des protéines

Abréviation de « problème de prédiction de la structure des protéines ». Le défi est le suivant : peut‑on prédire la structure 3D finale d’une protéine à partir de sa seule séquence d’acides aminés ?

En 2008 : papier https://pmc.ncbi.nlm.nih.gov/articles/PMC2680823/

*Structure genomics is probably one of the most noteworthy efforts in protein structure determination, which aims to obtain 3D models of all proteins by an optimized combination of experimental structure solution and computer-based structure prediction.*

*The crucial problems/efforts in the field of protein structure prediction include: first, for the sequences of similar structures in PDB (especially those of weakly/distant homologous relation to the target), how to identify the correct templates and how to refine the template structure closer to the native; second, for the sequences without appropriate templates, how to build models of correct topology from scratch.*

Avant la révolution du deep learning, prédire le repliement des protéines était un problème extrêmement difficile. Deux grandes approches existaient :

1. **Modélisation basée sur des gabarits (Template‑Based Modeling, TBM)** Si une structure protéique similaire existait déjà dans la Protein Data Bank (PDB), on pouvait l’utiliser comme squelette ou modèle.
2. **Modélisation libre / repliement ab initio** Si aucune structure similaire n’existait, il fallait tenter de prédire le repliement uniquement à partir de la physique ou de statistiques.

En 2008, les méthodes basées sur des gabarits devenaient assez efficaces pour de nombreuses protéines. Mais les repliements vraiment nouveaux restaient extrêmement difficiles.

La modélisation libre était considérée comme l’un des problèmes les plus difficiles de la biologie computationnelle : il s’agissait de prédire la structure 3D d’une protéine uniquement à partir de sa séquence, sans s’appuyer sur une structure connue.

Les difficultés fondamentales venaient de plusieurs problèmes interconnectés.

La première difficulté était que l’espace de recherche conformationnel était astronomiquement grand. Une chaîne protéique peut tourner autour de nombreux liens chimiques. Ainsi, même une petite protéine possède un nombre gigantesque de conformations 3D possibles. Les protéines se replient rapidement dans la nature, mais une recherche informatique exhaustive prendrait un temps pratiquement infini. Cela empêche toute exploration complète de l’espace des conformations. Les chercheurs devaient donc utiliser des heuristiques, comme l’échantillonnage Monte Carlo ([The Concise Guide to Monte Carlo Simulation](https://www.statology.org/the-concise-guide-to-monte-carlo-simulation/?utm_source=copilot.com "www.statology.org")) ou le recuit simulé ([Simulated Annealing Explained | Baeldung on Computer Science](https://www.baeldung.com/cs/simulated-annealing?utm_source=copilot.com "www.baeldung.com")), mais ces méthodes pouvaient encore se retrouver piégées dans de mauvais minima locaux.

Un autre problème était que les modèles physiques étaient imparfaits. La modélisation libre reposait fortement sur l’approximation des forces physiques qui gouvernent les protéines : liaisons hydrogène, interactions de van der Waals, effets hydrophobes, entropie, etc. Le problème est que modéliser précisément toutes ces interactions est extrêmement difficile, et même de petites erreurs pouvaient conduire à une structure incorrecte.

Un autre défi était que les interactions à longue distance étaient difficiles à inférer. Des acides aminés très éloignés dans la séquence peuvent devenir voisins dans l’espace 3D. Prédire ces contacts à longue portée était extrêmement difficile.

La tâche la plus simple était la modélisation basée sur des gabarits. Trouver des structures similaires n’était plus si difficile : de nombreuses protéines avaient déjà des parents structurels éloignés dans la PDB, donc la détection de gabarits était devenue assez mature et faisable.

Le nouveau défi était d’améliorer les gabarits imparfaits, de modéliser correctement les boucles et les chaînes latérales. Le raffinement structurel était le problème ouvert le plus difficile : les chercheurs pouvaient souvent obtenir des structures « à peu près correctes », mais pas des modèles atomiques très précis.

Les petites protéines (<100–150 acides aminés) pouvaient parfois être repliées avec une précision proche de l’échelle atomique, mais passer à des protéines plus grandes restait extrêmement difficile. Cela limitait fortement la capacité à reconstruire le repliement global correct.

Beaucoup de ces limitations ont été profondément transformées par AlphaFold de DeepMind.   

Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC2680823/

---


*On parle de CASP, parce que c'est en cours d'une de ces compétitions que AlphaFold est devenu célèbre.*

## CASP

**CASP (Critical Assessment of Structure Prediction)** est une expérience communautaire mondiale, organisée tous les deux ans, qui évalue les méthodes computationnelles de prédiction de la structure tridimensionnelle (3D) des protéines à partir de leur séquence d’acides aminés. C’est la compétition de référence où les chercheurs prédisent des structures protéiques avant que les structures expérimentales correspondantes ne soient rendues publiques. CASP est donc aussi le terrain d’essai pour valider les outils d’intelligence artificielle (IA) et les méthodes computationnelles en biologie structurale.

CASP est en quelque sorte les « Jeux olympiques de la prédiction de structure protéique ». Les chercheurs reçoivent des séquences d’acides aminés de protéines dont la structure a été résolue expérimentalement mais pas encore publiée. Le défi est de prédire la structure 3D avant que la structure réelle ne soit révélée. Les prédictions sont ensuite comparées à la structure expérimentale.

CASP14 est devenu historique parce qu’AlphaFold2 a atteint une précision proche de celle des méthodes expérimentales pour de nombreuses protéines. Avant cela, la prédiction de structure protéique était considérée comme l’un des problèmes ouverts les plus difficiles de la biologie. Après CASP14, beaucoup de scientifiques ont estimé que le domaine avait fondamentalement changé.

Sources:
https://pmc.ncbi.nlm.nih.gov/articles/PMC8726744/

---

*Ainsi on arrive finalement à la méthode qui a autant révolutionné la bio-informatique structurale.*

## AlphaFold 

*Predicting the three-dimensional structure that a protein will adopt based solely on its amino acid sequence \[...\] has been an important open research problem for more than 50 years. Despite recent progress, existing methods fall far short of atomic accuracy, especially when no homologous structure is available. Here we provide the first computational method that can regularly predict protein structures with atomic accuracy even in cases in which no similar structure is known.*

AlphaFold est né comme l’évolution de nombreux modèles précédents construits avec l’apprentissage par renforcement, dont l’objectif était d’apprendre à jouer à des jeux (comme les échecs, le Go, StarCraft, etc.) et à battre des adversaires. AlphaFold est l’algorithme que DeepMind voulait créer pour s’attaquer au problème du repliement des protéines et le résoudre.

AlphaFold **ne** simule **pas** le repliement atome par atome comme le font les logiciels de physique moléculaire.

À la place, il apprend des motifs à partir des structures protéiques connues, de l’histoire évolutive, d’immenses bases de données de protéines et de régularités statistiques.

L’idée centrale est que l’évolution contient de l’information structurelle. Si deux acides aminés mutent ensemble au cours de l’évolution, ils sont souvent physiquement proches dans l’espace 3D. C’est ce qu’on appelle la **co‑évolution**. AlphaFold apprend automatiquement ces motifs.

Le système utilise deux types d’entrées :

1. La séquence brute d’acides aminés
2. Un alignement multiple de séquences (MSA) : en pratique, une mémoire évolutive issue de millions d’années de biologie. Les chercheurs rassemblent de nombreuses protéines apparentées. En comparant des milliers de séquences homologues, AlphaFold peut détecter des régions conservées, des mutations corrélées et des contraintes évolutives.

Le réseau est de bout en bout : à partir de la séquence et du MSA, AlphaFold prédit directement les coordonnées 3D des atomes.

L’architecture d’AlphaFold introduit plusieurs innovations.

AlphaFold crée et stocke des représentations internes apprises (embeddings) de l’information de séquence et des relations entre paires de résidus. L’information de séquence correspond à ce que l’on sait sur chaque résidu (comme ses propriétés biochimiques) à travers de nombreuses séquences alignées (MSA). On peut résumer cela comme : ce que nous savons sur cet acide aminé et son histoire évolutive. AlphaFold maintient aussi une représentation pour chaque paire de résidus, qui tente de capturer leur distance, leur orientation, leurs contacts possibles et leurs contraintes géométriques. Cette représentation cherche à répondre à la question : comment ces deux acides aminés sont‑ils liés dans l’espace 3D ? Ces représentations sont mises à jour de manière répétée.

(Qu’est‑ce qu’un résidu ? Un **résidu** est la partie d’un acide aminé qui reste après son incorporation dans une chaîne polypeptidique via une liaison peptidique. Lorsque deux acides aminés s’unissent, une réaction de condensation se produit, libérant une molécule d’eau. La structure restante de l’acide aminé, moins les atomes perdus lors de cette réaction, est appelée résidu. Chaque résidu conserve sa chaîne latérale, qui porte les propriétés chimiques propres à cet acide aminé.)

L’une des innovations les plus importantes est le bloc central : l’Evoformer. C’est un bloc de réseau neuronal profond qui traite l’information évolutive, échange de l’information entre résidus via des mécanismes d’attention similaires à ceux des Transformers, et met à jour les interactions entre paires. De manière simplifiée, l’information sur les acides aminés individuels et l’information sur les relations entre paires d’acides aminés sont échangées de manière itérative, permettant au réseau d’inférer progressivement :

- quels résidus interagissent,
- la géométrie approximative,
- l’organisation globale du repliement.

L’Evoformer met à jour de manière répétée la représentation du MSA et la représentation par paires, en utilisant des mécanismes d’attention. L’attention aide le modèle à apprendre les interactions à longue distance et les dépendances globales. C’est essentiel car les protéines contiennent de nombreuses interactions entre résidus éloignés dans la séquence. Sans attention, capturer ces relations globales serait beaucoup plus difficile.

Dans AlphaFold2, il y a **48 blocs Evoformer**. Chaque bloc contient plusieurs sous‑couches, ce qui rend la profondeur effective du réseau extrêmement grande. Ces blocs Evoformer sont suivis du module de structure. Après de nombreuses itérations de raisonnement sur les relations entre résidus, AlphaFold convertit cette information en coordonnées 3D réelles. Ce module prédit les positions, les orientations et la géométrie atomique, donc les coordonnées atomiques finales, qui doivent respecter la cohérence physique.

Le module de structure utilise des transformations géométriques et un raisonnement en corps rigide. L’idée clé est que le réseau doit comprendre la géométrie 3D de manière cohérente vis‑à‑vis des rotations. Si l’on fait tourner la protéine, la prédiction doit tourner correctement aussi. Cette propriété s’appelle l’équivariance ou invariance rotationnelle.

Une astuce élégante d’AlphaFold2 est le **recycling**. AlphaFold exécute la prédiction plusieurs fois. La structure produite est réinjectée dans le réseau pour être raffinée. Ce raffinement itératif améliore fortement la précision.

Une vue simplifiée du pipeline complet est :

Séquence protéique
        +
Séquences évolutives (MSA) 
        ↓
Embeddings (représentations) initiales
        ↓
48 blocs Evoformer 
(raisonnement séquence ↔ paires)
        ↓
Module de structure 
        ↓
Coordonnées 3D 
        ↓
Recyclage / raffinement 
        ↓
Structure finale

AlphaFold a été entraîné sur des structures résolues expérimentalement issues de la PDB, en utilisant des bases de données évolutives pour les MSA, et des millions de séquences.

Le nombre exact de paramètres du modèle n’est pas indiqué dans l’article principal, mais des estimations issues d’analyses et d’implémentations ouvertes situent AlphaFold2 autour de **90 à 100 millions de paramètres** pour le modèle principal (97 millions de paramètres selon https://arxiv.org/html/2404.11068v1).

Le réseau apprend des contraintes géométriques, des interactions entre résidus et des motifs statistiques de repliement sans mémoriser directement les structures, mais en apprenant leurs régularités.

Avant AlphaFold, de nombreux systèmes prédisaient d’abord les contacts entre acides aminés, puis construisaient séparément la structure, puis la raffinaient séparément. AlphaFold a unifié tout cela dans une architecture de bout en bout. Cela a permis au réseau d’apprendre conjointement l’évolution, la géométrie, les contraintes de repliement et la génération de structure.

AlphaFold a été révolutionnaire. La percée ne venait pas d’un seul élément, mais de la combinaison du deep learning, de l’information évolutive, des mécanismes d’attention, du raisonnement géométrique, du raffinement itératif et de l’entraînement de bout en bout. Ensemble, ces éléments ont produit un saut spectaculaire de précision lors de la compétition du 14ᵉ concours CASP (Critical Assessment of Structure Prediction) ou CASP14. L’article principal sur AlphaFold rapporte une précision proche de l’expérimental pour de nombreuses cibles.

En résumé :

1. Les protéines ayant une histoire évolutive similaire contiennent des indices structurels.
2. AlphaFold apprend les relations géométriques entre résidus.
3. L’Evoformer affine de manière répétée les représentations de séquence et de paires.
4. Les mécanismes d’attention capturent les interactions à longue distance.
5. Le modèle prédit directement les coordonnées 3D de bout en bout.
6. Le recycling améliore la structure de manière itérative.

Petite précision : bien que le modèle **AlphaFold1** ait obtenu la première place au classement général du CASP13 en décembre 2018, il n’était pas jugé suffisamment précis pour être réellement exploitable par les chercheurs. C’est **AlphaFold2** qui a atteint, lors du **CASP14**, un niveau de précision bien supérieur à toutes les autres méthodes, devenant ainsi un outil extrêmement puissant pour la recherche en biologie.

Sources:
https://pmc.ncbi.nlm.nih.gov/articles/PMC8371605/
https://pmc.ncbi.nlm.nih.gov/articles/PMC8592092/

---

*Mais c'est important toujours de garder à l'esprit que tout n'est pas résolu: AlphaFold a ses limites. De plus, on ne peut pas completement se passer des méthodes expérimentales.*

## Ce que AlphaFold ne résout pas entièrement

AlphaFold a résolu une **grande partie** du problème de prédiction de structure protéique. Il a accéléré la recherche biologique. Il a aidé les chercheurs à étudier des protéines difficiles à analyser expérimentalement. Il a ouvert de nouvelles possibilités en médecine, en découverte de médicaments et en biotechnologie. Mais il n’a **pas** résolu l’ensemble du problème biologique plus large consistant à comprendre les protéines.

Étant donné une séquence d’acides aminés et des informations évolutives, AlphaFold peut prédire une structure 3D probable pour une protéine unique, souvent avec une précision proche des méthodes expérimentales. Mais le problème réel est bien plus complexe. Les protéines dépendent de leur environnement cellulaire et fonctionnent souvent grâce à leur **dynamique**, plutôt qu’à travers une structure rigide unique. Il existe donc plusieurs défis majeurs que nous présentons ci‑dessous.

### 1. Prédire des structures à partir d’une seule séquence protéique

L’un des plus grands atouts d’AlphaFold est aussi l’une de ses dépendances : il repose fortement sur l’**information évolutive**. En effet, AlphaFold n’analyse pas une séquence protéique complètement « isolée » : grâce à l’alignement multiple de séquences (MSA), il compare la séquence à de nombreuses protéines apparentées issues de l’évolution.

L’idée est que si deux acides aminés ont tendance à muter ensemble au cours de l’évolution, ils sont probablement proches dans la structure repliée. Ce signal évolutif donne à AlphaFold une puissance prédictive énorme.

La limite est que certaines protéines n’ont **pas** beaucoup de parents évolutifs connus.

Par exemple :

- protéines nouvellement découvertes,
- protéines synthétiques,
- protéines très atypiques,
- protéines virales,
- protéines provenant d’organismes peu étudiés.

Dans ces cas, le modèle devient moins fiable : moins de motifs évolutifs, moins d’exemples de structures similaires, moins de contraintes statistiques.

C’est l’une des raisons pour lesquelles les chercheurs veulent encore des méthodes capables de prédire des structures à partir d’une **seule séquence**.

### 2. Interpolation vs compréhension

Certains scientifiques estiment qu’AlphaFold reconnaît extrêmement bien les motifs présents dans les protéines connues, mais qu’il comprend moins bien la physique du repliement. AlphaFold excelle pour prédire des structures similaires à ce qu’il a « déjà vu », mais peut avoir du mal avec des situations réellement nouvelles.

C’est pourquoi les prédictions deviennent plus risquées pour des protéines très différentes des données d’entraînement.

### 3. Les protéines sont dynamiques, pas statiques

C’est probablement la limitation **la plus importante** soulignée dans les publications récentes. AlphaFold prédit généralement **une seule structure** pour une protéine.

Mais les protéines réelles ne sont pas des objets figés. Elles bougent, interagissent, changent de forme et passent par de nombreuses conformations.

Cet ensemble de formes possibles s’appelle un **ensemble conformationnel**.

Beaucoup de protéines fonctionnent **parce qu’elles changent de forme**. Par exemple :

- les enzymes s’ouvrent et se ferment pendant la catalyse,
- les protéines de signalisation ne s’activent que dans certaines conformations,
- les récepteurs changent de conformation lorsqu’ils se lient à une molécule.

Les protéines passent plus souvent d’une structure à une autre qu’elles ne restent dans une forme statique.

AlphaFold prédit généralement la structure la plus probable ou la plus stable. Mais des événements biologiques importants peuvent se produire dans des conformations rares, des états intermédiaires transitoires ou des structures de courte durée. Ce sont parfois **exactement** les états cruciaux pour comprendre une maladie, un site de liaison d’un médicament ou un mécanisme de signalisation.

Un exemple majeur concerne la **découverte de médicaments** : certains sites de liaison n’apparaissent que temporairement lors du mouvement de la protéine. On les appelle parfois des **poches cryptiques**. Si AlphaFold ne prédit que la structure moyenne ou la plus stable, ces poches peuvent ne jamais apparaître, et des cibles thérapeutiques importantes peuvent être manquées.

Autre limite : AlphaFold prédit souvent presque la même structure pour une protéine normale et pour une version mutée responsable d’une maladie. Or la maladie peut venir d’une flexibilité modifiée, ou d’un changement dans les probabilités de certaines conformations, et non d’un changement structurel visible. Une prédiction statique passe à côté de ces phénomènes.

Pour compliquer encore les choses, certaines protéines n’ont **pas** de structure stable du tout. Ce sont les **protéines intrinsèquement désordonnées (IDPs)** ou les protéines contenant des **régions désordonnées (IDRs)**. Elles n’adoptent pas une forme unique, mais un ensemble fluctuant de conformations.

AlphaFold a été entraîné principalement sur la PDB, une base dominée par des protéines stables et bien structurées.

Résultat : pour les IDPs, AlphaFold peut produire des prédictions de faible confiance, des structures fragmentées ou artificiellement ordonnées. Ce n’est pas un cas marginal : les protéines désordonnées jouent un rôle majeur dans la signalisation cellulaire, la régulation, l’expression génique, les maladies neurodégénératives, le cancer, etc.

Ainsi, certaines des protéines biologiquement les plus importantes sont précisément celles qui sont les plus difficiles à modéliser avec des méthodes statiques.

### 4. Prédire les complexes protéiques et les interactions

Beaucoup de protéines ne fonctionnent pas seules. Elles interagissent avec d’autres protéines, l’ADN, l’ARN, les membranes, etc. Comprendre ces interactions est souvent plus important que connaître la structure isolée.

De plus, de nombreuses protéines changent de comportement selon le pH, la concentration en sels, l’environnement membranaire, etc. AlphaFold ignore ce contexte, alors qu’il peut modifier profondément la structure ou la fonction.

Prédire comment deux protéines s’assemblent, comment leurs interfaces flexibles se comportent, ou comment des interactions transitoires (faibles et très brèves) se forment est extrêmement difficile. AlphaFold‑Multimer a amélioré ce domaine, mais les performances restent moins fiables que pour les protéines individuelles.

### 5. L’IA ne remplace pas les expériences

Une idée répandue mais incorrecte est que « AlphaFold a remplacé la biologie expérimentale ». C’est faux.

Les méthodes expérimentales (cristallographie, cryo‑EM, RMN, etc.) restent essentielles, car elles fournissent validation, dynamique et contexte biologique.

Une prédiction AlphaFold est un modèle très informé, mais **pas** une observation physique directe. Les chercheurs valident donc encore les prédictions expérimentalement, en particulier en découverte de médicaments, en recherche sur les maladies et en biotechnologie.

### 6. La structure n’explique pas automatiquement la fonction

Un autre point crucial : connaître une structure ne permet **pas** automatiquement de comprendre ce que fait une protéine.

Deux protéines peuvent avoir des structures similaires mais des rôles biologiques très différents.

La fonction dépend souvent de la dynamique et de l’environnement. Le défi majeur devient donc de comprendre comment les protéines se comportent dans les systèmes vivants, pas seulement la forme qu’elles adoptent.

### Le prochain grand défi

Le nouveau défi est de prédire des **ensembles complets** de conformations protéiques. C’est beaucoup plus difficile que de prédire une seule structure.

L’une des raisons majeures est qu’il n’existe **pas** d’équivalent de la Protein Data Bank pour la dynamique des protéines.

Les chercheurs manquent de grands jeux de données standardisés sur les mouvements protéiques, de représentations cohérentes d’ensembles conformationnels et de mesures dynamiques à haute résolution.

Cela rend l’entraînement de systèmes d’IA pour la dynamique beaucoup plus difficile.

Sources:
https://onlinelibrary.wiley.com/doi/full/10.1002/qub2.70035
https://pmc.ncbi.nlm.nih.gov/articles/PMC11892350/
https://pmc.ncbi.nlm.nih.gov/articles/PMC10011655/

---

*Ce qui a changé depuis AlphaFold2 : des nouvelles perspectives.*

## La révolution de l'IA : au‑delà d'AlphaFold

Comme nous l'avons vu dans la section précédente, AlphaFold a résolu une grande partie du problème de prédiction de structure protéique, mais il a aussi mis en lumière tout ce qu'il ne résout pas : la dépendance à l'information évolutive, l'incapacité à rendre compte de la dynamique des protéines, la difficulté à prédire les complexes et leurs interactions. Or, ces limites ne sont pas restées sans réponse. Elles ont au contraire défini la feuille de route de la recherche des dernières années, et c'est précisément cette nouvelle vague de méthodes que nous présentons ici.

L'idée centrale de cette section est qu'AlphaFold n'est pas un point d'arrivée, mais le point de départ d'une transformation plus profonde de la biologie computationnelle. Nous procéderons en deux temps. Dans un premier temps, nous resterons dans le fil conducteur du cours, c'est‑à‑dire la structure des protéines, pour montrer comment l'intelligence artificielle (IA) s'attaque désormais aux problèmes qu'AlphaFold laissait ouverts : prédire les complexes moléculaires, se passer de l'information évolutive, concevoir des protéines entièrement nouvelles, et capturer la dynamique. Dans un second temps, nous élargirons la perspective pour montrer que cette même révolution traverse aujourd'hui l'ensemble de la bio‑informatique, bien au‑delà de la seule biologie structurale.

### AlphaFold3 et la prédiction des complexes moléculaires

Une des limites principales que nous avions soulignée était qu'AlphaFold2 prédisait avant tout la structure d'une protéine **isolée**, alors que la plupart des protéines n'agissent jamais seules. **AlphaFold3**, publié en 2024, constitue la réponse directe de DeepMind à ce problème.

La différence majeure avec AlphaFold2 est conceptuelle. AlphaFold2 prédisait essentiellement les structures de protéines ; AlphaFold3, lui, vise à prédire la structure de **complexes biomoléculaires complets**, c'est‑à‑dire non seulement des protéines, mais aussi leurs interactions avec l'ADN, l'ARN, les petites molécules (*ligands*), les ions et certaines modifications chimiques. Autrement dit, là où le cours s'arrêtait à la forme d'une chaîne polypeptidique unique, AlphaFold3 tente de modéliser l'assemblage moléculaire dans son ensemble, ce qui se rapproche beaucoup plus de la réalité biologique.

Cette extension s'accompagne d'un changement d'architecture. Le module de structure d'AlphaFold2, qui reposait sur un raisonnement géométrique en corps rigide, est remplacé par un **module de diffusion** (*Diffusion Module*). Le principe des modèles de diffusion, sur lequel nous reviendrons plus loin à propos du design de protéines, consiste à partir d'un nuage d'atomes essentiellement aléatoire, puis à le « débruiter » progressivement jusqu'à obtenir une structure cohérente. Ce changement permet de générer directement les coordonnées atomiques de l'ensemble du complexe, sans imposer la même rigidité géométrique qu'auparavant. Le bloc Evoformer, cœur d'AlphaFold2, est également remanié et allégé, le réseau s'appuyant désormais un peu moins sur l'alignement multiple de séquences (MSA) et davantage sur le raisonnement direct au niveau des paires de résidus.

Le schéma ci‑dessous résume cette évolution en mettant les deux pipelines en regard. On y voit que la partie « entrées » s'élargit aux acides nucléiques et aux ligands, que le raisonnement central reste fondé sur l'échange itératif entre représentations, mais que la production des coordonnées finales bascule d'un module géométrique en corps rigide vers un module de diffusion.

```mermaid
flowchart TB
    subgraph AF2["AlphaFold2 (2021)"]
        direction TB
        A1["Séquence protéique<br/>+ MSA (séquences évolutives)"]
        A2["Embeddings initiaux"]
        A3["48 blocs Evoformer<br/>(séquence ↔ paires)"]
        A4["Module de structure<br/>(géométrie, corps rigide)"]
        A5["Coordonnées 3D"]
        A6["Recyclage / raffinement"]
        A7["Structure d'UNE protéine"]
        A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7
        A6 -. recyclage .-> A3
    end

    subgraph AF3["AlphaFold3 (2024)"]
        direction TB
        B1["Protéine(s) + ADN / ARN<br/>+ ligands + ions + modifications<br/>(MSA, rôle réduit)"]
        B2["Embeddings initiaux"]
        B3["Bloc central remanié<br/>(Evoformer allégé, ↓ dépendance MSA)"]
        B4["Module de DIFFUSION<br/>(débruitage d'un nuage d'atomes)"]
        B5["Coordonnées 3D du complexe"]
        B6["Recyclage / raffinement"]
        B7["Structure d'un COMPLEXE complet"]
        B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> B7
        B6 -. recyclage .-> B3
    end

    classDef diff fill:#ffe0b2,stroke:#e65100,stroke-width:2px;
    class B4 diff;
```

Le schéma ci‑dessous résume cette évolution en mettant les deux pipelines en regard. On y voit que la partie « entrées » s'élargit aux acides nucléiques et aux ligands, que le raisonnement central reste fondé sur l'échange itératif entre représentations, mais que la production des coordonnées finales bascule d'un module géométrique en corps rigide vers un module de diffusion.

```mermaid
flowchart TB
    subgraph AF2["AlphaFold2 (2021)"]
        direction TB
        A1["Séquence protéique<br/>+ MSA (séquences évolutives)"]
        A2["Embeddings initiaux"]
        A3["48 blocs Evoformer<br/>(séquence ↔ paires)"]
        A4["Module de structure<br/>(géométrie, corps rigide)"]
        A5["Coordonnées 3D"]
        A6["Recyclage / raffinement"]
        A7["Structure d'UNE protéine"]
        A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7
        A6 -. recyclage .-> A3
    end

    subgraph AF3["AlphaFold3 (2024)"]
        direction TB
        B1["Protéine(s) + ADN / ARN<br/>+ ligands + ions + modifications<br/>(MSA, rôle réduit)"]
        B2["Embeddings initiaux"]
        B3["Bloc central remanié<br/>(Evoformer allégé, ↓ dépendance MSA)"]
        B4["Module de DIFFUSION<br/>(débruitage d'un nuage d'atomes)"]
        B5["Coordonnées 3D du complexe"]
        B6["Recyclage / raffinement"]
        B7["Structure d'un COMPLEXE complet"]
        B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> B7
        B6 -. recyclage .-> B3
    end

    classDef diff fill:#ffe0b2,stroke:#e65100,stroke-width:2px;
    class B4 diff;
```

AlphaFold3 a néanmoins suscité une controverse importante, qui mérite d'être mentionnée car elle illustre une tension propre à ce domaine. Contrairement à AlphaFold2, dont le code et les poids du modèle avaient été rendus publics, ce qui avait largement contribué à son adoption massive et à l'émergence d'outils dérivés, AlphaFold3 n'a d'abord été accessible qu'au travers d'un serveur web, sans publication du code ni des paramètres entraînés. Une partie de la communauté scientifique a vivement critiqué ce choix, jugé contraire aux principes de reproductibilité et de partage qui avaient justement fait la force d'AlphaFold2. Le code a finalement été libéré quelques mois plus tard, pour un usage académique, mais cet épisode rappelle que la « révolution de l'IA » en biologie soulève aussi des questions d'ouverture, de transparence et de gouvernance, et non uniquement des questions techniques.

Sources :  
https://www.nature.com/articles/s41586-024-07487-w

### Se passer de l'évolution : les modèles à séquence unique

Une autre limite importante que nous avions identifiée tenait à la dépendance d'AlphaFold à l'information évolutive : sans alignement multiple de séquences riche, c'est‑à‑dire sans un grand nombre de protéines apparentées, ses prédictions deviennent moins fiables. Cette dépendance pose problème pour les protéines orphelines, synthétiques, virales ou issues d'organismes peu étudiés, mais elle a aussi un coût pratique : construire un MSA de qualité est une opération lente, qui exige d'interroger d'immenses bases de données.

Une famille de méthodes a émergé précisément pour contourner cette difficulté : les **modèles de langage de protéines** (*protein language models*, pLM). L'idée repose sur une analogie séduisante avec les grands modèles de langage qui ont récemment transformé le traitement du texte. De même qu'un modèle de langage apprend la structure d'une langue en étant entraîné à prédire des mots manquants dans d'immenses corpus de texte, un modèle de langage de protéines apprend la « grammaire » des protéines en étant entraîné sur des centaines de millions de séquences d'acides aminés, sans jamais voir explicitement de structure 3D. En apprenant à prédire les acides aminés masqués dans une séquence, le modèle finit par capturer, dans ses représentations internes, une partie des contraintes physiques et évolutives qui gouvernent le repliement.

Le représentant le plus connu de cette approche est **ESMFold**, développé à partir de la série de modèles **ESM‑2** (*Evolutionary Scale Modeling*). Sa particularité essentielle est de prédire la structure 3D à partir d'une **séquence unique**, sans construire de MSA. Là où AlphaFold doit d'abord rassembler de nombreuses séquences homologues, ESMFold s'appuie uniquement sur les régularités que le modèle de langage a intériorisées au cours de son entraînement. Le gain principal est la **vitesse** : la prédiction devient beaucoup plus rapide, ce qui a permis de calculer des structures pour des centaines de millions de séquences, notamment des protéines microbiennes encore non caractérisées. La contrepartie est que la précision reste, en moyenne, en deçà de celle d'AlphaFold2 lorsque ce dernier dispose d'un MSA profond. Ainsi, le compromis est clair : on échange une part de précision contre une rapidité et une autonomie vis‑à‑vis de l'information évolutive, ce qui est particulièrement précieux pour les protéines justement dépourvues de parents évolutifs.

Sources :  
https://www.science.org/doi/10.1126/science.ade2574

> **Démonstration pratique.** Pour illustrer concrètement ce compromis, nous avons construit un notebook qui compare, sur une même séquence, la prédiction d'AlphaFold2 (avec MSA, via ColabFold) et celle d'ESMFold (sans MSA), toutes deux confrontées à la structure expérimentale issue de la PDB et évaluées par RMSD et TM-score. Le notebook est accessible ici : https://colab.research.google.com/drive/14GpngdTcJCzNoNgB3ZggNnuB45cmIg0z?usp=sharing

### Du prédire au concevoir : l'IA générative et le design de protéines

Les approches présentées jusqu'ici, y compris AlphaFold, partagent un même objectif : étant donné une protéine existante, en prédire la structure. Or, l'une des évolutions les plus marquantes de ces dernières années est un véritable renversement de perspective. La question n'est plus seulement « quelle est la forme de cette protéine ? », mais « quelle séquence d'acides aminés faut‑il construire pour obtenir une protéine ayant la forme et la fonction que je souhaite ? ». On passe ainsi de la **prédiction** à la **conception** (*protein design*), c'est‑à‑dire à l'invention de protéines qui n'existent pas dans la nature.

Ce champ est dominé par les travaux du laboratoire de **David Baker**, dont l'importance a été consacrée par le **prix Nobel de chimie 2024**, partagé avec Demis Hassabis et John Jumper de DeepMind pour AlphaFold. Ce partage est en lui‑même révélateur : il distingue d'un côté la prédiction de structure et de l'autre la conception de protéines, désormais reconnues comme les deux grandes avancées de la biologie structurale computationnelle.

Deux outils résument bien cette approche. Le premier, **RFdiffusion**, est un **modèle de diffusion** appliqué aux protéines, dont le principe est analogue à celui des modèles génératifs d'images (de type *Stable Diffusion*) qui produisent des images à partir de bruit. Au lieu de générer une image, RFdiffusion génère un **squelette** protéique : il part d'un nuage d'atomes aléatoire, puis le débruite progressivement jusqu'à obtenir une ossature tridimensionnelle plausible, éventuellement contrainte par le concepteur (par exemple pour créer une protéine capable de se lier à une cible donnée, ou pour échafauder un site actif précis). Une fois ce squelette obtenu, il reste à déterminer **quelle séquence d'acides aminés** se repliera effectivement dans cette forme. C'est le rôle du second outil, **ProteinMPNN**, un réseau qui résout ce problème dit de « repliement inverse » (*inverse folding*) : à partir d'une structure cible, il propose les séquences les plus susceptibles d'adopter cette structure. La chaîne complète  (RFdiffusion pour imaginer la forme, ProteinMPNN pour en déduire la séquence, puis AlphaFold ou ESMFold pour vérifier que la séquence proposée se replie bien comme prévu) illustre parfaitement comment ces différents modèles se combinent aujourd'hui en véritables pipelines de conception.

L'enjeu est considérable. Concevoir des protéines sur mesure ouvre la voie à de nouveaux enzymes, à des protéines thérapeutiques inédites, à des vaccins, ou encore à des biomatériaux n'ayant aucun équivalent naturel. Nous passons donc d'une biologie qui décrit le vivant à une biologie qui le fabrique, ce qui constitue sans doute l'un des prolongements les plus spectaculaires de la révolution amorcée par AlphaFold.

Sources :  
https://www.nature.com/articles/s41586-023-06415-8  
https://www.science.org/doi/10.1126/science.add2187  

### Le défi de la dynamique : prédire des ensembles plutôt qu'une structure

Il nous reste à revenir sur ce que nous avions désigné, à la fin de la section précédente, comme le **prochain grand défi** : le fait que les protéines ne sont pas des objets figés, mais des entités dynamiques qui explorent un **ensemble conformationnel**, et qu'AlphaFold ne prédit en général qu'une seule structure, la plus stable ou la plus probable.

Plusieurs pistes sont explorées pour rendre compte de cette dynamique. Une approche, étonnamment simple, consiste à exploiter AlphaFold lui‑même de manière détournée : en **sous‑échantillonnant le MSA**, c'est‑à‑dire en ne lui fournissant qu'une fraction réduite et variable des séquences homologues, on peut amener le modèle à produire des structures alternatives plutôt qu'une réponse unique. En répétant l'opération, on obtient un éventail de conformations qui approxime, partiellement, la diversité réelle des états adoptés par la protéine. D'autres travaux développent des modèles génératifs dédiés, là encore souvent fondés sur la diffusion, dont l'objectif explicite est de produire non plus une structure, mais une **distribution** de structures représentative de l'ensemble conformationnel.

Cependant, comme nous l'avions déjà souligné, l'obstacle fondamental n'est pas seulement algorithmique : il est lié aux **données**. Il n'existe pas, pour la dynamique des protéines, d'équivalent de la Protein Data Bank, donc il n'y a pas de grand jeu de données standardisé décrivant les mouvements protéiques à haute résolution, ni de représentation unifiée des ensembles conformationnels. Or, les systèmes d'IA récents tirent leur puissance de l'abondance de données d'entraînement. C'est pourquoi la prédiction de la dynamique demeure aujourd'hui un problème largement ouvert, et constitue probablement la prochaine grande frontière de la biologie structurale computationnelle.

Sources :  
https://onlinelibrary.wiley.com/doi/full/10.1002/qub2.70035

### Une révolution qui dépasse la structure

Jusqu'ici, nous sommes restés dans le cadre de la biologie structurale, fidèle au fil conducteur de ce cours. Mais il serait réducteur de croire que la révolution de l'IA se limite à la prédiction et à la conception de structures protéiques. En réalité, les mêmes ingrédients (apprentissage profond ou *deep learning*, modèles génératifs, capacité à exploiter d'immenses jeux de données) transforment aujourd'hui l'ensemble de la bio‑informatique. Nous en donnons ici un aperçu, sans prétendre à l'exhaustivité, afin de situer AlphaFold dans un mouvement bien plus large.

En **génomique**, l'IA est devenue un outil central de l'analyse des données de séquençage. Un exemple emblématique est **DeepVariant**, développé par Google, qui reformule l'identification des variants génétiques (*variant calling*) à partir de données de séquençage de nouvelle génération (*Next‑Generation Sequencing*, NGS) comme un problème de reconnaissance d'images : les lectures alignées sont transformées en représentations visuelles, qu'un réseau de neurones profond apprend ensuite à classer pour distinguer les véritables variations génétiques des erreurs de séquençage, avec une précision remarquable.

En **découverte de médicaments** (*drug discovery*), les modèles génératifs sont employés pour proposer de nouvelles molécules candidates, prédire leur affinité de liaison avec une protéine cible, et hiérarchiser des milliers de composés avant toute synthèse expérimentale. Cette logique rejoint directement le design de protéines évoqué plus haut, et l'on conçoit aisément que la combinaison d'une structure prédite par AlphaFold et de modèles d'affinité accélère considérablement les premières étapes de la conception d'un médicament.

Enfin, dans l'analyse **multi‑omique** (*multi‑omics*), l'IA permet d'intégrer des données de natures très différentes (génomique, transcriptomique, protéomique) pour reconstruire des voies de signalisation, cartographier des réseaux de régulation génique et, à terme, soutenir une **médecine personnalisée** capable d'adapter le diagnostic et le traitement au profil moléculaire de chaque patient. La force de l'IA, dans tous ces domaines, tient à sa capacité à détecter des relations complexes et non linéaires que les modèles statistiques traditionnels peinent à capturer, et à passer ainsi de la simple organisation de bases de données à des prédictions réellement exploitables.

Il convient toutefois de conserver l'esprit critique qui a guidé l'ensemble de ce cours. L'IA ne remplace pas le biologiste, pas plus qu'AlphaFold n'a remplacé la cristallographie ou la cryo‑microscopie électronique : elle déplace le travail, en automatisant certaines tâches et en exigeant en retour de nouvelles compétences pour concevoir, interpréter et valider ces modèles. La région lémanique offre d'ailleurs un terrain particulièrement favorable pour s'y former, avec notamment le **SIB Swiss Institute of Bioinformatics**, qui mène des recherches sur une IA fiable appliquée aux sciences de la vie, et l'**EPFL**, dont plusieurs laboratoires sont dédiés à l'apprentissage automatique en biologie computationnelle.

Sources :  
https://www.nature.com/articles/nbt.4235  
https://pmc.ncbi.nlm.nih.gov/articles/PMC11413381/  
https://www.sib.swiss/trustworthy-ai  

---

*Pour les plus curieux.*
## Annexe : à quel point la bibliothèque de structures de la PDB est‑elle complète ?

La Protein Data Bank (PDB) est immense et extrêmement précieuse, mais elle est encore très loin d’être une « bibliothèque complète » de toutes les structures protéiques.

En 2026, la PDB contient environ **250 000 structures déterminées expérimentalement** de protéines, d’acides nucléiques et de complexes moléculaires. Or, les technologies modernes de séquençage ont identifié **des centaines de millions à des milliards de séquences protéiques**. Ainsi, les protéines dont la structure est caractérisée représentent seulement une minuscule fraction de l’espace des séquences protéiques connues.

Il faut aussi garder à l’esprit que de nombreuses entrées de la PDB ne correspondent pas à des protéines uniques. Beaucoup sont des versions légèrement modifiées, des mutants, des fragments protéiques, ou des études répétées de la même protéine. Le nombre de repliements uniques ou de familles protéiques uniques est donc bien plus faible que le nombre brut de structures.

Certaines protéines sont beaucoup plus faciles à résoudre expérimentalement que d’autres. La PDB est donc biaisée vers les protéines qui cristallisent bien, qui sont stables et relativement rigides. À l’inverse, les protéines difficiles (flexibles, membranaires, instables, très grandes) sont sous‑représentées.

Beaucoup de protéines ne sont résolues que **partiellement** : même lorsqu’une protéine existe dans la PDB, la structure peut ne couvrir qu’une partie de la séquence. Ainsi, « avoir une structure dans la PDB » ne signifie pas nécessairement que l’architecture complète de la protéine est connue.

La PDB contient des **structures mesurées expérimentalement**. En parallèle, les bases de données AlphaFold contiennent aujourd’hui **plus de 200 millions de structures prédites**, mais ce sont des prédictions computationnelles, pas des observations directes.

Nous avons donc aujourd’hui une couverture expérimentale relativement limitée, mais une couverture prédictive immense. Le défi se déplace désormais vers la validation des prédictions, la compréhension de la dynamique, et la connexion entre structure et fonction biologique.

## Pour aller plus loin

Vidéo documentaire sur AlphaFold et DeepMind: https://share.google/mjTa3bpnbsGMsNEfI.
Assez mainstream, pas très scientifique, un peu marqueteur, mais quand même intéressant.