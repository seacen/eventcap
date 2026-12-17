# Politique de confidentialité d’EventCap

Ce document est une traduction de la version chinoise. En cas de divergence, la version chinoise fait foi.

Dernière mise à jour : 16 décembre 2026

Date d’entrée en vigueur : 16 décembre 2026

**En bref :** EventCap ne nous envoie rien. Nous n’exploitons aucun serveur pour EventCap, et il n’y a ni compte, ni statistiques d’utilisation, ni rapports de plantage. EventCap ne capte le son qu’après que vous l’avez démarré. La voix des intervenants et votre glossaire partent directement de l’ordinateur de la salle vers votre propre compte Alibaba Cloud Model Studio ; tout le reste demeure sur l’ordinateur. Notre site web compte les visites, sans cookies (voir l’article 6).

## 1. Qui nous sommes

EventCap est fourni par Seacen Zhao, développeur indépendant (« nous »). La présente politique couvre l’application EventCap, l’outil en ligne de commande `eventcap` et la compétence pour agents (skill) qui les accompagne (ensemble, « EventCap ») sur Mac et Windows, ainsi que le site web eventcap.seacen.dev.

## 2. Informations conservées sur votre ordinateur

EventCap conserve dans son dossier de données (`~/Library/Application Support/EventCap/data/` sur un Mac, `%APPDATA%\EventCap\data\` sous Windows) : un enregistrement de chaque session (vous pouvez désactiver l’enregistrement avant de démarrer) ; l’historique des sous-titres (texte original, traductions, horodatages, état des connexions et consommation) ; les glossaires, qui peuvent contenir des noms de personnes et le nom des collègues ayant validé des traductions ; les fichiers de charte graphique, logos et polices ; les réglages ; et l’adresse de votre espace de travail.

Votre clé API est chiffrée par le système d’exploitation (le trousseau sur un Mac, DPAPI sous Windows), et ni la ligne de commande ni les agents ne peuvent la lire. Les enregistrements et l’historique ne font pas l’objet d’un chiffrement distinct : protégez donc l’ordinateur par un mot de passe.

## 3. Informations envoyées à Model Studio

Pendant que les sous-titres tournent, EventCap envoie le son et le glossaire, par des connexions chiffrées, directement de l’ordinateur de la salle vers l’espace de travail Model Studio que vous avez renseigné avec votre clé API, et reçoit en retour le texte original et les traductions. EventCap n’accepte que des adresses Model Studio. Il se connecte aussi une fois lorsque vous enregistrez une clé API, pour la vérifier, et renvoie l’enregistrement d’une session lorsque vous retraduisez cette session. EventCap ne se connecte à rien d’autre.

Model Studio traite ces informations dans le cadre de votre contrat avec Alibaba Cloud et de la politique de confidentialité d’Alibaba Cloud, et la consommation est facturée sur votre compte Model Studio. Nous ne recevons pas ces informations et ne pouvons pas y accéder. Le service de traduction fonctionne dans la région de votre espace de travail (par exemple la région de Pékin, en Chine continentale) ; si l’ordinateur de la salle se trouve dans un autre pays ou une autre région, le son et le glossaire franchissent des frontières.

## 4. Intervenants et public

**Avant l’événement, informez les intervenants que leur intervention sera enregistrée, traduite dans le cloud et affichée sur les écrans de la salle, et recueillez les consentements requis là où vous vous trouvez** (voir l’article 5 des [Conditions d’utilisation](./TERMS.fr.md)).

EventCap n’utilise que le son d’un micro ou d’une interface audio, jamais la caméra. Pour capter le son joué par un Mac, macOS demande l’autorisation d’enregistrement de l’écran et des sons du système ; EventCap ne l’utilise que pour le son et n’enregistre pas votre écran.

## 5. Autres tiers

- **Microsoft Store :** la version Windows est installée, mise à jour et concédée sous licence via le Microsoft Store, conformément à la déclaration de confidentialité de Microsoft.
- **GitHub :** lorsque vous téléchargez EventCap depuis GitHub ou notre site web, GitHub peut enregistrer votre adresse IP conformément à sa déclaration de confidentialité.
- **Agents :** EventCap place sa compétence dans les dossiers de compétences des agents installés sur l’ordinateur (comme Claude Code ou Codex). Lorsque vous utilisez EventCap par l’intermédiaire d’un agent, celui-ci peut lire et modifier vos glossaires, vos fichiers de charte et l’historique de vos sessions, et peut les envoyer au service de modèle qu’il utilise, conformément aux conditions de son fournisseur.

## 6. Informations que nous recevons

Nous ne recevons d’informations que dans les cas suivants :

- **Vous nous écrivez :** nous recevons votre adresse e-mail et votre message, et ne les utilisons que pour vous répondre.
- **Vous consultez notre site web :** pour savoir comment le site est utilisé, nous comptons les visites sur notre propre serveur. Nous enregistrons les pages que vous consultez, le site qui vous a dirigé vers le nôtre, les boutons de téléchargement sur lesquels vous cliquez, ainsi que votre navigateur, votre appareil, votre langue et votre localisation approximative. Les statistiques de visite n’utilisent pas de cookies et ne conservent pas votre adresse IP, et un navigateur qui envoie le signal Do Not Track (Ne pas me pister) n’est pas comptabilisé. Le site dépose un cookie uniquement lorsque vous changez de langue, pour mémoriser votre choix ; ce cookie n’est pas utilisé pour les statistiques.

Si le droit de la protection des données de l’UE ou du Royaume-Uni (le RGPD) vous est applicable, nos bases juridiques sont les suivantes : répondre à votre e-mail est nécessaire pour traiter votre demande et relève de notre intérêt légitime à répondre aux utilisateurs ; l’utilisation brève de votre adresse IP pendant que le site web délivre une page, ainsi que la conservation du cookie de langue, relèvent de notre intérêt légitime à exploiter le site web et à mémoriser la langue que vous avez choisie ; le comptage des visites relève de notre intérêt légitime à comprendre comment le site web est utilisé.

Nous ne vendons, ne louons ni ne partageons vos informations avec qui que ce soit.

## 7. Conservation et suppression

Les enregistrements, l’historique des sous-titres (qui peut contenir des noms réels) et les glossaires restent sur votre ordinateur jusqu’à ce que vous les supprimiez ; EventCap ne supprime jamais rien de lui-même. Lorsque vous supprimez une session dans EventCap, son enregistrement et son historique de sous-titres sont supprimés ensemble et ne peuvent pas être récupérés. Supprimer l’application EventCap ne supprime ni le dossier de données ni la clé API enregistrée ; pour tout effacer, voir [Supprimer EventCap et ses données](https://eventcap.seacen.dev/docs/uninstall/). Les informations déjà envoyées à Model Studio relèvent des règles d’Alibaba Cloud. Les statistiques de visite du site web sont conservées sur notre serveur pendant 25 mois.

## 8. Vos droits

Vos informations dans EventCap se trouvent sur votre ordinateur, et vous pouvez à tout moment les consulter, les copier, les modifier et les supprimer. Pour les e-mails que vous nous envoyez, vous pouvez demander l’accès, la rectification ou l’effacement, et nous vous répondrons sous 15 jours ouvrés. Si le droit de la protection des données de l’UE ou du Royaume-Uni vous est applicable, vous avez également le droit de demander la limitation du traitement de vos informations ou de vous y opposer, de les recevoir dans un format couramment utilisé, et d’introduire une réclamation auprès de l’autorité de protection des données de votre lieu de résidence.

## 9. Enfants

EventCap est conçu pour les organisations qui organisent des événements et n’est pas destiné aux enfants de moins de 14 ans.

## 10. Modifications de la présente politique

Nous publierons les versions mises à jour sur notre site web, avec leur date, et publierons les modifications importantes au moins sept jours avant leur entrée en vigueur. Avant qu’EventCap n’envoie des informations vers une nouvelle destination, nous l’indiquerons dans la présente politique. Nous ne restreindrons pas vos droits au titre de la présente politique sans votre consentement explicite.

## 11. Nous contacter

- E-mail : mail@seacen.dev
- Site web : [eventcap.seacen.dev](https://eventcap.seacen.dev)
