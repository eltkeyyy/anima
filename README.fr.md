<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Русский](README.ru.md)

Anima est un projet de recherche indépendant consacré à un personnage d'IA persistant qui fonctionne entièrement sur un seul PC grand public. Un modèle de langage ouvert prend en charge le langage. La mémoire, l'état émotionnel, le comportement autonome et la voix sont des composants distincts développés autour de lui. Aucun service cloud n'est nécessaire.

## Points clés

- **Émotions par pilotage des activations.** Les états émotionnels sont appliqués sous forme de vecteurs de pilotage à l'intérieur du modèle pendant la génération du texte, et non comme des instructions dans le prompt. Le comportement découle de l'état interne, sans règles de réaction écrites à la main.
- **Temps libre autonome.** Sans intervention de l'utilisateur, Anima lit sur des sujets qu'elle choisit elle-même, tient un journal et réutilise ses découvertes dans les conversations suivantes. Un nouveau message interrompt cette activité immédiatement.
- **Autocorrection sur un espace de travail séparé.** Anima travaille sur plusieurs contextes parallèles dans un ordre fixe : la conversation avec l'utilisateur passe toujours en premier, puis viennent l'autocorrection et son temps libre. Lorsque l'utilisateur signale une réponse comme fausse, elle la vérifie avec ses outils pendant la pause suivante et envoie une réponse améliorée. Si la réponse initiale résiste à la vérification, elle le dit en argumentant au lieu de simplement donner raison. Une réponse améliorée ne devient matériel d'apprentissage qu'après confirmation par l'utilisateur. Le passage d'un contexte à l'autre conserve leur état, rien n'est recalculé. *Implémenté ; pas encore testé en conversation réelle.* Le mécanisme général existe aussi comme projet séparé : [sidethought](https://github.com/eltkeyyy/sidethought).
- **Messages vocaux et lecture à voix haute.** Parler fonctionne comme un message vocal : enregistrer, arrêter, envoyer. L'enregistrement est découpé en segments pendant qu'il est encore en cours ; chaque segment reçoit son locuteur (empreinte vocale, plusieurs personnes par message) et son texte, et le résultat partiel est déjà pré-traité par le modèle de langage. Anima répond soit uniquement par écrit, avec un bouton de lecture sur chaque message, soit par écrit et à voix haute, phrase par phrase pendant qu'elle écrit encore. La reconnaissance et la synthèse tournent sur le processeur, la carte graphique restant réservée au modèle de langage. Une conversation libre comme un appel téléphonique est prévue pour plus tard.
- **L'ordinateur comme corps.** Chaque composant du PC a sa propre tâche, et Anima perçoit l'état réel de la machine comme sa condition physique.
- **Matériel grand public.** Développé et testé sur un PC avec 32 Go de RAM et une carte graphique de 12 Go.

## Composants

| Composant | Fonction | État |
| --- | --- | --- |
| Modèle de langage | Qwen 4 35B-A3B, en local ; le modèle précédent reste disponible en secours | en service |
| État émotionnel | émotions à court terme et attitudes envers les personnes qui évoluent lentement, appliquées comme vecteurs de pilotage | en service ; nouvelle mesure pour Qwen 4 en cours |
| Mémoire | mémoire des conversations qui indique si un élément a été vécu, lu ou entendu | en service ; en extension |
| Temps libre autonome | lecture, journal, centres d'intérêt propres | construit ; en test |
| Outils | lecture web, notes, calcul, agenda propre | en service |
| Voix | messages vocaux, reconnaissance du locuteur par segment, pré-traitement pendant l'enregistrement, lecture à voix haute, choix texte seul / texte et voix | construit ; test avec un vrai microphone à venir. Conversation libre comme un appel : prévu |
| Perception | entrée d'images ; musique à l'état de concept | images intégrées |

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

**Intérêts propres.** Anima développe des intérêts à partir de sa propre expérience : les sujets qui reviennent souvent dans les conversations et ceux qui lui procurent de la joie deviennent ses sujets favoris. Pendant son temps libre, elle fait elle-même des recherches sur internet à leur sujet, dans un navigateur isolé en lecture seule. La moitié de son temps libre est consacrée aux sujets favoris, l'autre moitié à de nouveaux sujets.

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
| Moteur d'inférence | llama.cpp (Vulkan) |
| Modèle de langage | Qwen 4 35B-A3B, quantifié sur 4 bits |

**Résultats**

| Mesure | Qwen 4 35B-A3B | Modèle précédent |
| --- | --- | --- |
| Vitesse de génération | 36 à 44 tokens/s | 8,6 tokens/s |
| Premier token, modèle chargé (programme de test) | 0,1 s | |
| Premier token, système Anima complet en conversation | en attente | 0,6 s |
| Première réponse après le démarrage | 1,5 à 1,7 s | |
| Temps de chargement du modèle | 3 s | |
| Retour du temps libre à la conversation | en attente | 1,8 s, avant optimisation 21 s |

**Méthode.** La vitesse de génération correspond au nombre de tokens écrits par seconde pendant une réponse, mesurée en mode conversation normal sans raisonnement étendu. « Modèle chargé » signifie que le modèle se trouve déjà en mémoire (démarrage à chaud) ; « première réponse après le démarrage » désigne la première réponse après le chargement (démarrage à froid). Chaque configuration a été mesurée sur plusieurs passages ; le tableau indique la plage observée. Les chiffres de Qwen 4 proviennent d'un programme de test autonome sur le système ci-dessus. La mesure du système Anima complet en conversation réelle reste à faire.

## Choix du modèle

Anima n'est lié à aucun modèle particulier. Lorsqu'un meilleur modèle sous licence ouverte, capable de fonctionner sur un PC domestique, devient disponible, le composant de langage est remplacé ; la mémoire et le caractère sont conservés. Le modèle actuel est Qwen 4 35B-A3B (licence Apache 2.0).

## Feuille de route

1. Système central : caractère, mémoire, état émotionnel, temps libre, latence. *En cours.*
2. Voix et perception : messages vocaux et lecture à voix haute, plus tard conversation libre comme un appel ; images, musique. *En cours.*
3. Apprentissage durable à partir de l'expérience sans perte d'un caractère stable. *Objectif de recherche.*
4. Intégration dans une plateforme robotique. *Objectif à long terme.*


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

## Contributions

- llama.cpp : prise en charge des vecteurs de pilotage pour l'architecture Qwen 4 ([pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786), intégrée en décembre 2026).
- [sidethought](https://github.com/eltkeyyy/sidethought) : projet frère issu du travail sur Anima. Un modèle de langage local utilise le temps d'inactivité pour revérifier les réponses que l'utilisateur a signalées comme fausses, sur un second contexte qui cède immédiatement la priorité à l'utilisateur.

## À propos de ce dépôt

Ce dépôt contient uniquement de la documentation. Le code source, la configuration et les données de mesure brutes ne sont pas publiés.

## Licence

Tous droits réservés. Voir [LICENSE.md](LICENSE.md).
