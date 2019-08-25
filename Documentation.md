## Lancer le bot
 - 0 Installer [nodejs](https://nodejs.org/fr/)
 - 1 Télécharger l'archive du projet.
 - 2 Extraire le projet
 - 3 Aller dans le répertoir du projet à partir de la console (command prompt pour Windows, shell pour linux, terminal pour macOS)
 - 4 Faire `npm i` dans la console 
 - 5 Renommer `.env.dist` en `.env`, puis y mettre vos tokens d'API
 - 6 Remplissez les champs dans la config
 - 7 Executer le bot à l'aide de la commande `npm start`


## Documentation des commandes
### Addon Pack:
  Description : Permet de d'avoir un pack d'addon correspondant à une certaine version de Minecraft.
  Regex : `/add?ons?(-|_)?pack|pack(-|_)?add?ons?/gimu`
  Utilisation : .addon-pack <votre version de serveur>
  Exemple : .addon-pack 1.14

### Automatic Messages:
  Description : Envoyer un message prédéfini parmis ceux-là : `%s`. Merci de ne pas abuser de cette commande, et de l'utiliser seulement si besoin.
  Regex : `/auto(mati(que|c))?(-|_)?(messages?|msg)?/gimu`
  Utilisation : .automsg <nom du message>
  Exemple : .automsg asktoask

### Code:
  Description : Permet de mettre votre code dans un block de code.
  Regex : `/(code|balise)/gimu`
  Utilisation : .code <votre code>
  Exemple : .code broadcast "Yeah!"

### Error Finder:
  Description : Commande qui permet de vous aider à régler les erreurs que vous pouvez avoir lorsque vous faites /sk reload. Attention, cette commande est en BETA, donc le pourcentage de précision n'est pas garanti à 100%. Il se peut aussi que certaines erreur ne soit pas disponibles.
  Regex : `/(find(_|-)?my(_|-)?err(or)?|trouve(_|-)?mon(_|-)?err(eure?)?)/gimu`
  Utilisation : .findmyerror <votre erreur>
  Exemple : .findmyerror Can't compare 'if arg 1' with a text

### Help:
  Description : Afficher la page d'aide de toutes les commandes de Swan, ou donne des informations sur une commande spécifique.
  Regex : `/(help|aide)/gimu`
  Utilisation : .help [<commande | page>]
  Exemple : .help ping,help,help 4

### Links:
  Description : Avoir plusieurs liens importants relatifs à Skript, tels que des documentations, des forums, des liens de téléchargement, des discords...
  Regex : `/(link|lien)s?/gimu`
  Utilisation : .link [<la page que vous souhaitez>]
  Exemple : .link 3

### Mathematiques:
  Description : Permet de tester une expression mathématique en Skript.
  Regex : `/(math((é|e)matique)?s?|eval(uation)?)/gimu`
  Utilisation : .math <expression mathématique de skript>
  Exemple : .math sqrt(12) + 18 - abs(-13)

### Ping:
  Description : Permet de savoir la latence entre vous et le bot.
  Regex : `/(ping|ms)/gimu`
  Utilisation : .ping
  Exemple : .ping

### Rules:
  Description : Permet de notifier un rôle qui n'est pas mentionnable.
  Regex : `/(rule|r(e|è)gle)s?/gimu`
  Utilisation : .rule <règle>
  Exemple : .rule 2

### Statistics:
  Description : Avoir diverses statistiques sur le bot et le serveur.
  Regex : `/stat(isti(c|que))?s?/gimu`
  Utilisation : .statistique
  Exemple : .statistique

### Toggle role notification:
  Description : Permet de vous mettre ou de vous enlever le rôle Notifications Évenement.
  Regex : `/(add|give|ask|toggle|remove)(-|_)?notif(ication)?(-|_)?role/gimu`
  Utilisation : .toggle-notif-role
  Exemple : .toggle-notif-role

### 8ball:
  Description : Le bot répondra par Oui ou Non à une n'importe quelle question que vous lui posez ! Réponse sûre garantie à 7%
  Regex : `/(?:8|eight)-?ball/gimu`
  Utilisation : .8ball <question>
  Exemple : .8ball suis-je le plus beau ?

### poll:
  Description : Lancer un sondage temporaire par lequel on peut répondre Oui ou Non.
  Regex : `/poll|vote|sond(?:age)?/gimu`
  Utilisation : .poll <durée> [description avec espaces]
  Exemple : .poll 10min Mon_titre Ma description

### addonInfo:
  Description : Obtenir diverses informations sur un addon, telles que son auteur, sa dernière version, un lien de téléchargement, si l'addon est déprecié, les dépendances...
  Regex : `/a(?:dd?ons?)?-?infos?/gimu`
  Utilisation : .addon-info <addon>
  Exemple : .addon-info skquery-lime,addonsinfos -list,addoninfo mirror

### playerinfo:
  Description : Afficher diverses informations sur un certain joueur, que vous avez définit par son pseudo minecraft.
  Regex : `/(?:player|joueur)-?info(?:rmation)?s?/gimu`
  Utilisation : .player-info <pseudo>
  Exemple : .player-info noftaly

### serverinfo:
  Description : Afficher diverses informations sur un certain serveur minecraft, selon son IP.
  Regex : `/se?rv(?:eu?r)?-?info(?:rmation)?s?/gimu`
  Utilisation : .serveur-info <IP>
  Exemple : .serv-info hypixel.net

### skriptinfo:
  Description : Avoir diverses informations sur Skript, telles que sa version actuelle, un lien de téléchargement, les versions de Skript à utiliser selon la version minecraft...
  Regex : `/s(?:k|c)(?:ript?)?-?infos?/gimu`
  Utilisation : .skript-info
  Exemple : .skriptInfo

### userinfo:
  Description : Commande userinfo
  Regex : `/(?:user|utilisateur)-?info(?:rmation)?s?-?(?:utilisateur)?s?/gimu`
  Utilisation : .user-info <@mention | ID>
  Exemple : .userinfo @noftaly,user-infos 188341077902753794

### Ban:
  Description : Appliquer une restriction du discord à un joueur.
  Regex : `/ban/gimu`
  Utilisation : .ban <@mention | ID> <durée> <raison>
  Exemple : .ban @AlexLew 5d Une raison valable... ou non

### ghostping:
  Description : Commande ghostping
  Regex : `/ghostping/gimu`
  Utilisation : .ghostping @mention
  Exemple : .ghostping @Vengelis_ le FISC

### Mute:
  Description : Rendre muet un joueur dans les salons d'aide.
  Regex : `/mute/gimu`
  Utilisation : .mute <@mention | ID> <durée> <raison>
  Exemple : .mute @AlexLew 5d Une raison plus ou moins valable

### Purge:
  Description : Supprimer X messages dans un channel, selon un certain utilisateur ou non. La limite est fixée à 100.
  Regex : `/purge/gimu`
  Utilisation : .purge [<@mention>]
  Exemple : .purge @utilisateur 20

### Tag Role:
  Description : Permet de notifier un rôle qui n'est pas mentionnable.
  Regex : `/(tag|mention|notif)(-|_)?role/gimu`
  Utilisation : .tag-role <rôle>
  Exemple : .tagrole Notifications Évènements

### Unban:
  Description : Retirer une restriction du discord à un joueur.
  Regex : `/unban/gimu`
  Utilisation : .unban <@mention | ID> <raison>
  Exemple : .unban @Acenox Oups je voulais ban qqun d'autre

### Unmute:
  Description : Redonner la parole à un joueur dans les salons d'aide.
  Regex : `/unmute/gimu`
  Utilisation : .unmute <@mention | ID> <raison>
  Exemple : .unmute @4rno G mété tronpé hé

### Warn:
  Description : Donner un avertissement à un joueur.
  Regex : `/warn/gimu`
  Utilisation : .warn <@mention | ID> <raison>
  Exemple : .warn @polymeth Langage incorrect
