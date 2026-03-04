# TP3 : Sécurisation des VPS
## Objectif :  
L'objectif de ce TP est de sécuriser notre VPS. Pour cela, nous allons utiliser le [guide disponible sur le site d'OVH](https://help.ovhcloud.com/csm/fr-vps-security-tips?id=kb_article_view&sysparm_article=KB0047708#aller-plus-loin) (l'hebergeur de notre VPS).

Après avoir sécurisé le VPS, nous pourrons aussi le prendre en main et y mettre un site web statique grâce à Docker.

### étapes a suivre :  
- Mettre à jour le système d’exploitation,
- Modifier le port d’écoute SSH par défaut,
- Créer un utilisateur avec des droits restreints,
- Désactiver l’accès SSH de l’utilisateur root,
- Configurer le pare-feu,
- Installer Fail2ban et le configurer,
- Mise en place de l’authentification SSH par clé,
- Tester l’exemple “Hello World” du TP1,
- Déployer un site web statique dans un container Docker.

***

## Mettre à jour le système d’exploitation :  
Pour faire cela, il suffit juste de faire la commande : `sudo apt upgrade` et `sudo apt update` pour mettre à jour Debian et les app installées.

Mise à jours de Debian : 
```sh
debian@vps-12de907d:/home/william$ sudo apt upgrade
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Calculating upgrade... Done
The following packages will be upgraded:
  docker-compose-plugin
1 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
Need to get 7847 kB of archives.
After this operation, 217 kB of additional disk space will be used.
Do you want to continue? [Y/n]
Get:1 https://download.docker.com/linux/debian bookworm/stable amd64 docker-compose-plugin amd64 5.1.0-1~debian.12~bookworm [7847 kB]
Fetched 7847 kB in 0s (33.4 MB/s)
Reading changelogs... Done
(Reading database ... 28632 files and directories currently installed.)
Preparing to unpack .../docker-compose-plugin_5.1.0-1~debian.12~bookworm_amd64.deb ...
Unpacking docker-compose-plugin (5.1.0-1~debian.12~bookworm) over (5.0.2-1~debian.12~bookworm) ...
Setting up docker-compose-plugin (5.1.0-1~debian.12~bookworm) ...
```

Mise à jours des app : 
```sh
debian@vps-12de907d:/home/william$ sudo apt update
Get:1 file:/etc/apt/mirrors/debian.list Mirrorlist [30 B]
Get:5 file:/etc/apt/mirrors/debian-security.list Mirrorlist [39 B]
Hit:7 https://download.docker.com/linux/debian bookworm InRelease
Hit:2 https://deb.debian.org/debian bookworm InRelease
Get:3 https://deb.debian.org/debian bookworm-updates InRelease [55.4 kB]
Get:4 https://deb.debian.org/debian bookworm-backports InRelease [59.4 kB]
Hit:6 https://deb.debian.org/debian-security bookworm-security InRelease
Fetched 115 kB in 1s (211 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
1 package can be upgraded. Run 'apt list --upgradable' to see it.
W: https://download.docker.com/linux/debian/dists/bookworm/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
```

***

## Modifier le port d’écoute SSH par défaut : 
Il est tres important pour la sécurité de notre VPS de changer le port par défaut de SSH car pour s'y connecter il faut donc connaître le bon port ce qui reduit le risque de se faire piraté.

Pour le changé, il faut se rendre dans le fichier de configuration du SSH `sudo nano /etc/ssh/sshd_config`, et modifier la ligne avec `#Port 22` en retirant le commentaire et en mettant un numéro de port disponible (Ex : `Port 5678`)
<img width="1477" height="712" alt="image" src="https://github.com/user-attachments/assets/faa6f7e5-9dae-4ea1-8efb-09ccc16d4b6e" />

apres avoir changé le port, vous devez redémarrer SSH en utilisant la commande `sudo systemctl restart sshd`. essayez de vous connecter en utilisant un autre terminal, sans fermer l'ancien pour s'assurer que tout fonctionne bien.  Maintenant pour se connecter nous devons préciser le port que nous utilisons en ajoutant ` -p le_nouveau_port` (Ex : `ssh moi@1.1.1.1 -p 5678`).

***

## Créer un utilisateur avec des droits restreints : 
Pour des raisons de sécurité, il faut éviter d'utiliser des utilisateurs avec des droits administrateur si nous n'en n'avons pas besoin, car utiliser l'utilisateur **Root** ou un equivalant au quotidien peux être très dangereux en cas de piratage. C'est pour cela que nous allons créé un utilisateur avec des droits restreints.

Pour faire cela, il faut faire `sudo adduser Nom_de_l_utilisateur`, ensuite, entré le mot de passe. apres cela, il demandera plein d'informations qu'on peut passer en appuyant sur **Enter** plusieurs fois.
```sh
debian@vps-12de907d:~$ sudo adduser userexemple
Adding user `userexemple' ...
Adding new group `userexemple' (1002) ...
Adding new user `userexemple' (1002) with group `userexemple (1002)' ...
Creating home directory `/home/userexemple' ...
Copying files from `/etc/skel' ...
New password:
Retype new password:
passwd: password updated successfully
Changing the user information for userexemple
Enter the new value, or press ENTER for the default
        Full Name []:
        Room Number []:
        Work Phone []:
        Home Phone []:
        Other []:
Is the information correct? [Y/n]
Adding new user `userexemple' to supplemental / extra groups `users' ...
Adding user `userexemple' to group `users' ...
```

Apres l'avoir créé, on peut l'ajouter au groupe docker avec : `sudo usermod -aG docker userexemple`. maintenant, il faut vérifier si on a bien été rajouté au groupe grâce à la commande `groups userexemple` et les différents groupes devraient s'afficher.
```sh
debian@vps-12de907d:~$ groups william
william : william sudo users docker
```

une fois fait, il faut tester que la connection SSH avec le nouvelle user fonctionne bien.

***

## Désactiver l’accès SSH de l’utilisateur root : 
Pour s'assurer qu'on ne puisse pas se connecter en tant que root sur notre VPS, il est important d'empêché la connection de l'utilisateur **Root** par SSH pour qu'on puisse devenir Root seulement si l'on est deja connecté sous un autres utilisateur.

Pour ce faire, nous allons retourné dans le fichier de configuration du SSH `sudo nano /etc/ssh/sshd_config` et mettre le `PermitRootLogin` sur **no**.
<img width="1472" height="704" alt="image" src="https://github.com/user-attachments/assets/1d2af990-74a1-4a3c-9890-31e9831753dd" />

Puis on redémarrer SSH avec `sudo systemctl restart ssh`. Pensez bien à testé que tout fonctionne avant de vous déconnectés.

***

## Configurer le pare-feu : 
Pour le pare-feu, nous allons utiliser **ufw**. Donc la première étape est de l'installer avec `sudo apt install ufw`.  
ensuite, nous devons configurer les différentes choses à laisser passer : 
- le port SSH utilisé,
- le port DNS
- et bloquer l'écoute des autres ports vers l'extérieur

```sh
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 5678/tcp
sudo ufw allow 53
```
Et pour finir, `sudo ufw enable` et `sudo ufw status verbose` pour activer le pare-feu et vérifier qu'il fonctionne bien.
<img width="713" height="320" alt="image" src="https://github.com/user-attachments/assets/30d090e5-95e3-4a93-aaef-7b1ebc6b5128" />  
**Attention**, essayez de vous connecter avec un nouveau terminal avant de quitter votre session. Si vous n'avez pas bien accepté votre port SSH, vous ne pourrez plus vous connecter.

***

## Installer Fail2ban et le configurer : 
Fail2ban va nous servir à renforcer la sécurité de notre VPS en le protégeant du **brute force**.  
Dans ma configuration, après 3 tentatives de connexion, nous sommes bannis du VPS pendant 10 min.

Pour commencer, il faut installer Fail2Ban (`sudo apt install fail2ban`). Ensuite, on va créer un nouveau fichier de configurations, car c'est plus facile que de modifier celui déjà proposé -> `sudo nano /etc/fail2ban/jail.local`. Dedans, nous pouvons mettre ceci :
```sh
[DEFAULT]
bantime  = 10m
findtime = 10m
maxretry = 3
backend  = systemd

[sshd]
enabled = true
port    = 5678
```
Il est bien sûr important de changer le port par le nouveau port SSH. Nous pouvons aussi changer le temps de bannissement avec **bantime** et le nombre d'essais avec **maxretry**.

Une fois la configuration terminée, nous pouvons redémarrer fail2ban avec `sudo systemctl restart fail2ban` et verifier si il fonctionne bien avec `sudo systemctl status fail2ban`.  
<img width="1437" height="378" alt="image" src="https://github.com/user-attachments/assets/872f7369-52b3-4688-9345-14ed30242a3d" />

***

## Mise en place de l’authentification SSH par clé : 
Pour garder la clef sur Windows, un tutoriel très complet est disponible sur le site d'[OVH](https://help.ovhcloud.com/csm/fr-dedicated-servers-creating-ssh-keys?id=kb_article_view&sysparm_article=KB0043385). et pour lier cette clef à votre VPS, il vous suffit juste de coller cette ligne super compliquée après la ligne qui vous permet de vous connecter à votre VPS :
`type <le chemin d'acces vers votre fichier .pub> | <votre connection SSH> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"`  
Ex : 
```sh
type "C:\Users\wills\.ssh\id_ed25519.pub" | ssh -p 5678 debian@1.1.1.1 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Après cela, nous pouvons désactiver le mdp en nous rendant dans le fichier de configuration de SSH (ENCORE) `sudo nano /etc/ssh/sshd_config` et mettre le `PasswordAuthentication` sur **no**. On redémarre `sudo systemctl restart ssh` tout ça sans oublier de tester avant de se déconnecter.

***

## Tester l’exemple “Hello World” du TP1 : 
pour faire cela, c'est tres symple, nous devons juste faire un run de l'image **hello-world** (`docker run hello-world`).  
<img width="968" height="673" alt="image" src="https://github.com/user-attachments/assets/9ab1c741-ea60-4514-a7c7-067323d6b1a4" />

et en faisant un `docker container ls -a` on voit bien qu'un container a été construit sur base de l'images **hello-world**.
```sh
william@vps-12de907d:~$ docker container ls -a
CONTAINER ID   IMAGE         COMMAND    CREATED         STATUS                     PORTS     NAMES
91107af17d60   hello-world   "/hello"   4 minutes ago   Exited (0) 4 minutes ago             youthful_joliot
```

***

## Déployer un site web statique dans un container Docker : 
La premiere chose a faire est d'autoriser le port 80 au niveau du fire-wall pour que le site soit publique.
```sh
sudo sfw allow 80/tcp
sudo ufw reload
sudo ufw status verbose
```
et on verifie bien que le port 80 soit en **ALLOW IN** et que le status soit **active**.  
<img width="711" height="453" alt="image" src="https://github.com/user-attachments/assets/3e29fac9-e751-491b-b801-742bf9faeb8a" />

Ensuite, nous allons créé un **index.html** dans le dossier on nous compterons mettre tout les fichier du site. nous pouvons mettre sa dans le site.
```html
<!DOCTYPE html>
<html>
<head>
    <title>Mon Site Ultra Basic</title>
</head>

<body>

    <h1>Bienvenue</h1>

    <p>Ceci est un site HTML très simple.</p>

    <h2>Une liste</h2>
    <ul>
        <li>HTML</li>
        <li>Rien d'autre</li>
        <li>Vraiment rien</li>
    </ul>

    <h2>Un bouton</h2>
    <button>Je ne fais rien</button>

</body>
</html>
```
et maintenant, nous pouvons lancer le docker dans le dossier avec un volume (`-v $(pwd):/usr/share/nginx/html`) le dossier local devient le dossier nginix.
```docker run -d -p 80:80 \ -v $(pwd):/usr/share/nginx/html \ --name monsite nginx```

Une fois cela fait, il ne nous reste plus qu'a aller sur l'ip de notre VPS pour voir notre site.
<img width="1919" height="500" alt="image" src="https://github.com/user-attachments/assets/f4f9c6ce-729c-4b68-a589-02c5b19889eb" />
