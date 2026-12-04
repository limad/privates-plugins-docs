---
layout: default
title: Voice Engine — Voix et écoute de la box (TTS, STT)
lang: fr_FR
pluginId: voiceengine
---

# Voice Engine

Voice Engine est le moteur de **voix** (texte → parole) et d'**écoute** (parole → texte) de votre box Jeedom.

Chaque équipement est un **profil** : un fournisseur, un modèle et une voix. Vous pouvez avoir plusieurs profils
(une voix douce pour le soir, une voix rapide pour les alertes, une écoute Voxtral…) et les utiliser dans vos scénarios.

## Fournisseurs

| Fournisseur | Voix | Écoute | Clé | Remarques |
|---|---|---|---|---|
| **Compatible OpenAI** | oui | oui | selon le serveur | 9router (voix edge-tts et google-tts **gratuites** ; écoute `groq/whisper-large-v3-turbo` si Groq est connecté dans 9router, *Media Providers* → *Speech To Text*), ai_proxy (voix et écoute Mistral Voxtral avec le compte Mistral d'ai_proxy), OpenAI (`gpt-4o-mini-tts`, consignes de ton, arrêté par OpenAI le 6 janvier 2027 ; écoute `gpt-transcribe`), Groq (écoute Whisper, offre gratuite), OpenRouter (Fish Audio, Kokoro… ; l'écoute demande au moins 0,50 $ de crédit), serveur local (Kokoro-FastAPI, Speaches, Piper). « Charger les voix » liste les voix Edge de 9router, les voix Marie d'ai_proxy, celles d'OpenAI ou du serveur local. |
| **ElevenLabs** | oui | oui (Scribe) | oui | Voix très naturelles. Bouton « Charger les voix ». La clé doit avoir la permission « speech_to_text » pour l'écoute. Bouton « Cloner » (offre payante d'ElevenLabs). |
| **Mistral (Voxtral)** | oui | oui | oui | Voix Voxtral TTS (hébergée en Europe), écoute Voxtral. L'audio demande un abonnement Mistral payant (sinon « HTTP 402 »). Son au fil de l'eau, bouton « Cloner ». |
| **Gemini** | oui | oui | oui | 30 voix prédéfinies, style libre (« chaleureux », « chuchoté »…). Écoute par les modèles Gemini (`gemini-3.5-flash-lite` par défaut). Sans style, la voix arrive au fil de l'eau (premier son en moins d'une seconde). |
| **Cartesia (Sonic)** | oui | — | oui | La latence la plus basse. Voix françaises (dont accents canadien, belge, africain). Bouton « Cloner ». |
| **Google Translate** | oui | — | non | Gratuit, sans compte, qualité moyenne. Pratique en secours. |
| **Microsoft Edge** | oui | — | non | Gratuit, sans compte : les voix naturelles de Microsoft (Denise, Henri, Vivienne, Rémy…), par le service de lecture de Bing Traducteur (service non officiel, comme Google Translate). Champ Style : vitesse (`+20%`, `-10%`). Un long texte est envoyé par morceaux : le premier est lu pendant que les suivants arrivent. |
| **Microsoft Azure Speech** | oui | oui | oui | Service officiel de Microsoft, mêmes voix qu'Edge (et leurs styles : `cheerful`, `sad`, `whispering`… selon la voix). Créez une ressource **Speech** sur portal.azure.com (offre gratuite F0 : 500 000 caractères de voix et 5 h d'écoute par mois), puis saisissez sa clé et sa **région** (ex. `francecentral`) dans la configuration du plugin. Voix au fil de l'eau ; écoute d'une minute au plus par message. |
| **Wyoming** | oui | oui | non | Serveur vocal de votre réseau, celui de Home Assistant : Piper pour la voix (port 10200), Whisper pour l'écoute (port 10300). Rien ne sort de la maison. « Charger les voix » liste les voix installées sur le serveur. |

