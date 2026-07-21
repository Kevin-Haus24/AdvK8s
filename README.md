# AdvK8s

Проект для развертывания распределенного микросервисного приложения в Kubernetes на базе k3s. В репозитории собраны манифесты для запуска инфраструктуры, настройки доменного доступа через Ingress, выпуска wildcard-сертификата и проверки работы приложения через Postman.

## 📋 Обзор

Инфраструктура поднимается в Kubernetes-окружении и демонстрирует полный цикл эксплуатации микросервисного приложения:
- 🧱 **k3s-кластер** — облегченная Kubernetes-среда для локального или учебного развертывания
- 🌐 **NGINX Ingress Controller** — входная точка для внешнего доступа к приложению
- 🔐 **cert-manager** — автоматический выпуск wildcard-сертификата для домена
- 🗄️ **PostgreSQL** — центральное хранилище данных с persistent volume
- 🐰 **RabbitMQ** — очередь сообщений для асинхронного взаимодействия сервисов
- 📦 **7 микросервисов** — отдельные компоненты приложения, развертываемые независимо

Проект показывает практическую работу с базовыми Kubernetes-объектами:
- 🔧 управление конфигурацией через ConfigMap
- 🔐 хранение чувствительных данных через Secret
- 📄 публикация сервисов через Service
- 🚀 развертывание приложений через Deployment
- 💾 сохранение данных PostgreSQL через PV и PVC

## 🏗️ Архитектура

### 🧱 Прикладной стек

Приложение состоит из семи микросервисов, каждый из которых вынесен в отдельные манифесты:

- `session-service` — авторизация и работа с сессиями пользователей
- `hotel-service` — каталог и данные об отелях
- `booking-service` — создание и управление бронированиями
- `payment-service` — обработка платежей
- `loyalty-service` — бонусы и программа лояльности
- `report-service` — отчеты и аналитика
- `gateway-service` — API Gateway для маршрутизации запросов

### 💾 Инфраструктура данных

Каталог [src/k3s/k8s/services/](src/k3s/k8s/services/) содержит манифесты для PostgreSQL и RabbitMQ:

- [src/k3s/k8s/services/postgres-deployment.yaml](src/k3s/k8s/services/postgres-deployment.yaml) — Deployment для PostgreSQL
- [src/k3s/k8s/services/postgres-service.yaml](src/k3s/k8s/services/postgres-service.yaml) — Service для доступа к PostgreSQL
- [src/k3s/k8s/services/postgres-pv.yaml](src/k3s/k8s/services/postgres-pv.yaml) — PersistentVolume для сохранения данных
- [src/k3s/k8s/services/postgres-pvc.yaml](src/k3s/k8s/services/postgres-pvc.yaml) — PersistentVolumeClaim для подключения хранилища
- [src/k3s/k8s/services/postgres-configmap.yaml](src/k3s/k8s/services/postgres-configmap.yaml) — конфигурация базы данных
- [src/k3s/k8s/services/rabbitmq-deployment.yaml](src/k3s/k8s/services/rabbitmq-deployment.yaml) — Deployment для RabbitMQ
- [src/k3s/k8s/services/rabbitmq-service.yaml](src/k3s/k8s/services/rabbitmq-service.yaml) — Service для брокера сообщений

### ⚙️ Конфигурация и секреты

- [src/k3s/k8s/00-secret.yaml](src/k3s/k8s/00-secret.yaml) — секреты для чувствительных параметров приложения
- [src/k3s/k8s/01-configmap.yaml](src/k3s/k8s/01-configmap.yaml) — некритичные настройки и переменные окружения

### 🌍 Доступ извне

Файлы [src/k3s/ingress.yaml](src/k3s/ingress.yaml), [src/k3s/clusterissuer.yaml](src/k3s/clusterissuer.yaml) и [src/k3s/wildcard-cert.yaml](src/k3s/wildcard-cert.yaml) отвечают за:

- настройку Ingress для маршрутизации трафика к сервисам
- интеграцию с cert-manager
- выпуск wildcard-сертификата для домена

### 🎯 Сервисы приложения

Каждый сервис имеет отдельный Deployment и Service в [src/k3s/k8s/services/](src/k3s/k8s/services/):

- [booking-deployment.yaml](src/k3s/k8s/services/booking-deployment.yaml) и [booking-service.yaml](src/k3s/k8s/services/booking-service.yaml)
- [gateway-deployment.yaml](src/k3s/k8s/services/gateway-deployment.yaml) и [gateway-service.yaml](src/k3s/k8s/services/gateway-service.yaml)
- [hotel-deployment.yaml](src/k3s/k8s/services/hotel-deployment.yaml) и [hotel-service.yaml](src/k3s/k8s/services/hotel-service.yaml)
- [loyalty-deployment.yaml](src/k3s/k8s/services/loyalty-deployment.yaml) и [loyalty-service.yaml](src/k3s/k8s/services/loyalty-service.yaml)
- [payment-deployment.yaml](src/k3s/k8s/services/payment-deployment.yaml) и [payment-service.yaml](src/k3s/k8s/services/payment-service.yaml)
- [report-deployment.yaml](src/k3s/k8s/services/report-deployment.yaml) и [report-service.yaml](src/k3s/k8s/services/report-service.yaml)
- [session-deployment.yaml](src/k3s/k8s/services/session-deployment.yaml) и [session-service.yaml](src/k3s/k8s/services/session-service.yaml)

