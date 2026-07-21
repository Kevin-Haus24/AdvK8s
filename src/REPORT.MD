## Part 1

### Task 1

- Получить набор виртуальных машин для кластера.
  - ![](../misc/images/1.png)

### Task 2 + Task 3

- Установить k3s на всех трех машинах. При установке не использовать стандартный Ingress Controller при помощи флага `--disable=traefik`.
- Выполнить подключение узлов к кластеру, используя команду k3s server и флаги --token и --server для рабочих узлов и мастера соответственно. Когда k3s установлен, можно использовать переменную окружения NODE_TOKEN.
  - ![](../misc/images/2.png)
  - ![](../misc/images/3.png)
  - ![](../misc/images/4.png)

### Task 4

- Установить Ingress Controller Nginx вместо стандартного. Ты можешь использовать официальный файл манифеста Ingress контроллера на базе Nginx, доступный на GitHub.
  - ![](../misc/images/5.png)
  - ![](../misc/images/6.png)

### Task 5

- Получить доменное имя и сконфигурировать внутри кластера утилиту cert-manager, которая должна генерировать wildcard-сертификат для полученного домена.
  - ![](../misc/images/7.png)
  - ![](../misc/images/8.png)
  - ![](../misc/images/9.png)
  - ![](../misc/images/10.png)

### Task 6

- Создать ресурс Ingress для своего личного домена и настроить его для использования контроллера nginx ingress и полученного сертификата.
  - ![](../misc/images/13.png)
  - ![](../misc/images/11.png)
  - ![](../misc/images/12.png)

### Task 7

- Создать PV (Persistent Volume) для базы данных PostgreSQL в манифесте из десятого проекта.
  - ![](../misc/images/14.png)
  - ![](../misc/images/15.png)

### Task 8

- Запустить приложение, описанное в манифесте.
  - ![](../misc/images/16.png)

### Task 9

- Запустить функциональные тесты Postman и удостовериться в работоспособности приложения.
  - ![](../misc/images/17.png)

### Task 10

- Установить и запустить Prometheus Operator для сбора метрик в системе. Продемонстрировать в отчете результат выполнения команды kubectl get pods -n monitoring.
  - ![](../misc/images/18.png)
  - ![](../misc/images/19.png)
  - ![](../misc/images/20.png)
  - ![](../misc/images/21.png)
