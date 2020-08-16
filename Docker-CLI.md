## Работа с контейнерами

`$ docker container [command_name]`

| [command_name] | Description |
| --- | --- |
| ls | Вывод списка работающих контейнеров. |
| run | Создание контейнера и его запуск. |
| create | Создание контейнера из образа. |
| start | Запуск существующего контейнера. |
| stop | Остановка работающего контейнера, позволяя ему корректно завершить работу. У контейнера есть, по умолчанию, 10 секунд, на то, чтобы завершить работу. |
| kill | Быстрая остановка работающего контейнера. |
| rm | Удаление остановленного контейнера. |
| logs | Вывод логов. |
| inspect | Вывод подробной информации о контейнере. |

`$ docker rename [name_from] [name_to]` - переименование контейнера

`$ docker update --cpu-shares 512 -m 300M [container_name]` - обновление контейнера

`$ docker restart [container_name]` - перезапуск контейнера

`$ docker container prune ` - удаление всех остановленных контейнеров

## Работа с образами

`$ docker image [command_name]`

| [command_name] | Description |
| --- | --- |
| build | Сборка образа. |
| push | Отправка образа в удалённый реестр. |
| inspect | Вывод подробной информации об образе, в том числе — сведений о слоях. |
| ls | Вывод списка образов. |
| history | Вывод сведений о слоях образа. |
| rm | Удаление образа. |

`$ docker run -d —name nginx -p 8080:80 nginx` - -**d** запускает контейнер в бэкграунде, **-p** форвардит порт из системы в контейнер. Теперь перейдя по адресу http://localhost:8080 мы окажемся на приветственной страничке nginx.

## Другие команды

`$ cat > [file_name]`

`# df -h` - показать объем занимаемой памяти

`$ sha256sum [file_name]`

`# cat /proc/version` - узнать, какой дистрибутив линукса в контейнере

`apt-get update && apt-get install -y procps` - установить пакет ps в контейнер

`ps aux | grep httpd` - посмотреть запущенные процессы в контейнере ии отфильтровать их по имени проесса

`$ docker run ubuntu:18.04`

`$ docker cp [container_name]:/hello [file_name]` - копирование файла из контейнера в локальную файловую систему

`$ docker version` - показывает ведения о версиях клиента и сервера Docker

`$ docker login` или `$ docker login localhost:8080` - вход в реестр Docker

`$ docker logout` или `$ docker logout localhost:8080` - выход из реестра Docker

`$ docker pull [container_name]` или `$ docker pull eon01/nginx localhost:5000/myadmin/nginx` - выгрузка образа из реестра Docker

`$ docker push eon01/nginx` или `$ docker push eon01/nginx localhost:5000/myadmin/nginx` - выгрузка образа из реестра Docker

`$ docker ps` - показывает запущенные контейнеры

`$ docker ps -a` - показывает запущенные и остановленные контейнеры

`$ docker network create -d overlay [network_name]` или `$ docker network create -d bridge [network_name]` - создание сети

`$ docker network create -d overlay \
  --subnet=192.168.0.0/16 \
  --subnet=192.170.0.0/16 \
  --gateway=192.168.0.100 \
  --gateway=192.170.0.100 \
  --ip-range=192.168.1.0/24 \
  --aux-address="my-router=192.168.1.5" --aux-address="my-switch=192.168.1.6" \
  --aux-address="my-printer=192.170.1.5" --aux-address="my-nas=192.170.1.6" \
  [network_name]` - создание сети

`$ docker network rm [network_name]` - удаление сети

`$ docker network ls` - список сетей

`$ docker network inspect [network_name]` - информация о сети

`$ docker network connect [network_name] [container_name]` - подключение работающего контейнера к сети

`$ docker run -it -d --network=[network_name] [container_name]` - подключение контейнера к сети при его запуске

`$ docker network disconnect [network_name] [container_name]` - отключение контейнера от сети


***

Что происходит под капотом, когда мы запускаем $ docker run -i -t ubuntu bin/bash

1. Cкачивает образ ubuntu: docker проверяет наличие образа ubuntu на локальной машине, и если его нет — то скачивает его с Docker Hub. Если же образ есть, то использует его для создания контейнера.
2. Cоздает контейнер: когда образ получен, docker использует его для создания контейнера.
3. Инициализирует файловую систему и монтирует read-only уровень: контейнер создан в файловой системе и read-only уровень добавлен образ.
4. Инициализирует сеть/мост: создает сетевой интерфейс, который позволяет Docker общаться хост машиной.
5. Установка IP-адреса: находит и задает адрес.
6. Запускает указанный процесс: запускает ваше приложение.
7. Обрабатывает и выдает вывод вашего приложения: подключается и логирует стандартный вход, вывод и поток ошибок вашего приложения, что бы вы могли отслеживать как работает ваше приложение.