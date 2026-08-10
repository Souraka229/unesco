# Projet UNESCO Youth Hackathon 2026 — Définition finale & Roadmap (v2)
*Document de synthèse : combine l'analyse tactique initiale, la stratégie gagnante (`strategie-gagnante-unesco-2026.md`), et le contenu des 7 sessions de mentoring (`July 1/2 - *.md`)*
*v2 remplace l'idée "FrictIA" (extension navigateur) par "Vrai ou IA ?" (jeu collectif + volet digital), suite à critique stratégique.*

---

## ⚠️ Calendrier

**Aujourd'hui : 7 août 2026. Deadline : 16 août 2026, 23:59 heure de Paris.**
➡️ **10 jours calendaires restants, deadline incluse.** Le plan ci-dessous est calé dessus.

---

## 1. Pourquoi on a abandonné "FrictIA" (résumé de la critique)

L'idée initiale (extension Chrome de friction sur ChatGPT) avait un bon insight de fond mais cumulait des faiblesses stratégiques :
- **Format saturé** : "app/extension numérique" est la catégorie la plus commune, pas la plus gagnante (le jeu a la probabilité de succès la plus élevée dans l'historique des gagnants).
- **Public non marginalisé** : "étudiants avec ChatGPT et Chrome" est un public privilégié, à l'opposé du pattern des 4 gagnants 2025 (populations spécifiques/exclues).
- **Contradiction avec les priorités UNESCO** : nécessite ordinateur + connexion stable, alors que l'UNESCO valorise explicitement le low-tech/accessible.
- **Outil solo** vs récit collectif attendu par "Play Your Part".
- **Risque CGU** : script injecté sur l'interface ChatGPT = fragilité technique et de conformité.

L'insight conservé : **interrompre le réflexe de confiance au moment exact où il se forme** — ce mécanisme survit, mais en volet digital secondaire, pas en cœur du projet.

---

## 2. L'idée finale : **"Vrai ou IA ?"**

### En une phrase
> Un jeu collectif (cartes/quiz) animé en présentiel, où les joueurs votent si une affirmation est **Vraie**, **générée par IA (hallucination)** ou **Manipulée (désinformation)** — puis découvrent en direct la méthode pour la vérifier eux-mêmes. Prolongé par une mini-page web pour rejouer seul chez soi.

### Le mécanisme
1. Le "Maître du Jeu" (un membre de l'équipe, avec un script préparé — ou la page web en solo) énonce une affirmation courte issue d'un deck de 15-20 cartes.
   *Ex. : "Selon une étude, boire du café réduit le stress de 40%."*
2. Les joueurs votent : **Vrai** / **IA (halluciné)** / **Manipulé (désinfo)** — reprend explicitement le triptyque des mentors (misinformation / hallucination / disinformation, cf. slide *July 1 - Lizette Feris.md*).
3. Révélation + **méthode de vérification concrète** utilisée (source primaire, reverse image search, recoupement — repris des conseils d'Elizabeth Sherr).
4. Points/cartes à collecter par bonne réponse ET par bonne justification (pas juste deviner au hasard).
5. **Volet digital bonus** : une page web simple (mobile-friendly, sans app à installer) reproduisant le même quiz pour jouer seul ou en asynchrone — c'est le "prototype fonctionnel" livré techniquement, sans dépendance risquée (pas d'API tierce complexe).

### Scope du prototype livré (honnête et réaliste pour 2 non-codeurs)
- **Noyau garanti** : le jeu physique/animé (cartes + script), zéro risque technique, testable dès maintenant.
- **Prototype digital** : une page web statique interactive (HTML/JS), construite pas à pas avec Claude Code, hébergée gratuitement — pas de backend, pas d'API externe fragile.
- **Vision V2** (à écrire dans le document, pas à construire) : bot WhatsApp/SMS pour une diffusion plus large sans besoin d'ordinateur, extension du deck à d'autres thèmes (santé, élections locales).

### Public cible
**Lycéens/étudiants d'un groupe réel et testable par l'équipe** (classe, lycée, groupe d'amis) — assez précis pour être crédible, assez proche de votre réseau pour permettre un vrai test terrain filmé (conseil de Dun Abiera : "parlez d'un problème que vous vivez, pas d'une généralité mondiale").

### Track officiel
**AI and MIL** (principal) + **MIL Education** (secondaire, format pédagogique/atelier).

### Tagline
> **"Vrai ou IA ? — Le jeu qui vous fait douter avant que l'IA ne vous fasse croire."**

---

## 2bis. Les 4 super-pouvoirs (ce qui rend l'idée imbattable)

Quatre ajouts, quasi gratuits en développement, qui transforment une bonne idée en idée mémorable :

### 🎯 1. La preuve mesurable — sondage avant/après
Avant la partie : *"Sur 5, à quel point fais-tu confiance à ce que dit une IA ?"* (main levée, 5 secondes). Après la partie : même question, même méthode.
**Pourquoi c'est fort :** donne un vrai chiffre d'impact mesuré ("confiance moyenne passée de 4,2/5 à 2,6/5") — la plupart des projets de hackathon ne peuvent que *prétendre* avoir un impact, vous le **prouvez avec vos propres données de test terrain**. Coût : zéro.

### 🎯 2. Le moment de vérité en direct — carte générée sous les yeux du public
En fin de session (ou pendant la vidéo), arrêter d'utiliser les cartes préparées : ouvrir un chatbot en direct, poser une question piège devant le groupe/jury, jouer la manche avec la vraie réponse en train de se générer sous leurs yeux.
**Pourquoi c'est fort :** tue instantanément le doute "c'est mis en scène ?". Preuve la plus forte possible, filmée en une seule prise, sans montage.

### 🎯 3. Le lien qui se propage tout seul
La page web génère un **lien de défi personnalisé** en fin de partie : *"J'ai eu 14/18. Bats-moi 👉 [lien]"*, partageable directement sur WhatsApp/Instagram.
**Pourquoi c'est fort :** répond à la variable **S (Scalabilité)** de façon concrète et intégrée au produit, pas comme une promesse théorique en V2.

### 🎯 4. La punchline et l'ouverture de la vidéo
Ouverture de la vidéo de pitch (méthode Dun Abiera — commencer par un moment vécu, pas une statistique) :
> *"On a demandé à ChatGPT une question toute simple. Il a inventé une réponse totalement fausse, avec une confiance absolue. On y a cru pendant 10 minutes. Puis on s'est demandé : combien de fois ça nous arrive sans qu'on s'en rende compte ?"*

| Ajout | Coût de dev | Ce qu'il rapporte |
|---|---|---|
| Sondage avant/après | 0 | Preuve d'impact chiffrée et réelle |
| Carte générée en direct | 0 | Authenticité irréfutable, moment mémorable |
| Lien de défi partageable | Faible (une fonction JS en plus sur la page web déjà prévue) | Scalabilité réelle, pas théorique |
| Punchline + ouverture vidéo | 0 | Un pitch qui marque |

---

## 3. Alignement avec les mentors (preuve d'écoute active pour le jury)

| Mentor / source | Recommandation | Où c'est intégré |
|---|---|---|
| **Jenna Khanna** (Common Sense Media) | *"Can you build a 'gut check' that works faster than a lie spreads?"* — Detection Problem posé aux participants | Objectif central du jeu : réflexe collectif de vérification en temps réel |
| **Elizabeth Sherr** | Méthodes concrètes de vérification (reverse image search, source primaire, recoupement) + format "Real or Fake?" testé en direct | Mécanisme de révélation après chaque manche |
| **Dhanyashri Kamalakannan** (Pranava Institute) | "Pause before trusting", "source trace button" comme pistes de design | Devient le volet digital bonus (page web + vision V2 bot) |
| **Dun Concha Abiera** | Pitch en une phrase, localiser le problème sur son propre terrain | Structure du pitch + choix d'un public réel et testable |
| **Lizette Ferris / DW Akademie** | Cadre AACRA (Access-Analyze-Reflect-Create-Act), personnages Hero/Villain, triptyque misinformation/disinformation/hallucination | Habillage du jeu (catégories de vote, mascotte possible type "Amina/Analyse") |
| **Sherri Hope Culver** | Les jeunes sont influencés par la pop culture et les influenceurs, pas seulement par des faits isolés | Diversifie les cartes du deck (pas que des faits scientifiques — aussi du contenu type réseaux sociaux/influenceurs) |

---

## 4. Vérification contre l'Équation du Gagnant

*(P_gagnant = (T×I) + (F×S) + (A×L) — cf. `strategie-gagnante-unesco-2026.md`)*

| Variable | Évaluation | Commentaire |
|---|---|---|
| **T — Thème** | ✅ Fort | Répond littéralement au défi de Jenna Khanna ; plus participatif que FrictIA ("jeunes qui conçoivent", pas "jeunes qui subissent un outil") |
| **I — Innovation** | ✅ Bon | Hybride jeu/digital ; le mécanisme de friction est conservé en bonus |
| **F — Faisabilité (10 jours, 2 non-codeurs)** | ✅ **Meilleur que FrictIA** | Jeu physique = zéro risque technique ; page web statique = build simple avec Claude Code, pas de DOM scraping fragile ni d'API tierce |
| **S — Scalabilité** | ✅ Fort | Rejouable dans n'importe quelle classe, aucune infra requise |
| **A — Audience** | ✅ Fort (si public précisé dès J1) | Groupe réel et testable, plus précis que "les étudiants" en général |
| **L — Localisation** | ✅ Fort | Affirmations en français, ancrées sur l'actualité locale |

**Conclusion** : cette version coche tous les points faibles identifiés dans FrictIA, sans perdre l'insight de fond.

---

## 5. Rattachement au cadre MIL officiel (AACRA)

- **Analyse** — comparer, détecter le biais, distinguer vrai/IA/manipulé
- **Reflect** — pause consciente avant de croire, débat collectif après chaque révélation
- **Act** — repartir avec une méthode concrète de vérification, pas juste une sensation de méfiance

**Villain combattu** : le **Manipulateur** (Media Creation Zone — "crafts convincing illusions... to shape what you think is true") ET l'**Agitateur** (viralité/émotion) selon les catégories des cartes choisies.

---

## 6. Checklist contre les 5 critères officiels d'évaluation 2026

| Critère officiel | Comment "Vrai ou IA ?" y répond |
|---|---|
| Consistency with the Theme | Répond au défi mentor Jenna Khanna, aligné "Play Your Part" |
| Clarity of Presentation | Pitch en une phrase + structure Dun Abiera |
| Innovation & Creativity | Format hybride jeu/digital, triptyque vrai/hallucination/manipulé |
| Feasibility & Sustainability | Prototype physique garanti + page web sans dépendance fragile ; zéro coût récurrent |
| Impact & Inclusion | Public réel testé, format accessible sans équipement individuel, low-tech par nature |

---

## 7. Roadmap — 10 jours (7 → 16 août 2026)

| Jour | Date | Objectif | Détail |
|---|---|---|---|
| J1 | **Jeu. 7 août (aujourd'hui)** | Trancher tout | Rédiger 15-20 affirmations (vrai/IA/manipulé) avec leur méthode de vérification ; fixer les règles du jeu et le système de points ; choisir le public/groupe test réel ; décider du format digital (page web statique) ; rédiger les 2 questions du sondage avant/après ; préparer 1-2 questions pièges pour la carte générée en direct |
| J2 | Ven. 8 août | Contenu visuel + script | Design des cartes/supports (Canva) ; rédaction complète du script du Maître du Jeu (incluant le moment "carte en direct") ; squelette de la page web avec Claude Code |
| J3-J4 | Sam. 9 – Dim. 10 août | Construction du prototype digital | Page web interactive : question → vote → révélation + méthode de vérification → score → **lien de défi partageable** en fin de partie. Mobile-friendly, pas à pas avec Claude Code |
| J5 | Lun. 11 août | Répétition | Session d'essai complète entre les 2 membres (jeu physique + sondage avant/après + moment carte en direct + page web) ; finitions et corrections |
| J6 | Mar. 12 août | **Test terrain réel** | Vraie session avec le groupe cible (classe, lycée, amis) — **administrer le sondage avant/après**, **filmer** les réactions/débats et le moment "carte générée en direct" : matière brute pour la vidéo de pitch |
| J7 | Mer. 13 août | Document de proposition | Rédaction en **anglais**, structure imposée (voir section 8) ; intégrer les tableaux de justification + les chiffres réels du sondage avant/après |
| J8 | Jeu. 14 août | Montage vidéo de pitch | 3 min max : ouverture avec la punchline/anecdote (20s) → problème (20s) → angle différenciant (20s) → images réelles du test terrain + moment carte en direct + chiffres du sondage (70-90s) → démo page web + lien de défi (20s) → clôture/vision (15-20s) |
| J9 | Ven. 15 août | Relecture & finitions | Vérifier document + vidéo, sous-titres anglais si besoin, cohérence des deux livrables |
| J10 | **Sam. 16 août — deadline 23:59 Paris** | Soumission | Soumettre **bien avant** 23:59 (marge de sécurité, ne pas attendre la dernière heure) |

---

## 8. Structure imposée du document de proposition

D'après le règlement officiel (`UNESCO Presentation - Youth Hackathon 2026 (1).md`), en anglais, PDF ou Word, max 10 MB :

1. **Team members**
2. **Problem statement** — stats Jenna Khanna + le "Detection Problem"
3. **Objectives**
4. **Target audience** — le groupe précis choisi au J1
5. **Prototype or concept** — préciser honnêtement : "jeu physique fonctionnel + prototype web fonctionnel, vision V2 bot documentée"
6. **Sustainability** — pas de coût récurrent, rejouable sans infrastructure
7. **Creativity** — triptyque vrai/IA/manipulé, hybridation jeu+digital
8. **Feasibility** — s'appuyer sur le test terrain réel filmé comme preuve

---

## 9. Ce qu'il ne faut plus jamais écrire dans la proposition
- Ne pas prétendre avoir un bot WhatsApp fonctionnel s'il n'existe pas → dire "**vision V2 documentée**"
- Ne pas dire que le jeu "empêche" de croire une fausse info → dire "**crée une pause collective de vérification**"
- Ne pas inventer de statistiques d'impact → s'appuyer uniquement sur le **retour qualitatif du test terrain réel**

---

## Objectif
L'idée coche désormais tous les critères stratégiques identifiés (thème, faisabilité réaliste, audience précise, alignement mentors, priorités UNESCO). La suite ne dépend plus de l'idée mais de l'exécution des 10 prochains jours : un prototype simple qui marche vraiment, un test terrain réel et filmé, et une présentation nette — exactement le schéma suivi par les 4 gagnants 2025.
