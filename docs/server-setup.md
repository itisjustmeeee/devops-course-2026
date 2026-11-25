# Конфигурация виртуальной машины

## 1. Параметры машины

- Объем памяти (оперативная): 2048 МБ
- Количество ядер: 2
- Объем диска: 25.00 ГБ

## 2. Сетевые интерфейсы

- Тип адаптера: intel PRO/1000 MT Desktop (82540EM)
- Полученный адрес: Адаптер 1 - 080027B5FCF7, Адаптер 2 - 080027322BA4
- Назначение: сетевой адаптер

## 3. Правило проброса портов

- Порт хостовой системы: 2222
- Порт гостевой системы: 2222

## 4. Учетные записи

- Имя: запись 1 - vboxuser, запись 2 - devops
- Принадлежность к группам: запись 2 - devops
- способ аутентификации: запись 1 - password, publickey; запись 2 - password, publickey

## 5. Служба SSH

- Порт: 2222
- Измененные директивы и их значения:
devops:<br>
```text
Port 2222

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30

AllowUsers devops

X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```

vboxuser:<br>
```text
Port 2222

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30

AllowUsers devops vboxuser

X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```
- Расположение файла конфигурации:<br>
devops: -rw-r--r-- 1 root root 230 Oct  7 21:32 99-hardening.conf<br>
vboxuser: -rw-r--r-- 1 root root 230 Oct  7 21:32 99-hardening.conf

## 6. Правила межсетевого экрана

- Политики по умолчанию:<br>
devops:<br>
```text
Status: active
Logging: on (medium)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
80/tcp                     ALLOW IN    Anywhere                   # HTTP
443/tcp                    ALLOW IN    Anywhere                   # HTTPS
2222/tcp                   LIMIT IN    Anywhere                   # SSH rate-limited
80/tcp (v6)                ALLOW IN    Anywhere (v6)              # HTTP
443/tcp (v6)               ALLOW IN    Anywhere (v6)              # HTTPS
2222/tcp (v6)              LIMIT IN    Anywhere (v6)              # SSH rate-limited
```

vboxuser:<br>
```text
Status: active
Logging: on (medium)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
80/tcp                     ALLOW IN    Anywhere                   # HTTP
443/tcp                    ALLOW IN    Anywhere                   # HTTPS
2222/tcp                   LIMIT IN    Anywhere                   # SSH rate-limited
80/tcp (v6)                ALLOW IN    Anywhere (v6)              # HTTP
443/tcp (v6)               ALLOW IN    Anywhere (v6)              # HTTPS
2222/tcp (v6)              LIMIT IN    Anywhere (v6)              # SSH rate-limited
```
- Перечень правил:<br>
devops:<br>
```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 80/tcp                     ALLOW IN    Anywhere                   # HTTP
[ 2] 443/tcp                    ALLOW IN    Anywhere                   # HTTPS
[ 3] 2222/tcp                   LIMIT IN    Anywhere                   # SSH rate-limited
[ 4] 80/tcp (v6)                ALLOW IN    Anywhere (v6)              # HTTP
[ 5] 443/tcp (v6)               ALLOW IN    Anywhere (v6)              # HTTPS
[ 6] 2222/tcp (v6)              LIMIT IN    Anywhere (v6)              # SSH rate-limited
```

vboxuser:<br>
```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 80/tcp                     ALLOW IN    Anywhere                   # HTTP
[ 2] 443/tcp                    ALLOW IN    Anywhere                   # HTTPS
[ 3] 2222/tcp                   LIMIT IN    Anywhere                   # SSH rate-limited
[ 4] 80/tcp (v6)                ALLOW IN    Anywhere (v6)              # HTTP
[ 5] 443/tcp (v6)               ALLOW IN    Anywhere (v6)              # HTTPS
[ 6] 2222/tcp (v6)              LIMIT IN    Anywhere (v6)              # SSH rate-limited
```

## 7. Снимки состояния

- Наименование:
1. 01-clean-install
2. 02-keys-configured
3. 03-ssh-hardened
- Момент создания:
1. 28.09.2026 21:04
2. 07.10.2026 21:11
3. 07.10.2026 21:52

## 8. Веб-сервер

