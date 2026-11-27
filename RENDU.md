# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Ferriere Raphael
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds. `k3d-lab-server-0` est le control plane : il expose l'API Server, conserve l'état du cluster, place les pods (scheduler) et maintient l'état désiré (contrôleurs). `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les 2 workers, qui exécutent les pods. Leur colonne `ROLES` affiche `<none>` car aucun label de rôle ne leur est attribué.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > 4 conteneurs : les 3 nœuds (image `rancher/k3s`) et le load balancer `k3d-lab-serverlb` (image `k3d-proxy`), qui n'est pas un nœud Kubernetes. Dans k3d, un nœud est un conteneur Docker qui exécute k3s, une distribution légère de Kubernetes.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Le Deployment `web`, qui a créé un ReplicaSet (`web-68d995574f`), qui a lui-même créé un pod. Le Service `web` a été créé ensuite par `kubectl expose`.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > L'ancien pod `web-68d995574f-m2kf6` s'est arrêté et un nouveau, `web-68d995574f-g7qw4`, a été créé avec un autre nom. Le Deployment demande 1 réplica : son ReplicaSet recrée le pod manquant pour revenir à l'état désiré (auto-réparation).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, la page « Welcome to nginx! » est revenue. Le fichier avait été modifié uniquement dans le conteneur, sans volume. Le nouveau pod repart de l'image `nginx` : les conteneurs sont éphémères.

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Même lancé avec `svc/web`, `kubectl port-forward` choisit un pod au démarrage et reste connecté à celui-ci, sans basculer vers un autre. Après sa suppression, le journal affiche `lost connection to pod` et la commande s'arrête. Il faut relancer le tunnel.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` crée une ressource et échoue si elle existe déjà. `kubectl apply` est déclaratif avec des manifestes : il crée les ressources absentes ou met à jour les existantes selon l'état décrit. On peut le relancer plusieurs fois (`created`, `configured` ou `unchanged`).

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il désigne par leurs labels les pods qui reçoivent le trafic (ici `app: site`). S'il ne correspond à aucun pod, le Service existe mais n'a aucun endpoint : les connexions échouent.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.

   Un réplica sur chacun des 3 nœuds : `k3d-lab-agent-0`, `k3d-lab-server-0` et `k3d-lab-agent-1`.

   ```
   NAME                    READY   STATUS    RESTARTS   AGE    IP          NODE               NOMINATED NODE   READINESS GATES
   site-74bdbfc8b5-74b77   1/1     Running   0          117s   10.42.1.9   k3d-lab-agent-0    <none>           <none>
   site-74bdbfc8b5-qzhrb   1/1     Running   0          13s    10.42.0.5   k3d-lab-server-0   <none>           <none>
   site-74bdbfc8b5-sn9ht   1/1     Running   0          13s    10.42.3.6   k3d-lab-agent-1    <none>           <none>
   ```

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > `ImagePullBackOff`, après `ErrImagePull`. `kubectl describe pod site-66866d95d6-69v5b` a donné la cause dans la section `Events` : `docker.io/library/nginx:9.99: not found`. Ce tag d'image est introuvable.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, `curl` a renvoyé `HTTP/1.1 200 OK`. Le rolling update ne retire pas les anciens pods nécessaires tant que les nouveaux ne sont pas prêts. Les 3 pods `nginx:1.28` sont donc restés en fonctionnement.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://fantastic-fortnight-v6qj5qr7rw7hxrpx-8585.app.github.dev/

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, les deux parlent à l'API Server de Kubernetes (Portainer le joint depuis le cluster via `kubernetes.default.svc`). Le Deployment créé avec Portainer apparaît donc avec `kubectl get deploy mario -o yaml`. C'est un Deployment classique, auquel Portainer a ajouté des labels `io.portainer.kubernetes.application.*`, par exemple `owner: admin`.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > Aucun bonus réalisé.

---

**Score obtenu avec `./scripts/check.sh` :** 15 / 18
