## Questions
1. How would you rollback to a previous version of the deployment?
2. How would you scale the deployment to 3 replicas?
3. How would you apply a Resource Quota to the namespace? Write the yaml file and the command to apply it.


## Answers
1. To rollback to a previous version of the deployment you can use the following command:
```bash
 kubectl rollout undo deployment/notes-deployment -n notes-app
  ```
or to go back to a specific revision you can use:
```bash
kubectl rollout undo deployment/notes-deployment \
  --to-revision=2 -n notes-app
```

2. To scale the deployment to 3 replicas you can use the following command:
```bash
kubectl scale deployment notes-deployment --replicas=3 -n notes-app
```
or directly edit the deployment.yaml
```bash
spec:
  replicas: 2

```
then apply the changes:
```bash
kubectl apply -f deployment.yaml
```

3- resource-quota.yaml
```bash
apiVersion: v1
kind: ResourceQuota
metadata:
  name: notes-quota
  namespace: notes-app
spec:
  hard:
    pods: "5"
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
```

then apply the changes:
```bash
kubectl apply -f resource-quota.yaml

```