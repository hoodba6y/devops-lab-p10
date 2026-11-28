# Лабораторная П10. Дополнительные инструменты для k8s (Helm, Kompose, Kustomize + переменные окружения)

## Задание
На базе двух проектов из прошлых лабораторных работ (`prometheus_grafana` и `flask_redis`) выполнить:
1. **Helm + Kompose**:
   - Конвертировать `prometheus_grafana/compose.yaml` в Helm-чарт `promgra` с помощью `kompose convert --chart`;
   - Настроить публикацию Grafana через `LoadBalancer` (`externalIPs: [10.0.2.15]`), упаковать и развернуть релиз в `minikube`;
   - Добавить параметры в `values.yaml`, проверить чарт (`helm lint`, `helm show values`) и обновить релиз (`helm upgrade`) с переопределением порта (`--set EXTERNAL_PORT=3456`);
   - Удалить релиз (`helm uninstall promgra`).
2. **Kustomize**:
   - Создать базовый набор манифестов `base/` с общими метками и два overlay-окружения `dev/` (префикс `dev-`, порт `54321`, 2 реплики) и `prod/` (префикс `prod-`, порт `12345`, 5 реплик);
   - Развернуть оба окружения параллельно в кластере.
3. **Бонус (проброс переменных окружения в поды)**:
   - Продемонстрировать ошибку подключения к Redis из-за захардкоженного имени хоста `redis` при использовании префиксов `dev-redis` / `prod-redis`;
   - Вынести имя сервера БД и имя окружения в переменные окружения `REDIS_HOST` и `ENV` в `app.py` (образ `flask:v2`);
   - Передать нужные значения через патчи деплойментов в `dev/` и `prod/` и проверить работу обоих окружений.

## Окружение
- Хост: macOS (Apple Silicon), гипервизор VirtualBox
- Виртуальная машина `u6`: Ubuntu Server 24.04.5 LTS (`aarch64`), 4 CPU, 4 ГБ RAM, пользователь `runner`
- `minikube` v1.39.0 (`--driver=docker`, `minikube tunnel --bind-address 10.0.2.15`), `kubectl`, `helm`, `kompose` v1.34.0 (`arm64`)

### Проброс портов в VirtualBox (NIC 1, NAT `10.0.2.15`)
| Сервис | Хост | Гость (VM) | Назначение |
|---|---|---|---|
| Grafana (Helm v0.0.1) | `127.0.0.1:3000` | `10.0.2.15:3000` | Первичная установка чарта |
| Grafana (Helm v0.0.2 upgrade) | `127.0.0.1:3456` | `10.0.2.15:3456` | Переопределение `EXTERNAL_PORT=3456` |
| `dev-service-devops` | `127.0.0.1:54321` | `10.0.2.15:54321` | Kustomize `dev` (2 реплики) |
| `prod-service-devops` | `127.0.0.1:12345` | `10.0.2.15:12345` | Kustomize `prod` (5 реплик) |

## Файлы репозитория
- `prometheus_grafana/`: исходный `compose.yaml` с конфигами и сгенерированный Helm-чарт [`promgra/`](prometheus_grafana/promgra/) (`Chart.yaml`, `values.yaml`, `templates/`, пакет `promgra-0.0.2.tgz`)
- `flask_redis_k8s/`:
  - [`base/`](flask_redis_k8s/base/): исходные манифесты k8s, `kustomization.yaml` и исходный код `flask_redis/` (`app.py`, `Dockerfile`, `requirements.txt`)
  - [`dev/`](flask_redis_k8s/dev/): overlay `dev` (`kustomization.yaml`, `service-patch.yaml`, `deployment-patch.yaml`)
  - [`prod/`](flask_redis_k8s/prod/): overlay `prod` (`kustomization.yaml`, `deployment-patch.yaml`)
- `screenshots/`: скриншоты этапов выполнения

---

# Часть 1. Helm и Kompose

## 1. Очистка кластера и установка Helm + Kompose
Удалены ресурсы из прошлой лабораторной работы (`kubectl delete all --all`), установлены `helm` и `kompose` (`v1.34.0`, `arm64`).

![Очистка кластера и установка инструментов](screenshots/01-cleanup-tools.png)

## 2. Конвертация `compose.yaml` в Helm-чарт
Предварительно загружены образы `prom/prometheus`, `grafana/grafana`, `prom/blackbox-exporter` в `minikube`, выполнена команда `kompose convert --chart`, каталог переименован в `promgra`, в `Chart.yaml` задано `name: promgra`.

![Kompose convert](screenshots/02-kompose-convert.png)

