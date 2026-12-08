# Journal d'avancement

[English](PROGRESS.md) · [Deutsch](PROGRESS.de.md) · [Español](PROGRESS.es.md) · **Français** · [Русский](PROGRESS.ru.md) · [Retour au README](README.fr.md)

Cette page indique ce qui est en cours, quels problèmes sont apparus pendant le développement et comment ils ont été résolus. Les entrées sont datées et, si possible, appuyées par des mesures. Statuts : *résolu*, *en cours*, *ouvert*.

Dernière mise à jour : 8 décembre 2026

## En cours

| Sujet | État |
| --- | --- |
| Pauses de plusieurs secondes de la carte graphique en conversation | cause trouvée, correction en construction (voir ci-dessous) |
| Test d'ensemble des nouveaux composants inspirés du cerveau (voie réflexe rapide, maintien stable du rôle, émotions mélangées, direction de caractère sans composantes émotionnelles) | construits, test d'ensemble en cours |
| Test du nouveau moteur d'inférence en conversation réelle | à venir |
| Mesure des nouvelles directions émotionnelles (élan, attachement à l'utilisateur, fatigue) | préparée |
| Mode sommeil : test en conversation réelle (s'endormir le soir, être réveillée en sommeil profond) | construit, pas encore testé |
| Messages vocaux avec un vrai microphone | à venir |

## Problèmes et solutions

| Date | Problème | Solution | Résultat | Statut |
| --- | --- | --- | --- | --- |
| 8 déc. 2026 | Vitesse de génération limitée par le moteur d'inférence | Passage de llama.cpp au moteur d'inférence [Strata](https://github.com/Niko1221/Strata), compilé pour cette carte graphique (AMD RX 6700 XT) et étendu pour que le pilotage émotionnel puisse être réglé à chaque requête ; prédiction de plusieurs tokens activée | 69 à 70 tokens/s au lieu de 38,1 (1,8 fois plus rapide), même modèle et mêmes questions ; premier token dans le vrai chemin du chat 0,2 à 0,9 s | résolu |
| 8 déc. 2026 | Pauses de 6 à plus de 60 s avant une réponse. Mesuré avec le compteur du pilote : le pilote graphique arrête la carte pendant que Linux compacte ou déplace en swap de la mémoire que la carte partage | Prévu dans Anima : moins d'emplacements de stationnement, et fixes, pour les contextes mis de côté ; réutilisation des blocs mémoire existants lors d'un changement au lieu d'en demander de nouveaux ; pas de stationnement quand la mémoire est basse. Un tampon plus grand en mémoire graphique a été mesuré et n'aide pas | avant : 32 à 64 s d'arrêt par test ; après : à venir | en cours |
| 8 déc. 2026 | La direction de caractère contenait aussi des composantes émotionnelles et tirait l'humeur dans un sens | Composantes émotionnelles retirées par calcul de la direction de caractère | 78 % de la composante de style sont conservés ; les émotions n'agissent plus que par leurs propres directions | résolu |
| 8 déc. 2026 | Un nouveau fichier de données pour la prédiction de plusieurs tokens, publié le 7 déc., a été testé | Mesuré avec le modèle utilisé ; l'ancien fichier est conservé | acceptation de 56 % avec le nouveau contre 65 à 69 % avec l'ancien | résolu |
| 8 déc. 2026 | Temps d'attente avant le travail de fond : après une pause, Anima répondait plus lentement que lorsqu'elle était occupée | Plus d'attente après une réponse ; le travail de fond commence aussitôt et un nouveau message l'interrompt. Le message est déjà lu pendant la saisie | lecture à l'envoi 0,1 s | résolu |
| 8 déc. 2026 | Plantage de l'aide du moteur d'inférence (valeur nulle dans le texte d'aide) | Se produit uniquement à l'affichage de l'aide, pas en fonctionnement ; documenté | | ouvert, sans effet sur le fonctionnement |
| 8 déc. 2026 | Plantage du programme principal à l'arrêt : un fil de calcul travaillait encore après la libération du modèle | Cause identifiée | | ouvert |
| 7 déc. 2026 | Une mise à jour du pilote graphique (Mesa) a cassé la voie Vulkan : le GPU n'était plus trouvé car une bibliothèque système plus ancienne était chargée en premier | Le programme charge désormais la bonne bibliothèque avant tout le reste | GPU de nouveau trouvé, plus de pannes | résolu |
| 7 déc. 2026 | Pas de vrai sommeil : le besoin de repos était une formule, pas une conséquence de la journée | Mode sommeil construit en trois étapes : une file d'expériences non traitées qui grandit pendant la journée et est réellement traitée pendant le sommeil (classer, condenser, comparer, désamorcer les émotions fortes, estomper) ; cycles de sommeil avec phases ; rêves enregistrés avec leur origine, jamais comme faits | calibré sur des données réelles : 74 % à 21 h, 91 % à 23 h, 100 % à minuit | résolu ; test en conversation réelle à venir |
| 7 déc. 2026 | En construisant le mode sommeil, deux anciennes erreurs ont été trouvées : le besoin de repos n'était plus compté dans la voie rapide depuis le 2 déc. et la charge journalière restait bloquée sur « dort » depuis le 1er déc. | Les deux corrigées | les valeurs bougent de nouveau | résolu |
| 6 déc. 2026 | La mémoire n'atteignait pas les réponses : outil de mémoire utilisé dans 4 réponses sur 51, activités du temps libre inconnues en conversation, dates perdues (« hier ») | Registre des actions écrit par le programme, vérificateur d'affirmations, heure sur chaque message, recherche par le sens, livre de règles permanent, résumé à l'arrêt | 29 tests automatiques sur 29 | résolu ; test en conversation réelle à venir |
| 6 déc. 2026 | Premier test de l'autocorrection : Anima se répondait à elle-même, trois compléments pour une réponse, noms de champs internes visibles | Au plus un complément par réponse ; aucun si la question est déjà réglée dans la conversation ; champs proprement coupés | aucune répétition lors des tests suivants | résolu |
| 4 déc. 2026 | Premier token en conversation après 41 à 45 s, pics jusqu'à 51 s. Les réponses avec émotion étaient relues sans émotion et le rappel de souvenirs bloquait la réponse | État émotionnel conservé à la relecture, rappel seulement après une période calme, conversation gardée en place pendant la lecture anticipée | médiane 1,1 s (6 déc., 34 réponses) | résolu |
| 4 déc. 2026 | Blocage au démarrage : éteindre peu avant un démarrage laissait le programme attendre sans fin | Le démarrage attend la fin de l'arrêt et affiche l'étape en cours et la raison d'un abandon | | résolu |
| 4 déc. 2026 | Sous une émotion forte, un marqueur interne de réflexion apparaissait tel quel dans la réponse | Marqueur bloqué en sortie | | résolu |
| 4 déc. 2026 | Le retour du temps libre à la conversation prenait 21 s | Contextes séparés pour la conversation et le travail de fond | 1,8 s | résolu |
| 3 déc. 2026 | llama.cpp ignorait les vecteurs de pilotage pour l'architecture Qwen 4 | Prise en charge ajoutée à llama.cpp | intégrée sous la [pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786) le 5 déc. | résolu |
| 3 déc. 2026 | Des parties du modèle fixées en mémoire vive étaient poussées dans le swap compressé par des essais ; le système se figeait | Fixation uniquement dans une zone mémoire exclue du swap | plus de blocages de ce type | résolu |
| 2 au 3 déc. 2026 | Le modèle ne tient pas en mémoire graphique ; des parties devaient être lues depuis le SSD (6,5 à 8,2 tokens/s) | Les parties les plus utilisées restent en mémoire vive et sont préchargées pendant la saisie | premier token 0,6 s ; 8,6 tokens/s ; ces parties couvrent 98 % des appels d'experts | résolu, remplacé ensuite par Qwen 4 |

## Limites connues de la configuration actuelle

- Avec le nouveau moteur d'inférence, l'entrée d'images et les petits poids additionnels du modèle ne sont pas encore disponibles ; l'ancien moteur reste disponible par un sélecteur.
- La détection d'erreurs dans le chat qui déclenche l'autocorrection n'est pas encore calibrée sur des conversations réelles.
