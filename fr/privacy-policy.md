---
title: "Privacy Policy (Français) — Local LLM Tycoon"
---

> Ceci est une traduction fournie à titre de commodité. En cas de divergence avec la version anglaise, la version anglaise prévaut. [English](../privacy-policy)

# Politique de confidentialité — Local LLM Tycoon

**Éditeur :** One More Box (« nous »)
**Date d'entrée en vigueur :** 27 décembre 2026
**Contact :** onemoreboxplz@gmail.com · 3-105, 12, Gaya-daero 284beon-gil, Sasang-gu, Busan, Republic of Korea

Cette politique explique ce qu'il advient de vos données lorsque vous jouez à « Local LLM Tycoon », un jeu en ligne de type idle/tycoon pour Android (Google Play) et iPhone (version de test sur Apple TestFlight). Nous la gardons courte et claire.

## 1. En bref
- Vous vous connectez avec Google Play Games ou avec votre compte Google. Avec un compte Google, Google envoie aussi un jeton de connexion contenant votre adresse e-mail, votre nom et le lien de votre photo de profil. Il sert uniquement à vérifier la connexion ; le jeu n'enregistre pas ces informations. Notre serveur de jeu (Unity Gaming Services) attribue un identifiant de joueur à votre compte.
- Vous pouvez aussi vous connecter avec Apple. Sur iPhone, c'est le seul moyen. Nous ne demandons à Apple ni votre nom ni votre adresse e-mail. Nous recevons seulement un numéro d'utilisateur qui représente votre compte Apple et un jeton servant à mettre fin au lien. De ce numéro, notre serveur ne conserve qu'une partie d'une empreinte irréversible (hachage).
- Le jeu nécessite une connexion Internet. Votre progression est conservée sur votre appareil et sur notre serveur de jeu, afin de pouvoir être restaurée sur un nouvel appareil et vérifiée pour détecter la triche.
- Notre serveur vérifie la progression envoyée afin de détecter la triche. Si quelque chose paraît inhabituel, votre progression revient à la dernière sauvegarde vérifiée et vous voyez un avertissement. Aucun compte n'est suspendu automatiquement : une personne examine d'abord l'enregistrement et décide. Vous pouvez contester par e-mail avec le numéro de cas indiqué dans l'avis.
- Les achats sont gérés par Google Play. Nous vérifions chaque achat auprès de Google et conservons les enregistrements de commande. Nous ne voyons jamais les données de votre carte.
- Les publicités sont diffusées par Google AdMob, qui peut collecter des données sur l'appareil (section 5).
- Nous n'utilisons aucun SDK d'analyse et nous ne vendons pas de données personnelles.
- Les classements sont facultatifs. Si vous participez, les autres joueurs voient le nom que vous avez choisi et votre score. Vous pouvez en sortir à tout moment.
- Vous pouvez supprimer votre compte dans le jeu : Plus > Options > Supprimer le compte (More > Settings > Delete account).

## 2. Données que nous traitons