## 🚀 Быстрый старт

### 1. Подготовка кластера

Поднимите k3s-кластер и убедитесь, что `kubectl` подключен к нему.

### 2. Применить базовые манифесты

Сначала разверните секреты и конфигурацию:

```bash
kubectl apply -f src/k3s/k8s/00-secret.yaml
kubectl apply -f src/k3s/k8s/01-configmap.yaml
```

Затем примените инфраструктурные ресурсы:

```bash
kubectl apply -f src/k3s/k8s/services/postgres-pv.yaml
kubectl apply -f src/k3s/k8s/services/postgres-pvc.yaml
kubectl apply -f src/k3s/k8s/services/postgres-configmap.yaml
kubectl apply -f src/k3s/k8s/services/postgres-deployment.yaml
kubectl apply -f src/k3s/k8s/services/postgres-service.yaml
kubectl apply -f src/k3s/k8s/services/rabbitmq-deployment.yaml
kubectl apply -f src/k3s/k8s/services/rabbitmq-service.yaml
```

Проверьте состояние ресурсов:

```bash
kubectl get pods
kubectl get svc
kubectl get pvc
```

### 3. Развернуть приложение

Примените манифесты всех микросервисов:

```bash
kubectl apply -f src/k3s/k8s/services/
```

### 4. Настроить внешний доступ

Разверните Ingress и сертификаты:

```bash
kubectl apply -f src/k3s/clusterissuer.yaml
kubectl apply -f src/k3s/wildcard-cert.yaml
kubectl apply -f src/k3s/ingress.yaml
```

## 🔗 Доступные компоненты

После развертывания доступны следующие элементы инфраструктуры и приложения:

- **Gateway Service** — единая точка входа в приложение
- **Session Service** — управление авторизацией и сессиями
- **Hotel Service** — данные об отелях
- **Booking Service** — бронирования и резервации
- **Payment Service** — платежные операции
- **Loyalty Service** — бонусная система
- **Report Service** — генерация отчетов
- **PostgreSQL** — основная база данных с постоянным хранилищем
- **RabbitMQ** — брокер сообщений для асинхронных сценариев

## 🧪 Тестирование приложения

Для проверки API используется коллекция Postman:

- импортируйте [src/application_tests.postman_collection.json](src/application_tests.postman_collection.json) в Postman
- настройте переменные окружения под адреса ваших сервисов
- запустите запросы и проверьте ответы микросервисов

## 📊 Отчет и результаты

Подробный отчет по выполнению лабораторной работы находится в [src/REPORT.MD](src/REPORT.MD). В нем зафиксированы шаги по настройке кластера, ingress, сертификатов, базы данных и запуску приложения.

## 📁 Структура проекта

```text
AdvK8s/
├── README.md
├── misc/
│   └── images/
└── src/
    ├── REPORT.MD
    ├── Vagrantfile
    ├── application_tests.postman_collection.json
    └── k3s/
        ├── clusterissuer.yaml
        ├── ingress.yaml
        ├── wildcard-cert.yaml
        └── k8s/
            ├── 00-secret.yaml
            ├── 01-configmap.yaml
            └── services/
                ├── booking-deployment.yaml
                ├── booking-service.yaml
                ├── gateway-deployment.yaml
                ├── gateway-service.yaml
                ├── hotel-deployment.yaml
                ├── hotel-service.yaml
                ├── loyalty-deployment.yaml
                ├── loyalty-service.yaml
                ├── payment-deployment.yaml
                ├── payment-service.yaml
                ├── postgres-configmap.yaml
                ├── postgres-deployment.yaml
                ├── postgres-pv.yaml
                ├── postgres-pvc.yaml
                ├── postgres-service.yaml
                ├── rabbitmq-deployment.yaml
                ├── rabbitmq-service.yaml
                ├── report-deployment.yaml
                ├── report-service.yaml
                ├── session-deployment.yaml
                └── session-service.yaml
```

## 🛠️ Полезные команды

```bash
# Посмотреть все ресурсы в кластере
kubectl get all

# Посмотреть логи конкретного пода
kubectl logs <pod-name>

# Посмотреть описание ресурса
kubectl describe pod <pod-name>

# Удалить все развернутые ресурсы
kubectl delete all --all

# Проверить состояние PVC
kubectl get pvc

# Проверить ingress и сертификаты
kubectl get ingress
kubectl get certificate
```

## 📝 Примечания

- Проект рассчитан на запуск в кластере k3s
- Внешний доступ организован через Ingress и wildcard-сертификат
- PostgreSQL использует постоянное хранилище для сохранения данных
- Все сервисы развертываются отдельными манифестами, что упрощает поддержку и масштабирование
- Для production-сценария можно дополнительно настроить ресурсы, health checks, autoscaling и централизованное управление секретами

## 📄 Дополнительные материалы

- [src/REPORT.MD](src/REPORT.MD) — подробный отчет о развертывании и результатах
- [src/application_tests.postman_collection.json](src/application_tests.postman_collection.json) — коллекция для тестирования API