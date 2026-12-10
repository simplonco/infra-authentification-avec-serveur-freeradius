---
title: "Authentification avec serveur FreeRadius"
description: "Installe le paquet FreeRADIUS sur pfSense et mets en place un portail captif qui authentifie les utilisateurs avec le protocole RADIUS."
show_toc: true
---

![](images/freeradius-banniere.png)

## Introduction

`FreeRADIUS` est un serveur d'authentification. RADIUS `(Remote Authentication Dial-In User Service)` est un protocole dédié à la mise en place d'une authentification sécurisée dans les réseaux. Cela permet également de centraliser des données d'authentification dans un réseau informatique. Le protocole `Radius` a été inventé et développé en 1991 par la société `Livingston enterprise`.

- On utilise le protocole `EAP (Extensible Authentication Protocol)` et un serveur d'authentification qui est un serveur `RADIUS`. Le serveur `RADIUS` va automatiquement connecter chaque client qui se connecte au réseau sur un port précis.

- Le protocole `EAP` permet de définir quel type d'authentification sera prise en compte, cela peut être avec un mot de passe, un certificat, via une encapsulation sécurisée, etc.

  - **EAP-TLS (Transport Layer Security)** : authentification par certificat du client et du serveur.
  - **EAP-TTLS (Tunneled Transport Layer Security)** : authentification par certificat et mot de passe grâce à la génération d'un tunnel sécurisé.
  - **EAP-MD5** : authentification avec mot de passe.
  - **PEAP (Protected EAP)** : authentification avec mot de passe via une encapsulation sécurisée.
  - **LEAP (protocole Cisco)** : authentification avec mot de passe via une encapsulation sécurisée.

- Il existe également des protocoles comme `PAP (Password Authentication Protocol)` qui est peu sécurisé car les données peuvent être interceptées en clair, mais assez simple à mettre en place dans un réseau informatique, notamment dans des environnements comme `pfSense`.

- Le protocole `MD5-CHAP` est assez similaire au protocole `PAP` mais beaucoup plus sécurisé que son prédécesseur. L'objectif de `CHAP (Challenge Handshake Authentication Protocol)` est que le pair s'authentifie auprès d'un authentificateur sans échange de mot de passe en clair sur le réseau et sans que l'échange puisse être rejoué par un tiers à l'écoute. Il existe également des versions beaucoup plus poussées du protocole `CHAP` comme `MS-CHAPv1` et `MS-CHAPv2`.

## 🤓 Objectifs

- ✅ Comprendre comment fonctionne le protocole `RADIUS` et ses sous-protocoles.
- ✅ Installer et mettre en place le protocole `RADIUS` avec le système du `Captive Portal`.

---

## Installation du package `FreeRadius`

Nous utiliserons `pfSense` pour configurer notre serveur `FreeRadius`, la mise en place n'est pas très compliquée. Tu peux directement installer `pfSense` dans une machine virtuelle [depuis le site de pfSense](https://www.pfsense.org/download/), l'installation est simple et rapide.

Maintenant, nous devons installer le `package` nécessaire pour configurer et faire fonctionner notre serveur `FreeRadius`. Allons dans `pfSense`, dans `Système` et ensuite dans `Gestionnaire de paquets`.

Il suffit simplement de taper dans la barre de recherche le nom du paquet qu'on souhaite installer, dans notre cas ça sera `freeradius`, et ensuite de cliquer sur le bouton `Install` pour installer le paquet en question.

## Configuration du serveur FreeRadius

Qu'est-ce qu'on va configurer ? Lorsqu'un client tentera de contacter `Internet` en allant par exemple sur `google.fr`, il sera dirigé vers une page de connexion qui lui demandera un `login` et un `mot de passe`. Sans cette authentification, il ne pourra pas accéder au serveur `WEB`. C'est ce qu'on appelle un `Captive Portal` ou portail captif (en français). Pour chaque client, il est possible de créer un utilisateur et un mot de passe uniques, et toutes les informations passeront par la passerelle : nous pouvons centraliser les données d'authentification de cette manière.

Une fois que le `package` a été installé avec succès, il suffit d'aller dans `Services`, `FreeRadius`, et enfin dans `Interfaces`.

