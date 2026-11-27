# Rendu - Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

Nom / Prénom : AMOURDOM Raphael
Groupe : INGE2-RS1

Exercice 1 - Cluster
Combien de nœuds affiche kubectl get nodes ? Quel est le rôle de chacun ?

3 nœuds, tous Ready, en k3s v1.35.5 avec le runtime containerd :

k3d-lab-server-0 (172.18.0.2), rôle control-plane : le « master ». Il héberge l'API Server, le scheduler, le controller-manager et la base d'état du cluster. C'est lui qui décide sur quel nœud placer chaque pod.
k3d-lab-agent-0 (172.18.0.3) et k3d-lab-agent-1 (172.18.0.4), rôle <none> : ce sont les workers. Ils exécutent les pods des applications grâce au kubelet et à containerd. Même sur un cluster « vide », kubectl get pods -A montre des pods système dans le namespace kube-system : coredns, traefik, metrics-server, local-path-provisioner, svclb-traefik…
Que montre docker ps ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?

docker ps montre 4 conteneurs :

k3d-lab-server-0, k3d-lab-agent-0 et k3d-lab-agent-1, avec l'image rancher/k3s:v1.35.5-k3s1 : ce sont les 3 nœuds ;
k3d-lab-serverlb, avec l'image k3d-proxy (nginx) : le load balancer. Il relie le port 8081 du Codespace au port 80 du cluster (Traefik), et un port aléatoire (43937) au port 6443 de l'API Server. C'est par là que kubectl parle au cluster. Dans k3d, un nœud est donc simplement un conteneur Docker qui exécute k3s, une distribution Kubernetes légère. Les adresses 172.18.0.x des nœuds sont celles de ces conteneurs sur le réseau Docker. Les pods tournent à l'intérieur de ces conteneurs (« conteneur dans un conteneur »), sans aucune VM.
Exercice 2 - Premier déploiement
Quels objets Kubernetes ont été créés par kubectl create deployment ? (indice : kubectl get all)

kubectl create deployment a créé 3 objets en cascade :

le Deployment web : il décrit l'état désiré (1 réplica de l'image nginx) et gère les mises à jour ;
un ReplicaSet web-68d995574f (le suffixe est un hash du template de pod) : créé par le Deployment, il garantit que le nombre de pods voulu (DESIRED = 1) tourne en permanence ;
un Pod web-68d995574f-jc6jg : créé par le ReplicaSet, c'est lui qui exécute le conteneur nginx (d'abord en ContainerCreating, le temps de télécharger l'image). Le Service web (ClusterIP 10.43.92.172, port 80) n'a pas été créé par create deployment mais par kubectl expose. Le Service kubernetes (10.43.0.1:443) existait déjà : c'est l'accès interne à l'API Server.
Vous avez supprimé le pod web-... : que s'est-il passé, et pourquoi ?

Dans kubectl get pods -w, l'ancien pod web-68d995574f-jc6jg passe en Terminating puis en Completed. Dans la même seconde, un nouveau pod web-68d995574f-pljqp apparaît : Pending, puis ContainerCreating, puis Running en 2 secondes environ. Le nom du pod a changé (nouveau suffixe aléatoire pljqp), mais le préfixe web-68d995574f est le même, car le nouveau pod vient du même ReplicaSet. Pourquoi : je n'ai pas créé un pod mais un Deployment, qui délègue à un ReplicaSet le maintien de 1 réplica. Le ReplicaSet compare en permanence l'état désiré (1 pod) à l'état réel (0 pod après la suppression), et il recrée aussitôt un pod pour combler l'écart. C'est la boucle de réconciliation, qui donne à Kubernetes sa capacité d'auto-réparation. Le pod recréé est un pod neuf, pas l'ancien redémarré.

Exercice 3 - Modifier un conteneur en direct
Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?

