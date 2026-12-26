<p align="center"><img src="images/hero.png" alt="BlackBird : tous vos comptes de messagerie dans une seule boîte, et une recherche qui retrouve le bon message." width="100%"></p>

<p align="center">
  <a href="https://github.com/NoktuaLabs/BlackBird-releases/releases/latest"><img src="images/bouton-telecharger.png" alt="Télécharger BlackBird pour macOS" width="300"></a><br>
  <sub>macOS 26 ou plus récent · Mac à puce Apple</sub>
</p>

## Comment ça marche

<p align="center"><img src="images/etapes.png" alt="Trois temps : vous ajoutez vos comptes, tout arrive au même endroit, vous triez d'un geste" width="100%"></p>

BlackBird réunit vos comptes Gmail, Outlook, Yahoo, Orange, iCloud ou de votre domaine dans une seule boîte. Vos messages sont gardés sur votre Mac : vous les lisez et les cherchez même hors connexion. Pas de compte BlackBird, pas de serveur.

## La recherche

Vous savez que ce message existe, mais pas où il est. BlackBird a été créé pour ça : retrouver un message précis, même ancien, dans tous vos comptes à la fois.

<p align="center"><img src="images/recherche.png" alt="Recherche du mot « devis » avec un PDF joint, sauf les messages de Julien : les résultats à gauche, le message trouvé à droite" width="100%"></p>

Commencez par un mot ou un nom, puis précisez : une pièce jointe, une période, une étiquette. S'il reste trop de résultats, écartez ce qui gêne, par exemple un expéditeur trop bavard.

- **Critères combinés** : expéditeur, destinataire, objet, pièce jointe, date, étiquette, non lu, suivi.
- **Exclusions** : « Sauf de », « Sauf objet », « Sauf étiquette ».
- **Une personne, toutes ses adresses** : vous cherchez un nom, BlackBird trouve aussi les messages de ses autres adresses.
- **Le message, pas la conversation** : le résultat ouvre le bon message dans l'échange, avec les mots trouvés surlignés.
- **Texte des pièces jointes** : en option, BlackBird cherche aussi dans les documents reçus.
- **Sur votre Mac** : la réponse est immédiate, même hors connexion.

Tout se choisit d'un clic. Si vous préférez le clavier, quelques mots suffisent :

- Les PDF envoyés par Claire Martin : `de:"Claire Martin" pj:pdf`
- « devis », sauf dans les messages de Julien : `devis -de:julien`

## Ce qu'il sait faire aussi

<table>
<tr>
<td width="50%" valign="top"><img src="images/atout-etiquettes.png" alt="Liste de messages avec leurs étiquettes"><br><b>Étiquettes automatiques</b><br>Un nouveau message reprend l'étiquette de son fil ou de son expéditeur. Quand c'est moins net, BlackBird la propose et vous décidez.</td>
<td width="50%" valign="top"><img src="images/atout-resume.png" alt="Message avec son résumé, une échéance et une question repérées"><br><b>Résumés des messages, faits sur votre Mac</b><br>Un résumé en une ligne, les dates et les questions repérées. Tout est calculé sur votre Mac : aucun message n'est envoyé ailleurs.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/atout-redaction.png" alt="Fenêtre de rédaction avec plusieurs onglets"><br><b>Rédaction dans une fenêtre à part</b><br>Vous écrivez dans une fenêtre séparée, avec un onglet par message.</td>
<td width="50%" valign="top"><img src="images/atout-agenda.png" alt="Invitation avec la journée concernée et un rendez-vous en conflit"><br><b>Agenda sous les invitations</b><br>Sous une invitation, vous voyez votre journée et les rendez-vous en conflit, en rouge.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/atout-smime.png" alt="Message portant la mention « Signé par »"><br><b>Messages signés et chiffrés (S/MIME)</b><br>BlackBird vérifie les signatures, ouvre les messages chiffrés, et peut signer et chiffrer vos envois.</td>
<td width="50%" valign="top"><img src="images/atout-liens.png" alt="Message avec un bandeau d'alerte sur un lien trompeur"><br><b>Alerte sur les liens trompeurs</b><br>Quand un lien ne mène pas à l'adresse affichée, BlackBird montre la vraie et demande confirmation avant d'ouvrir.</td>
</tr>
</table>