Nous ajouterons une nouvelle interface pour configurer le serveur `FreeRadius`. Par défaut, dans le champ `IP` de l'interface, il y a une étoile (`*`) : cela signifie toutes les interfaces de la machine. Personnellement, j'ai mis l'adresse de `loopback`. J'ai également mis une description à ma nouvelle configuration pour `FreeRadius`, et le port par défaut est `1812`. Enregistrons la configuration.

Notre configuration est bien présente, c'est parfait !

## Configuration du client pour FreeRadius

Il suffit maintenant d'aller dans `NAS / Clients` et d'ajouter un nouveau client à notre serveur. J'ai mis à nouveau l'adresse de `loopback`, ainsi qu'un `shortname` et un mot de passe. Il s'agit du secret partagé (mot de passe) dont le NAS (commutateur, point d'accès, etc.) a besoin pour communiquer avec le serveur `RADIUS`.

`FreeRADIUS` est limité à 31 caractères pour le secret partagé.
{:.alert-warning}

Ensuite, il suffit d'enregistrer la configuration.

Et comme prévu, notre configuration est bien présente.

## Création d'utilisateur pour le client

Pour qu'un client ait accès au serveur `WEB`, il doit avoir des informations d'identification. Allons donc dans la partie `FreeRadius` et ensuite `Users`.

Cliquons sur `Ajouter` : nous ajouterons un utilisateur dans le serveur `FreeRadius`. Il suffit simplement de mettre le nom d'utilisateur et le mot de passe. Nous pouvons sauvegarder la configuration.

## Configuration de la méthode d'authentification

Nous devons ensuite configurer la méthode d'authentification du serveur. Il suffit simplement d'aller dans `Système`, `Gestionnaire d'usagers`, et sur `Serveurs d'authentification`. Ensuite, il suffira simplement d'ajouter une nouvelle méthode d'authentification.

Nous mettrons un nom descriptif. Par la suite, nous choisirons le protocole `RADIUS` (*ce qui est logique*). Ensuite, nous choisissons le protocole `PAP` car il est plus facile à mettre en place que les autres (*mais moins sécurisé*). Par la suite, nous mettrons l'adresse de `loopback` qui est `127.0.0.1`. Il est également important de mettre le secret partagé, et le plus important, tout en bas, est l'interface. Choisis la bonne interface, c'est généralement le réseau local `LAN`. Nous pouvons ensuite sauvegarder la configuration.

## Création et configuration du Portail Captif

Il nous reste encore une dernière chose à faire : mettre en place le système `Portail Captif`. Il suffit d'aller dans `Services` et sur `Portail Captif`. Nous ajouterons une nouvelle zone de portail captif, donc cliquons sur `Ajouter`.

Il faut attribuer un nom de zone au `Portail Captif`. Il y a aussi la possibilité de mettre une description si tu le souhaites, mais c'est facultatif. Enregistrons la configuration et poursuivons.

Il suffit simplement d'activer le `Portail Captif` et de sélectionner l'interface (*c'est généralement le LAN*).

Tout en bas, dans la partie `Authentification`, pour la méthode d'authentification, il suffit de prendre `Use an Authentication backend`, et ensuite de sélectionner le serveur d'authentification (*celui que nous avons créé avant, dans le gestionnaire d'usagers*). Il suffit ensuite de sauvegarder la configuration.

## Essaie avec un client du Portail Captif

Maintenant, imaginons qu'un client se connecte à son ordinateur et décide d'aller sur Google : le serveur le redirigera et lui demandera un `nom d'utilisateur` et un `mot de passe`.

Donc, si je lui envoie le nom d'utilisateur et le mot de passe, j'aurai normalement accès à `Google`.

Tu peux encore aller plus loin avec la vidéo ci-dessous, qui montre comment configurer une authentification à deux facteurs (`OTP`) avec FreeRadius.
{:.alert-info}

**Two-Factor Authentication With PFsense (FreeRadius)**

[https://www.youtube.com/watch?v=arGofrM-YjA](https://www.youtube.com/watch?v=arGofrM-YjA)

## ☝️ Résumé

- Le protocole `RADIUS` permet de s'authentifier en toute sécurité. Il a été mis au point par `Livingston`.
- Le protocole `RADIUS` connaît deux protocoles de mots de passe :
  1. **PAP (échange en clair du nom et du mot de passe).**
  2. **CHAP (protocole d'authentification, bien plus sûr que le PAP).**
- Le serveur `RADIUS` consulte sa base de données d'identification afin de connaître le type de scénario d'identification demandé pour l'utilisateur.