| Données | Finalité | Lieu de conservation |
|---|---|---|
| Identifiant du compte Google Play Games ou Google, reçu lors de la connexion, et identifiant de joueur Unity qui lui est associé | Connexion, restauration de votre progression, assistance (l'identifiant de joueur est affiché dans les Options) | Unity Authentication |
| Connexion avec Apple, seulement si vous l'utilisez : une partie de l'empreinte irréversible (hachage) de votre numéro d'utilisateur Apple | Ouvrir la même partie pour le même compte Apple | Unity Authentication |
| Connexion avec Apple, seulement si vous l'utilisez : un jeton fourni par Apple | Mettre fin au lien avec Apple lorsque vous supprimez votre compte | Unity Cloud Save (une zone que seul notre serveur peut lire) |
| Connexion avec Apple, sur iPhone uniquement : votre numéro d'utilisateur Apple | Vérifier au démarrage du jeu que vous n'avez pas mis fin au lien | Votre appareil uniquement |
| Sauvegarde de jeu : progression, monnaies du jeu, objets, droits d'achat, journal des attributions de jetons, vérifications du temps de jeu et de l'horloge | Sauvegarde et restauration dans le cloud, détection de la triche | Votre appareil et Unity Cloud Save (une zone dans laquelle les joueurs ne peuvent pas écrire directement) |
| Vérification de l'appareil : si vous jouez sur Android ou sur iPhone et, sur Android uniquement, l'empreinte (SHA-256) du certificat de signature de l'application et le nom de la boutique d'applications qui a installé le jeu | Détecter les copies modifiées ou non officielles du jeu | Dans la sauvegarde de jeu |
| Session de l'appareil : un identifiant d'installation de l'application (une valeur aléatoire créée à l'installation du jeu, pas un identifiant matériel) et le nom du modèle de l'appareil | Faire en sorte qu'un compte ne joue que sur un appareil à la fois et vous indiquer sur quel appareil il joue (fonctionnement de l'application, sécurité) | Votre appareil (l'identifiant d'installation uniquement) et Unity Cloud Save (une zone dans laquelle les joueurs ne peuvent pas écrire directement) |
| Enregistrements de vérification anti-triche : type et date des infractions détectées, nombre d'avertissements, statut de suspension, taux de revenu le plus élevé observé, chiffres clés de vos 20 derniers envois (argent, jetons, temps de jeu) | Jeu équitable, suspension de compte | Unity Cloud Save |
| Cas de vérification anti-triche, uniquement lorsqu'une sauvegarde paraît inhabituelle : identifiant de joueur, chiffres clés d'environ 20 envois avant et jusqu'à 10 après, mouvements de jetons de cet envoi, achats et récompenses réclamées des 48 heures précédentes (produit et heure), version de l'application, source d'installation, début du certificat de signature, modèle de l'appareil et partie de l'identifiant de session, notre décision et une note | Permettre à une personne de vérifier ce qui s'est passé avant de décider, et corriger les erreurs | Unity Cloud Save (une zone que seul notre serveur peut lire) |
| Enregistrements d'achat : produit, identifiant de commande, date d'achat, empreinte (hash) à sens unique du jeton d'achat, résultat de la vérification | Livrer les achats une seule fois, prévenir la fraude, traiter les remboursements | Unity Cloud Save et Cloud Code. Le jeton d'achat est envoyé à Google Play uniquement pour vérifier l'achat ; nous n'en conservons que l'empreinte. |
| Enregistrements d'exploitation en direct : coupons utilisés, courriers et récompenses d'événements que vous avez réclamés | Livrer les récompenses une seule fois | Unity Cloud Save |
| Classements, uniquement si vous participez : le nom que vous choisissez (il n'a pas à être votre vrai nom), vos scores du jour et de la semaine, vos places et vos récompenses | Afficher les classements, livrer les récompenses, vérifier les scores contre la triche. **Les autres joueurs voient votre nom et votre score.** Ils ne voient jamais votre compte ni votre identifiant de joueur | Unity Cloud Save (une zone où seul notre serveur peut écrire) |
| Paramètres : langue, volume, vibration, fréquence d'images | Mémoriser vos paramètres | Votre appareil uniquement |
| Version de test pour iPhone (TestFlight) : journaux de plantage, fréquence d'utilisation de la version de test, modèle de l'appareil et version d'iOS, ainsi que les commentaires et captures d'écran que vous envoyez | Trouver et corriger les problèmes | Apple collecte ces données et nous les montre dans App Store Connect |

**Ce que nous ne collectons pas :** votre numéro de téléphone, vos contacts, votre localisation précise, vos photos, ni les données du microphone ou de l'appareil photo. Votre nom et votre adresse e-mail ne sont conservés ni dans le jeu ni dans votre sauvegarde ; ils sont seulement transmis dans le jeton de connexion lorsque vous utilisez votre compte Google (section 1). Nous ne les demandons pas à Apple. Si vous rejoignez le test sur iPhone par le lien TestFlight public, nous ne voyons ni votre nom ni votre adresse e-mail, sauf si vous indiquez votre adresse e-mail en envoyant un commentaire.

Les images prises avec le bouton photo du jeu sont créées sur votre appareil et enregistrées dans sa galerie (l'app Photos sur iPhone). Elles ne quittent votre appareil que lorsque vous appuyez sur Partager, et vont vers l'application que vous choisissez ; nous ne les recevons pas.

## 3. Prestataires de services
- **Unity Technologies** (Unity Gaming Services : Authentication, Cloud Save, Cloud Code) exploite notre serveur de jeu et conserve pour notre compte les données de la section 2.
- **Google** fournit la connexion Google Play Games et la connexion par compte Google, Google Play Billing et la vérification des achats (Google Play Developer API), ainsi que les publicités AdMob.
- **Apple** fournit la connexion avec Apple et, pour la version de test sur iPhone, TestFlight. Dans TestFlight, Apple collecte les journaux de plantage, les informations d'utilisation et vos commentaires, et nous les transmet. Détails : [TestFlight et confidentialité (en anglais)](https://www.apple.com/legal/privacy/data/en/test-flight/).
- **GitHub** (GitHub Pages) héberge nos pages web. L'une d'elles vous ramène dans le jeu après la connexion avec Apple sur Android. Comme pour toute requête web, cela montre votre adresse IP à GitHub. Le code de connexion d'Apple n'est pas envoyé à GitHub, et la page n'enregistre rien.
- **Google Firebase Cloud Messaging** (Android uniquement) transmet les annonces du développeur, uniquement si vous avez activé les notifications de nouvelles. Votre téléphone reçoit un jeton d'enregistrement Firebase et rejoint un sujet pour votre langue ; Google conserve ce jeton pour transmettre les annonces. Nous ne le recevons pas et rien d'autre vous concernant n'est envoyé. Désactiver les notifications fait quitter le sujet.
- **Vérification de l'heure :** pour empêcher la triche par modification de l'horloge, le jeu lit l'heure actuelle dans l'en-tête de réponse d'une adresse web de Google ou de Cloudflare. Comme pour toute requête web, cela leur montre votre adresse IP ; aucune donnée de jeu n'est envoyée et nous ne recevons rien en retour.

Chaque prestataire traite les données conformément à sa propre politique de confidentialité et à ses propres conditions. Nous ne partageons des données avec eux que dans la mesure nécessaire aux finalités ci-dessus.

## 4. Paiements
Les achats intégrés sont traités par Google Play Billing, conformément à la politique de confidentialité de Google. Nous ne recevons jamais les données de votre carte ni de paiement. La version iPhone ne propose aucun achat pour le moment. La monnaie virtuelle (« Jetons ») et l'argent du jeu n'ont aucune valeur dans le monde réel et ne peuvent pas être échangés contre de l'argent. Si un achat est remboursé ou annulé, les objets qu'il a livrés peuvent être retirés du jeu.

## 5. Publicités
**Pour l'instant, les publicités sont fermées :** depuis la version 1.1.0 (build 17), le jeu ne démarre pas le service publicitaire. Cette section ne s'applique donc qu'aux versions antérieures et après une réouverture des publicités. Nous l'annoncerons auparavant dans le jeu ou sur la page du store.

Nous affichons des publicités avec récompense via Google AdMob. Google peut collecter, selon ses propres politiques : l'identifiant publicitaire de votre appareil, des informations sur l'appareil et le système d'exploitation, l'adresse IP, la localisation approximative et les données d'interaction avec les publicités. Les achats « sans publicité » vous permettent d'obtenir les récompenses publicitaires sans regarder de publicités.

**Vos choix :**
- **Android :** Paramètres > Google > Annonces (ou Paramètres > Confidentialité > Annonces) : réinitialiser ou supprimer votre identifiant publicitaire et refuser la personnalisation des annonces.
- **EEE/Royaume-Uni :** nous affichons un formulaire de consentement (Google UMP) lorsque cela est requis. Vous pouvez modifier votre choix à tout moment dans Plus > Options > « Confidentialité / consentement pub » (More > Settings > "Privacy / Ad consent"), ou en nous contactant.

## 6. Conservation et suppression
- **Compte, sauvegarde et enregistrements de vérification anti-triche :** conservés tant que votre compte existe. Lorsque vous supprimez votre compte (Plus > Options > Supprimer le compte (More > Settings > Delete account), ou par e-mail), votre compte Unity est supprimé et Unity supprime les données qui y sont associées, y compris votre sauvegarde cloud, selon la procédure de suppression d'Unity. Le jeu supprime également sa copie sur votre appareil. La suppression est définitive : les jetons, les animaux et les autres objets de ce compte ne peuvent pas être restaurés.
- **Connexion avec Apple :** l'empreinte et le jeton sont conservés tant que votre compte existe. Lorsque vous supprimez votre compte dans le jeu, nous demandons à Apple de mettre fin au lien et nous supprimons le jeton. Si cela échoue, ou si vous avez demandé la suppression par e-mail, mettez-y fin vous-même : account.apple.com > Connexion et sécurité > Se connecter avec Apple. Vous pouvez aussi y mettre fin à tout moment.
- **TestFlight (version de test pour iPhone) :** Apple conserve vos commentaires pendant un an, et les journaux de plantage et informations d'utilisation jusqu'à la résolution des problèmes, selon ses propres règles de confidentialité.
- **Classements :** si vous quittez le classement ou supprimez votre compte, votre nom et vos scores sont retirés des tableaux des jours et semaines encore ouverts. Vos propres enregistrements sont nettoyés à la prochaine ouverture ou mise à jour de votre classement : scores du jour après environ 3 semaines, résultats après 30 jours, totaux de la semaine après environ 5 semaines. Les tableaux d'une semaine sont supprimés environ 4 semaines plus tard. Nous pouvons retirer un nom contraire à nos règles.
- **Cas de vérification anti-triche :** une fois 90 jours écoulés depuis la dernière entrée, ils sont supprimés la prochaine fois que notre liste de cas est ouverte ou mise à jour. Ils sont conservés séparément de votre compte ; la suppression du compte ne les efface donc pas immédiatement. Vous pouvez nous demander de les supprimer.
- **Enregistrements d'achat** (identifiant de commande, produit, date, statut de remboursement) : conservés pendant 5 ans, même après la suppression du compte, comme l'exige la loi coréenne sur la protection des consommateurs dans le commerce électronique (Act on Consumer Protection in Electronic Commerce) pour les enregistrements relatifs aux contrats, aux paiements et à la fourniture. Les enregistrements relatifs aux réclamations ou litiges de consommateurs sont conservés pendant 3 ans. Passé ce délai, ils sont supprimés.
- **Paramètres sur votre appareil :** supprimés lorsque vous désinstallez le jeu.

## 7. Vos droits
Selon votre lieu de résidence, vous pouvez disposer de droits d'accès, de rectification, d'effacement, de limitation ou de portabilité de vos données personnelles, d'opposition au traitement et de retrait du consentement :
- **UE/Royaume-Uni (RGPD/GDPR) :** les droits ci-dessus, ainsi que le droit d'introduire une réclamation auprès de votre autorité de protection des données. Nous traitons les données de jeu et de compte pour fournir le jeu que vous avez demandé (contrat), et les enregistrements anti-triche et d'achat pour garantir un jeu équitable, prévenir la fraude et conserver les enregistrements légaux (intérêts légitimes et obligation légale).
- **Californie (CCPA/CPRA) :** le droit de savoir, de supprimer, de rectifier, et de refuser la « vente » ou le « partage » d'informations personnelles. Nous ne vendons pas de données personnelles ; notre fournisseur de publicité peut « partager » des données publicitaires, et vous pouvez vous y opposer comme décrit à la section 5.
- **Corée (PIPA) :** le droit d'accéder à vos informations personnelles, de les rectifier, de les supprimer et de suspendre leur traitement.

Vous pouvez supprimer votre compte vous-même dans les Options. Pour toute autre demande, contactez-nous à onemoreboxplz@gmail.com en indiquant l'identifiant de joueur affiché dans les Options. Nous répondrons dans le délai exigé par la loi.

## 8. Transferts internationaux
Unity, Google, Apple et GitHub peuvent traiter des données dans des pays autres que le vôtre (par exemple les États-Unis ou des pays de l'UE). Ils fournissent des garanties en vertu de leurs propres conditions, telles que des clauses contractuelles types.

## 9. Sécurité
Les données sont transmises aux serveurs d'Unity via des connexions chiffrées. Les sauvegardes sont scellées contre toute altération, et le serveur conserve la copie de référence dans une zone dans laquelle les joueurs ne peuvent pas écrire. Aucune méthode n'est sûre à 100 %, nous ne pouvons donc pas garantir une sécurité absolue.

## 10. Enfants
Ce jeu s'adresse à un public général et n'est pas destiné aux enfants de moins de 13 ans (COPPA) ni de moins de 14 ans en Corée. Nous ne collectons pas sciemment de données personnelles les concernant. Si vous pensez que les données d'un enfant nous sont parvenues, contactez onemoreboxplz@gmail.com et nous les supprimerons.

## 11. Modifications de cette politique
Nous pouvons mettre à jour cette politique. Nous modifierons la date d'entrée en vigueur et, pour les changements importants, publierons un avis dans le jeu ou sur la page de la boutique.

## 12. Contact
One More Box — onemoreboxplz@gmail.com — 3-105, 12, Gaya-daero 284beon-gil, Sasang-gu, Busan, Republic of Korea
