```
kubectl set image deployment/app  k8sphp=yazerohub/my_flask_app:v1 -record
kubectl rollout status deployment/app   статус обновления
kubectl rollout history deployment/app   история обновления
kubectl rollout undo deployment/app   вернуться на предыдущую обновления
kubectl rollout undo deployment/app --to-version=2   вернуться на указанную версию обновления
kubectl rollout restart deployment/app   передеплоить текущую обновления
```

### Kubernetes: почему так важно настроить управление ресурсами системы?
https://habr.com/ru/company/nixys/blog/480072/


### kubeconfig
https://serverascode.com/2020/06/02/kubernetes-tips-and-tricks.html


### event мониторинг
https://mcs.mail.ru/blog/monitoring-events-in-kubernetes-4-free-tools