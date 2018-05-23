# Pour Ubuntu

Il faut ajouter le dépôt de Launchpad :
<pre class="console">sudo add-apt-repository ppa:jerome-ortais/ppa</pre>
Puis télécharger la clef gpg :
<pre class="console">sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 9B245E3CCC82CBA7</pre>
Mettre à jour la base de données des paquets :
<pre class="console">sudo apt-get update</pre>
Puis il suffit d'installer le paquet [pyromaths](apt://pyromaths).

_Note: la version de pyromaths se mettra automatiquement à jour à l'avenir._

# Pour Debian

Il existe un dépôt pour Pyromaths. Voici la démarche à suivre pour en profiter.
Vous pouvez par exemple ouvrir une console et copier/coller les lignes suivantes :

1. Créer le fichier /etc/apt/sources.list.d/pyromaths.sources.list en tant que root avec le contenu suivant :  <br/>*deb http://ppa.launchpad.net/jerome-ortais/ppa/ubuntu bionic main <br/>deb-src http://ppa.launchpad.net/jerome-ortais/ppa/ubuntu bionic main*<pre class="console">sudo tee /etc/apt/sources.list.d/pyromaths.sources.list << EOF <br/>deb http://ppa.launchpad.net/jerome-ortais/ppa/ubuntu bionic main <br/>deb-src http://ppa.launchpad.net/jerome-ortais/ppa/ubuntu bionic main <br/>EOF</pre>
1. Inclure la clé PGP dans le gestionnaire de paquets :
<br/><pre class="console">sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 9B245E3CCC82CBA7</pre>
1. Mettre à jour les sources : <pre class="console">sudo apt-get update</pre>
1. Installer Pyromaths : <pre class="console">sudo apt-get install pyromaths</pre>

Cette installation inclura toutes les dépendances nécessaires à l’exécution de Pyromaths (PyQt4 et LaTeX). De plus, les mises à jours s’effectueront automatiquement par la suite.

Vous retrouverez Pyromaths dans le menu _Applications / Éducation_ sous Gnome.

# RPM et DEB

Pour les distributions utilisant le format RPM ou DEB, téléchargez le fichier qui vous convient dans la rubrique "Téléchargement":/telecharger/ de Pyromaths. Il vous faudra ensuite consulter régulièrement le site pour vous tenir au courant des mises à jour.

Les dépendances sont les suivantes :

* python-qt4,
* python-lxml,
* texlive-pstricks,
* texlive-latex-base,
* texlive-latex-extra,
* texlive-fonts-recommended,
* texlive-latex-recommended. 

Vous retrouverez Pyromaths dans le menu _Applications / Éducation_ sous Gnome.

# Et les autres ?

Les autres devront utiliser directement les sources.