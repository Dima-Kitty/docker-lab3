# Лабораторная работа № 3. Docker

**Выполнил:** Кошечкин Дмитрий Сергеевич, группа ИС-24

**Цель работы:** изучить создание и публикацию Docker-образов, управление контейнерами, проброс портов, подключение директорий и работу с Docker Compose, локальным Registry и Portainer.

Работа выполнена на виртуальной машине Debian 13 в VirtualBox. Управление виртуальной машиной осуществлялось через SSH из Windows.

## Задача 1. Создание собственного Docker-образа

На виртуальной машине установлены Docker Engine и Docker Compose. Работоспособность Docker проверена запуском тестового контейнера:

```bash
docker --version
docker compose version
docker run hello-world
```

Загружен базовый образ Nginx и создана рабочая директория:

```bash
docker pull nginx:1.21.1
mkdir -p ~/docker-lab3/task1
cd ~/docker-lab3/task1
```

Создан файл `index.html`:

```html
<html>
<head>
Hey, ZGU!
</head>
<body>
<p>I will be IT Engineer!</p>
</body>
</html>
```

Создан `Dockerfile`:

```dockerfile
FROM nginx:1.21.1
COPY index.html /usr/share/nginx/html/index.html
```

Инструкция `FROM` задаёт базовый образ, а `COPY` заменяет стандартную индексную страницу Nginx пользовательским файлом.

Выполнены сборка образа, авторизация и публикация в публичном репозитории Docker Hub:

```bash
docker build -t dimakpc/custom-nginx:1.0.0 .
docker login -u dimakpc
docker push dimakpc/custom-nginx:1.0.0
```

**Результат:** собственный образ Nginx с тегом `1.0.0` опубликован в Docker Hub.

