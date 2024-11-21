
# Identification du problème

    Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

L'utilisateur sur la machine "direction" ne peut pas accéder à internet, et de plus il ne possède pas d'adresse IP.

Pour vérifier l'accès à internet, j'ai effectué la commande ping www.google.com. Sur le terminal, j'ai également constaté que le DHCP ne fonctionnait pas correctement puisque nous pouvons observer qu'il effectue des requêtes Discover mais il n'obtient aucune IP en retour.

![Capture d’écran du 2024-11-21 05-38-42](https://github.com/user-attachments/assets/8d92b371-5d13-4ec3-bac9-03c3022317ca)

Donc le DNS ne fonctionne pas, une première piste serait de penser qu'il ne possède pas d'IP et qu'il s'agit d'un problème d'adressage DHCP.

Je veux m'assurer qu'il ne possédait aucune adresse IP, alors, j'ai effectué la commande "ip a". Normalement, cette étape peut être ignoré puisque nous devinons qu'il n'en possède pas grâce à l'image ci-dessus. Il a effectué plusieu  rs requêtes Discover (DHCP) pour obtenir une adresse IP mais sans succès. Un message confirme qu'il n'a pas reçu d'adresse IP par le DHCP "failed to get a dhcp lease"

![Capture d’écran du 2024-11-21 05-39-29](https://github.com/user-attachments/assets/4f46d92d-87a0-44d9-9aa9-1f8f0a1b1f18)

La capture ci-dessus montre qu'il n'y a aucune adresse IP attribuée. Nous verrons plus tard une capture similaire avec une adresse IP attribuée à cette machine pour que vous puissiez voir la différence.

# Collecte des symptômes
  
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 

    Nommez-le
    Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
    Donnez un screenshot de l'output obtenu 
    Indiquez ce que vous déduisez de cet output

## Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 

# Description du problème 

    Où se trouve l'erreur?   
    Quel est le lien entre les symptômes et cette erreur? 

# Proposition de solution 

    Que faire pour régler le problème? 
    Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 