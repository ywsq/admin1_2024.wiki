
# Identification du problème

    Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

Je n'arrive pas à accéder à www.google.com avec la commande ping www.google.com. Le problème persiste malgré le fait que j'éteigne et rallume la machine.

# Collecte des symptômes
  
    Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 

    Nommez-le
    Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
    Donnez un screenshot de l'output obtenu 
    Indiquez ce que vous déduisez de cet output

L'utilisateur sur la machine "direction" ne peut pas accéder à www.google.com, et de plus il ne possède pas d'adresse IP.

Pour vérifier l'accès au nom de domaine, j'ai effectué la commande ping www.google.com. Sur le terminal, j'ai également constaté que le DHCP ne fonctionnait pas correctement puisque nous pouvons observer qu'il effectue des requêtes Discover mais il n'obtient aucune IP en retour.

![Capture d’écran du 2024-11-21 05-38-42](https://github.com/user-attachments/assets/8d92b371-5d13-4ec3-bac9-03c3022317ca)

## Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 


# Description du problème 

Donc le DNS ne fonctionne pas, une première piste serait de penser qu'il ne possède pas d'IP et qu'il s'agit d'un problème d'adressage DHCP.

Je veux m'assurer qu'il ne possédait aucune adresse IP, alors, j'ai effectué la commande "ip a". Normalement, cette étape peut être ignoré puisque nous devinons qu'il n'en possède pas grâce à l'image ci-dessus. Il a effectué plusieu  rs requêtes Discover (DHCP) pour obtenir une adresse IP mais sans succès. Un message confirme qu'il n'a pas reçu d'adresse IP par le DHCP "failed to get a dhcp lease"

![Capture d’écran du 2024-11-21 05-39-29](https://github.com/user-attachments/assets/4f46d92d-87a0-44d9-9aa9-1f8f0a1b1f18)

La capture ci-dessus montre qu'il n'y a aucune adresse IP attribuée. Nous verrons plus tard une capture similaire avec une adresse IP attribuée à cette machine pour que vous puissiez voir la différence.

J'ai également fait une trace wireshark sur la direction afin d'analyser les requêtes DHCP. On peut constater sur l'image ci-dessous que les requêtes sont des Discover. Une demande d'adresse IP complète se compose de 4 étapes (DORA) Discover, Offer, Request et Ack, ici la machine direction effectue la même requête Discover en boucle.

![Capture d’écran du 2024-11-21 05-40-07](https://github.com/user-attachments/assets/33ca3f2c-6174-4f29-9491-cbcc94ea0108)

Je suis allé sur le terminal de la machine DHCP pour voir la configuration du service DHCP (etc/dhcpd/dhcpd.conf). Le fichier semble bien configuré, je lance donc la commande pour activer le service DHCP ("dhcpd -cf dhcpd.conf" puisque je suis déjà dans le fichier dhcp je ne dois pas écrire "dhcpd -cf **etc/dhcp/dhcpd.conf**"). 


![Capture d’écran du 2024-11-21 07-27-17](https://github.com/user-attachments/assets/5bde8af2-8491-4476-acef-1b3a83cb04a5)

Le serveur DHCP est maintenant actif, il faut maintenant retourner sur la machine direction pour voir si le ping fonctionne.

De retour sur la machine direction, je tape la commande ping www.google.com pour voir si ça fonctionne maintenant.

![Capture d’écran du 2024-11-21 05-47-44](https://github.com/user-attachments/assets/8e3f3f4c-cf30-4a07-99d4-851ac4e4c9b4)

On peut voir sur la capture ci-dessus que la résolution DNS ne fonctionne toujours pas pour le nom de domaine www.google.com. En effet, le problème persiste, d'après moi le problème n'est pas dû au DHCP puisque j'ai vérifié la configuration du fichier dhcpd.conf et le service DHCP est démarré. Par précaution, j'ai vérifié si l'adresse IP a bien été attribuée avec la commande **ip a**. On constate qu'il y a bien une adresse IP attribuée. Cela m'amène à penser que le problème pourrait venir du serveur DNS.

Je suis allé dans le terminal du serveur DNS et le service n'était pas en cours. J'ai alors démarré le service avec la commande **named -g**.

![Capture d’écran du 2024-11-21 05-48-41](https://github.com/user-attachments/assets/87e8d39b-c96a-474c-a26e-155fa91448a0)

Normalement le problème devrait être résolu puisque le poste direction a une adresse IP grâce au DHCP et le service DNS est en cours. Je vais sur le terminal de la direction et je tape la commande **ping www.google.com**.

![Capture d’écran du 2024-11-21 05-49-28](https://github.com/user-attachments/assets/486864f2-411b-4e34-aaec-6a83f356f383)

Malheureusement, sur le poste direction je constate que le domaine www.google.com n'est pas accessible. Je suis retourné sur le terminal du serveur DNS et j'ai observé le message de la capture ci-dessus.

Je vais alors vérifier la configuration du service DNS dans le fichier named.conf. En effet, dès les premières lignes je remarque une erreur dans le range pour lequel le service DNS est autorisé.

![Capture d’écran du 2024-11-21 05-51-39](https://github.com/user-attachments/assets/cff93c1c-8f76-4f91-8be1-27e6c1680356)



# Proposition de solution 

D'après moi l'erreur survient car aucune machine du réseau actuel n'est autorisé à faire de requêtes. Ce qui empêche donc la machine direction de **ping** www.google.com.
Bien que la machine direction possède une adresse IP grâce au DHCP et que le service DNS soit activé, il n'est pas possible pour la machine direction d'effectuer de requêtes car son adresse IP dynamique est 192.168.0.10. Or, les machines autorisées à effectuer des requêtes devaient être dans le réseau 192.168.1.0/24.

La solution serait d'aller dans les options de configuration du DNS dans le fichier named.conf. En effet, la plage d'adresses autorisée à faire des requêtes récursives doit être 192.168.0.0/24 et non 192.168.1.0/24 comme il est indiqué initialement.

    Que faire pour régler le problème? 
    Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 