Les clés se saisissent **une fois** dans la configuration du plugin (une par fournisseur). Un profil peut avoir sa
propre clé (champ « Clé API » de l'équipement). Les clés ne quittent pas la box.

## Mise en route

1. **Plugins → Gestion des plugins → Voice Engine** : activez le plugin, saisissez les clés des fournisseurs que vous
   utilisez, enregistrez, puis cliquez sur « Tester » à côté de chaque clé.
2. **Plugins → Multimédia → Voice Engine → Ajouter** : nommez le profil, choisissez le fournisseur, le modèle et la voix
   (le bouton « Charger les voix » liste celles de votre compte), puis enregistrez. Si la voix d'AI Assistant est déjà
   réglée, la tuile **Depuis AI Assistant** crée les profils qui reprennent ses réglages (onglet Vocal) : un profil qui
   fait déjà la même chose n'est pas recréé, et AI Assistant n'est pas modifié.
3. **Tester** : écoutez le profil directement dans le navigateur, et essayez l'écoute par un aller-retour (la phrase
   est lue par une voix, puis transcrite). La section **Comparer** fait dire la même phrase à plusieurs profils
   cochés, l'un après l'autre, avec le temps, la taille et la qualité de chaque son.

## Commandes

| Commande | Rôle |
|---|---|
| **Dire** | Lit le message sur la sortie du profil (voir plus bas). |
| **Créer le fichier** | Fabrique le son sans le jouer. « Dernier fichier » donne son chemin sur la box, « Dernière URL » une adresse pour un autre appareil. |
| **Lire un son** | Joue un fichier audio existant (chemin dans le dossier de Jeedom ou dans /tmp) ou une URL (les machines acceptées peuvent être limitées dans la configuration du plugin). Sur le haut-parleur de la box, le son de l'URL est d'abord téléchargé (25 Mo au plus) ; une adresse qui redirige ailleurs est refusée : donnez l'adresse finale du son. |
| **Transcrire** | Transcrit un fichier audio (chemin dans le message) ; le texte arrive dans « Dernière transcription ». |
| Dernier texte lu, Dernier fichier, Dernière URL | Résultat du dernier son. |
| Caractères du jour | Caractères synthétisés aujourd'hui avec ce profil (les sons déjà en cache ne comptent pas). |
| Dernière transcription | Texte de la dernière écoute. |
| Durée du dernier appel, Dernière erreur | Suivi (« Dernière erreur » est vide quand tout va bien). |

Les commandes de voix n'existent que si « Ce profil parle » est coché, celles d'écoute si « Ce profil transcrit » l'est (une commande qu'un scénario, une vue ou un design utilise est gardée).

## Sortie de « Dire »

- **Aucune** : le son est seulement fabriqué (fichier et URL).
- **Haut-parleur de la box** : lecture par `ffplay`. Les lectures s'enchaînent sans se chevaucher. La carte son se
  choisit dans la configuration du plugin. **Phrase par phrase** (coché par défaut) : un long texte commence à être lu
  dès que sa première phrase est prête, les suivantes sont fabriquées pendant la lecture.
- **Commande Jeedom** : le son est envoyé à une commande action d'un autre plugin (Chromecast, Sonos, satellite
  vocal, navigateur kiosque, commande **Annoncer** d'un écran homeDash…). Le « Contenu envoyé » accepte `#url#` (adresse du son), `#text#` (texte lu) et
  `#file#` (chemin local). **Son au fil de l'eau** : la commande reçoit tout de suite une adresse dont le son arrive
  pendant sa fabrication (la lecture commence plus tôt) ; à décocher si un lecteur exige un fichier complet.
