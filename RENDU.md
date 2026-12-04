# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : NGUYEN Ngoc Uyen Chi**
**Groupe : RS3**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds. 
   > k3d-lab-server-0 : il fait tourner l'API Server, le scheduler et les controllers. 
   > k3d-lab-agent-0 et k3d-lab-agent-1 : ils exécutent les pods. 
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > Chaque nœud est un conteneur Docker qui fait tourner k3s. 
   > k3d-lab-serverlb : un load balancer qui relie le port 8081 au port 80. Ce n'est pas un nœud Kubernetes. 

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un Deployment web, qui crée un ReplicaSet, qui crée un Pod. Le expose a ajouté un Service web. 
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod a été recréé automatiquement, avec un nom différent. C'est le ReplicaSet : il maintient le nombre de pods demandé. C'est la boucle de réconciliation. 

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Le système de fichiers d'un conteneur est éphémère, et le nouveau pod repart de l'image nginx d'origine. 
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Un port-forward vers un Service s'attache à un seul pod. Quand ce pod meurt, le tunnel casse. 

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > create est impératif : il crée l'objet et échoue s'il existe déjà. 
   > apply est déclaratif : il compare le YAML au cluster, puis crée ou met à jour l'objet. On peut le relancer autant de fois qu'on veut. 
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il choisit les pods qui reçoivent le trafic : ceux dont les labels correspondent (app: site). 
   > S'il ne correspond à aucun pod, le Service n'a aucun endpoint et le trafic ne va nulle part. 

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS             RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-55dccc9879-f5ldb   0/1     ImagePullBackOff   0          33m   10.42.0.8   k3d-lab-agent-0    <none>           <none>
   site-6cd7895676-22cbz   1/1     Running            0          34m   10.42.1.7   k3d-lab-agent-1    <none>           <none>
   site-6cd7895676-497gx   1/1     Running            0          34m   10.42.2.8   k3d-lab-server-0   <none>           <none>
   site-6cd7895676-x6htv   1/1     Running            0          39m   10.42.0.7   k3d-lab-agent-0    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le pod passe en ErrImagePull, puis ImagePullBackOff. La cause apparaît dans les Events de kubectl describe pod : le tag nginx:9.99 n'existe pas. 
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui car Le rolling update ne supprime les anciens pods que si les nouveaux sont Ready. Les anciens pods en nginx:1.28 ont donc continué à servir le site. 

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://obscure-dollop-5ggrqx7v6w642jxx-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, à l'API Server du control plane. Le Deployment mario est un Deployment normal, visible avec kubectl get deploy mario -o yaml. 


## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** 15 / 18
