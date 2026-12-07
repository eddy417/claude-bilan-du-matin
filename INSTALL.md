# Installation du Bilan du matin

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer le Bilan du matin depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `bilan-du-matin`, enregistré dans son Claude ;
2. une tâche planifiée qui lui envoie son bilan par mail, à l'heure choisie ;
3. un premier bilan reçu tout de suite, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-bilan-du-matin/main/modele/SKILL.md
- Exemple de bilan : https://raw.githubusercontent.com/eddy417/claude-bilan-du-matin/main/modele/exemple-bilan.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, charte, logo, portails, courtier, horaires, modèles). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et votre courtier. » Si une réponse donnée pendant l'installation servira à d'autres outils (nouveau modèle, nouveau courtier), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose toutes les questions.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser une dizaine de questions, puis je crée votre bilan et je vous en envoie un premier tout de suite. Ça prend 5 minutes. »

Vérifie ensuite que tu as accès à :
- **Gmail** (lire les mails, envoyer un mail) ;
- **Google Agenda** (lire les événements) ;
- **la recherche web** (uniquement pour la veille immobilière).

S'il manque Gmail ou Google Agenda, explique-lui comment les brancher : dans l'app Claude, **Paramètres → Connecteurs → Google** (Gmail et Google Agenda), puis **Connecter**, avec le compte Google qui reçoit ses mails professionnels. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

Son agenda n'est pas Google Agenda (iCloud, Outlook…) ? Dis-lui que le bilan fonctionne avec Google Agenda. Il peut synchroniser son agenda avec Google, ou continuer sans la partie RDV.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Prénom et ville.** « Quel est votre prénom, et sur quelle ville ou quel secteur travaillez-vous ? » (Il sert pour la veille locale.)
2. **Réseau.** « Vous travaillez avec quel réseau ou quelle agence ? » (iad, Safti, Capifrance, agence indépendante…)
3. **Heure.** « À quelle heure voulez-vous recevoir votre bilan ? » (7h30)
4. **Jours.** « Quels jours ? » (du lundi au samedi)
5. **Adresse de réception.** « Sur quelle adresse mail voulez-vous le recevoir ? » (son adresse Gmail ; vérifie-la avec le connecteur)
6. **Agenda.** Liste ses agendas Google et demande lesquels lire. (Son agenda pro. Laisse de côté les agendas partagés et les jours fériés.)
7. **Mails urgents.** « Pour vous, qu'est-ce qui est un mail urgent ? » Propose : un client acheteur ou vendeur, un notaire, une banque ou un courtier, une offre ou un compromis, un mail de votre réseau qui demande une action. Demande-lui s'il y a des personnes dont les mails sont toujours urgents (son manager, son assistante…).
8. **Portails.** « Sur quels sites recevez-vous des demandes d'acheteurs ? » (SeLoger, Leboncoin, Bien'ici, Jinka, Logic-Immo, le site de son réseau.) Le bilan signalera les demandes arrivées depuis la veille qui n'ont pas encore de réponse.
9. **Relances.** « Au bout de combien de jours sans réponse voulez-vous que je vous signale un mail à relancer ? » (3 jours)
10. **Aperçu de la semaine.** « Le lundi, voulez-vous en plus un aperçu de vos RDV de la semaine ? » (oui)
11. **Version à écouter.** « Voulez-vous un résumé de 5 lignes en haut du mail, à écouter dans la voiture ? » (oui)
12. **Veille immobilière.** « Voulez-vous une veille immobilière chaque matin ? » (oui) Si oui, demande-lui les sujets qui l'intéressent. Propose : les taux de crédit, les nouvelles lois et règles (DPE, location, copropriété…), l'actualité immobilière de sa ville, les annonces de son réseau. Demande-lui aussi s'il a des sources préférées.
13. **Longueur.** « Vous préférez un bilan court, à lire en 1 minute, ou détaillé ? » (court)

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses (s'il n'a pas d'expéditeur toujours urgent, écris « aucun »). Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : s'il a dit oui, garde le contenu et retire seulement les deux balises ; s'il a dit non, retire tout le bloc. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `bilan-du-matin/` avec ce `SKILL.md` à l'intérieur.
4. Fais-en une archive `bilan-du-matin.zip` dont le dossier `bilan-du-matin/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 4 : envoyer un premier bilan

Suis maintenant les instructions de son skill, comme si c'était le matin, et envoie le bilan à son adresse.

Au moment de l'envoi, Claude va lui demander l'autorisation d'envoyer le mail. Dis-lui de choisir **« Toujours autoriser »** pour l'envoi de mails. Sinon, la tâche du matin restera bloquée en attente de son accord.

Demande-lui s'il a bien reçu le mail et si quelque chose doit changer. Si oui, modifie son skill : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : créer la tâche planifiée

Cet outil a besoin d'une tâche récurrente : le bilan doit arriver tout seul chaque matin. Avant de la créer, regarde dans ses tâches planifiées (**Cowork → Planifiés**) s'il en existe déjà une pour cet outil, par exemple après une réinstallation : si oui, mets-la à jour au lieu d'en créer une deuxième.

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Bilan du matin
- **Quand :** les jours et l'heure choisis (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill bilan-du-matin : prépare mon bilan du matin et envoie-le-moi par mail. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint. Avec un dossier, elle ne tourne que si l'ordinateur est allumé et l'app Claude ouverte.

## Étape 6 : conclure

Termine par un message court :
- son bilan arrivera chaque [jours] à [heure] ;
- pour le modifier : **Personnaliser → Skills**, menu **⋯** à côté de « bilan-du-matin », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« ajoute les mails de mon notaire en urgent », « enlève la veille »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour changer l'heure ou les jours : **Cowork → Planifiés**, puis modifier la tâche ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

## Règles

- Le bilan **lit** les mails et l'agenda. Il n'envoie de mail qu'à l'utilisateur lui-même, jamais à un client.
- Ne recopie aucune donnée personnelle de client dans des fichiers en dehors du bilan.
- Si une étape échoue (connecteur, envoi, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
