# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** AMOURDOM Raphael
**Groupe :** INGE2-RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il y a 3 nœuds, tous en Ready (k3s v1.35.5) :
   > - `k3d-lab-server-0` a le rôle `control-plane`. C'est le master : il fait tourner l'API Server, le scheduler et le controller-manager, et c'est lui qui décide où placer les pods.
   > - `k3d-lab-agent-0` et `k3d-lab-agent-1` n'ont pas de rôle affiché (`<none>`), ce sont les workers. Ils font tourner les pods des applications.
   >
   > Sur le cluster "vide", `kubectl get pods -A` montre déjà des pods dans le namespace `kube-system` : coredns, traefik, metrics-server, local-path-provisioner et svclb-traefik.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` montre 4 conteneurs : les 3 nœuds (`k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1`, image `rancher/k3s`) et `k3d-lab-serverlb`, le load balancer. Ce dernier redirige le port 8081 vers le port 80 du cluster, et un autre port vers le 6443 de l'API Server (c'est par là que passe kubectl).
   >
   > Un nœud dans k3d, c'est juste un conteneur Docker qui fait tourner k3s. Les IP des nœuds (172.18.0.x) sont celles des conteneurs sur le réseau Docker. Les pods tournent donc dans des conteneurs, eux-mêmes dans des conteneurs, sans VM.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande a créé un Deployment `web`, qui a créé un ReplicaSet `web-68d995574f`, qui a lui-même créé le pod `web-68d995574f-jc6jg`. Le Deployment décrit ce qu'on veut (1 réplica de nginx), le ReplicaSet s'assure que ce nombre de pods tourne, et le pod contient le conteneur.
   >
   > Le Service `web` a été créé par `kubectl expose`, pas par `create deployment`. Le Service `kubernetes` existait déjà, il sert à accéder à l'API depuis le cluster.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > L'ancien pod est passé en Terminating, et un nouveau pod (`web-68d995574f-pljqp`) a été créé presque en même temps. Il était Running au bout de 2 secondes. Le nom a changé, seul le préfixe du ReplicaSet est resté le même.
   >
   > C'est parce que le ReplicaSet doit maintenir 1 pod. Quand il voit qu'il en manque un, il en recrée un nouveau. C'est la boucle de réconciliation : Kubernetes compare en permanence l'état voulu et l'état réel.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, la page "Welcome to nginx!" est revenue. Le système de fichiers d'un conteneur est éphémère : ma modification n'existait que dans l'ancien conteneur. Le nouveau pod repart de l'image nginx d'origine, donc le changement est perdu. Pour garder du contenu, il faut le mettre en dehors du conteneur (ConfigMap, volume, ou dans l'image).

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Dans `/tmp/web.log` on voit `network namespace for sandbox ... is closed` puis `lost connection to pod`. Même si on fait le port-forward sur le Service, kubectl se connecte en fait à un seul pod. Quand ce pod est supprimé, le tunnel n'a plus de cible et il s'arrête, il ne bascule pas sur le nouveau pod. C'est pour ça que le port-forward sert surtout à débugger.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` est impératif : il crée la ressource, et renvoie une erreur si elle existe déjà. `kubectl apply` est déclaratif : on décrit l'état voulu dans un fichier YAML, et Kubernetes crée la ressource ou la met à jour selon ce qui change. On peut relancer `apply` plusieurs fois sans problème. Ça permet de garder les fichiers dans Git comme référence.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector (`app: site`) indique au Service vers quels pods envoyer le trafic, grâce aux labels. Comme ça, le Service n'a pas besoin de connaître le nom ou l'IP des pods, qui changent à chaque recréation.
   >
   > S'il ne correspond à aucun pod, le Service est quand même créé, mais il n'a aucun endpoint (`kubectl get endpoints site` affiche `<none>`). Les requêtes n'arrivent nulle part, et il n'y a pas de message d'erreur.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-5979ddd94c-47z2c   1/1     Running   0          21s   10.42.2.5   k3d-lab-server-0   <none>           <none>
   site-5979ddd94c-84c2f   1/1     Running   0          21s   10.42.1.8   k3d-lab-agent-1    <none>           <none>
   site-5979ddd94c-mmvt4   1/1     Running   0          63s   10.42.0.9   k3d-lab-agent-0    <none>           <none>
   ```
   > Un pod par nœud. On remarque qu'un pod est sur le control plane (`server-0`) : avec k3s, le master accepte aussi des pods applicatifs, ce qui n'est en général pas le cas en production.

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le pod était en `ImagePullBackOff` (après des `ErrImagePull`). J'ai trouvé la cause dans les Events de `kubectl describe pod site-7d4767b784-nmkcs` : `Failed to pull image "nginx:9.99" ... not found`. Le tag 9.99 n'existe pas sur Docker Hub, et Kubernetes réessaie de télécharger l'image de moins en moins souvent.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Pendant un rolling update, Kubernetes ne supprime un ancien pod que quand le nouveau est prêt. Le pod en 9.99 n'a jamais été prêt, donc les 3 anciens pods sont restés en Running et le Service continuait à leur envoyer le trafic. Ensuite, `kubectl rollout undo` a remis la version précédente.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://orange-broccoli-5vr99gwpv64qcpxjv-8585.app.github.dev/

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > `kubectl get deploy mario` affiche bien le Deployment créé depuis Portainer. C'est un Deployment normal, comme ceux créés à la main. Portainer et kubectl passent tous les deux par l'API Server : kubectl depuis le Codespace, Portainer depuis l'intérieur du cluster avec un ServiceAccount. C'est pour ça qu'ils voient les mêmes ressources.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A (Ingress)** : j'ai complété `ingress.yaml` avec le Service `site` sur le port 80. Traefik reçoit les requêtes sur le port 8081 et les envoie au Service. Contrairement au port-forward, ça passe par le Service, donc le site reste accessible quand on supprime un pod.
    >
    > **B (Probes et ressources)** : j'ai ajouté une readinessProbe HTTP sur `/`, ainsi que des requests (50m CPU / 32Mi) et des limits (100m CPU / 64Mi). Avec la probe, un pod ne reçoit du trafic qu'une fois qu'il répond. Si la probe pointait vers `/nope`, les pods resteraient à 0/1 et ne recevraient jamais de trafic.
    >
    > Remarque : le script `check.sh` détecte aussi le mot TODO dans les commentaires, j'ai donc dû modifier le commentaire en haut de `deployment.yaml`.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18