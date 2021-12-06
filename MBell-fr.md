![mbell intro](http://www.meteobell.com/mbell/presentation/MBell_intro.jpg)

# Description

MBell est un système de gestion de contenu (CMS - content management system) pour propriétaire de stations météos disposant d'une API au format json, leur permettant de diffuser leurs données météorologiques en temps réel sur leur propre hébergement internet.

Exemple de station météo utilisant mbell à cette adresse : http://www.meteobell.com/mbell/index.php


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


# Versions (2.0b)

* 2.0 - Initial Release
* 2.0a - Fix : Root Link - Change the root link
* 2.0b - Fix : Github Footer Link - Change the footer link to Github