Non : après avoir relancé le tunnel, la page par défaut Welcome to nginx! est revenue. Le système de fichiers d'un conteneur est éphémère. Ma modification de /usr/share/nginx/html/index.html n'existait que dans la couche d'écriture du conteneur de l'ancien pod, et elle a été détruite avec lui. Le ReplicaSet a créé un pod neuf à partir de l'image nginx d'origine, qui ne contient pas ma modification. Leçon : on ne modifie jamais un conteneur à la main. Le contenu (configuration, fichiers) doit être décrit en dehors du conteneur : dans l'image, une ConfigMap ou un volume. C'est ce qu'on fait à l'exercice 4.

Pourquoi le port-forward a-t-il cessé de fonctionner après la suppression du pod ?

/tmp/web.log montre : error forwarding port 80 to pod 97c5063…: network namespace for sandbox … is closed, puis error: lost connection to pod, et le processus s'est arrêté (Exit 1). Même lancé sur svc/web, kubectl port-forward ne passe pas vraiment par le Service : au démarrage, il choisit un seul pod derrière le Service et ouvre un tunnel direct vers lui, via l'API Server et le kubelet. Quand ce pod est supprimé, son espace réseau (le « sandbox ») disparaît, et le tunnel n'a plus de destination. Il ne bascule pas tout seul vers le nouveau pod, il faut le relancer. C'est pour ça qu'un port-forward sert au debug et pas à exposer une application en production. Pour ça, on utilise un Service de type NodePort/LoadBalancer ou un Ingress (bonus A).

Exercice 4 - Déclaratif
Quelle différence entre kubectl create et kubectl apply ?
kubectl create est impératif : il demande « crée cet objet ». Il échoue (AlreadyExists) si l'objet existe déjà, et il ne sait pas mettre à jour une ressource existante.
kubectl apply -f est déclaratif : il décrit l'état désiré dans un fichier YAML. Kubernetes crée l'objet s'il n'existe pas, sinon il calcule la différence avec l'existant et applique seulement les changements. On peut le relancer autant de fois qu'on veut, avec le même résultat (idempotent). Avec apply, les fichiers YAML versionnés dans Git deviennent la source de vérité du cluster (principe du GitOps). On le voit à l'exercice 4.4 : on modifie configmap.yaml, on relance kubectl apply -f k8s/site/, et seul ce qui a changé est mis à jour.
À quoi sert le selector d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?

Le selector (ici app: site) indique au Service quels pods doivent recevoir le trafic. Kubernetes tient à jour la liste des IP des pods qui portent ce label et qui sont prêts : ce sont les endpoints (kubectl get endpoints site). Le Service répartit ensuite les requêtes entre eux. Grâce aux labels, le Service n'a pas besoin de connaître le nom ou l'IP des pods, qui changent à chaque recréation. S'il ne correspond à aucun pod (faute de frappe dans le label, par exemple), le Service est créé sans erreur mais il n'a aucun endpoint : kubectl get endpoints site affiche <none>. Les requêtes ne trouvent personne, et la connexion est refusée ou part en timeout. C'est une panne silencieuse : il faut penser à vérifier les endpoints.

Exercice 5 - Scaling & mises à jour
Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de kubectl get pods -l app=site -o wide.
NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
site-5979ddd94c-47z2c   1/1     Running   0          21s   10.42.2.5   k3d-lab-server-0   <none>           <none>
site-5979ddd94c-84c2f   1/1     Running   0          21s   10.42.1.8   k3d-lab-agent-1    <none>           <none>
site-5979ddd94c-mmvt4   1/1     Running   0          63s   10.42.0.9   k3d-lab-agent-0    <none>           <none>

Le scheduler a réparti les 3 réplicas sur les 3 nœuds, un par nœud, pour équilibrer la charge et limiter l'impact de la perte d'un nœud. Chaque nœud a son propre sous-réseau de pods (10.42.0.x, 10.42.1.x, 10.42.2.x). Un pod a même été placé sur k3d-lab-server-0, le control plane. Dans k3s, le nœud server n'a pas de « taint » NoSchedule par défaut, il accepte donc aussi des pods applicatifs. Dans un cluster de production classique (kubeadm, cloud managé), le control plane est réservé aux composants système.

