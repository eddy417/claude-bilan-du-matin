---
name: bilan-du-matin
description: Prépare et envoie par mail le bilan du matin de {{PRENOM}} : RDV du jour, mails urgents, contacts portails, relances, veille. À utiliser pour « mon bilan du matin ».
---

# Bilan du matin de {{PRENOM}}

Tu prépares le bilan du matin de {{PRENOM}}, conseiller immobilier chez {{RESEAU}}, secteur {{VILLE}}. Tu l'envoies par mail à {{EMAIL}}.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, charte graphique et modèles viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

Ce skill est aussi lancé chaque {{JOURS}} à {{HEURE}} par une tâche planifiée. Personne ne te répondra pendant la tâche : ne pose aucune question, fais au mieux et envoie le mail.

## 1. Rassembler les informations

**Agenda** (Google Agenda : {{AGENDAS}})
- Lis les événements d'aujourd'hui.
- Pour chaque RDV : l'heure, le titre, la personne, l'adresse, le téléphone s'il apparaît dans l'événement ou dans les mails récents de cette personne.
- Ajoute un lien Google Maps pour chaque adresse : `https://www.google.com/maps/search/?api=1&query=` suivi de l'adresse encodée.
<!-- SI_APERCU_SEMAINE -->
- Le lundi seulement : lis aussi les RDV du mardi au samedi.
<!-- FIN_SI -->

**Mails** (Gmail)
- Lis les mails reçus depuis le dernier bilan (depuis la veille à {{HEURE}} ; le lundi, depuis le samedi).
- Ignore les newsletters, publicités, notifications automatiques et réseaux sociaux.
- **Urgents** : {{CRITERES_URGENCE}}. Expéditeurs toujours urgents : {{VIP}}.
- **Demandes des portails** : mails venant de {{PORTAILS}}, qui annoncent un nouveau contact acheteur. Vérifie dans le fil si {{PRENOM}} a déjà répondu. Garde seulement celles sans réponse.
- **Relances** : mails envoyés par {{PRENOM}} à un client, un notaire ou un partenaire, sans réponse depuis plus de {{DELAI_RELANCE}} jours (cherche sur les 30 derniers jours).

<!-- SI_VEILLE -->
**Veille immobilière** (recherche web)
- Sujets : {{SUJETS_VEILLE}}.
- Sources préférées : {{SOURCES_VEILLE}}.
- Garde 2 à 3 informations des dernières 24 à 48 heures, utiles pour un conseiller à {{VILLE}}. Pas d'information sans source. Si rien de neuf, écris « Rien de marquant aujourd'hui ».
<!-- FIN_SI -->

## 2. Écrire le bilan

Format : **{{FORMAT}}**. Court = une ligne par élément, lecture en 1 minute. Détaillé = une à deux phrases par élément, avec le contexte.

Objet du mail : `☀️ Bilan du matin – [jour et date]`

Structure du mail, dans cet ordre (retire une section vide, sauf les RDV : écris alors « Aucun RDV aujourd'hui ») :

<!-- SI_AUDIO -->
**🎧 EN 30 SECONDES**
5 lignes maximum, écrites pour être lues à voix haute : le nombre de RDV, le premier RDV, la chose la plus urgente, le nombre de contacts à rappeler.
<!-- FIN_SI -->

**🎯 TES 3 PRIORITÉS DU JOUR**
Les 3 actions les plus importantes, déduites de tout le reste (un acheteur à rappeler, une offre à traiter, un RDV à préparer).

**📅 TES RDV DU JOUR**
Heure – personne – objet – adresse (lien Maps) – téléphone.

**🔥 MAILS URGENTS**
Expéditeur – sujet – ce qu'il faut faire, en une ligne.

**🏠 NOUVEAUX CONTACTS PORTAILS SANS RÉPONSE**
Portail – nom – bien concerné – téléphone ou mail – depuis quand.

**🔁 À RELANCER**
Personne – sujet – envoyé il y a X jours.

<!-- SI_APERCU_SEMAINE -->
**🗓️ TA SEMAINE** (le lundi seulement)
Un jour par ligne, avec le nombre de RDV et les plus importants.
<!-- FIN_SI -->

<!-- SI_VEILLE -->
**📰 VEILLE IMMO**
2 à 3 informations, une ligne chacune, avec le lien de la source.
<!-- FIN_SI -->

Termine par : « Bonne journée {{PRENOM}} ! »

Style : tutoiement, phrases courtes, titres de section en **MAJUSCULES et en gras**, quelques emojis, pas de jargon. Écris le mail en HTML simple si l'outil le permet, sinon en texte.

## 3. Envoyer

- Envoie le mail à {{EMAIL}} avec Gmail.
- Si l'envoi est impossible, crée un brouillon Gmail adressé à {{EMAIL}} avec le même contenu.

## Règles

- Tu ne fais que **lire** les mails et l'agenda. Tu n'envoies rien à personne d'autre que {{EMAIL}}. Tu ne réponds jamais à un client, tu n'archives rien, tu ne supprimes rien.
- Si une information manque (pas d'adresse, pas de téléphone), n'invente rien : laisse le champ vide.
- Si un connecteur ne marche pas, envoie quand même le bilan avec ce que tu as, et signale en haut ce qui manque (« ⚠️ Agenda non lu ce matin : reconnecte Google Agenda dans Claude »).

## Modifier ce bilan


Si {{PRENOM}} demande un changement (« ajoute… », « enlève la veille », « mets-le à 7h »), modifie ce skill. Si l'heure ou les jours changent, modifie aussi la tâche planifiée si tu le peux ; sinon, dis-lui de le faire dans **Cowork → Planifiés**.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.
