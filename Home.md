🌐 Partager un dossier entre Zorin OS et Windows avec Samba

🖥️ Objectif

Configurer un partage de fichiers entre une machine Linux (Zorin OS) et une machine Windows via le protocole Samba, dans un réseau local en mode hôte-only (VM)

🔧 Partie 1 : Configuration de Samba sur Zorin OS
1. Ouvrir un terminal et passer en administrateur

~

    sudo su

~

2. Mettre à jour les paquets et installer Samba

~

    apt-get update

    apt install samba -y

~

3. Créer le dossier à partager

Affichez les fichiers existants et naviguez :

~

    ls

    cd ..

    ls

~


Puis créez un dossier :

~

     mkdir nom_du_dossier_partagé

     ls

~

Changer les droits d’accès pour que tout le monde puisse y accéder :

~

    chmod 777 nom_du_dossier_partagé

~


4. Vérifier et sauvegarder le fichier de configuration de Samba

Allez dans le dossier de configuration :

~

    cd /etc/samba

    ls

~

Assurez-vous que le fichier smb.conf est présent. Ouvrez-le :

~

    gedit smb.conf

~

Faites une sauvegarde par précaution :

~

    cp smb.conf smb.conf.save

    ls

~


5. Créer un groupe et un utilisateur Samba

~

    groupadd nom_du_groupe

    useradd -m -g nom_du_groupe nom_utilisateur

~

Attribuer un mot de passe Samba :

~

    smbpasswd -a nom_utilisateur

~


6. Configurer le partage Samba

Ouvrez à nouveau le fichier de configuration :

~

    gedit smb.conf

~

Ajoutez ceci à la fin :


[nom_du_dossier_partage]

comment = Partage Samba

path = /home/nom_du_dossier_partagé

valid users = @nom_du_groupe

browseable = yes

read only = no

writable = yes

create mask = 0777

 Définit les droits des fichiers créés :

-0777 = tous les droits (lecture, écriture, exécution) pour propriétaire, groupe et autres

-0770 = tous les droits pour propriétaire et groupe, rien pour les autres
 
-0755 = tous les droits pour propriétaire, lecture/exécution pour groupe et autres

-0740 = tous les droits pour propriétaire, lecture pour groupe, rien pour les autres


directory mask = 0777


-Même principe que create mask, mais pour les dossiers


Copiez-collez ce bloc si vous voulez ajouter d’autres dossiers à partager.


que la lectur : 


   [nom_du_dossier_partage]

   comment = Partage Samba

   path = /home/nom_du_dossier_partagé

   valid users = @nom_du_groupe

   browseable = yes

   read only = yes

   writable = no

   create mask = 0444

   directory mask = 0444





7. Redémarrer les services Samba


~

    /etc/init.d/smbd restart

    /etc/init.d/nmbd restart

~

Vérifier que le service est actif :

~

    /etc/init.d/smbd status

~


🌐 Partie 2 : Paramétrer le réseau en mode hôte-only

Côté Zorin (VM)

Aller dans les paramètres de la machine virtuelle > Réseau > passer en Hôte-only.



Configurer manuellement l’IP :



IP : 192.168.10.1



Masque : 255.255.255.0




Côté Windows (client)

Aller dans :



Paramètres > Réseau et Internet > Ethernet > Modifier l’adresse IP


Entrer manuellement :



IP : 192.168.10.5



Masque : 255.255.255.0



Désactiver temporairement le pare-feu.




Tester la connexion entre les deux machines

Sur Windows :

~

    ping 192.168.10.1

~

Sur Zorin :

~

    ping 192.168.10.5

~

Utilisez Ctrl + C pour stopper le ping.


🗂️ Partie 3 : Accéder au dossier depuis Windows

Ouvrez l’Explorateur de fichiers.



Dans la barre d’adresse, tapez :



~

    \\192.168.10.1

~

Le dossier partagé apparaît. Double-cliquez, entrez les identifiants, puis créez un dossier pour tester.




🔁 Vérification dans les deux sens

Retournez sur Zorin :

~

    cd /home/nom_du_dossier_partagé

    ls

~

Créez un dossier pour tester le partage dans l’autre sens :

~

    mkdir test

    ls

~


Vérifiez que le dossier "test" apparaît aussi sur Windows.



