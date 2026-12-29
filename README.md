# Домашнее задание: LDAP

## Цель задания
Научиться настраивать LDAP-сервер и подключать к нему LDAP-клиентов

## Описание задания
1. Развернуть стенд из трёх виртуальных машин (`ipa.otus.lan`, `client1.otus.lan`, `client2.otus.lan`) с помощью Vagrant.
2. Установить и настроить сервер **FreeIPA**.
3. Написать **Ansible-playbook** для автоматической конфигурации и ввода клиентов в домен FreeIPA.
4. Проверить работу Kerberos-аутентификации и создание домашнего каталога доменного пользователя на клиенте.


## Особенности проектирования и реализации

* **Платформа (AlmaLinux 9):** Стенд реализован на локально импортированном образе `almalinux-9`. В отличие от CentOS 8 Stream, в AlmaLinux 9 пакеты `ipa-server` и `ipa-client` входят в стандартный репозиторий `AppStream`, поэтому предварительное подключение модуля `@idm:DL1` не требуется.
* **Полная автоматизация (`vagrant up`):** Развёртывание как сервера (`ansible/server.yml`), так и клиентов (`ansible/client.yml`) интегрировано в `Vagrantfile` через Ansible provisioner. Машины поднимаются последовательно: сначала настраивается `ipa.otus.lan`, затем к нему подключаются `client1.otus.lan` и `client2.otus.lan`.
* **Идемпотентность:** Перед запуском `ipa-server-install` и `ipa-client-install` плейбуки проверяют наличие файла `/etc/ipa/default.conf`, что позволяет безопасно перезапускать `vagrant provision` без ошибок повторной инициализации.
* **Разрешение имён:** Вместо отдельного DNS-сервера используется локальное разрешение имён через шаблон `ansible/templates/hosts.j2`, формирующий корректные записи в `/etc/hosts` на всех узлах.
* **Системные службы:** В минимальном образе AlmaLinux 9 служба `firewalld` отсутствует, поэтому задача её остановки снабжена `ignore_errors: true`. SELinux переведён в режим `disabled`, а синхронизация времени настроена через `chronyd` (часовой пояс `Europe/Moscow`).

---

## Ход выполнения и вывод команд

### 1. Проверка состояния виртуальных машин
```
ubuntu@HOST:~/ldap\$ vagrant status
Current machine states:

ipa.otus.lan              running (virtualbox)
client1.otus.lan          running (virtualbox)
client2.otus.lan          running (virtualbox)
```

### 2. Проверка сервера FreeIPA и создание доменного пользователя (`ipa.otus.lan`)
Получение билета администратора Kerberos и добавление пользователя `otus-user`:

```
ubuntu@HOST:~/ldap\$ vagrant ssh ipa.otus.lan
Last login: Tue Dec 29 14:58:07 2026 from 10.0.2.2
[vagrant@ipa ~]\$ sudo -i
[root@ipa ~]# kinit admin
Password for admin@OTUS.LAN:
[root@ipa ~]# klist
Ticket cache: KCM:0
Default principal: admin@OTUS.LAN

Valid starting       Expires              Service principal
12/29/2026 15:43:04  12/30/2026 14:44:14  krbtgt/OTUS.LAN@OTUS.LAN
[root@ipa ~]# ipa user-add otus-user --first=Otus --last=User --password
Password:
Enter Password again to verify:
----------------------
Added user "otus-user"
----------------------
  User login: otus-user
  First name: Otus
  Last name: User
  Full name: Otus User
  Display name: Otus User
  Initials: OU
  Home directory: /home/otus-user
  GECOS: Otus User
  Login shell: /bin/sh
  Principal name: otus-user@OTUS.LAN
  Principal alias: otus-user@OTUS.LAN
  User password expiration: 20261229124339Z
  Email address: otus-user@otus.lan
  UID: 1233000003
  GID: 1233000003
  Password: True
  Member of groups: ipausers
  Kerberos keys available: True
```

### 3. Проверка аутентификации и создания домашнего каталога на клиенте (`client1.otus.lan`)
Проверка получения билета Kerberos пользователем `otus-user`, смена временного пароля при первом входе и проверка автоматического создания `/home/otus-user` (опция `--mkhomedir`):

```
ubuntu@HOST:~/ldap\$ vagrant ssh client1.otus.lan
Last login: Tue Dec 29 15:28:48 2026 from 10.0.2.2
[vagrant@client1 ~]\$ sudo -i
[root@client1 ~]# kinit otus-user
Password for otus-user@OTUS.LAN:
Password expired.  You must change it now.
Enter new password:
Enter it again:
[root@client1 ~]# klist
Ticket cache: KCM:0
Default principal: otus-user@OTUS.LAN

Valid starting       Expires              Service principal
12/29/2026 15:45:20  12/30/2026 15:21:56  krbtgt/OTUS.LAN@OTUS.LAN
[root@client1 ~]# su - otus-user
Creating home directory for otus-user.
[otus-user@client1 ~]\$ id
uid=1233000003(otus-user) gid=1233000003(otus-user) groups=1233000003(otus-user) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
```
