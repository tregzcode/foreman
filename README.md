1. Развернуть Foreman (можно в VM/контейнере)

Одним из минусов является, что Foreman не поддерживает архитектуру на базе ARM64.
Можно попытаться установить через эмуляцию линукса через UTM, но у меня возникла проблема с Java при запуске Puppet Server.

Развернул Foreman на Ubuntu 24.04.5 согласно официальной документации на другом ПК:
https://docs.theforeman.org/5.0/Quickstart/index-foreman-deb.html

При установке foreman-installer может возникнуть ошибка с доменным именем, согласно документации:
https://docs.theforeman.org/3.1/Installing_Server/index-foreman-deb.html
Доменное имя не должно быть коротким.

Изменить: hostnamectl set-hostname <name>
Добавить в /etc/hosts

2. Зарегистрировать один хост (можно виртуалку) как managed host.

Зарегистрировали хост Ubuntu 24.04 на виртуальной машине через curl.
Пример:
set -o pipefail && curl --silent --show-error   'https://foreman.tensor.test/register?download_utility=curl&location_id=2&organization_id=1&update_packages=false' --header 'Authorization: Bearer TOKEN
![alt text](image.png)

![alt text](image-1.png)

3. Создать Host Group с базовым provisioning template, который при установке ОС выполняет донастройку ОС. Для примера взять настройку NTP.

Создал хост группу с названием Host_Groups, в параметрах добавил ntp-server со значением ntp.ubuntu.com.
Параметр взял из стандартного шаблона ntp. 
В завершающем стандартном шаблоне Preseed default finish есть <%= snippet 'ntp' %>.

![alt text](image-2.png)

![alt text](image-3.png)

Завершающий шаблон так же привязан в асоциации к группе узлов.

![alt text](image-4.png)


4. Cделать интеграцию с ansible внутри foreman с применением ролей по созданной hostgroup. Для примера взять создать роль по запрету входа рута.

Необходимо установить плагины:
https://docs.theforeman.org/5.0/Managing_Configurations_Ansible/index-foreman-deb.html

foreman-installer \
--enable-foreman-plugin-ansible \
--enable-foreman-proxy-plugin-ansible

После этого на сервере Foreman создадим директории Ansible с ролями (Пример yml во вложении).
Импортировал роль disable_root_ssh:

![alt text](image-5.png)

Выполнил Run Ansible roles:

![alt text](image-7.png)

Роль отработала:

![alt text](image-6.png)


5. Описать, чем предложенный подход (Foreman) отличается от того, что делал руками (Docker+Nginx+Samba сервер раздачи), какие плюсы/минусы.

 - Преимущество в том, что с Foreman можно управлять большим количеством серверов, при ручной настройке для этого понадобится больше количества времени, настраивать конфигурацию на каждом сервере.
 - Возможность использовать Ansible для автоматизациию
 - Возможность объединять сразу же несколько хостов в группу

Минусы:
 - Для небольшого количества серверов проще установить все в ручную.
 - Первоначальная настройка более сложная.
 - Нет поддержки управлением серверами на ARM64 архитектуре.

