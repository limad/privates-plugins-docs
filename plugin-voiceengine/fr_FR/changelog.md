---
layout: default
title: Voice Engine — Changelog
lang: fr_FR
pluginId: voiceengine
---

# Changelog Voice Engine

## Version en cours de développement

### 03/12/2026

- **Nouveauté** : fournisseur **Microsoft Edge**, gratuit et sans compte : les voix naturelles de Microsoft (Denise,
  Henri, Vivienne, Rémy…) sans installer 9router. Un long texte commence à être lu avant d'être entièrement prêt.
- **Nouveauté** : fournisseur **Microsoft Azure Speech**, le service officiel de Microsoft (offre gratuite) : mêmes
  voix, styles de voix (joyeux, triste, chuchoté…), voix et écoute.
- **Nouveauté** : la fenêtre **Tester** compare plusieurs profils : la même phrase passe par chaque profil coché, avec
  le temps, la taille, la qualité du son (kHz, kbit/s, durée) et un lecteur pour chacun ; l'essai simple affiche aussi
  la qualité. Fermer la fenêtre arrête la comparaison.
- **Amélioration** : avec 9router, une longue réponse lue au fil de l'eau commence plus vite (environ 0,6 s au lieu
  de 1 s sur un téléphone).
- **Correction** : avec 9router, un texte contenant « & », « < » ou « > » n'est plus refusé par la voix.
- **Corrections** : « Désactive le sous-titrage » n'est plus effacé de l'écoute ; avec le préréglage ai_proxy ou
  9router et une adresse saisie dans le profil, le plugin arrêté n'empêche plus d'utiliser cette adresse.
- **Sécurité et fiabilité** : la clé OpenAI du plugin n'est jamais envoyée sans chiffrement ; un son reçu ne peut plus
  faire lire un autre fichier de la box ; conversion d'un son bornée en durée et en taille ; voix Google bornée en
  durée et en taille ; un serveur qui envoie autre chose que du MP3 au fil de l'eau passe par le son entier ; sortie
  SSH : une lecture bloquée n'attend plus indéfiniment.
- **Corrections (audit de fonctionnement)** : dans un scénario, le champ **Titre** de « Dire » et « Lire un son »
  réapparaît (choix de la sortie, comme le promet la documentation) ; quand le profil de secours parle, les commandes
  « Dernière URL », « Dernier fichier » et « Dernière transcription » du profil demandé suivent ; une clé refusée ou un
  serveur injoignable en lecture au fil de l'eau passe tout de suite au secours ; les pannes de sortie (commande
  Jeedom, SSH, haut-parleur de la box, AIA Voix) et un texte vide apparaissent dans « Dernière erreur » ; un profil
  supprimé n'est plus gardé comme profil par défaut ou de secours ; une comparaison (« <18 °C ») n'est plus avalée
  par la voix ; la sortie AIA Voix n'est plus perdue à l'enregistrement quand AI Assistant est désactivé ; le
  préréglage « Autre serveur » ne décoche plus la voix.
- **Fiabilité** : deux demandes simultanées du même texte ne paient le son qu'une fois ; un son coupé (serveur
  Wyoming arrêté en route) ou vide n'est plus gardé dans le cache ; une carte son absente ou occupée est signalée et
  ne bloque plus la lecture sur la box ; machine SSH éteinte : échec en 5 s ; cache purgé aussi en journée quand il
  dépasse sa taille ; changer la voix du profil par défaut vide le cache du moteur TTS de Jeedom.
- **Santé** : taille du cache dépassée, extension ssh2, ai_proxy, 9Router, AI Assistant, clé obligatoire absente,
  profil par défaut ou de secours introuvable ; « Rafraîchir » met aussi à jour les profils.

### 02/12/2026

- **Correction** : une longue voix au fil de l'eau d'ai_proxy (ou d'un autre serveur compatible OpenAI) annonce sa
  vraie durée : un téléphone ou une enceinte pouvait afficher quelques secondes pour une réponse de 24 s.
- **Amélioration** : sur la page du profil, Groq et OpenRouter signalent qu'une clé est obligatoire (« Aucune » en
  rouge au lieu de « pas nécessaire »).
- **Corrections** : plafond du jour atteint pendant une voix au fil de l'eau : l'erreur n'est plus notée deux fois ;
  la reformulation avec l'IA refuse une réponse anormalement longue.

### 01/12/2026

- **Corrections** : deux lecteurs qui ouvrent en même temps la même voix au fil de l'eau ne la font plus fabriquer (et
  compter) deux fois ; choisir le préréglage ai_proxy ne bloque plus l'enregistrement du profil ; un profil Groq
  (écoute seule) ne se croit plus capable de parler ; « Active les sous-titres » ou « Bye bye » ne sont plus effacés
  de l'écoute ; une transcription mal encodée n'est plus perdue ; le plafond de 5 000 caractères s'applique aussi à
  « Dire » phrase par phrase sur la box.
- **Sécurité** : la clé d'ai_proxy, de 9router ou d'OpenAI n'est plus envoyée à une autre adresse saisie dans le
  profil ; voix au fil de l'eau d'un serveur compatible OpenAI bornée en taille et en durée, sans nouvel essai sur un
  refus ; flux coupé dès qu'une réponse est invalide ; son copié par SSH lisible par le seul compte distant.

### 29/11/2026

- **Changement** : l'identifiant technique du plugin devient `voiceengine` (sans « _ », règle du Market Jeedom). Les
  profils, commandes et réglages d'une version précédente sont repris automatiquement ; seuls les scénarios ou scripts
  qui appelaient le plugin par son ancien nom sont à adapter.