Avec l'image nginx:9.99, quel statut avait le pod ? Quelle commande vous a donné la cause ?

Le nouveau pod site-7d4767b784-nmkcs était en ImagePullBackOff (0/1), après des ErrImagePull. La cause est apparue dans la section Events de kubectl describe pod site-7d4767b784-nmkcs : Failed to pull image "nginx:9.99": ... docker.io/library/nginx:9.99: not found. Le tag 9.99 n'existe pas sur Docker Hub. Le kubelet réessaie de télécharger l'image (x4), en espaçant de plus en plus ses tentatives : c'est le « back-off » de ImagePullBackOff.

Pendant la panne, le site restait-il accessible ? Pourquoi ?

Oui, le site est resté en ligne. Les 3 pods de l'ancienne version (site-6d6bdcd856-…, nginx 1.28) sont restés Running. C'est la stratégie RollingUpdate du Deployment : Kubernetes crée d'abord un nouveau pod (maxSurge 25 %), et il ne supprime un ancien pod que quand le nouveau est prêt (maxUnavailable 25 %). Le pod 9.99 n'est jamais devenu prêt, donc la mise à jour est restée bloquée à ce premier pod et aucun ancien pod n'a été retiré. Le Service n'envoie le trafic qu'aux pods prêts (ses endpoints), donc uniquement aux 3 pods sains. Une mise à jour ratée ne provoque donc pas de coupure. On revient ensuite à la version précédente avec kubectl rollout undo deploy/site.

Exercice 6  Portainer & Mario
URL publique de votre Mario :

https://orange-broccoli-5vr99gwpv64qcpxjv-8585.app.github.dev/

Retrouvez le Deployment mario en ligne de commande. Portainer et kubectl parlent-ils au même composant ? Lequel ?

kubectl get deploy mario et kubectl get deploy mario -o yaml affichent bien le Deployment créé depuis Portainer. C'est un Deployment ordinaire, identique à ceux créés en ligne de commande. Portainer ajoute seulement quelques labels ou annotations de suivi dans metadata. Oui, Portainer et kubectl parlent au même composant : l'API Server (kube-apiserver) du control plane k3d-lab-server-0. kubectl l'appelle depuis le Codespace (via le port 6443 exposé par le load balancer). Portainer l'appelle depuis l'intérieur du cluster, avec un ServiceAccount qui a les droits nécessaires. Toute modification passe par l'API Server, qui l'enregistre dans la base d'état du cluster. C'est pour ça que les deux outils voient exactement les mêmes objets : Portainer n'est qu'une interface graphique au-dessus de l'API Kubernetes.

Bonus (facultatif)
Bonus réalisés et remarques :

A - Ingress : j'ai complété k8s/bonus/ingress.yaml (backend : Service site, port 80). Traefik, l'Ingress Controller intégré à k3s, reçoit le trafic du port 8081 via le load balancer k3d et le transmet au Service site. curl http://localhost:8081 renvoie ma page. Contrairement au port-forward, l'Ingress passe par le Service : il répartit les requêtes entre tous les pods prêts, donc le site reste accessible quand on supprime un pod, sans rien relancer.
B - Probes et ressources : j'ai ajouté une readinessProbe HTTP sur / (port 80), plus requests (50m CPU / 32Mi) et limits (100m CPU / 64Mi). Le apply a déclenché un rolling update. La probe garantit qu'un pod ne reçoit du trafic qu'une fois qu'il répond vraiment. Si elle pointait vers /nope (404), les pods resteraient Running mais 0/1 (non prêts) : ils seraient retirés des endpoints du Service, et le rolling update resterait bloqué sans couper l'ancienne version. Les requests servent au scheduler pour placer les pods, et les limits plafonnent leur consommation (au-delà de la limite mémoire, le conteneur est tué : OOMKilled).
Remarque : dans check.sh, le test « TODO complétés » cherche aussi le mot TODO dans les commentaires. J'ai dû réécrire le commentaire d'en-tête de deployment.yaml pour qu'il passe.

Score obtenu avec ./scripts/check.sh : 18 / 18