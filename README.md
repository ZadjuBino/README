# Gestionnaire d'envois d'email en mass avec SMTP déja intégré par @Zadju_Bino

https://t.me/Zadju_Bino

## Support

L'application est déjà configurée et en cours d'exécution. Aucune installation ou configuration supplémentaire nécessaire.

Pour les problèmes ou questions:  https://t.me/Zadju_Bino

1. Assurez-vous que tous les champs requis sont correctement remplis

2. Contactez: Telegram @Zadju_bino        https://t.me/Zadju_Bino

Une application web professionnelle pour gérer plusieurs comptes SMTP avec rotation automatique pour l'envoi d'emails en masse.

## Fonctionnalités

### Gestion des Comptes SMTP
- ✅ Suivre les nombres d'envois réussis et échoués par compte
- ✅ Stockage sécurisé des mots de passe (jamais exposés dans les réponses API)
- ✅ Nom d'expéditeur et adresse email personnalisables

### Envoi d'Emails en Masse
- ✅ Envoyer des emails à plusieurs destinataires
- ✅ **Support HTML**: Envoyez des emails en texte brut ou HTML
- ✅ **Support BBC Sender**: Envoyez des emails en copie cachée
- ✅ **Aperçu HTML**: Prévisualisez le contenu HTML avant l'envoi
- ✅ **🎯 ROTATION DE SUJETS**: Alternez automatiquement entre plusieurs sujets pour chaque email
- ✅ **✨ VARIATION DE SUJETS**: Ajoutez des emojis ou modificateurs aléatoires aux sujets
- ✅ Rotation automatique round-robin entre les comptes SMTP actifs
- ✅ Suivi de progression en temps réel avec mises à jour live
- ✅ Statistiques par compte pendant l'envoi
- ✅ Fonctionnalité d'arrêt/pause
- ✅ **Journaux d'emails échoués**: Page détaillée montrant toutes les livraisons échouées avec messages d'erreur

### Mise à Jour Groupée
- ✅ Mettre à jour le nom d'expéditeur pour tous les comptes en une fois

### Interface Utilisateur
- ✅ Design moderne et épuré avec Bootstrap 5
- ✅ Interface responsive pour ordinateur et mobile
- ✅ Interface à onglets pour une navigation facile
- ✅ Tableau de bord en temps réel avec statistiques globales
- ✅ Indicateurs de progression visuels
- ✅ **Interface complètement en français**

## Nouvelle Fonctionnalité: Rotation et Variation de Sujets

### Rotation de Sujets
Entrez plusieurs sujets (un par ligne) et l'application alternera automatiquement entre eux pour chaque email envoyé. Cela permet de:
- Éviter les filtres anti-spam qui détectent les envois en masse avec le même sujet
- Tester différents sujets pour voir lesquels fonctionnent le mieux
- Personnaliser automatiquement vos campagnes d'emailing

### Variation de Sujets
Activez la variation pour ajouter automatiquement des emojis ou modificateurs aléatoires à vos sujets:
- Emojis: 🎯, ✨, 🚀, 💡, ⭐
- Modificateurs: !, ?, ..., - Important, - Urgent, [New], [Info]

**Exemple de résultat:**
- "Offre spéciale pour vous 🎯"
- "Découvrez nos nouveautés!"
- "Ne ratez pas cette opportunité - Urgent"

## Démarrage

### Prérequis
- Python 3.11+ (déjà installé)
- Flask (déjà installé)

### Installation

L'application est déjà configurée et en cours d'exécution. Aucune installation ou confifuration supplémentaire nécessaire.

### Utilisation


1. **Envoyer des Emails en Masse**
   - Basculez vers l'onglet "Envoi d'emails en masse"
   - **Option 1 - Sujet simple**: Entrez un sujet unique dans le champ "Sujet"
   - **Option 2 - Rotation de sujets**: Laissez le champ "Sujet" vide et entrez plusieurs sujets dans "Liste de sujets" (un par ligne)
   - **Option 3 - Variation de sujets**: Cochez "Activer la variation de sujets" pour ajouter des emojis/modificateurs aléatoires
   - Choisissez le format (Texte brut ou HTML)
   - Entrez votre message
   - Ajoutez les adresses email des destinataires (une par ligne)
   - Cliquez sur "Envoyer les emails"
   - Surveillez la progression en temps réel dans le panneau de statut

