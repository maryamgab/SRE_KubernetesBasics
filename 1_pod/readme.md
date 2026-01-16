### Pod

Во всех командах `kubectl` опущен флаг `-n <namespace>`.
Используйте его, чтобы выполнить команду в своём namespace.

Можно задать неймспейс по умолчанию, выполнив команду (заменив `<namespace>` на свой namespace):
```bash
kubectl config set-context --current --namespace=<namespace>
```


**1. Создаем Pod**

Для этого выполним команду:
```bash
kubectl apply -f pod.yml
```
Проверим результат, для чего выполним команду:
```bash
kubectl get pod
```
Результат должен быть примерно следующим:
```bash
NAME      READY     STATUS              RESTARTS   AGE
my-pod    0/1       ContainerCreating   0          2s
```
Через какое-то время Pod должен перейти в состояние `Running`
и вывод команды `kubectl get po` станет таким:
```bash
NAME      READY     STATUS    RESTARTS   AGE
my-pod    1/1       Running   0          59s
```
![](1_1.jpg)

**2. Скейлим приложение**

Открываем файл pod.yaml на редактирование:
```bash
vim pod.yml
```
И заменяем там строку:
```diff
-  name: my-pod
+  name: my-pod-1
```
![](1_2.jpg)

Сохраняем и выходим. Для vim нужно нажать `:wq<Enter>`

Применяем изменения, для этого выполним команду:
```bash
kubectl apply -f pod.yml
```
Проверяем результат, для этого выполним команду:
```bash
kubectl get pod
```
Результат должен быть примерно следующим:
```bash
NAME      READY     STATUS    RESTARTS   AGE
my-pod    1/1       Running   0          10m
my-pod-1  1/1       Running   0          59s
```

![](1_3.jpg)

**3. Обновляем версию Image**

Обновляем версию image в Pod `my-pod`, для этого выполним команду:
```bash
kubectl edit pod my-pod
```
И заменяем там строку:
```diff
-  - image: nginx:1.12
+  - image: nginx:1.13
```

![](1_4.jpg)

Проверяем результат, для этого выполним команду:
```bash
kubectl describe pod my-pod
```

В результате должны присутствовать строки:
```bash
Containers:
  nginx:
    Container ID:
    Image:          nginx:1.13
```

![](1_5.jpg)

**4. Удаляем все созданные поды**
```bash
kubectl delete pods --all
```

Проверяем, что все поды удалены
```bash
kubectl get pod
```

![](1_6.jpg)

---