Et aussi : règles de tri, profils, messages remis à plus tard, gestes annulables (⌘Z), images distantes et pixels espions bloqués, désabonnement en un clic, notifications par compte et moments calmes, signatures, modèles, répondeur d'absence, photos des expéditeurs, vue scindée en plein écran, taille du texte réglable, thème clair ou sombre.

## Installer

1. Téléchargez `BlackBird-<version>.dmg` dans la [dernière version](https://github.com/NoktuaLabs/BlackBird-releases/releases/latest).
2. Ouvrez-le et glissez **BlackBird** dans le dossier **Applications**.
3. Premier lancement : macOS refuse d'ouvrir l'app. Allez dans **Réglages Système → Confidentialité et sécurité**, puis cliquez sur **Ouvrir quand même** (voir la question plus bas).
4. BlackBird vous guide ensuite : trousseau, notifications, puis votre premier compte.

## Questions fréquentes

<details>
<summary><b>Mes messages quittent-ils mon Mac ?</b></summary>

Non. BlackBird garde une copie de vos messages dans votre dossier utilisateur, et parle directement à votre fournisseur de messagerie. Il n'y a aucun serveur BlackBird entre les deux.

Les accès à vos comptes sont rangés dans le trousseau de votre Mac. Pour Google, Microsoft et Yahoo, vous vous connectez sur leur propre page : BlackBird ne voit jamais votre mot de passe.

Les résumés et les repères sont calculés sur votre Mac. Le détail est dans la [politique de confidentialité](https://noktualabs.com/blackbird/confidentialite/).
</details>

<details>
<summary><b>Pourquoi macOS refuse-t-il d'ouvrir l'app la première fois ?</b></summary>

BlackBird n'est pas distribué par l'App Store, et sa signature n'est pas certifiée par Apple. Au premier lancement, macOS l'arrête donc par précaution.

Pour l'ouvrir : **Réglages Système → Confidentialité et sécurité**, descendez jusqu'au message sur BlackBird, puis cliquez sur **Ouvrir quand même** et confirmez. Vous ne le faites qu'une fois.
</details>

<details>
<summary><b>Pourquoi Google affiche-t-il un avertissement à la connexion ?</b></summary>

C'est normal pour l'instant : Google n'a pas encore validé BlackBird. Cliquez sur **Paramètres avancés**, puis sur **Accéder à BlackBird (non sécurisé)**.
</details>

<details>
<summary><b>Quels comptes puis-je ajouter ?</b></summary>

Gmail et Google Workspace, Outlook.com et Microsoft 365, Yahoo, et tout compte IMAP : Orange, Free, SFR, iCloud, votre domaine…

Pour Yahoo, l'accès au courrier dépend d'un accord de Yahoo, en cours de demande.
</details>

<details>
<summary><b>Pourquoi macOS me redemande-t-il mon mot de passe après une mise à jour ?</b></summary>

La signature de BlackBird change à chaque version, et le trousseau de macOS demande alors de confirmer que la nouvelle version peut relire vos accès. BlackBird vous l'explique d'abord sur un écran à lui. Répondez « Toujours autoriser ».
</details>

<details>
<summary><b>Comment se font les mises à jour ?</b></summary>

BlackBird vérifie s'il existe une nouvelle version, chaque jour par défaut (Réglages → Mises à jour). Quand une version sort, il vous montre ses nouveautés ; vous choisissez de l'installer ou non. Avant d'installer, il contrôle sa signature : une app qui n'est pas la bonne est refusée.
</details>
