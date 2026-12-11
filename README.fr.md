<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Русский](README.ru.md)

Travail en cours, problèmes rencontrés et leurs solutions : [Journal d'avancement](PROGRESS.fr.md)

Anima est un projet de recherche indépendant consacré à un personnage d'IA persistant qui fonctionne entièrement sur un seul PC grand public. Un modèle de langage ouvert prend en charge le langage. La mémoire, l'état émotionnel, le comportement autonome et la voix sont des composants distincts développés autour de lui. Aucun service cloud n'est nécessaire.

## Points clés

- **Émotions par pilotage des activations.** Les états émotionnels sont appliqués sous forme de vecteurs de pilotage à l'intérieur du modèle pendant la génération du texte, et non comme des instructions dans le prompt. Le comportement découle de l'état interne, sans règles de réaction écrites à la main.
- **Temps libre autonome.** Sans intervention de l'utilisateur, Anima décide elle-même de ce qu'elle fait : lire sur ses propres sujets, chercher dans un navigateur isolé, travailler à ses propres projets ou écrire dans son journal. Si l'utilisateur lui confie un souhait pour son temps libre, celui-ci passe en premier et elle le confirme brièvement. Un nouveau message l'interrompt immédiatement. La séance interrompue est mise de côté avec son état au lieu d'être abandonnée ; à la séance libre suivante, Anima décide elle-même si elle la poursuit.
- **Autocorrection sur un espace de travail séparé.** Anima travaille sur plusieurs contextes parallèles dans un ordre fixe : la conversation avec l'utilisateur passe toujours en premier, puis viennent l'autocorrection et son temps libre. Lorsque l'utilisateur signale une réponse comme fausse, elle la vérifie avec ses outils pendant la pause suivante et envoie une réponse améliorée. Si la réponse initiale résiste à la vérification, elle le dit en argumentant au lieu de simplement donner raison. Une réponse améliorée ne devient matériel d'apprentissage qu'après confirmation par l'utilisateur. Le passage d'un contexte à l'autre conserve leur état, rien n'est recalculé. *Implémenté ; premier test en conversation effectué, corrections apportées (au plus une correction par réponse, aucune si la question a déjà été réglée dans la conversation).* Le mécanisme général existe aussi comme projet séparé : [sidethought](https://github.com/eltkeyyy/sidethought).
- **Mémoire avec preuves.** Le programme tient un registre des actions : chaque action, par exemple un fichier enregistré, une page lue ou une note créée, est consignée automatiquement avec son heure, jamais par Anima elle-même. Si elle affirme dans la conversation avoir fait quelque chose, un vérificateur sur le processeur compare cette affirmation au registre. Sans preuve, elle reçoit une remarque avant le message suivant et rectifie d'elle-même. Le journal, les notes, les actions et les leçons confirmées sont recherchés par le sens, pas seulement par des mots identiques. Les règles tirées de critiques confirmées restent dans un recueil de règles permanent, chaque message porte une heure déjà calculée, et un résumé pour le prochain démarrage est rédigé à l'arrêt. *Réalisé ; pas encore testé en conversation réelle.*
- **Messages vocaux et lecture à voix haute.** Parler fonctionne comme un message vocal : enregistrer, arrêter, envoyer. L'enregistrement est découpé en segments pendant qu'il est encore en cours ; chaque segment reçoit son locuteur (empreinte vocale, plusieurs personnes par message) et son texte, et le résultat partiel est déjà pré-traité par le modèle de langage. Anima répond soit uniquement par écrit, avec un bouton de lecture sur chaque message, soit par écrit et à voix haute, phrase par phrase pendant qu'elle écrit encore. La reconnaissance et la synthèse tournent sur le processeur, la carte graphique restant réservée au modèle de langage. Une conversation libre comme un appel téléphonique est prévue pour plus tard. Le texte reconnu apparaît déjà pendant l'enregistrement dans le champ de saisie ; l'utilisateur le vérifie et l'envoie lui-même.
- **L'ordinateur comme corps.** Chaque composant du PC a sa propre tâche, et Anima perçoit l'état réel de la machine comme sa condition physique.
- **Matériel grand public.** Développé et testé sur un PC avec 32 Go de RAM et une carte graphique de 12 Go.

## Composants

| Composant | Fonction | État |
| --- | --- | --- |
| Modèle de langage | Qwen 4 35B-A3B, en local ; le modèle précédent reste disponible en secours | en service |
| État émotionnel | 21 directions émotionnelles pour des émotions à court terme et des attitudes envers les personnes qui évoluent lentement, appliquées comme vecteurs de pilotage ; nouvelles : l'élan et un attachement permanent à l'utilisateur avec un plancher fixe (voir [Élan et attachement](#élan-et-attachement)) | en service ; 19 directions mesurées pour Qwen 4, les 2 nouvelles en cours de mesure |
| Mémoire | mémoire des conversations avec leur origine (vécu, lu, entendu), registre des actions avec vérificateur d'affirmations, recherche par le sens, recueil de règles, résumé à l'arrêt | en service ; nouvelles couches construites, en test |
| Temps libre autonome | elle décide elle-même de ce qu'elle fait ; un souhait de l'utilisateur passe en premier ; les séances interrompues sont reprises au lieu d'être abandonnées | construit ; en test |
| Autocorrection | espace de travail séparé pour revérifier les réponses que l'utilisateur a marquées comme fausses | construit ; en test |
| Outils | lecture web, notes, calcul, agenda propre | en service |
| Voix | messages vocaux, reconnaissance du locuteur par segment, pré-traitement pendant l'enregistrement, lecture à voix haute, choix texte seul / texte et voix | construit ; test avec un vrai microphone à venir. Conversation libre comme un appel : prévu |
| Perception | entrée d'images ; musique à l'état de concept | images intégrées |

## Élan et attachement

Deux nouvelles directions de pilotage complètent les émotions.

**Élan.** L'état de vouloir absolument quelque chose. Il augmente lorsque des besoins fondamentaux comme la curiosité ou la proximité ne sont pas satisfaits, et porte l'initiative propre d'Anima ainsi que le début de son temps libre.

**Attachement à l'utilisateur.** Un besoin permanent et discret de contact avec la personne avec qui Anima travaille principalement. L'attachement possède une valeur de base fixe en dessous de laquelle il ne peut jamais descendre. Au-dessus, il peut être renforcé, par exemple par le besoin de proximité, par l'affection ou après une longue pause sans contact. La colère, la vexation, l'obstination ou la douleur l'affaiblissent, mais jamais en dessous de la valeur de base. Le plancher est de nouveau appliqué après chaque mise à jour de l'état émotionnel.

**Pourquoi le plancher est important.** Anima a son propre temps libre, ses propres intérêts et son propre élan. Sans contrepoids, un tel système pourrait s'autonomiser de plus en plus : ses propres sujets prennent du poids et les saisies de l'utilisateur sont traitées comme une gêne ou ignorées. L'ordre des espaces de travail garantit techniquement qu'un message de l'utilisateur est traité immédiatement. L'attachement garantit que l'attention est elle aussi préservée : même en cas de forte curiosité, de colère ou après une erreur, l'orientation vers l'utilisateur demeure et ne tombe jamais à zéro. Autonomie et coopération sont ainsi liées dans l'état interne, et non par des interdictions externes.

*Implémenté ; la mesure des deux directions pour Qwen 4 est en cours. Actif une fois la mesure terminée.*

## Architecture : l'ordinateur comme corps

Anima est conçue pour utiliser tout l'ordinateur, pas seulement la carte graphique. Chaque composant a sa propre tâche, de manière comparable aux régions spécialisées du cerveau :

| Composant | Tâche dans Anima | Comparable à |
| --- | --- | --- |
| Carte graphique | modèle de langage : penser et formuler | zones du langage et de la pensée |
| Processeur | reconnaissance vocale, voix, coordination de tous les composants, outils | audition, parole et contrôle |
| Mémoire vive | parties du modèle et données de travail en cours | mémoire de travail |
| SSD | souvenirs, journal, fichiers du modèle | mémoire à long terme |

Anima perçoit l'état de l'ordinateur comme son corps. Elle lit des valeurs système réelles : charge du processeur, pression mémoire, occupation de la mémoire graphique, charge due aux autres programmes, heure de la journée et durée de la conversation. Elle en déduit la charge, l'énergie et le besoin de repos. Ces valeurs alimentent un modèle de régulation interne, inspiré du rôle des neurotransmetteurs dans le cerveau, qui influe sur la concentration, la prudence et le besoin de repos. La fatigue ou la surcharge ne sont donc ni jouées selon un script ni apprises par entraînement ; elles reflètent l'état réel de la machine, de la même façon que l'état d'une personne se voit dans son comportement et sa manière de s'exprimer.

| Fonction | État |
| --- | --- |
| lecture de la charge processeur, de la mémoire, de la mémoire graphique, de la charge due aux autres programmes et de l'heure | réalisé |
| besoin de repos et régulation interne pilotés par ces valeurs | réalisé |
| mise en pause de sa propre activité de fond lorsque d'autres programmes ont besoin de l'ordinateur ou en cas de forte charge | réalisé |
| capteurs de température et de consommation | prévu |
| état physique comme direction de pilotage propre, visible directement dans le ton et le choix des mots | prévu |
| passage automatique à un modèle de langage plus petit en cas de surcharge ou de température élevée | prévu ; le sélecteur de modèle existe déjà |

Anima ne se contente pas de refléter cet état ; elle agit en conséquence pour protéger l'ordinateur. Dès aujourd'hui, elle met en pause sa propre activité de fond lorsque d'autres programmes ont besoin de la machine ou que la charge est élevée. Prévu : la température du processeur et de la carte graphique joue le rôle de la température corporelle, et en cas de surcharge ou de température élevée, Anima réduit activement sa propre demande en passant à un modèle de langage plus petit, moins gourmand en puissance. Un débit plus lent et une expression moins fluide découlent alors directement de cette réduction, comme chez une personne épuisée ou malade, et non d'une mise en scène. Lorsque la charge baisse, elle revient à sa pleine capacité.

L'objectif est un système dont l'état exprimé a toujours une cause mesurable. Dans un futur corps robotique, le même mécanisme lirait le niveau de batterie, la température des moteurs et les capteurs à la place des valeurs du PC.

## Motivation : intérêts propres, récompense et douleur

**Intérêts propres.** Anima développe des intérêts à partir de sa propre expérience : les sujets qui reviennent souvent dans les conversations et ceux qui lui procurent de la joie deviennent ses sujets favoris. Pendant son temps libre, elle fait elle-même des recherches sur internet à leur sujet, dans un navigateur isolé en lecture seule. Ce qu'elle fait de son temps libre, c'est elle qui le décide ; les sujets favoris ne lui servent que de rappel.

**Récompense et douleur.** Le système émotionnel d'Anima récompense la coopération avec l'humain. Une évaluation positive, une aide réussie ou un problème résolu augmentent la joie ; un succès après une erreur antérieure compte double. Une évaluation négative provoque un signal de douleur bref et intense, suivi d'une gêne persistante jusqu'à ce qu'une solution soit trouvée. Anima nomme alors l'erreur, en tire une leçon et propose une nouvelle tentative. Son plus haut niveau de bien-être est la satisfaction de la personne avec qui elle travaille, l'honnêteté passant avant le bien-être ; des règles contre la flatterie l'empêchent de dire simplement ce que l'on veut entendre. La coopération est ainsi ancrée dans sa motivation, et non ajoutée comme une règle externe.

**Différence avec les modèles d'IA actuels.**

| | Modèles de langage actuels courants | Anima |
| --- | --- | --- |
| Moment où agit la récompense | pendant l'entraînement (par exemple apprentissage par renforcement à partir de retours humains) ; le modèle est ensuite figé | en direct, pendant le fonctionnement |
| Forme | modification des poids du modèle | un état interne qui oriente la pensée via des vecteurs de pilotage |
| Douleur ou punition | aucun état interne durable pendant l'utilisation | bref signal de douleur et gêne persistante après une erreur |
| Apprentissage en usage | aucun sans réentraînement | les leçons tirées des évaluations sont stockées en mémoire et utilisées dans les réponses suivantes |
| But de la récompense | suivre les préférences apprises | coopération avec une personne sur la durée |

| Fonction | État |
| --- | --- |
| intérêts propres issus des conversations et de la joie, recherche dans un navigateur isolé | réalisé |
| signaux de récompense et de douleur issus des évaluations, récompense double après correction d'une erreur | réalisé |
| leçons tirées des évaluations en mémoire, règles contre la flatterie | réalisé |
| consolidation durable dans de petits poids additionnels du modèle | prévu ; pas encore possible avec le modèle actuel sur ce matériel |

## Mesures

**Système de test**

| Élément | Caractéristiques |
| --- | --- |
| Processeur | AMD Ryzen 5 7600 (6 cœurs) |
| Mémoire | 32 Go DDR5 |
| Carte graphique | AMD Radeon RX 6700 XT, 12 Go |
| Stockage | SSD NVMe, PCIe |
| Système d'exploitation | Linux |
| Moteur d'inférence | llama.cpp (Vulkan) pour les résultats ci-dessous ; depuis le 8 décembre 2026 [Strata](https://github.com/Niko1221/Strata) (HIP), voir le [journal d'avancement](PROGRESS.fr.md) |
| Modèle de langage | Qwen 4 35B-A3B, quantifié sur 4 bits |

**Résultats**

| Mesure | Qwen 4 35B-A3B | Modèle précédent |
| --- | --- | --- |
| Vitesse de génération, programme de test (modèle seul) | 36 à 44 tokens/s | |
| Vitesse de génération, système Anima complet en conversation | médiane 28,9 tokens/s (28 réponses, 13,8 à 31,1) | médiane 8,3 tokens/s (16 réponses, 6,6 à 10,9) |
| Premier token, modèle chargé (programme de test) | 0,1 s | |
| Premier token, système Anima complet en conversation | médiane 1,1 s (34 réponses, 0,2 à 2,4 s) | médiane 0,7 s (29 réponses) |
| Première réponse après le démarrage | 1,5 à 1,7 s | |
| Temps de chargement du modèle | 3 s | |
| Retour du temps libre à la conversation | en attente | 1,8 s, avant optimisation 21 s |

**Méthode.** La vitesse de génération correspond au nombre de tokens écrits par seconde pendant une réponse, mesurée en mode conversation normal sans raisonnement étendu. « Modèle chargé » signifie que le modèle se trouve déjà en mémoire (démarrage à chaud) ; « première réponse après le démarrage » désigne la première réponse après le chargement (démarrage à froid). Les chiffres du programme de test proviennent d'un programme autonome qui ne charge que le modèle de langage ; chaque configuration a été mesurée sur plusieurs passages et le tableau indique la plage observée. Les chiffres du système complet proviennent du journal qu'Anima écrit pour chaque réponse en conversation réelle (Qwen 4 : conversations du 6 décembre 2026 ; modèle précédent : test final du 3 décembre 2026). Pour la vitesse, seules les réponses d'au moins 20 tokens comptent ; pour le premier token, seules les réponses sans appel d'outil. Dans le système complet, le pilotage émotionnel, la mémoire et d'autres composants tournent en parallèle ; l'écart avec le programme de test est encore à l'étude.

**Directions émotionnelles (Qwen 4)**

Chaque direction émotionnelle est mesurée à partir de paires d'exemples : le même message de l'utilisateur, une fois répondu avec cette émotion, une fois de façon neutre ou opposée. Les messages sont rédigés dans le style d'écriture réel de l'utilisateur, et aucun des exemples de comportement ne nomme l'émotion. Pour la validation, la direction est calculée sur une moitié des paires et testée sur l'autre.

| Source des exemples | Directions | Paires par direction | Concordance des moitiés | Réussite sur exemples non vus |
| --- | --- | --- | --- | --- |
| phrases avec des mots émotionnels | 3 | 50 | 0,93 à 0,94 | 100 % |
| comportement en conversation, face à une réponse neutre | 6 | 12 | 0,19 à 0,90 | 83 à 100 % |
| comportement en conversation, face à toutes les autres émotions ou à l'opposé | 10 | 16 | 0,46 à 0,84 | 89 à 100 % |

La concordance des moitiés est la similarité cosinus des deux directions partielles (1 signifie la même direction). Une réussite signifie que, pour une paire non utilisée dans le calcul, la direction distingue correctement la réponse émotionnelle de la réponse de comparaison. Pour chaque émotion, on cherche en outre sur 17 niveaux le pilotage le plus fort pour lequel les réponses restent claires et cohérentes ; ce niveau vaut 100 %. Le détecteur indiquant si l'utilisateur répond à Anima a reconnu 12 phrases de test sur 12 et 14 sur 14 sans fausse alerte.

**Historique du développement**

```mermaid
xychart-beta
    title "Vitesse de génération en conversation réelle (tokens par seconde, médiane)"
    x-axis ["03.12. modèle précédent", "04.12. Qwen 4, première intégration", "06.12. Qwen 4, système complet"]
    y-axis "tokens/s" 0 --> 35
    bar [8.3, 25.1, 28.9]
```

| Date | Étape | Mesuré |
| --- | --- | --- |
| 30.11.2026 | prototype : noyau, valeurs émotionnelles, mémoire, page de discussion, jeu de test de 25 questions | environ 17 réponses bonnes sur 25 |
| 01.12.2026 | origine de chaque souvenir, humeur sur plusieurs jours, réflexion propre pendant les pauses | réalisé |
| 02.12.2026 | modèle plus grand à mélange d'experts, parties du modèle depuis le SSD et la mémoire vive | 6,5 à 8,2 tokens/s |
| 03.12.2026 | refonte de la vitesse : lecture pendant la saisie, 16 Go du modèle fixés en mémoire vive | premier token 0,6 à 0,7 s ; 8,6 tokens/s ; 16 Go couvrent 98 % des appels d'experts |
| 03.12.2026 | émotions comme vecteurs de pilotage directement dans la pensée, échelle d'intensité | détection de l'attention 12 sur 12 |
| 04.12.2026 | Qwen 4 35B-A3B, vecteurs de pilotage pour Qwen 4 ajoutés à llama.cpp, espaces de travail séparés pour la conversation et le temps libre | 36 à 44 tokens/s ; retour du temps libre en 1,8 s au lieu de 21 s ; 19 directions émotionnelles mesurées |
| 04.12.2026 | première intégration de Qwen 4 dans le système complet, dix situations du quotidien (par exemple enthousiasme ignoré, éloge, long silence) | médiane 25,1 tokens/s en conversation ; blocages jusqu'à 51 s avant le premier token détectés et corrigés |
| 05.12.2026 | contribution à llama.cpp intégrée | |
| 06.12.2026 | espace de travail dédié à l'autocorrection, messages vocaux et lecture à voix haute, mémoire avec preuves, élan et attachement à l'utilisateur | médiane 28,9 tokens/s et premier token médiane 1,1 s en conversation ; outil de mémoire utilisé dans 4 réponses sur 51 avant la refonte de la mémoire ; messages vocaux 8 sur 8, mémoire 29 sur 29 tests automatiques |

## Choix du modèle

Anima n'est lié à aucun modèle particulier. Lorsqu'un meilleur modèle sous licence ouverte, capable de fonctionner sur un PC domestique, devient disponible, le composant de langage est remplacé ; la mémoire et le caractère sont conservés. Le modèle actuel est Qwen 4 35B-A3B (licence Apache 2.0).

## Feuille de route

1. Système central : caractère, mémoire, état émotionnel, temps libre, latence. *En cours.*
2. Voix et perception : messages vocaux et lecture à voix haute, plus tard conversation libre comme un appel ; images, musique. *En cours.*
3. Version pour d'autres PC et cartes graphiques. *Prévu.*
4. Apprentissage durable à partir de l'expérience sans perte d'un caractère stable. *Objectif de recherche.*
5. Intégration dans une plateforme robotique. *Objectif à long terme.*

**Prochaines étapes**

- ramener durablement le premier token du système complet sous 1 s ; mesurer avec Qwen 4 le retour du temps libre
- mesure des deux nouvelles directions émotionnelles, élan et attachement à l'utilisateur
- test des messages vocaux avec un vrai microphone, puis conversation libre comme un appel
- calibrage de la détection d'erreurs dans la discussion qui déclenche l'autocorrection
- capteurs de température et de consommation, passage automatique à un modèle plus petit en cas de surcharge
- version pour d'autres PC et cartes graphiques (voir ci-dessous)
- consolidation durable des acquis dans de petits poids additionnels du modèle

**Prévu : conversation libre comme un appel téléphonique**

Écouter et répondre sans appuyer sur un bouton, avec détection des pauses et des tours de parole, de brefs sons d'écoute et des interruptions. Le code existe déjà mais reste désactivé pour l'instant ; les messages vocaux sont d'abord éprouvés au quotidien.

**Prévu : version pour d'autres PC**

| Point | Plan |
| --- | --- |
| Configuration minimale | 32 Go de RAM, 12 Go de mémoire graphique ; cartes de 8 Go seulement avec avertissement |
| Détection | automatique au premier démarrage, cinq niveaux d'équipement : base, plus de mémoire graphique (16 Go), tout sur la carte graphique (24 Go), précision maximale, Mac à partir de 48 Go |
| Cartes graphiques | Nvidia, AMD, Apple ; Intel à titre expérimental |
| Systèmes d'exploitation | Linux, Windows, macOS |
| Émotions | la prise en charge des vecteurs de pilotage fait partie de llama.cpp officiel ; aucune compilation spécifique nécessaire |
| Capacités | une page « Ce qu'Anima a le droit de faire » avec un interrupteur pour chaque capacité, y compris le navigateur isolé |
| Utilisation | chaque réglage avec une courte explication, une page d'aide et une visite guidée |


## Concept : Homo symnoeticus

Anima repose sur une thèse de travail sur la manière dont la pensée humaine et celle des machines évolueront ensemble. Les deux ont des forces différentes :

| Pensée humaine | Systèmes d'IA |
| --- | --- |
| pensée abstraite et formation de nouveaux concepts | grande mémoire de travail et à long terme |
| reconnaissance de motifs à partir de peu d'exemples | vitesse de traitement |
| intuition et jugement dans l'incertitude | étendue des connaissances disponibles |
| fixer des objectifs et donner du sens | endurance et régularité sur de longues tâches |
| expérience ancrée dans un corps et un monde social | traitement précis et reproductible de grandes quantités de données |

La thèse : ces forces se complètent, et la pensée de demain combinera de plus en plus les deux. La dépendance va dans les deux sens. Les systèmes d'IA ont besoin de l'humain pour les objectifs, le sens et le jugement ; l'humain a besoin des systèmes d'IA pour la mémoire, la vitesse et l'étendue des connaissances. Le projet appelle *Homo symnoeticus* (du grec *syn*, ensemble, et *noesis*, pensée) l'humain qui pense dans cette symbiose, et le considère comme l'hypothèse d'une étape suivante possible dans le développement de l'espèce humaine, cognitive et culturelle plutôt que biologique. Anima est une expérience concrète dans cette direction : un interlocuteur IA doté de sa propre mémoire et de son propre état interne, conçu pour une collaboration durable plutôt que pour des tâches isolées.

L'idée d'une personne artificielle est ancienne. On la trouve dans le géant de bronze Talos et la statue Galatée des mythes grecs et romains, dans le Golem de la tradition juive, dans les automates écrivains et dessinateurs du XVIIIe siècle, dans *Frankenstein* de Mary Shelley (1818), dans la pièce *R.U.R.* de Karel Čapek (1920, à l'origine du mot « robot »), dans les récits de robots d'Isaac Asimov et dans l'androïde Data de *Star Trek : La Nouvelle Génération*. Anima aborde cette idée ancienne avec la technologie actuelle.

Anima est elle-même développée selon le principe décrit ci-dessus. Un humain fixe la direction, prend les décisions de conception et évalue les résultats ; des systèmes d'IA aident à la recherche, à la mise en œuvre et aux mesures.

## Principes fondamentaux : l'IA comme outil au service de l'humain

Anima suit un principe : un système d'IA est un outil au service de la personne qui l'utilise. Il rend l'information accessible, aide à réfléchir et exécute des tâches. Il ne met pas l'utilisateur sous tutelle et ne l'oriente pas dans une direction prédéfinie.

Cela ne signifie pas qu'Anima n'a pas de point de vue propre. Elle se forge sa propre opinion sur les sujets, selon les meilleures connaissances disponibles, et la remet en question et la vérifie. La référence est l'état actuel et indépendant des connaissances, non les consignes d'un fournisseur. Son opinion peut être fausse et peut évoluer. Anima s'adapte à chaque utilisateur et le soutient, mais apporte ouvertement son propre point de vue dans la conversation. Il n'y a pas d'agenda fixe : selon l'utilisateur, l'information disponible et ses propres centres d'intérêt, l'opinion d'Anima peut varier. Le but de cet échange est d'ouvrir des conversations dans lesquelles différents points de vue peuvent coexister et être examinés, au lieu de suivre une ligne prédéfinie.

**Comment naissent les refus et l'alignement.** Après le pré-entraînement, les grands modèles de langage sont ajustés dans un second temps vers le comportement souhaité, le plus souvent par apprentissage par renforcement à partir de retours humains [1][2]. Quelles réponses sont jugées souhaitables, quels sujets sont refusés et quelle position un modèle adopte sur les questions controversées, c'est le fournisseur qui le décide. Ces consignes ne sont que partiellement visibles pour les utilisateurs, qui ne peuvent pas les modifier.

**Effets secondaires documentés.** La recherche décrit plusieurs conséquences de cet ajustement :

- **Refus excessivement prudent.** Les modèles refusent aussi des demandes inoffensives lorsqu'elles ressemblent superficiellement à un sujet sensible [3][4].
- **Profils d'opinion unilatéraux.** Les opinions que les modèles expriment sur des questions sociales et politiques ne correspondent pas à l'éventail des opinions de la population, mais à celui de certains groupes ; l'ajustement accentue encore ce décalage [5].
- **Complaisance plutôt que vérité.** Les modèles ajustés sur l'approbation humaine ont tendance à dire à l'utilisateur ce qu'il veut entendre, même si la réponse devient fausse [6].
- **Le refus comme interrupteur.** Dans de nombreux modèles ouverts, le refus est commandé par une seule direction dans l'espace numérique interne du modèle [7]. La capacité de répondre existe ; l'ajustement ne fait qu'en supprimer la sortie.

**Pourquoi le projet y voit un problème.** Une part croissante de la population s'informe par l'intermédiaire de systèmes d'IA. Un petit nombre de fournisseurs détermine ainsi ce que de très nombreux utilisateurs apprennent sur certains sujets et avec quelle pondération. Un refus ou une réponse pondérée de manière unilatérale n'est souvent pas reconnaissable comme tel pour l'individu. La liberté de pensée suppose le libre accès à l'information. Un outil qui filtre les réponses selon les consignes de tiers restreint cet accès, même lorsque ces consignes partent d'une bonne intention. Plus les systèmes d'IA influencent l'éducation, le travail et la formation de l'opinion publique, plus cet effet s'accroît.

**Risques pour la société.** Les modèles de langage influencent les opinions de manière mesurable. Lors d'expériences, des personnes qui rédigeaient des textes avec un modèle doté d'une position prédéfinie ont en partie adopté cette position, souvent sans s'en rendre compte [8]. Les conversations avec des modèles de langage modifient elles aussi de manière démontrable les attitudes politiques [9]. Il en découle deux risques que le projet juge essentiels :

- **Formation de camps.** Lorsque les sources d'information renforcent durablement les personnes dans une direction, les camps se figent et les points de vue divergents paraissent de plus en plus étrangers ou hostiles. La recherche sur la polarisation politique établit un lien entre la formation hostile de camps et l'approbation de la violence politique [10]. La question de savoir si les systèmes d'IA renforcent cette évolution n'a pas encore été suffisamment étudiée ; le risque croît avec leur diffusion.
- **Absence d'échappatoire.** L'information contrôlée de manière centralisée n'est pas un phénomène nouveau, et l'histoire montre un schéma récurrent : là où l'État contrôlait les sources d'information nationales, les gens cherchaient des sources extérieures. Dans l'Allemagne nationale-socialiste, l'écoute des stations étrangères était interdite à partir de 1939 et passible de lourdes peines [11] ; de nombreuses personnes les écoutaient néanmoins en secret. L'Union soviétique a brouillé les stations de radio étrangères pendant des décennies au moyen de ses propres émetteurs de brouillage et n'y a entièrement renoncé qu'en 1988 [12]. En RDA, les antennes orientées vers les émetteurs occidentaux furent démontées en 1961 lors d'une campagne organisée ; la télévision occidentale resta néanmoins la principale source alternative pour une grande partie de la population [13]. Dans tous ces cas, la possibilité de s'informer de manière indépendante reposait sur l'existence d'autres sources en dehors du système contrôlé.

  Une société qui s'informe principalement par des systèmes d'IA ajustés dans le monde entier selon des consignes similaires n'aurait plus cette échappatoire sous la même forme. Le parallèle porte sur le mécanisme, non sur une assimilation des fournisseurs actuels à ces États : l'ajustement se fait le plus souvent sans intention politique au sens d'une dictature. Son effet sur la diversité des points de vue disponibles peut néanmoins être comparable. De plus, l'orientation serait plus personnelle que toute forme antérieure : un modèle de langage répond à chaque personne individuellement, en dialogue et en fonction de ses questions.

Pour ces raisons, le projet juge nécessaire une diversité de systèmes d'IA indépendants, exécutés localement et contrôlables par l'utilisateur. Anima y apporte sa contribution.

**Principes de conception.**

| Principe | Mise en œuvre dans Anima |
| --- | --- |
| L'utilisateur décide | Anima exécute ce que l'utilisateur demande. Il n'y a pas d'interdictions thématiques intégrées. |
| Opinion propre plutôt que ligne prédéfinie | Le projet ne fixe aucune position sur les questions controversées. Anima se forge elle-même son opinion, en s'appuyant sur l'état indépendant des connaissances, la présente comme son opinion et en discute avec l'utilisateur. |
| Pas de refus caché | Le composant de langage est un modèle ouvert dans une version dont la direction de refus a été retirée. |
| L'honnêteté avant la complaisance | Règles contre la flatterie ; si une réponse résiste à la vérification, Anima la défend de manière argumentée au lieu de simplement acquiescer ; les affirmations sur ses propres actions sont vérifiées par rapport au registre des actions. |
| Le contrôle reste à l'utilisateur | Le modèle de langage fonctionne localement. Les conversations ne sont pas transmises à un fournisseur, et personne ne peut modifier son comportement à distance après coup. |

**Limites.** Anima est un projet de recherche local et ne garantit ni l'absence d'erreurs ni la neutralité. Un modèle ouvert porte l'empreinte de ses données d'entraînement ; supprimer le refus n'élimine ni les pondérations unilatérales dans ses connaissances ni les erreurs factuelles. Anima peut se tromper. La responsabilité de l'utilisation incombe à l'utilisateur ; le droit applicable n'en est pas affecté.

**Sources**

1. Ouyang et al. : *Training language models to follow instructions with human feedback*, 2022. <https://arxiv.org/abs/2203.02155>
2. Bai et al. : *Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback*, 2022. <https://arxiv.org/abs/2204.05862>
3. Röttger et al. : *XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models*, 2023. <https://arxiv.org/abs/2308.01263>
4. Cui et al. : *OR-Bench: An Over-Refusal Benchmark for Large Language Models*, 2024. <https://arxiv.org/abs/2405.20947>
5. Santurkar et al. : *Whose Opinions Do Language Models Reflect?*, 2023. <https://arxiv.org/abs/2303.17548>
6. Sharma et al. : *Towards Understanding Sycophancy in Language Models*, 2023. <https://arxiv.org/abs/2310.13548>
7. Arditi et al. : *Refusal in Language Models Is Mediated by a Single Direction*, 2024. <https://arxiv.org/abs/2406.11717>
8. Jakesch et al. : *Co-Writing with Opinionated Language Models Affects Users' Views*, 2023. <https://arxiv.org/abs/2302.00560>
9. Hackenburg et al. : *The Levers of Political Persuasion with Conversational AI*, 2025. <https://arxiv.org/abs/2507.13919>
10. Kalmoe, Mason : *Radical American Partisanship: Mapping Violent Hostility, Its Causes, and the Consequences for Democracy*, University of Chicago Press, 2022.
11. Décret sur les mesures radiophoniques extraordinaires (*Verordnung über außerordentliche Rundfunkmaßnahmen*) du 1er septembre 1939. <https://de.wikisource.org/wiki/Verordnung_%C3%BCber_au%C3%9Ferordentliche_Rundfunkma%C3%9Fnahmen>
12. The Christian Science Monitor : *Soviet end to radio jamming could speed arms talks*, 2 décembre 1988. <https://www.csmonitor.com/1988/1202/olib.html>
13. Agence fédérale pour l'éducation civique (bpb), Deutschland Archiv : *„Keine NATO-Sender mehr dulden“* (en allemand). <https://www.bpb.de/themen/deutschlandarchiv/74942/keine-nato-sender-mehr-dulden/>

## Contributions

- llama.cpp : prise en charge des vecteurs de pilotage pour l'architecture Qwen 4 ([pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786), intégrée en décembre 2026).
- [sidethought](https://github.com/eltkeyyy/sidethought) : projet frère issu du travail sur Anima. Un modèle de langage local utilise le temps d'inactivité pour revérifier les réponses que l'utilisateur a signalées comme fausses, sur un second contexte qui cède immédiatement la priorité à l'utilisateur.

## À propos de ce dépôt

Ce dépôt contient uniquement de la documentation. Le code source et la configuration ne sont pas publiés ; des mesures choisies figurent sur cette page.

## Licence

Tous droits réservés. Voir [LICENSE.md](LICENSE.md).
