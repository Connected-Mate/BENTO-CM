---
title: "Vigie"
url: https://connectedmate.com/fr/apps/vigie/
lang: fr
---

MCP · Node.js · Open source

# Vigie

Votre agent de code vérifie les failles connues avant d'installer une brique, à chaque fois, dans plusieurs bases publiques.

[Visiter le site](https://connected-mate.github.io/vigie/) [Voir sur GitHub](https://github.com/Connected-Mate/vigie)

## Comment ça marche

### Les étapes, dans l'ordre

- On copie un prompt
- L'agent installe
- Il vérifie avant d'installer

Une vigie, c'est le guetteur qui surveille la forêt depuis sa tour et signale le départ de feu tant qu'il est petit. Vigie fait la même chose pour les briques sur lesquelles votre projet est construit : votre agent de code lui donne les noms et les versions, elle recoupe quatre bases publiques de failles — OSV.dev, CISA KEV, EPSS et le CERT-FR — plus deps.dev pour les signaux précoces, et rend une seule réponse classée par urgence : ce qui ne va pas, à quel point c'est pressé, et vers quelle version passer. La version conseillée est elle-même vérifiée avant d'être conseillée.

Trois usages, un seul moteur. Des outils pour l'agent (MCP), pour vérifier des versions précises, un projet entier ou des technologies par mot-clé. Un crochet, parce qu'une consigne s'oublie et pas un crochet : avant une commande qui installe ou lance une brique, la commande est bloquée si la brique a une faille connue de priorité haute ou si elle est malveillante, et l'agent reçoit le rapport et la correction; après chaque installation, le projet est revérifié. Et une commande, vigie check, pour vous et pour votre intégration continue.

L'installation tient en un prompt copié dans Claude Code, Codex, Cursor, Gemini CLI, Copilot ou Windsurf, depuis le dossier de votre projet : l'agent installe Vigie par-dessus, sans toucher à votre code, puis vous montre le rapport de votre propre projet. Sans compte, sans clé, et sans aucune dépendance : du Node.js simple (18 et plus), assez petit pour être lu avant de lui faire confiance.

Elle dit franchement ses limites. Seules les failles publiques des briques publiées sont couvertes : pas les erreurs de votre propre code, pas les mauvais réglages, pas les failles encore inconnues. « Rien de connu aujourd'hui » ne veut pas dire « sûr ». Quand une base ne répond pas, Vigie la nomme et ne conclut jamais « tout va bien ». Ce qui sort de votre machine : les noms et les versions des briques, jamais votre code. Gratuit, sous licence MIT; testé sur macOS avec Node 22.

Conçu par Connected Mate, à Paris. Open source sur GitHub.

[Voir sur GitHub](https://github.com/Connected-Mate/vigie)

## Nos autres apps

macOS · Windows · Linux

### GPT Image Studio

Un studio d'images qui tourne sur ton ordinateur et dessine avec GPT Image, sur ton abonnement ChatGPT, sans clé d'API.

Web

### Vitrine

Une capture d'écran déposée devient un visuel prêt à publier, au bon format pour X, LinkedIn, Instagram ou Product Hunt, sans rien quitter du navigateur.

macOS

### Hex by Alex

Ma version de Hex, l'app de dictée open source d'Anomaly : on maintient ⌥, on parle, le texte s'écrit. Un fork non officiel, gratuit.

MCP · macOS

### iMessage Connector

Votre agent de code vous écrit quand le travail est fini, et vous lui répondez depuis votre iPhone, sous des règles qu'il ne peut pas assouplir.

macOS

### Builder Nutch

Plusieurs comptes Claude Code, Codex et Kimi Code sur un seul Mac, et le bon choisi en un clic — ou selon le quota qu'il vous reste.

macOS

### Balaye

On balaye son Mac un fichier à la fois. Un fichier, une carte, son vrai aperçu — à gauche la corbeille, à droite on garde.

Web · iOS

### Annotate Kit

On pointe le pixel, l'agent reçoit le changement. Une idée, deux produits : le web et iOS.

macOS

### Better Dictate

Dictée vocale native pour Mac, propulsée par Whisper. Transcription privée, précise et ultra-rapide — 100 % hors ligne.

iOS

### Dys Keyboard

Le clavier qu'on aurait tous dû avoir. Touches plus grandes, code couleur qui guide l'œil et soulage la mémoire.

iOS · Apple Watch

### NoteTaker AI

Enregistre, transcrit et analyse vos conversations. 100 % privé.

iOS · Apple Watch

### Pock

Votre patrimoine, en un coup d'œil. Comptes bancaires, investissements, crypto et immobilier dans une app élégante et 100 % privée.

MCP · macOS

### SpecDrive

Le développement piloté par la spec, mais imposé : specs, scénarios, tâches à preuve et revue indépendante.

[Nos apps](https://connectedmate.com/fr/apps/)

On en parle ?

## Dites-nous ce que vous avez en tête.

WhatsApp pour aller vite, e-mail si vous préférez écrire long. Dans les deux cas, c'est nous qui répondons.

[Écrire sur WhatsApp](https://wa.me/alexandre.cormeraie?text=Bonjour%20Alexandre%2C%20je%20viens%20de%20connectedmate.com%20et%20j'aimerais%20%C3%A9changer%20avec%20vous.) [ou par e-mail](mailto:alex.connectedmate@gmail.com?subject=Connected%20Mate)

réponse sous 24 h.