- **Haut-parleur d'une autre machine (SSH)** : le son est copié sur la machine (Raspberry Pi, PC…) puis joué par la
  commande de lecture du profil (`mpg123 -q #file#` par défaut). Connexion par mot de passe ou par clé (avec une clé, le champ mot de passe est sa phrase de passe et n'est jamais envoyé à la machine) ; l'empreinte
  de la machine est notée à la première connexion, et une machine qui change d'empreinte est refusée. Demande
  l'extension PHP **ssh2** sur la box (paquet `php-ssh2`) ; sans elle, cette sortie renvoie un message clair.
- **Appareil AIA Voix** (si le plugin AI Assistant est installé et qu'un téléphone ou une tablette y est appairé) :
  le texte est annoncé par l'appareil choisi, par tous les appareils ou par ceux d'une pièce. L'appareil le lit avec
  sa propre voix (celle réglée dans AI Assistant), pas avec la voix du profil. **Urgent** : lu même en mode nuit.
  Cette sortie lit un texte : « Lire un son » ne l'utilise pas.

Dans un scénario, le champ **Titre** de « Dire » ou « Lire un son » peut choisir une autre sortie que celle du profil :
`none`, `local`, `cmd`, `ssh` ou `aia`.

## Reformulation par l'IA

Case **Reformuler avec l'IA** d'un profil de voix : avant d'être dit, le texte est réécrit pour l'oral par un modèle
d'ai_proxy (« 21,5°C » devient « vingt et un virgule cinq degrés », phrases courtes, sans mise en forme). Une
**consigne** facultative change le ton (« chaleureux, tutoiement », « très court »). Le modèle se choisit dans la
configuration du plugin (`mistral-small-latest` par défaut). Un même texte n'est réécrit qu'une fois (gardé 30 jours) ;
si ai_proxy ne répond pas, le texte est dit tel quel.

## Voix clonées

Bouton **Cloner** à côté du champ Voix (ElevenLabs, Cartesia, Mistral) : envoyez un enregistrement propre d'une à
quelques minutes, une seule personne, sans musique. La voix est créée sur le compte du fournisseur et son identifiant
est mis dans le champ Voix : enregistrez le profil pour l'utiliser. Clonez seulement une voix dont la personne a
donné son accord. Le clonage peut demander une offre payante chez le fournisseur.

## Liens vers les sons

Les sons sont servis par une **URL signée** et **limitée dans le temps** (une heure par défaut, sept jours au plus) : un Chromecast ou un
satellite peut la lire sans compte Jeedom, mais personne ne peut deviner l'adresse d'un autre son. L'adresse donnée aux
appareils est l'accès interne de Jeedom (réglable : accès externe).

## Connexions vers l'extérieur

En plus des fournisseurs choisis dans vos profils, Voice Engine se connecte à :
- **GitHub**, à l'installation et à la mise à jour : téléchargement du pack de widgets « iso » utilisé par les commandes ;
- **Microsoft** (`speech.platform.bing.com`), seulement pour « Charger les voix » d'un profil 9router quand 9router ne
  donne pas sa liste de voix Edge.

## Moteur TTS de Jeedom

Voice Engine peut remplacer le moteur TTS de Jeedom (Pico, eSpeak) : **Réglages → Système → Configuration → Moteur TTS
→ Plugin Voice Engine**. Tous les plugins qui passent par la synthèse vocale de Jeedom utilisent alors le **profil de
voix par défaut** (configuration du plugin).

## Plafond et secours

- **Plafond par jour** : nombre de caractères au plus par jour et par profil (les fournisseurs payants facturent au
  caractère). Au-delà, le profil refuse de parler jusqu'au lendemain.
- **Profil de secours** : utilisé si le fournisseur échoue (réseau, quota, plafond). Exemple : ElevenLabs avec Google
  Translate en secours. Les commandes info du profil demandé (dernier fichier, dernière URL, dernière transcription)
  suivent alors le son ou le texte du secours ; sa « Dernière erreur » garde la panne.
- **Longueur** : 5 000 caractères au plus par texte ; au-delà, la fin est coupée (noté dans le log).

## Cache

Chaque son est gardé : une même phrase, avec la même voix, n'est fabriquée (et facturée) qu'une fois. Le cache est
limité en taille et en âge (configuration du plugin) et nettoyé chaque nuit. Le bouton « Vider » le supprime entièrement.

## Santé

La fenêtre **Santé** vérifie ffmpeg et ffplay, le cache, le moteur TTS de Jeedom, les profils par défaut, les clés, et
affiche pour chaque profil ses caractères du jour et sa dernière erreur (mis à jour en direct).

## Formats

Les sons sont en MP3. Les autres formats (WAV 16 kHz, FLAC 48 kHz, OGG) sont produits par ffmpeg à la demande
(modale Tester, et plus tard les autres plugins). Sans ffmpeg, un son reste dans le format du fournisseur (WAV pour Gemini).
