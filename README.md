# Основы Kubernetes

Этот проект представляет собой пошаговое руководство по изучению основных объектов и концепций Kubernetes. В рамках заданий я изучила ключевые ресурсы Kubernetes: Pod, ReplicaSet, Deployment, DaemonSet, ConfigMap, Secret, Job, CronJob и Service.

## Требования

- Установленный kubectl
- Доступ к работающему Kubernetes-кластеру (например, Minikube, Kind, или облачный кластер)
- Базовое понимание YAML-синтаксиса

---

## №1 Pod

Под — минимальная единица развертывания в Kubernetes. Однако он не обеспечивает самовосстановление или масштабирование.

**Цель:** Создать и управлять отдельным Pod'ом.

**Команды:**
```bash
kubectl apply -f pod.yml
kubectl get pod
kubectl edit pod my-pod          # обновить образ вручную
kubectl describe pod my-pod
kubectl delete pods --all
```

---

## №2 Replicaset

**Цель:** Обеспечить желаемое количество реплик Pod’ов и автоматическое восстановление при их удалении.

**Команды:**
```bash
kubectl apply -f replicaset.yml
kubectl scale replicaset my-replicaset --replicas=3
kubectl delete pod <имя-pod>
kubectl set image replicaset my-replicaset nginx=nginx:1.13
kubectl describe replicaset my-replicaset
kubectl delete replicaset my-replicaset
```

---

## №3 Deployment

**Цель:** Использовать контроллер высокого уровня для управления ReplicaSet и обеспечения безопасных обновлений.

**Команды:**
```bash
kubectl apply -f deployment.yml
kubectl get pod,replicaset
kubectl set image deployment my-deployment nginx=nginx:1.13
kubectl get pod
kubectl describe pod <новый-pod>
kubectl delete deployment my-deployment
```

---

## №4 DaemonSet

Используется для системных задач, таких как node-exporter, fluentd, calico-node.

**Цель:** Запустить по одному экземпляру Pod на каждом узле кластера (например, для мониторинга или логирования).

**Команды:**
```bash
kubectl apply -f daemonset.yml
kubectl get pod -o wide
kubectl delete -f daemonset.yml
```

---

## №5 ConfigMap

ConfigMap может монтироваться как volume или использоваться как переменная окружения.

**Цель:** Передать конфигурационные данные в Pod без изменения образа контейнера.

**Команды:**
```bash
kubectl apply -f .
kubectl port-forward <pod> 8080:80 &
curl 127.0.0.1:8080
```

---

## №6 Secret

**Цель:** Безопасно передавать чувствительные данные (пароли, токены) в Pod.

**Команды:**
```bash
kubectl create secret generic test --from-literal=test1=asdf
kubectl apply -f .
kubectl describe pod <pod>
```

---

## №7 Job

Job идеально подходит для миграций БД, пакетной обработки, отправки уведомлений.

**Цель:** Выполнить задачу до успешного завершения (однократно или с ограничениями).

**Сценарии:**
- Простой Job → завершается успешно.
- Job с exit 1 → демонстрация backoffLimit.
- Бесконечный цикл → демонстрация activeDeadlineSeconds.

**Команды:**
```bash
kubectl apply -f job.yml
kubectl get job,pod
kubectl logs <pod>
kubectl describe job hello
kubectl delete job hello
```

## №8 CronJob

**Цель:** Запускать Jobs по расписанию (аналог cron в Linux).

**Команды:**
```bash
kubectl apply -f cronjob.yml
kubectl get cronjob,job,pod
# Подождать 1+ минуту
kubectl delete -f cronjob.yml
```

---

## №9 Service

Service абстрагирует IP-адреса Pod’ов и обеспечивает балансировку нагрузки внутри кластера.

**Цель:** Обеспечить стабильный сетевой доступ к группе Pod’ов.

**Шаги:**
1. Убедиться, что Pod’ы имеют нужные labels.
2. Создать Service типа ClusterIP.
3. Проверить Endpoints.
4. Протестировать доступ через временный Pod.

**Команды:**
```bash
kubectl get po --show-labels
kubectl apply -f service.yaml
kubectl get service,endpoints
kubectl get pod -o wide
kubectl run -it --rm --image=centosadmin/utils test -- bash
# внутри: curl -i my-service
```
## Очистка ресурсов

После завершения всех заданий удалите все созданные ресурсы:
```bash
kubectl delete all --all
kubectl delete configmap,secret,daemonset,job,cronjob --all
```

Или по отдельности, как указано в каждом разделе.