- устанавливаемый пакет: nginx 1.28.3-2ubuntu1.11
- путь к конфигурации реурса: /etc/nginx/nginx.conf
- путь к сертификату: /etc/ssl/certs/devops.crt
- путь к ключу: /etc/ssl/private/devops.key
- права: drwxr-xr-x (755) devops:devops /var/www/devops-site, -rw-r--r-- (644) devops:devops /var/www/devops-site/index.html, -rw-r--r-- (644) root:root /etc/ssl/certs/devops.crt
- команда формирования сертификата: sudo sh -c 'cat /home/vboxuser/.ssh/devops_vm.pub >> /home/vboxuser/.ssh/authorized_keys'
- срок действия: notBefore=Oct 18 11:04:06 2026 GMT, notAfter=Oct 18 11:04:06 2027 GMT

## 9. Контейнеризация

- способ установки Docker: containerd.io 2.4.2-2~ubuntu.26.04~resolute, docker-buildx-plugin 0.38.0-1~ubuntu.26.04~resolute, docker-ce 5:29.9.1-1~ubuntu.26.04~resolute, docker-ce-cli 5:29.9.1-1~ubuntu.26.04~resolute, docker-compose-plugin 5.6.0-1~ubuntu.26.04~resolute (официальный репозиторий download.docker.com)
- версия: Docker version 29.9.1, build dfc520d
- участники группы docker: docker:x:981:devops
- расположение проекта на сервере: /home/devops/app
- расположение файла .env: /home/devops/app/.env
- права: -rw------- (600)
- публикуемые порты и адреса: app-app-1, app-db-1, 127.0.0.1:5000, 5432/tcp
- именованные тома: app_db_data
- конфигурация обратного прокси-сервера: lrwxrwxrwx 1 root root 38 Oct 18 10:50 devops-site -> /etc/nginx/sites-available/devops-site

## 10. Ansible

- Расположение проекта: devops-ci-app [ссылка на репозиторий](https://github.com/itisjustmeeee/devops-ci-app)
- Управляющий и управляемый узлы:
1. Управляющий узел: Ansible, inventory, playbooks, SSH-ключ
2. Управляемый узел: devops-vm, 192.168.56.101, Ubuntu, Docker, Nginx, приложение
- inventory: ansible/inventory/bootstrap.ini с user=vboxuser, ansible/inventory/prod.ini с user=devops и ansible_private_key_file
- Учетные записи bootstrap и prod:
1. Bootstrap - vboxuser - используется для первоначального подключения к виртуальной машине и выполнения базовой конфигурации
2. Production - devops - используется для дальнейшего управления виртуальной машиной, развертывания приложения и выполнения проверок
- Роли и их ответственность:
1. base - базовая настройка системы. Отвечает за первоначальную настройку Ubuntu: настройка OpenSSL, настройка параметров TLS, обновление кэша APT, другие базовые системные настройки
2. app - развертывание приложения. Отвечает за запуск приложения в Docker: добавление devops в группу docker, загрузка проверенного Docker-образа из GHCR, создание и запуск контейнера, проверка /health
3. nginx - настройка обратного прокси. Отвечает за маршрутизацию HTTP-запросов к приложению: настройка конфигурации Nginx, отключение стандартного сайта, включение сайта приложения, управление службой Nginx, проверка конфигурации и ее перезагрузка через handlers
- Адрес образа GHCR: ghcr.io/itisjustmeeee/devops-ci-app
- Полный SHA: sha256:6a2ad6cba565a00c5bb03ae2d48080a0c8f5d8c57294afca51502a253bcd344e
- Порт контейнера:
1. app_host_port: 5001
2. app_internal_port: 5000
- health endpoint:
1. При проверке на Виртуальной машине: http://127.0.0.1:5001/health
2. При обращении через Nginx: http://192.168.56.101/health
- Команды первичного и повторного запусков: Перед запуском необходимо, чтобы SSH-ключ был добавлен в агент:
```bash
eval "$(ssh-agent -s)"
ssh-add /home/devops/.ssh/devops_vm
```
1. Первичный запуск через Bootstrap:
```bash
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
```
2. Повторный запуск через Production:
```bash
ansible-playbook -i inventory/prod.ini site.yml --ask-pass --ask-become-pass
```
- Команда read-only аудита:
Для проверки используется файл verify.yml<br>
Команда для запуска:
```bash
ansible-playbook -i inventory/prod.ini verify.yml
```