**Ссылка на репозиторий:** [dimakpc/custom-nginx](https://hub.docker.com/repository/docker/dimakpc/custom-nginx/general).

## Задача 2. Запуск контейнера и проброс портов

Контейнер запущен в фоновом режиме с публикацией порта 80 контейнера на локальном порту 8080 хостовой системы. Затем контейнер переименован без удаления.

```bash
docker run -d --name koshechkin-dmitriy-sergeevich-custom-nginx-t2 -p 127.0.0.1:8080:80 dimakpc/custom-nginx:1.0.0
docker ps
docker rename koshechkin-dmitriy-sergeevich-custom-nginx-t2 custom-nginx-t2
docker ps
```

![Запуск и переименование контейнера](screenshots/01.png)

Выполнена проверочная команда из задания:

```bash
date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080 ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html
```

Команда выводит дату и время, список запущенных контейнеров, информацию о сетевом сокете, последнюю строку логов и содержимое индексной страницы в кодировке Base64.

![Проверочная команда и её результат](screenshots/02.png)

Доступность страницы проверена с помощью `curl`:

```bash
curl http://127.0.0.1:8080
```

![Проверка HTML-страницы](screenshots/03.png)

**Результат:** контейнер работает, запросы с порта 8080 хоста перенаправляются на порт 80 контейнера, веб-сервер возвращает созданную HTML-страницу.

## Задача 3. Работа внутри контейнера

### Подключение к основному процессу

С помощью `docker attach` выполнено подключение к стандартным потокам основного процесса контейнера:

```bash
docker attach --help
docker attach custom-nginx-t2
```

После нажатия `Ctrl+C` проверено состояние контейнера:

```bash
docker ps -a
```

**Почему контейнер остановился:** при нажатии `Ctrl+C` сигнал SIGINT был передан основному процессу Nginx. После завершения основного процесса контейнер остановился.

![Подключение через attach и остановка контейнера](screenshots/04.png)

### Повторный запуск и вход в контейнер

```bash
docker start custom-nginx-t2
docker exec -it custom-nginx-t2 bash
```

В отличие от `docker attach`, команда `docker exec` запускает дополнительный процесс внутри уже работающего контейнера.

### Установка текстового редактора

При выполнении `apt-get update` возникла ошибка 404, так как базовый образ содержит Debian 10 (Buster), пакеты которого перенесены в архив. Для установки Nano внутри контейнера был настроен архивный репозиторий:

```bash
cp /etc/apt/sources.list /etc/apt/sources.list.bak
echo 'deb http://archive.debian.org/debian/ buster main' > /etc/apt/sources.list
apt-get update
apt-get install -y nano
```

Отдельный скриншот повторного запуска, входа в контейнер и установки Nano не сохранился. Последующее изменение конфигурации и работа Nginx подтверждаются скриншотами ниже.

### Изменение конфигурации Nginx

Открыт конфигурационный файл:

```bash
nano /etc/nginx/conf.d/default.conf
```

Порт прослушивания изменён с 80 на 81. Для применения настроек выполнена перезагрузка конфигурации Nginx:

```bash
nginx -s reload
curl http://127.0.0.1:80 ; curl http://127.0.0.1:81
```

![Изменённые порты в конфигурации Nginx](screenshots/05.png)

![Перечитывание конфигурации и проверка портов](screenshots/06.png)

### Проверка проброса портов на хосте

После выхода из контейнера выполнены команды:

```bash
exit
ss -tlpn | grep 127.0.0.1:8080
docker port custom-nginx-t2
curl http://127.0.0.1:8080
```

**Причина возникшей проблемы:** после изменения конфигурации Nginx начал принимать подключения на порту 81. При этом Docker продолжил перенаправлять запросы с порта 8080 хостовой системы на порт 80 контейнера. Поэтому веб-сервер работал, но через прежний проброс портов был недоступен.

![Проверка прежнего проброса портов](screenshots/07.png)

### Дополнительное задание. Исправление проброса портов

Для восстановления доступа к Nginx без пересоздания контейнера были остановлены контейнер и служба Docker. После создания резервных копий в каталоге `/var/lib/docker/containers/<ID>/` в файле `hostconfig.json` (параметр `PortBindings`) и в файле `config.v2.json` (параметр `ExposedPorts`) порт `80/tcp` был изменён на `81/tcp`. После запуска Docker и того же контейнера проброс `127.0.0.1:8080 → 81/tcp` заработал. Конфигурация Nginx повторно не изменялась. Идентификатор контейнера `41f184168366` остался прежним, что видно на скриншоте перед удалением. Отдельные скриншоты изменения JSON-файлов не делались.

Источник: [изменение проброса портов существующего контейнера](https://www.baeldung.com/linux/assign-port-docker-container).

### Удаление контейнера

Работающий контейнер удалён без предварительной остановки:

```bash
docker ps
docker rm -f custom-nginx-t2
docker ps -a
docker images
```

Параметр `-f` позволяет принудительно удалить работающий контейнер. Исходный образ при удалении контейнера сохраняется.

![Исправленный проброс и принудительное удаление контейнера](screenshots/08.png)

## Задача 4. Подключение общей директории к контейнерам

Создана рабочая директория:

```bash
mkdir -p ~/docker-lab3/task4
cd ~/docker-lab3/task4
```

Запущены два контейнера с подключением текущей директории хоста в `/data` каждого контейнера:

```bash
docker run -dit --name centos-t4 -v "$(pwd):/data" centos:7 bash
docker run -dit --name debian-t4 -v "$(pwd):/data" debian:13 bash
docker ps
```

![Запуск двух контейнеров](screenshots/09.png)

В контейнере CentOS создан текстовый файл:

```bash
docker exec -it centos-t4 bash
cd data
echo 'Hello from CentOS container!' > centos.txt
ls -l
cat centos.txt
exit
```

![Создание файла внутри CentOS](screenshots/10.png)

На хостовой системе создан второй текстовый файл:

```bash
ls -l
echo 'Hello from Debian host!' > host.txt
ls -l
cat host.txt
```

![Создание файла на хосте](screenshots/11.png)

В контейнере Debian проверены список и содержимое файлов:

```bash
docker exec -it debian-t4 bash
cd data
ls -l
cat centos.txt
cat host.txt
```

![Проверка файлов в контейнере Debian](screenshots/12.png)

**Результат:** оба файла доступны внутри контейнера Debian, поскольку с помощью Bind Mount к обоим контейнерам подключена одна и та же директория хостовой системы. Файлы не копируются между контейнерами, а хранятся в общей директории.

## Задача 5. Docker Compose, Registry и Portainer

### 5.1. Создание и запуск Compose-файлов

Создана отдельная директория:

```bash
mkdir -p ~/docker-lab3/task5
cd ~/docker-lab3/task5
```

Первоначальное содержимое `compose.yaml`:

```yaml
version: "3"
services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

Содержимое `docker-compose.yaml`:

```yaml
version: "3"
services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"
```

Выполнены команды:

```bash
docker compose up -d
docker compose ps
```

**Какой файл был выбран и почему:** Docker Compose выбрал `compose.yaml`, поскольку это приоритетное имя конфигурационного файла. Имя `docker-compose.yaml` поддерживается для обратной совместимости. Поэтому при первом запуске был создан только контейнер Portainer. Предупреждение `version is obsolete` означает, что современный Compose игнорирует поле `version`; оно сохранено согласно методичке.

![Содержимое двух Compose-файлов](screenshots/13.png)

![Первый запуск Compose](screenshots/14.png)

### 5.2. Подключение второго Compose-файла

В `compose.yaml` добавлена инструкция `include`:

```yaml
version: "3"
include:
  - docker-compose.yaml
services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

Итоговый файл: [compose.yaml](compose.yaml). Подключаемый файл: [docker-compose.yaml](docker-compose.yaml).

```bash
docker compose config
docker compose up -d
docker compose ps
```

Инструкция `include` включает сервис Registry из второго файла в общую конфигурацию проекта. После запуска работают Portainer и Registry.

![Итоговая конфигурация Compose](screenshots/15.png)

![Запуск двух сервисов](screenshots/16.png)

### 5.3. Публикация образа в локальном Registry

Создана дополнительная ссылка на существующий образ с адресом локального хранилища и тегом `latest`:

```bash
docker tag dimakpc/custom-nginx:1.0.0 127.0.0.1:5000/custom-nginx:latest
docker images
docker push 127.0.0.1:5000/custom-nginx:latest
curl http://127.0.0.1:5000/v2/_catalog
```

Команда `curl` к `/v2/_catalog` вернула `{"repositories":["custom-nginx"]}`, подтверждая публикацию. Команда `docker tag` не пересобирает образ, а назначает ему дополнительное имя. Адрес `127.0.0.1:5000` указывает Docker, в какое хранилище отправлять образ.

![Публикация образа в Registry](screenshots/17.png)

### 5.4. Настройка Portainer и развёртывание Stack

Выполнена первоначальная настройка Portainer и создана учётная запись администратора. Для регистрации использован Setup token из логов Portainer. Пароль и токен в отчёт не включены. Использован HTTPS-порт 9443, доступный в установленной версии Portainer, вместо порта 9000 из методички.

В окружении `local` через раздел Stacks и встроенный Web editor развёрнут следующий Compose-проект:

```yaml
version: '3'

services:
  nginx:
    image: 127.0.0.1:5000/custom-nginx
    ports:
      - "9090:80"
```

Веб-сервер использует образ с тегом `latest` из локального Registry. Для доступа к Nginx опубликован порт 9090 хостовой системы.

![Развёрнутый Stack в Portainer](screenshots/18.png)

### 5.5. Просмотр конфигурации контейнера

В разделе Containers выбран контейнер Nginx. С помощью функции Inspect в режиме Tree раскрыт объект `Config` и получена информация о конфигурации контейнера от поля `AppArmorProfile` до поля `Driver`.

![Inspect: AppArmorProfile и Config](screenshots/19.png)

![Inspect: продолжение Config до Driver](screenshots/20.png)

### 5.6. Удаление orphan-контейнера

Удалён основной Compose-файл, после чего проект запущен повторно:

```bash
rm compose.yaml
docker compose up -d
```

**Причина предупреждения:** после удаления `compose.yaml` сервис Portainer больше не описывался в текущей конфигурации проекта, однако его контейнер продолжал существовать. Docker Compose обнаружил orphan-контейнер и предложил удалить его с помощью параметра `--remove-orphans`.

Выполнено предложенное действие:

```bash
docker compose up -d --remove-orphans
```

![Предупреждение и удаление orphan-контейнера](screenshots/21.png)

### 5.7. Завершение Compose-проекта

Проект остановлен и удалён одной командой:

```bash
docker compose down
```

В результате удалены контейнер `task5-registry-1` и сеть `task5_default`. Для проверки выполнена команда:

```bash
docker compose ps -a
```

Список контейнеров проекта пуст. Docker-образы и контейнеры, относящиеся к другим проектам, при этом не удаляются.

![Завершение Compose-проекта](screenshots/22.png)

## Вывод

В ходе лабораторной работы были получены практические навыки создания и публикации Docker-образов, управления жизненным циклом контейнеров, настройки проброса портов и подключения общей директории. Также были изучены Docker Compose, локальное хранилище образов Registry и веб-интерфейс Portainer. Все пять основных заданий выполнены.
