![mbell intro](http://www.meteobell.com/mbell/presentation/MBell_intro.jpg)

# Description

MBell est un système de gestion de contenu (CMS - content management system) pour propriétaire de stations météos disposant d'une API au format json, leur permettant de diffuser leurs données météorologiques en temps réel sur leur propre hébergement internet.

Exemple de station météo utilisant mbell à cette adresse : http://www.meteobell.com/mbell/index.php

# Quel est l'intérêt de MBell ? Pourquoi l'utiliser ?

1. Contrairement à beaucoup d'autres services et au site weatherlink.com lui-même, mbell vous permet de consulter vos données météos directement depuis votre propre site internet, donc à l'adresse web de votre choix. Ce sont vos données météos sur votre propre page web, pas celle d'un autre.
2. Mbell est responsive, c'est-à-dire qu'il est totalement optimisé et orienté mobile
3. En un simple clic, tout est traduit en anglais-français et toutes les unités sont convertis en km/h-mph °C/°F mm/in hPa/inHg. Vous pouvez même forcer l'affichage par défaut avec ces paramètres pour vos utilisateurs. A vous de décider.
4. Mbell va plus loin que les données proposées par Weatherlink : phases de la lune / calcul de l'évapotranspiration même sans capteur solaire - détection réel de l'ensoleillement/nuageux en fonction de votre capteur et de la position du soleil calculé en direct - détection du brouillard, brume, risque de neige, verglas... en fonction des valeurs de station
5. Toutes les données disponibles de votre station, même maximum/minimum journalier-mensuel-annuel sont visualisables en 1 seul affichage sans besoin de scroller : optimisation de l'affichage et un affichage couleur dynamique est possible pour visualiser les données en 1 coup d'oeil
6. Des millions de possibilités de configurations différents rendant chaque mbell unique (2 langues, 4 designs, 3 couleurs, avec ou sans icônes, un affichage jour-nuit, affichage de 1 à 10 lignes et chaque case peut afficher une donnée différente)
7. Mbell est un projet open source creative commons, avec un code source propre et clair, vous pouvez donc vous en servir comme brique de base pour coder votre propre affichage personnalisé sur votre site internet. Changez les couleurs, le design, tout ce que vous voulez.
8. Vous pouvez installer plusieurs mbell avec chacun des paramètres et affichages différents, en ne vous servant que d'1 seul bdd. Un mbell tout en anglais avec unités anglaise et un autre mbell en français. Un mbell sur 1 ligne pour la page d'accueil et un autre ailleurs plus complet. Tout est possible.

# Prérequis

* Disposer d'une station météo de la marque Davis Instruments avec datalogger IP (weatherlink v1 et v2) ou connexion USB (weatherlink v2)
* Disposer d'un hébergement internet
* Disposer d'1 base de données sur son hébergement internet

NOTE 1 : Si vous ne disposez ni d'hébergement internet et/ou ni de base de données, vous pouvez cependant installer Mbell sur votre ordinateur en local. Suivre dans ce cas la procédure d'installation avec localhost.

NOTE 2 : Une base de donnée est nécessaire depuis la version 2.0 de mbell, mais vous pouvez toutefois télécharger la version précédente, sans base de données, à cette adresse, avec mbell 1.6 : http://www.meteobell.com/mbell.php Attention cette version, bien que parfaitement opérationnelle, ne sera plus mis à jour et ne disposera donc pas des dernières évolutions depuis la version 2.0. Contrairement à la version 2.0, cette version 1.6, plus ancienne, nécessite une inscription obligatoire sur meteobell.com.


# Installation

1. Télécharger MBell sur Github (clic sur le bouton vert "Code" -> "Download ZIP")
2. Dézipper le fichier mbell-main.zip

NOTE 1 : le dossier "mbell-main" obtenus peut être renommé comme bon vous semble.


## Installation sur Internet

3. Avec un logiciel FTP (exemple FileZilla), installer le dossier "mbell-main" sur votre site internet
4. Aller à l'adresse url de votre site à l'emplacement de mbell : http://www.votre-site.com/mbell-main/
5. La procédure d'installation se lance automatiquement en vous guidant pas à pas

NOTE 1 : vous pouvez placer le dossier "mbell-main" à n'importe quel endroit de votre site.

NOTE 2 : les informations de connexions à votre base de données vous sont fournis par votre hébergeur. Il vous sera peut-être nécessaire de créer la base de données (avec PHPMyAdmin) si elle n'existe pas encore (clic sur "Nouvelle base de données"). Dans ce cas vous n'avez qu'à donner un nom de base de donnée et choisissez l'encodage "utf8_general_ci". Enfin préférez MariaDB que MySQL si possible.


## Installation en localhost

3. Avec un logiciel de serveur virtuel (Wamp ou EasyPHP) aller à l'emplacement du dossier "mbell-main" sur votre disque dur
4. La procédure d'installation se lance automatiquement en vous guidant pas à pas

NOTE 1 : La base de données en local doit avoir comme propriétés : Adresse = localhost / Utilisateur = root / Pas besoin de mot de passe / Comme pour l'installation Internet, le nom de la base de données doit être créé au préalable avec PHPMyAdmin (même procédure)


# Présentation Détaillée

[PDF - Présentation de MBell](http://www.meteobell.com/mbell/presentation/MBell_presentation.pdf)

![mbell description](http://www.meteobell.com/mbell/presentation/MBell_description.jpg)

![mbell technique](http://www.meteobell.com/mbell/presentation/MBell_technique.jpg)

![mbell cas utilisation](http://www.meteobell.com/mbell/presentation/MBell_cas_utilisation.jpg)

![mbell mld](http://www.meteobell.com/mbell/presentation/MBell_mld.jpg)

![mbell zone publique](http://www.meteobell.com/mbell/presentation/MBell_zone_publique.jpg)

![mbell menu](http://www.meteobell.com/mbell/presentation/MBell_menu.jpg)

![mbell zone administration](http://www.meteobell.com/mbell/presentation/MBell_admin.jpg)

![mbell zone options](http://www.meteobell.com/mbell/presentation/MBell_options.jpg)

![mbell zone défauts](http://www.meteobell.com/mbell/presentation/MBell_defaut.jpg)

![mbell zone configuration](http://www.meteobell.com/mbell/presentation/MBell_configuration.jpg)


     

Posté(e) hier à 09:59 · IP

 

MBell_intro.thumb.jpg.f78d2562a5238ae6e00993c251273314.jpg

 

Téléchargement de mbell : https://github.com/Networkbell/mbell
Description

MBell est un système de gestion de contenu (CMS - content management system) pour propriétaire de stations météos disposant d'une API au format json, leur permettant de diffuser leurs données météorologiques en temps réel sur leur propre hébergement internet.

 

Exemple de station météo utilisant mbell à cette adresse : http://www.meteobell.com/mbell/index.php

 
Quel est l'intérêt de MBell ? Pourquoi l'utiliser ?

    Contrairement à beaucoup d'autres services et au site weatherlink.com lui-même, mbell vous permet de consulter vos données météos directement depuis votre propre site internet, donc à l'adresse web de votre choix. Ce sont vos données météos sur votre propre page web, pas celle d'un autre.
    Mbell est responsive, c'est-à-dire qu'il est totalement optimisé et orienté mobile
    En un simple clic, tout est traduit en anglais-français et toutes les unités sont convertis en km/h-mph °C/°F mm/in hPa/inHg. Vous pouvez même forcer l'affichage par défaut avec ces paramètres pour vos utilisateurs. A vous de décider.
    Mbell va plus loin que les données proposées par Weatherlink : phases de la lune / calcul de l'évapotranspiration même sans capteur solaire - détection réel de l'ensoleillement/nuageux en fonction de votre capteur et de la position du soleil calculé en direct - détection du brouillard, brume, risque de neige, verglas... en fonction des valeurs de station
    Toutes les données disponibles de votre station, même maximum/minimum journalier-mensuel-annuel sont visualisables en 1 seul affichage sans besoin de scroller : optimisation de l'affichage et un affichage couleur dynamique est possible pour visualiser les données en 1 coup d'oeil
    Des millions de possibilités de configurations différents rendant chaque mbell unique (2 langues, 4 designs, 3 couleurs, avec ou sans icônes, un affichage jour-nuit, affichage de 1 à 10 lignes et chaque case peut afficher une donnée différente)
    Mbell est un projet open source creative commons, avec un code source propre et clair, vous pouvez donc vous en servir comme brique de base pour coder votre propre affichage personnalisé sur votre site internet. Changez les couleurs, le design, tout ce que vous voulez.
    Vous pouvez installer plusieurs mbell avec chacun des paramètres et affichages différents, en ne vous servant que d'1 seul bdd. Un mbell tout en anglais avec unités anglaises et un autre mbell en français. Un mbell sur 1 ligne pour la page d'accueil et un autre ailleurs plus complet. Tout est possible.

 
Prérequis

    Disposer d'une station météo de la marque Davis Instruments avec datalogger IP (weatherlink v1 et v2) ou connexion USB (weatherlink v2)
    Disposer d'un hébergement internet
    Disposer d'1 base de données sur son hébergement internet

 

NOTE 1 : Si vous ne disposez ni d'hébergement internet et/ou ni de base de données, vous pouvez cependant installer Mbell sur votre ordinateur en local. Suivre dans ce cas la procédure d'installation avec localhost.

 

NOTE 2 : Une base de donnée est nécessaire depuis la version 2.0 de mbell, mais vous pouvez toutefois télécharger la version précédente, sans base de données, à cette adresse, avec mbell 1.6 : http://www.meteobell.com/mbell.php Attention cette version, bien que parfaitement opérationnelle, ne sera plus mis à jour et ne disposera donc pas des dernières évolutions depuis la version 2.0. Contrairement à la version 2.0, cette version 1.6, plus ancienne, nécessite une inscription obligatoire sur meteobell.com.
Installation

    Télécharger MBell sur Github (clic sur le bouton vert "Code" -> "Download ZIP") : https://github.com/Networkbell/mbell
    Dézipper le fichier mbell-main.zip

 

NOTE 1 : le dossier "mbell-main" obtenus peut être renommé comme bon vous semble.
Installation sur Internet

    Avec un logiciel FTP (exemple FileZilla), déplacer le dossier "mbell-main" sur votre site internet
    Aller à l'adresse url de votre site à l'emplacement de mbell : http://www.votre-site.com/mbell-main/
    La procédure d'installation se lance automatiquement en vous guidant pas à pas

 

NOTE 1 : vous pouvez placer le dossier "mbell-main" à n'importe quel endroit de votre site.

 

NOTE 2 : les informations de connexions à votre base de données vous sont fournis par votre hébergeur. Il vous sera peut-être nécessaire de créer la base de données (avec PHPMyAdmin) si elle n'existe pas encore (clic sur "Nouvelle base de données"). Dans ce cas vous n'avez qu'à donner un nom de base de donnée et choisissez l'encodage "utf8_general_ci". Enfin préférez MariaDB que MySQL si possible.
Installation en localhost

    Avec un logiciel de serveur virtuel (Wamp ou EasyPHP) aller à l'emplacement du dossier "mbell-main" sur votre disque dur
    La procédure d'installation se lance automatiquement en vous guidant pas à pas

 

NOTE 1 : La base de données en local doit avoir comme propriétés : Adresse = localhost / Utilisateur = root / Pas besoin de mot de passe / Comme pour l'installation Internet, le nom de la base de données doit être créé au préalable avec PHPMyAdmin (même procédure)

 
Présentation Détaillée

PDF - Présentation de MBell

 

MBell_description.thumb.jpg.8888f21d6af58c0fbbbb3850f941cc44.jpg

 

MBell_technique.thumb.jpg.ec7cf6fbe8bc2f13b59d82c2ed071329.jpg

 

MBell_cas_utilisation.thumb.jpg.12ac636b5628cf2b52521651f838c6dc.jpg

 

MBell_mld.thumb.jpg.401df434c5c448e1f5dd4167e9373105.jpg

 

MBell_zone_publique.thumb.jpg.1751a16ea4e36138d317e1915120502b.jpg

 

MBell_menu.thumb.jpg.dffa30a2c60243651a1cd002736acf47.jpg

 

MBell_admin.thumb.jpg.5be90c109da0da9834314935996c63e5.jpg

 

MBell_options.thumb.jpg.01f28f27c9bb827a487ef55a0627684f.jpg

 

MBell_defaut.thumb.jpg.d892d55b2e2918a39e9682d08d4c8de2.jpg

 

MBell_configuration.thumb.jpg.8d139cf8fbf1252537a6c3425a1af452.jpg
 

# Installation Simplifiée Pas à Pas

La grande nouveauté de la version 2 de mbell est sa facilité d'installation pour un très grand nombre de configurations et hébergements différents. Terminé par exemple les problèmes des versions 1.0 à 1.6 avec le fichier "htaccess" qui dépendaient de chaque hébergement internet où mbell était installé. À la première utilisation, mbell détecte automatiquement s'il n'est pas installé. Dans ce cas, il lance la phase d'installation. Elle se déroule en différentes étapes et est très similaire à un CMS très connu : Wordpress.

 

1. D'abord on choisit la langue : français ou anglais (vous pourrez rechanger cela par la suite)
2. On installe ensuite la base de données (bdd) sur votre hébergement (ou en localhost). Vous devrez connaitre l'adresse de connexion de votre bdd, le nom d'utilisateur et le mot de passe utilisé pour se connecter à la bdd et enfin le nom de la bdd où mbell sera installé (vous devrez peut-être au préalable créer la bdd avec PHPMyAdmin si elle n'existe pas encore). Notez que si votre bdd est déjà utilisé, vous pouvez ajouter mbell dessus sans crainte. Ajoutez alors un prefixe de table. Vous pouvez même installer plusieurs mbell sur la même bdd, en changeant simplement le préfixe de table. Par défaut le préfixe de table utilisé est "mb_"
3. Différents tests ont lieu à cette étape pour créer les 4 tables nécessaires au fonctionnement de mbell sur votre hébergement internet et détecter les erreurs les plus courantes, en vous aidant à les réparer (problème de Chmod par ex). Si tout se passe bien, alors la bdd est installé, vous n'avez alors qu'à valider.
4. L'étape d'enregistrement de login - mot de passe - adresse mail. Elle sera nécessaire pour vous connecter à la zone d'administration de mbell
5. Une simple étape de vérification de connexion avec le login - mot de passe que vous venez d'inscrire.
6. Choisissez maintenant votre type de station. Différentes informations pour vous aider, vous sont alors données en fonction de votre type de station (weatherlink v1 ou v2 actuellement)
7. Inscription des informations de votre station météos (DID/KEY pour weatherlink v1 - DID/Password/Token pour weatherlink v2)
8. Si Mbell parvient à se connecter à votre station, alors vous avez un résumé des infos de votre station.

Mbell est installé. Vous arrivez alors dans la Zone Administration

 
 
# Installation Avancée

La phase d'installation va créer un fichier "**admin.php**" dans le dossier config. Pour relancer la phase d'installation, il suffit alors de supprimer ce fichier "admin.php". Notez que si vous utilisez les mêmes préfixes de tables, lors de cette nouvelle installation, toute la bdd sera écrasé (détruite puis recréé pour être exact). **Ne supprimez ou ne modifiez jamais le fichier "admin-backup.php"**. Vous pouvez par contre installer manuellement mbell en **copiant** ce fichier "admin-backup.php" et en renommant cette nouvelle copie "admin.php" puis en remplissant manuellement les informations demandées à l'intérieur de ce nouveau fichier. Tout est expliqué à l'intérieur du fichier pour vous aider à installer manuellement mbell. 

# Versions (2.0b)

* 2.0 - Initial Release
* 2.0a - Fix : Root Link - Change the root link
* 2.0b - Fix : Github Footer Link - Change the footer link to Github