## Fonctionnalités en Détail

### Rotation Automatique des Comptes
L'application distribue automatiquement l'envoi d'emails entre tous les comptes SMTP actifs en utilisant un algorithme round-robin. Cela aide à:
- Distribuer la charge entre plusieurs comptes
- Éviter les limitations de débit sur les comptes individuels
- Augmenter la capacité d'envoi globale

### Rotation des Sujets
L'application alterne cycliquement à travers une liste de sujets que vous fournissez. Chaque email utilise le sujet suivant dans la liste, puis recommence au début. Cela permet de:
- Diversifier vos campagnes d'emailing automatiquement
- Contourner les filtres anti-spam qui détectent les sujets répétés
- Tester différentes approches de communication

### Variation des Sujets
Lorsqu'activée, cette fonctionnalité ajoute aléatoirement des emojis ou des modificateurs de texte à vos sujets. Les variations incluent:
- Emojis visuels: 🎯, ✨, 🚀, 💡, ⭐
- Suffixes textuels: !, ?, ..., - Important, - Urgent, - Info, [New], [Info]

**Combinaison**: Vous pouvez utiliser rotation ET variation ensemble pour maximiser la diversité de vos sujets!

### Sécurité
- Les mots de passe sont stockés de manière sécurisée sur le serveur
- Les mots de passe ne sont jamais envoyés au navigateur après la configuration initiale
- Secrets de session utilisés pour la sécurité Flask
- Interface protégée par mot de passe

### Thread Safety
- Toutes les opérations sont thread-safe avec un verrouillage approprié
- Sécurisé pour envoyer plusieurs emails en masse simultanément
- Les modifications de compte sont protégées pendant les opérations d'envoi


## Conseils


1. **Rotation de Sujets**: Utilisez plusieurs sujets pour éviter les filtres anti-spam et améliorer l'engagement
2. **Variation de Sujets**: Activez la variation pour rendre vos emails plus dynamiques et attractifs

## Dépannage

### Erreurs d'Authentification
- Vérifiez que votre nom d'utilisateur et mot de passe sont corrects
- Pour Gmail, assurez-vous d'utiliser un Mot de passe d'application
- Vérifiez que l'accès aux applications moins sécurisées est activé (si requis)

### Erreurs de Connexion
- Vérifiez que l'hôte et le port SMTP sont corrects
- Vérifiez les paramètres de votre pare-feu
- Assurez-vous que votre connexion Internet est stable

### Les Emails ne s'Envoient Pas
- Assurez-vous qu'au moins un compte est actif
- Testez d'abord vos connexions SMTP
- Vérifiez les journaux d'erreurs dans le panneau de statut d'envoi
- Vérifiez que vous n'avez pas atteint les limites d'envoi configurées

### Problèmes de Rotation de Sujets
- Assurez-vous d'entrer un sujet par ligne dans le champ "Liste de sujets"
- Si vous utilisez un sujet simple, laissez le champ "Liste de sujets" vide
- La rotation commence automatiquement dès que vous fournissez plusieurs sujets

## Support

Pour les problèmes ou questions:
1. Vérifiez les messages d'erreur dans l'application
2. Vérifiez vos paramètres SMTP avec votre fournisseur d'email
3. Assurez-vous que tous les champs requis sont correctement remplis
4. Contactez: Telegram @Zadju_bino    https://t.me/Zadju_Bino

## Licence

Cette application est fournie telle quelle pour gérer l'envoi d'emails en masse.
- Application code par @Zadju_Bino
- Telegrame : https://t.me/Zadju_Bino

---

**Développé par Zadju_bino** |Telegrame : https://t.me/Zadju_Bino |Interface en français | Rotation et variation de sujets intégrées | Send BBC activé
