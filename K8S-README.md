# JHipster-generated Kubernetes configuration

## Preparation

You will need to push your image to a registry. If you have not done so, use the following commands to tag and push the images:

```
$ docker image tag gatewaydemo cheong0427/gatewaydemo
$ docker push cheong0427/gatewaydemo
$ docker image tag microservicedemo cheong0427/microservicedemo
$ docker push cheong0427/microservicedemo
$ docker image tag microservicedemo1 cheong0427/microservicedemo1
$ docker push cheong0427/microservicedemo1
$ docker image tag microservicedemo2 cheong0427/microservicedemo2
$ docker push cheong0427/microservicedemo2
```

## Deployment

You can deploy all your apps by running the below bash command:

```
./kubectl-apply.sh -f (default option)  [or] ./kubectl-apply.sh -k (kustomize option) [or] ./kubectl-apply.sh -s (skaffold run)
```

If you want to apply kustomize manifest directly using kubectl, then run

```
kubectl apply -k ./
```

If you want to deploy using skaffold binary, then run

```
skaffold run [or] skaffold deploy
```

### Upgrading PostgreSQL databases deployed by an older JHipster version

PostgreSQL 18 keeps its data in `/var/lib/postgresql/18/docker`, so the PostgreSQL volumes are mounted at `/var/lib/postgresql` instead of `/var/lib/postgresql/data`. If you deployed these databases with an older JHipster version, their volume holds the data of an older PostgreSQL version, and PostgreSQL 18 refuses to start with it until it's upgraded.

Before applying the new manifests, dump each database from its current deployment:

```
kubectl exec deploy/microservicedemo-postgresql -- sh -c 'pg_dumpall --no-role-passwords -U "$POSTGRES_USER"' > microservicedemo-postgresql.sql
```

Then apply only the new database manifests, wait for the databases to be ready, and restore the dumps before deploying the applications (errors about roles or databases that already exist can be ignored):

```
kubectl apply -f microservicedemo-k8s/microservicedemo-postgresql.yml
kubectl rollout status deploy/microservicedemo-postgresql
kubectl exec -i deploy/microservicedemo-postgresql -- sh -c 'psql -U "$POSTGRES_USER" -d postgres' < microservicedemo-postgresql.sql
```

If you prefer to upgrade the data files in place, run [pg_upgrade](https://www.postgresql.org/docs/current/pgupgrade.html) on the old data, which stays at the root of the `postgres` directory of the volume. Once the data is migrated, you can delete the old files from the volume.

## Exploring your services

Use these commands to find your application's IP addresses:

```
$ kubectl get svc gatewaydemo
```

## Scaling your deployments

You can scale your apps using:

```
kubectl scale deployment <app-name> --replicas <replica-count>
```

## Zero-downtime deployments

The default way to update a running app in kubernetes, is to deploy a new image tag to your docker registry and then deploy it using:

```
kubectl set image deployment/<app-name>-app <app-name>=<new-image>
```

Using livenessProbes and readinessProbe allow you to tell Kubernetes about the state of your applications, in order to ensure availability of your services. You will need a minimum of two replicas for every application deployment if you want to have zero-downtime.
This is because the rolling upgrade strategy first stops a running replica in order to place a new. Running only one replica, will cause a short downtime during upgrades.

## Troubleshooting

> my app doesn't get pulled, because of 'imagePullBackof'

Check the docker registry your Kubernetes cluster is accessing. If you are using a private registry, you should add it to your namespace by `kubectl create secret docker-registry` (check the [docs](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/) for more info)

> my applications are stopped, before they can boot up

This can occur if your cluster has low resource (e.g. Minikube). Increase the `initialDelaySeconds` value of livenessProbe of your deployments

> my applications are starting very slow, despite I have a cluster with many resources

The default setting are optimized for middle-scale clusters. You are free to increase the JAVA_OPTS environment variable, and resource requests and limits to improve the performance. Be careful!
