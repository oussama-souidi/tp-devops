# Réponses aux questions — TP DevOps

## TP 1 — Pipeline CI/CD

### Étape 3 : le test cassé

**Q1. Pourquoi 3 tests échouent-ils alors qu'une seule ligne a changé ?**
`TAUX_TVA` est utilisé par `calculer_tva`, elle-même appelée par `prix_ttc`, elle-même appelée par la route `/produits`. Avec un taux de 0,18, trois tests deviennent faux : `test_tva_sur_100_dinars` (18,0 au lieu de 19,0), `test_prix_ttc` (236,0 au lieu de 238,0) et `test_creer_puis_lire_un_produit` (59,0 au lieu de 59,5). Le dernier est un test d'intégration : il détecte aussi une erreur située dans la logique métier.

**Q2. Quelle ligne du journal indique la cause exacte ?**
La ligne `E       assert 18.0 == 19.0`, suivie de `where 18.0 = calculer_tva(100)`. Elle donne la valeur obtenue, la valeur attendue et la fonction en cause. La ligne `tests/test_calculs.py:7: AssertionError` donne l'emplacement du test.

### Questions de compréhension

**Q1. Différence entre un job et un step ? Que se passe-t-il sans `needs: test` ?**
Un job s'exécute sur une machine qui lui est propre. Ses steps s'y enchaînent dans l'ordre et partagent les mêmes fichiers. Deux jobs, eux, n'ont pas de disque commun : c'est pourquoi `deploy` refait un `checkout`. Sans `needs: test`, les deux jobs partiraient en parallèle, et du code dont les tests échouent pourrait être déployé.

**Q2. Continuous Delivery ou Continuous Deployment ?**
Le déploiement en staging est automatique, mais il n'y a pas de production. Pour faire du Continuous Delivery, on ajouterait un job `production` lié à un environnement GitHub avec approbation manuelle. Si on retire cette approbation, chaque commit vert sur `main` part en production : c'est du Continuous Deployment.

**Q3. Pourquoi `'3.11'` entre guillemets ?**
Sans guillemets, YAML lit un nombre décimal. `3.11` passerait encore, mais `3.10` deviendrait `3.1`, donc une mauvaise version de Python. Les guillemets forcent une chaîne de caractères et évitent le piège.

**Q4. Quelle métrique DORA l'étape 3 améliore-t-elle ?**
Surtout le taux d'échec des changements (Change Failure Rate) : la régression est bloquée avant le déploiement. Le délai de mise en production (Lead Time for Changes) y gagne aussi, car le retour est rapide : notre exécution en échec a duré 19 secondes.

**Q5. Un mot de passe écrit dans `ci.yml` : risque et bonne pratique ?**
Toute personne qui lit le dépôt voit le mot de passe. Le supprimer dans un commit suivant ne suffit pas, car il reste dans l'historique Git : il faut le changer. La bonne pratique est de l'enregistrer dans *Settings › Secrets and variables › Actions* et de l'utiliser avec `${{ secrets.NOM_DU_SECRET }}`. GitHub le masque alors dans les journaux.

## TP 2 — Conteneurisation avec Docker