## 3. Упаковка и установка чарта `promgra`
В шаблоне [`grafana-service.yaml`](prometheus_grafana/promgra/templates/grafana-service.yaml) сервис переведён в `type: LoadBalancer` с `externalIPs: [10.0.2.15]`, в деплойментах задано `imagePullPolicy: IfNotPresent`. Чарт упакован (`helm package promgra`) и установлен (`helm install promgra ./promgra-0.0.1.tgz`).

![Helm install promgra](screenshots/03-helm-install.png)

Проверка Grafana в браузере на порту `3000` (`http://127.0.0.1:3000`):

![Grafana на порту 3000](screenshots/04-grafana-helm-3000.png)

## 4. Шаблонизация через `values.yaml`, проверка и обновление релиза
Создан файл [`values.yaml`](prometheus_grafana/promgra/values.yaml) (`EXTERNAL_IP: 10.0.2.15`, `EXTERNAL_PORT: 3113`, `GF_ADMIN_PASSWORD: HiGrafana`), значения подставлены в шаблоны `grafana-service.yaml` и `grafana-deployment.yaml`, версия чарта повышена до `0.0.2`.

Выполнена проверка `helm lint ./promgra` (0 ошибок), просмотр значений `helm show values`, затем обновление релиза с переопределением порта: `helm upgrade promgra ./promgra --set EXTERNAL_PORT=3456`.

![Helm lint и upgrade](screenshots/05-helm-values-lint.png)

Проверка Grafana в браузере на новом порту `3456` (`http://127.0.0.1:3456`):

![Grafana на порту 3456](screenshots/06-grafana-helm-3456.png)

## 5. Демонтаж релиза
После проверки релиз удалён командой `helm uninstall promgra`:

![Helm uninstall](screenshots/07-helm-uninstall.png)

---

# Часть 2. Kustomize и переменные окружения

## 6. Структура `base`, `dev` и `prod`
Создана структура `flask_redis_k8s/{base,dev,prod}`. В [`base/kustomization.yaml`](flask_redis_k8s/base/kustomization.yaml) добавлена общая метка `app: devops-course-2026`. Overlay [`dev/kustomization.yaml`](flask_redis_k8s/dev/kustomization.yaml) задаёт `namePrefix: dev-`, метку `environment: dev`, патч порта `54321` ([`service-patch.yaml`](flask_redis_k8s/dev/service-patch.yaml)) и 2 реплики (`deployment-patch.yaml`). Overlay [`prod/kustomization.yaml`](flask_redis_k8s/prod/kustomization.yaml) задаёт `namePrefix: prod-` и метку `environment: prod`.

![Структура и рендер Kustomize](screenshots/08-kustomize-tree-render.png)

## 7. Параллельный деплой `dev` и `prod`
Оба окружения применены командами `kubectl apply -k dev/` и `kubectl apply -k prod/`. В кластере одновременно запущены 2 пода `dev-flask-app` + `dev-redis` и 5 подов `prod-flask-app` + `prod-redis`:

![Применение dev и prod](screenshots/09-kustomize-apply.png)

## 8. Бонус: ошибка захардкоженного имени `redis` и её исправление через env
При обращении к `dev-service-devops` (`10.0.2.15:54321`) приложение из образа `flask:v1` падает с ошибкой `redis.exceptions.ConnectionError: Error -3 connecting to redis:6379`, так как в кластере сервисы Redis имеют имена `dev-redis` и `prod-redis`.

![Ошибка подключения к redis](screenshots/10-redis-host-error.png)

В [`base/flask_redis/app.py`](flask_redis_k8s/base/flask_redis/app.py) адрес Redis и название окружения вынесены в переменные `REDIS_HOST` и `ENV` (`os.getenv`), собран новый образ `flask:v2`, ссылка в [`base/flask.yml`](flask_redis_k8s/base/flask.yml) обновлена на `flask:v2`, а в [`dev/deployment-patch.yaml`](flask_redis_k8s/dev/deployment-patch.yaml) и [`prod/deployment-patch.yaml`](flask_redis_k8s/prod/deployment-patch.yaml) добавлены блоки `env:` со значениями `dev-redis`/`DEVELOPMENT` и `prod-redis`/`PRODUCTION`.

После повторного `kubectl apply -k dev/` и `kubectl apply -k prod/` оба сервиса работают корректно с изолированными счётчиками в своих базах Redis:

![Проверка dev и prod после исправления](screenshots/11-env-fix-verify.png)

Проверка в браузере окружения `dev` (`http://127.0.0.1:54321`):

![Браузер dev](screenshots/12-browser-dev.png)

Проверка в браузере окружения `prod` (`http://127.0.0.1:12345`):

![Браузер prod](screenshots/13-browser-prod.png)