- **Amélioration** : nouvelle icône.
- **Sécurité** : « Lire un son » sur le haut-parleur de la box télécharge d'abord le son et refuse les adresses qui
  redirigent ailleurs (elles contournaient la liste des adresses autorisées) ; avec une clé SSH, la phrase de passe
  n'est plus jamais envoyée à la machine distante ; messages d'erreur toujours affichés comme du texte.
- **Corrections** : une voix au fil de l'eau passe au profil de secours quand le plafond du jour est atteint (au lieu
  d'une erreur), et un 2e lecteur reçoit bien ce son ; un texte mal encodé n'est plus confondu avec un autre dans le
  cache ; un enregistrement WAV à l'en-tête faux ne bloque plus l'écoute Wyoming ; un serveur qui envoie sans fin est
  coupé ; « Lire un son » garde le vrai format des fichiers m4a, opus, webm et aac.
- **Amélioration** : l'écoute ignore mieux les mots inventés sur un bruit ou un silence (« you », « Спасибо. », un texte
  dans un autre alphabet que la langue attendue) : un carillon avant une question ne s'ajoute plus au message dicté.
- **Amélioration** : le préréglage 9router propose aussi l'écoute (`groq/whisper-large-v3-turbo`) : 9router la relaie à
  Groq, qu'il faut avoir connecté dans le dashboard 9router (*Media Providers* → *Speech To Text*).
- **Amélioration** : la voix au fil de l'eau d'un profil compatible OpenAI (9router, Edge…) démarre plus vite sur un
  long texte : premier son en 0,3–0,45 s au lieu de 2,4 s pour 1 500 caractères (texte envoyé par groupes de phrases).

### 28/11/2026

- **Nouveautés** : nouveau fournisseur **Wyoming** (Piper, Whisper… sur votre réseau, sans cloud) ; voix **Gemini**
  bien plus rapide (premier son en moins d'une seconde, son entier en 1,5 s au lieu de 6 s) ; son au fil de l'eau
  aussi pour Mistral ; case **Reformuler avec l'IA** (texte réécrit pour l'oral par ai_proxy) ; bouton **Cloner** pour
  créer une voix à partir d'un enregistrement (ElevenLabs, Cartesia, Mistral).
- **Amélioration** : les tableaux et les puces sont mieux lus à voix haute.
- **Nouveauté** : nouvelle sortie **Appareil AIA Voix** : « Dire » fait annoncer le texte par un téléphone ou une
  tablette appairé dans AI Assistant. AI Assistant peut aussi utiliser les profils de Voice Engine pour sa voix et son
  écoute.
- **Sécurité** : le texte lu et les messages d'erreur ne peuvent plus contenir de HTML (il s'affichait tel quel dans les
  widgets) ; liens vers les sons valables sept jours au plus ; « Lire un son » peut être limité à certaines machines
  (configuration du plugin) ; le diagnostic envoyé au forum ne contient plus l'adresse de la box.
- **Corrections** : vider le cache ne coupe plus un son en cours de lecture au fil de l'eau ; le plafond de caractères
  par jour est respecté même quand plusieurs voix sont fabriquées en même temps ; un serveur vocal qui répond sans fin
  ne bloque plus la box.
- **Nouveauté** : tuile **Depuis AI Assistant** pour créer en un clic les profils de voix et d'écoute qui reprennent
  les réglages d'AI Assistant.

### 27/11/2026

- **Nouveautés** : « Charger les voix » fonctionne aussi pour 9router (voix Edge), ai_proxy (voix Marie) et OpenAI ;
  choix de la carte son de la box ; lecture **phrase par phrase** sur la box (un long texte commence plus tôt) ;
  **son au fil de l'eau** vers un autre plugin (Chromecast, Sonos…) ; nouvelle sortie **haut-parleur d'une autre
  machine (SSH)** ; **écoute avec Gemini**.
- **Corrections** : fin des sons courts plus propre sur la box ; message clair quand un fournisseur n'a plus de
  crédit (au lieu de « clé refusée ») ; écoute OpenAI passée au modèle qui remplace ceux arrêtés en février 2027.
- **Nouveautés et corrections** : bouton « Importer depuis AI Assistant » dans la configuration, qui reprend les clés
  des fournisseurs (les clés déjà saisies sont gardées) ; le préréglage ai_proxy trouve tout seul l'adresse et la clé
  d'ai_proxy, et sait maintenant parler en plus d'écouter (voix Mistral, avec ai_proxy à jour).
- **Correction** : le préréglage 9router reprend tout seul la clé du plugin 9Router ; sans elle, les dernières
  versions de 9router refusaient la voix.

## 0.1.0 (2026-11-26)

- **Première version** : un équipement par voix ou par écoute, avec le fournisseur de votre choix : 9router et ai_proxy
  (sur la box), OpenAI, Groq, OpenRouter, ElevenLabs, Mistral Voxtral, Gemini, Cartesia ou Google Translate (gratuit).
- **Commandes pour vos scénarios** : Dire, Créer le fichier, Lire un son, Transcrire.
- **Où va le son** : haut-parleur de la box, ou un autre plugin qui joue un lien (Chromecast, Sonos, satellite vocal…).
  Les liens vers les sons sont protégés et valables une heure.
- **Moins de frais** : une même phrase avec la même voix n'est fabriquée (et facturée) qu'une fois ; plafond de
  caractères par jour ; profil de secours si un fournisseur ne répond pas.
- **Voix de tout Jeedom** : le plugin peut remplacer le moteur TTS de Jeedom.
- Fenêtres **Tester** (écouter une voix, essayer l'écoute) et **Santé**.
- Interface traduite en anglais.