**Q1. Différence entre `docker stop`, `docker rm` et `docker rmi` ?**
`stop` arrête un conteneur, qui existe toujours (`docker ps -a` l'affiche) et peut être relancé. `rm` supprime un conteneur arrêté. `rmi` supprime une image, ce qui est refusé tant qu'un conteneur l'utilise.

**Q2. Pourquoi `COPY requirements.txt .` avant `COPY . .` ?**
Pour profiter du cache des couches. Une couche est reconstruite si son contenu ou une couche précédente change. Les dépendances changent rarement et le code souvent : en les séparant, `pip install` n'est pas relancé à chaque modification. Dans notre essai, `pip install` a pris 62 secondes au premier build. Après une modification de `main.py`, il est passé à `CACHED` et le build complet a duré 2 secondes.

**Q3. L'API et la base sont-elles sur la même « machine » ? Comment l'API trouve-t-elle la base ?**
Ce sont deux conteneurs isolés sur le même hôte, chacun avec son système de fichiers et son adresse IP. Compose les relie par le réseau `tp-devops_default`. Le DNS interne de Docker traduit le nom de service `db` en adresse IP, d'où l'URL `postgresql://user:pass@db:5432/appdb`.

**Q4. Que deviennent les données après `down` ? Et après `down -v` ?**
`docker compose down` supprime les conteneurs et le réseau, mais garde le volume `db_data` : après un nouveau `up`, le produit « Clavier » était toujours là. `down -v` supprime aussi le volume : après un nouveau `up`, `GET /produits` a renvoyé `[]`.

**Q5. Deux différences entre ce conteneur et une machine virtuelle ?**
Le conteneur partage le noyau Linux de l'hôte, alors qu'une VM embarque un système complet avec son propre noyau. Il est aussi plus léger et plus rapide : notre image occupe 294 Mo sur le disque et le conteneur démarre en une seconde environ, contre plusieurs Go et souvent près d'une minute pour une VM.

## TP 3 — Déploiement sur Kubernetes

**Q1. Quel composant a recréé le pod supprimé ? Pourquoi « déclaratif » ?**
Le ReplicaSet géré par le Deployment. Après la suppression de `tp-api-796788df57-7qggq`, il a constaté 2 pods au lieu de 3 et a créé `tp-api-796788df57-nqr68`, prêt en 8 secondes environ. Kubernetes est déclaratif car on décrit l'état voulu (« 3 pods ») et non les actions à faire. Une boucle de contrôle compare en continu l'état réel à cet état et corrige les écarts.

**Q2. À quoi sert le `selector` du Deployment ? Et s'il ne correspond pas aux labels du template ?**
Il indique quels pods appartiennent au Deployment. S'il ne correspond pas aux labels du template, l'API Kubernetes refuse le manifeste (« selector does not match template labels »). Pour un Service, l'erreur est plus discrète : il est accepté, mais n'a aucun endpoint et ne répond pas.

**Q3. Pourquoi `EXTERNAL-IP` reste-t-elle `<pending>` sur Minikube ?**
Un Service `LoadBalancer` demande au fournisseur cloud de créer un répartiteur de charge avec une IP publique. GKE, EKS et AKS savent le faire. Minikube tourne sur notre poste, sans fournisseur cloud, donc personne n'attribue l'adresse. On passe par `minikube service tp-api-service --url`, ou par `minikube tunnel` qui joue ce rôle.

**Q4. Différence entre `readinessProbe` et `livenessProbe` ?**
La `readinessProbe` répond à « ce pod peut-il recevoir du trafic ? ». En cas d'échec, il est retiré du Service, sans redémarrage. La `livenessProbe` répond à « ce conteneur fonctionne-t-il encore ? ». En cas d'échecs répétés, Kubernetes le redémarre.

**Q5. Quelle stratégie `kubectl set env` utilise-t-elle ? Son inconvénient ?**
Le rolling update : modifier le template crée de nouveaux pods, et les anciens sont retirés au fur et à mesure, sans interruption de service. L'inconvénient est que les deux versions répondent en même temps pendant la mise à jour, donc elles doivent être compatibles. Le retour arrière n'est pas instantané non plus, car il refait un rolling update.

**Q6. Comment relier ce TP au job `deploy` du TP 1 ?**
Le job `deploy` remplacerait ses `echo` par trois étapes :

1. construire l'image avec le SHA du commit comme tag ;
2. la pousser dans un registre, par exemple `ghcr.io` ;
3. exécuter `kubectl set image deployment/tp-api tp-api=ghcr.io/<compte>/tp-api:<sha>`, avec un kubeconfig stocké dans les secrets GitHub.

Le cluster doit être joignable depuis GitHub, ce qui n'est pas le cas de Minikube sur notre poste. Il faudrait un cluster distant ou un runner auto-hébergé.
