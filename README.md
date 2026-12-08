# ansible_practice2

Учебный репозиторий с Ansible-плейбуками для настройки сервера Ubuntu.

## Структура файлов

| Файл | Назначение |
|------|------------|
| `inventory.ini` | Инвентаризация с адресом сервера, SSH-пользователем и настройками `become` |
| `playbook.yml` | Основной плейбук: установка Nginx + управление службой |
| `install-git.yml` | Отдельный плейбук установки Git |
| `remove-git.yml` | Отдельный плейбук удаления Git |

## Требования

- Сервер Ubuntu, указанный в `inventory.ini`
- SSH-пользователь с правом `sudo`
- Ansible на управляющей машине
- Пароль sudo запрашивается ключом `-K` при запуске плейбуков (секретов в репозитории нет)

## Запуск

### 1. Основной плейбук (Nginx)
```bash
ansible-playbook -i inventory.ini playbook.yml -K
````

### 2. Повторный запуск основного плейбука

```bash
ansible-playbook -i inventory.ini playbook.yml -K
```

### 3. Установка Git

```bash
ansible-playbook -i inventory.ini install-git.yml -K
```

### 4. Удаление Git

```bash
ansible-playbook -i inventory.ini remove-git.yml -K
```

### 5. Повторный запуск удаления Git

```bash
ansible-playbook -i inventory.ini remove-git.yml -K
```

## Выполненные проверки

### Плейбук `playbook.yml` (Nginx)

1. __Установка Nginx__ — задача `ansible.builtin.apt` с параметрами:

   - `name: nginx`
   - `state: present`
   - `update_cache: true`
   - `cache_valid_time: 3600`

2. __Управление службой__ — задача `ansible.builtin.service`:

   - `name: nginx`
   - `state: started`
   - `enabled: true` (запуск при загрузке системы)

3. __Проверка на сервере после первого запуска:__

   - `nginx -v` — выводит версию Nginx
   - `systemctl is-active nginx` — выводит `active`

4. __Повторный запуск плейбука__ — все задачи завершены без изменений, итоговая строка содержит `changed=0` (кеш apt ещё не истёк, состояние сервера не меняется).

5. __Параметр `become: true`__ задан на уровне всего плейбука.

### Плейбук `install-git.yml` (установка Git)

1. Задача `ansible.builtin.apt` с `name: git`, `state: present`.
2. После запуска на сервере команда `git --version` выводит версию установленной программы.

### Плейбук `remove-git.yml` (удаление Git)

1. Задача `ansible.builtin.apt` с `name: git`, `state: absent`.
2. После запуска на сервере команда `git --version` больше не находит команду (ошибка "command not found").
3. Nginx продолжает работать: `systemctl is-active nginx` выводит `active`.
4. Повторный запуск плейбука удаления Git завершается без изменений (`changed=0`).

### Безопасность

- Адреса серверов отсутствуют в плейбуках — указаны только в `inventory.ini`.
- Пароль для sudo не хранится в файлах репозитория — запрашивается интерактивно через флаг `-K`.
- В репозитории нет секретов, токенов или паролей.s