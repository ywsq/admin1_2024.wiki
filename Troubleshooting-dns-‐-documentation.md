# Élève
WASIQ YASSA 25/11 3TL1

# Situtation 1

## Identification du problème

Je n'arrive pas à accéder à www.google.com avec la commande ping www.google.com. Le problème persiste malgré le fait que j'éteigne et rallume la machine.

## Collecte des symptômes

L'utilisateur sur la machine "direction" ne peut pas accéder à www.google.com, et de plus il ne possède pas d'adresse IP.

Pour vérifier l'accès au nom de domaine, j'ai effectué la commande ping www.google.com. Sur le terminal, j'ai également constaté que le DHCP ne fonctionnait pas correctement puisque nous pouvons observer qu'il effectue des requêtes Discover mais il n'obtient aucune IP en retour.

![Capture d’écran du 2024-11-21 05-38-42](https://github.com/user-attachments/assets/8d92b371-5d13-4ec3-bac9-03c3022317ca)

Donc le DNS ne fonctionne pas, une première piste serait de penser qu'il ne possède pas d'IP et qu'il s'agit d'un problème d'adressage DHCP.

Je veux m'assurer qu'il ne possédait aucune adresse IP, alors, j'ai effectué la commande "ip a". Normalement, cette étape peut être ignoré puisque nous devinons qu'il n'en possède pas grâce à l'image ci-dessus. Il a effectué plusieu  rs requêtes Discover (DHCP) pour obtenir une adresse IP mais sans succès. Un message confirme qu'il n'a pas reçu d'adresse IP par le DHCP "failed to get a dhcp lease"

![Capture d’écran du 2024-11-21 05-39-29](https://github.com/user-attachments/assets/4f46d92d-87a0-44d9-9aa9-1f8f0a1b1f18)

La capture ci-dessus montre qu'il n'y a aucune adresse IP attribuée. Nous verrons plus tard une capture similaire avec une adresse IP attribuée à cette machine pour que vous puissiez voir la différence.

J'ai également fait une trace wireshark sur la direction afin d'analyser les requêtes DHCP. On peut constater sur l'image ci-dessous que les requêtes sont des Discover. Une demande d'adresse IP complète se compose de 4 étapes (DORA) Discover, Offer, Request et Ack, ici la machine direction effectue la même requête Discover en boucle.

![Capture d’écran du 2024-11-21 05-40-07](https://github.com/user-attachments/assets/33ca3f2c-6174-4f29-9491-cbcc94ea0108)


Le problème est que le serveur DHCP n'offre pas d'adresses IP au poste direction. Je suis allé sur le terminal de la machine DHCP pour voir la configuration du service DHCP (etc/dhcpd/dhcpd.conf). Le fichier semble bien configuré, je lance donc la commande pour activer le service DHCP ("dhcpd -cf dhcpd.conf" puisque je suis déjà dans le fichier dhcp je ne dois pas écrire "dhcpd -cf **etc/dhcp/dhcpd.conf**"). 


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


### Liste des outils

Wireshark, ping, ip a, affichage de fichiers de configuration, analyse des messages sur le terminal DNS


## Description du problème 

D'après moi le problème survient car aucune machine du réseau actuel n'est autorisé à faire de requêtes. Ce qui empêche donc la machine direction de **ping** www.google.com.
Bien que la machine direction possède une adresse IP grâce au DHCP et que le service DNS soit activé, il n'est pas possible pour la machine direction d'effectuer de requêtes car son adresse IP dynamique est 192.168.0.10. Or, les machines autorisées à effectuer des requêtes devaient être dans le réseau 192.168.1.0/24.

## Proposition de solution 

La solution serait d'aller dans les options de configuration du DNS dans le fichier named.conf. En effet, la plage d'adresses autorisée à faire des requêtes récursives doit être 192.168.0.0/24 et non 192.168.1.0/24 comme il est indiqué initialement.

Une fois l'adresse changée, je suis retourné sur le poste direction pour faire un ping.

![Capture d’écran du 2024-11-21 05-52-41](https://github.com/user-attachments/assets/83a01498-044b-4ea6-8c8d-d45cf8e2caec)

On observe que le ping fonctionne et que www.google.com est accessible.

# Situation 2

## Identification du problème
Je n'arrive pas à ping www.woodytoys.lab depuis le poste direction.

## Collecte des symptômes
J'ai démarré toutes les machines (dhcp, resolver, soa, direction) et tous les services qui y sont associés. Tous les services ont été démarré sans problème.

Depuis le poste client, j'ai effectué une demande d'adressage IP dynamique avec la commande **dhclient**, je vérifie ensuite si une adresse a été attribuée avec la commande **ip a**.

![image](https://github.com/user-attachments/assets/1d4d2e78-9e4e-42b2-af23-caa759f1193e)

La configuration IP est correcte et le poste direction a bien reçu une adresse IP.

J'ai ensuite effectué un **ping www.google.com** pour vérifier si le serveur DNS fonctionne correctement. Le service DNS fonctionne correctement vers www.google.com, alors, j'ai essayé de **ping www.woodytoys.lab** et là j'ai une erreur qui me dit que le nom ou le service n'est pas reconnu.

![image](https://github.com/user-attachments/assets/bc123c5b-a527-4e0f-9561-4b64c801c9cb)

Je pense alors à vérifier le serveur SOA puisqu'il est responsable de la résolution DNS interne du réseau.

### Liste des outils
ip a, ping, netstat -luptn, ps -A

## Description du problème 

Je vais voir le fichier de configuration named.conf et celui de la zone woodytoys qui se trouvent dans le serveur SOA.

![image](https://github.com/user-attachments/assets/316ee046-2675-48ec-a8ae-e7a8379de877)

Les options de configuration me semblent correctes, il me semble que la configuration pour la zone woodytoys.lab, j'ai effectué la commande netstat -luptn pour avoir une piste.
Normalement, il devrait y avoir l'adresse 192.168.0.0 mais je ne vois que 127.0.0.1

![image](https://github.com/user-attachments/assets/60e598df-c38b-439e-be4e-3669080dc121)

## Proposition de solution
Je suis allé voir les IP qui étaient autorisées sur le SOA dans le fichier de configuration et j'ai vu que le SOA n'écoutait pas sur l'adresse 192.168.0.0/24 mais il écoutait seulement les adresses 127.0.0.0/24.

![image](https://github.com/user-attachments/assets/c80d32be-6221-4ecd-b4d3-0dace409aa04)

J'ai alors modifié l'adresse qui se trouvait dans l'option listen-on, j'ai remplacé l'argument par **any**.

J'ai essayé de faire un ping depuis le poste client et ça ne fonctionne toujours pas.

Le problème n'est pas dû au SOA, le problème est peut-être en amont, le prochain suspect est le résolveur car le fonctionnement du SOA est basé sur le principe qu'il reçoit les requêtes du résolveur qui lui délègue la résolution des noms internes. 

Je vais alors vérifier le fichier de configuration named.conf du résolveur.

En global, le fichier de configuration semble correct sauf que la configuration de la zone forward manque un argument. En effet, il faut qu'il y ait l'argument **forward only**.

![image](https://github.com/user-attachments/assets/431cb9bb-7a27-4a77-ab1b-c9aa467cb37a)

Depuis le poste direction, j'effectue la commande **ping www.woodytoys.lab** pour vérifier si cela fonctionne maintenant.

![image](https://github.com/user-attachments/assets/c178ec2c-1f26-406c-a298-1b57fc13941d)

Cela fonctionne correctement maintenant.

# Situation 3

## Identification du problème

Je n'arrive pas à joindre la zone woodytoys.lab depuis le poste direction.

## Collecte des symptômes

Il n'est pas possible de ping www.woodytoys.lab mais il est possible de ping www.google.com

Le problème se situerait dans la configuration de la zone woodytoys.lab et non du résolveur puisque le ping vers www.google.com fonctionne.

J'ai effectué la commande **dig www.woodytoys.lab** et j'ai eu le statut NXDOMAIN, qui signifie que le nom de domaine n'existe pas dans le DNS. et également je n'ai pas reçu l'adresse IP qui est lié à ce

![image](https://github.com/user-attachments/assets/610d4148-726e-4546-8eb7-83e0b2e6cfde)

On peut voir que la requête a bien été envoyé mais il n'y a eu aucune réponse. La réponse aurait du être le nom de domaine suivi de l'adresse IP de la machine www (qui correspond à l'IP 192.168.0.4).

Le fait qu'il n'ait pas d'adresses IP peut signifier qu'il ne possède pas d'enregistrement A et je suis allé voir le fichier de configuration woodytoys.lab dans le SOA.

Le fichier était correct et contenait les bons resources record. J'ai également vérifié le fichier named.conf et aucun problème également.

Le problème doit probablement être dû au résolveur. Je suis allé dans le fichier named.conf du résolveur, j'y ai vu des informations manquantes, notamment les configuration de zones.

### Liste des outils

dig, ping, ip a

## Description du problème

Le problème est que ces configurations de zones sont importantes pour rediriger les requêtes pour la zone woodytoys.lab au serveur responsable de celui-ci (le SOA). Puisque les configurations de zones ne sont pas définies, le SOA ne peut pas renvoyer de réponse car le résolveur ne communique aucune informations avec le SOA. Il faut indiquer au résolveur qu'il doit rediriger les requêtes de la zone interne woodytoys.lab vers l'adresse IP 192.168.0.3 (SOA).

## Proposition de solution

J'ai ajouté les lignes suivantes au fichier named.conf pour permettre au résolveur de définir les zones ainsi que l'adresse IP du serveur responsable de leur traitement.

![image](https://github.com/user-attachments/assets/55653f95-b7f1-47d1-8ee7-d575d1370d08)

Après avoir ajouté ces lignes de configuration de zones, je suis retourné sur le poste client. J'ai effectué un **ping www.woodytoys.lab** et un **dig www.woodytoys.lab**

![image](https://github.com/user-attachments/assets/4c4483eb-7717-45db-bd2b-12e0d9e73442)

On peut constater que la réponse de la commande dig est maintenant visible et  il affiche bien l'adresse IP 192.168.0.4, et pour ce qui est du ping, il est bien fonctionnel.
