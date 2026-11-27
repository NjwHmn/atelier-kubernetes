# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom : HAMMANI / Prénom :Najewa
**Groupe :ING2-APP-RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > La commande affiche 3 noeuds : k3d-lab-agent-0, k3d-lab-agent-1 et k3d-lab-server-0. Le noeud serveur est le kubernetes control plane, il est chargé de l'orchestration du cluster. Les 2 autres noeuds sont les workers, ils exécutent. 
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > La commande affiche les conteneurs docker en cours d'exécution. Un noeud est un conteneur Docker qui exécute k3s. 

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande crée un Deployment qui génère automatiquement un ReplicaSet
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Suite à la suppression du pod, Kubernetes crée automatiquement un nouveau pod avec un nom différent. Kubernetes fonctionne avec un mécanisme d'auto-réparation, le ReplicaSet maintient le nombre de réplicas défini dans le Deployment.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non car le système de fichiers du conteneur est éphémère. Le nouveau pod est créé à partir de l'image nginx d'origine qui ne contient pas notre modification.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le port-forward établit une connexion vers un pod précis. Lorsque ce pod est supprimé alors la connexion est interrompue. Il faut donc relancer le tunnel vers le nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > La commande kubectl create permet de créer une nouvelle ressource et la commande kubectl apply permet de créer ou de mettre à jour une ressource à partir d'un fichier de configuration YAML. 
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector permet au Service d'identifier les pods vers lesquels rediriger le trafic grâce à leurs labels. Si aucun pod ne correspond au selector, le Service ne dispose d'aucune cible et l'application est inaccessible via ce Service.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
LEs 3 replicas se trouvent sur les 3 noeuds du cluster : k3d-lab-server-0, k3d-lab-agent-0 et k3d-lab-agent-1. 
   ```NAME                   READY   STATUS    RESTARTS   AGE    IP          NODE               NOMINATED NODE   READINESS GATES
site-75775484b-5fw6d   1/1     Running   0          5m8s   10.42.1.7   k3d-lab-server-0   <none>           <none>
site-75775484b-cdg2n   1/1     Running   0          18s    10.42.2.6   k3d-lab-agent-1    <none>           <none>
site-75775484b-mzxr2   1/1     Running   0          18s    10.42.0.6   k3d-lab-agent-0    <none>           <none>

   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod site-fc576997-szw29 présente les statuts ErrImagePull et ImagePullBackOff car Kubernetes ne parvient pas à télécharger l'image nginx:9.99. La commande kubectl describe pod permet de diagnostiquer cette erreur.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Le site reste accessible car Kubernetes conserve les 3 pods utilisant la version fonctionnelle nginx:1.28. Le mécanisme de Rolling Update évite de supprimer les anciens pods tant que les nouveaux ne sont pas opérationnels.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://shiny-sniffle-wrq749jvj56x2597g-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui Portainer et kubectl communiquent avec le même composant, l'API Server de Kubernetes. Portainer permet d'administrer graphiquement les ressources que kubectl permet de gérer en ligne de commande. Les objets Kubernetes créés sont de même nature.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >
Bonus A : Mise en place d'un Ingress avec Traefik permettant d'accéder au site sur le port 8081 sans utiliser kubectl port-forward.

Bonus B : Ajout d'une readinessProbe HTTP permettant de vérifier la disponibilité des pods avant de leur transmettre du trafic. Configuration des requests et limits pour maîtriser la consommation de CPU et de mémoire.
---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
@NjwHmn ➜ /workspaces/atelier-kubernetes (main) $ ./scripts/check.sh

Exercice 1 — Cluster
  ✔ Le cluster k3d 'lab' existe
  ✔ 3 nœuds sont Ready (1 server + 2 agents)
  ✔ Le port 8081 est relié au load balancer

Exercice 2 — Premier déploiement
  ✔ Le Deployment 'web' est disponible
  ✔ Le Service 'web' existe

Exercice 4 — Déclaratif
  ✔ Les TODO des manifestes k8s/site/ sont complétés
  ✔ Le Deployment 'site' est disponible
  ✔ 'site' utilise la ConfigMap 'site-html'
  ✔ Le Service 'site' a des endpoints

Exercice 5 — Scaling & mises à jour
  ✔ 'site' a au moins 3 réplicas prêts
  ✔ Les pods 'site' sont répartis sur ≥ 2 nœuds
  ✔ L'image de 'site' est versionnée (nginx:x.y)
  ✔ Au moins une mise à jour a été déployée

Exercice 6 — Portainer & Mario
  ✔ Portainer est disponible
  ✔ Le Deployment 'mario' est disponible

Bonus
  ✔ A — L'Ingress 'site' répond sur le port 8081
  ✔ B — 'site' a une readinessProbe
  ✔ B — 'site' a des limites de ressources

Score : 18 / 18  (l'exercice 3 n'est pas vérifiable automatiquement)