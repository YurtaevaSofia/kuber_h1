# Домашнее задание Запуск приложений в K8S - Юртаева Софья Вячеславовна

[Условия задания](https://github.com/netology-code/kuber-homeworks/blob/main/1.3/1.3.md)

Проверено в локальном кластере k3s v1.32.2+k3s1. На скриншотах показан сохранённый вывод команд.

## 1. Масштабирование приложения и доступ через Service

В [Deployment web](manifests/app.yaml) два контейнера используют общий сетевой адрес Pod. По умолчанию и nginx, и веб-сервер multitool пытаются занять TCP-порт 80. Второй процесс получает ошибку `Address already in use`. Для multitool задана переменная окружения `HTTP_PORT=8080`. Одного изменения `containerPort` недостаточно, поскольку этот параметр не меняет настройки процесса.

### Масштабирование с одной реплики до двух

```bash
kubectl apply -f manifests/app.yaml
kubectl rollout status deployment/web
kubectl get pods -l app=web -o wide

kubectl scale deployment/web --replicas=2
kubectl rollout status deployment/web
kubectl get pods -l app=web -o wide
```

![Одна и две реплики web](screenshots/scale.png)

Число строк в выводе `get pods` показывает количество реплик. Значение `2/2` в столбце READY означает, что в одном Pod готовы оба контейнера.

### Запросы из отдельного Pod

[Service web](manifests/web-service.yaml) выбирает обе реплики по метке `app=web`. У [клиентского Pod](manifests/client.yaml) такой метки нет, поэтому он не получает запросы от Service.

```bash
kubectl apply -f manifests/web-service.yaml -f manifests/client.yaml
kubectl wait --for=condition=Ready pod/client --timeout=120s
kubectl get svc web
kubectl get endpoints web
kubectl exec client -- curl -fsS http://web/
kubectl exec client -- curl -fsS http://web:8080/
```

![Ответы nginx и multitool из Pod client](screenshots/access.png)

Адреса в Endpoints можно сопоставить с IP обеих реплик из предыдущего вывода. На порту 80 доступна стартовая страница nginx, на порту 8080 — ответ multitool с именем Pod.

## 2. Запуск nginx после создания Service

В [Deployment gated](manifests/gated.yaml) init-контейнер BusyBox каждые две секунды проверяет DNS-имя сервиса в текущем пространстве имён. Проверка рассчитана на домен кластера `cluster.local`.

### До создания Service

```bash
kubectl apply -f manifests/gated.yaml
kubectl get pods -l app=gated
kubectl logs deployment/gated -c wait-for-service --tail=7
kubectl get svc
```

![До создания Service — Init:0/1 и NXDOMAIN](screenshots/before.png)

Пока DNS-записи нет, BusyBox повторяет запрос. Статус `Init:0/1` означает, что единственный init-контейнер ещё не завершился и Kubernetes пока не запускает nginx.

### После создания Service

```bash
kubectl apply -f manifests/gated-service.yaml
kubectl rollout status deployment/gated
kubectl get pods -l app=gated
kubectl logs deployment/gated -c wait-for-service --tail=6
kubectl exec client -- curl -fsSI http://gated/
```

![После создания Service — Running и HTTP 200 OK](screenshots/after.png)

У [Service gated](manifests/gated-service.yaml) типа ClusterIP DNS-запись появляется до готовности Pod. Поэтому BusyBox может успешно завершиться и разрешить запуск nginx. Если бы BusyBox ждал HTTP-ответа от самого nginx, оба контейнера ждали бы друг друга.
