# RL-Swarm на OCTA Space — Быстрый старт

> [!IMPORTANT]
> Этот репозиторий сохранён как исторический read-only snapshot и больше не
> поддерживается. Полезные границы работы с identity/login-файлами перенесены с
> точным provenance в
> [`gensyn-docker-multi`](https://github.com/ashishki/gensyn-docker-multi/blob/dabd4bf95ddead02844dd7b67bfec6cbe38b599f/docs/MIGRATED_OPERATIONS_NOTES.md).
> Цены, hardware, marketplace URLs, команды установки и поведение RL-Swarm могли
> измениться; перед изменением хоста сверяйтесь с текущей официальной
> документацией. Здесь не заявляется актуальная совместимость или поддержка
> OCTA/Gensyn.

[![GitHub](https://img.shields.io/badge/Repo-gensyn--ai/rl--swarm-blue?logo=github)](https://github.com/gensyn-ai/rl-swarm)
[![OCTA](https://img.shields.io/badge/OCTA-BlockAssist-orange)](https://marketplace.octa.space/compute?app=faed0e0d-0ace-4826-bab6-49870ffbf325)

> Простой гайд по запуску ноды Gensyn на OCTA Space. Все команды готовы к копированию.

---

## 📚 Оглавление

- [Что понадобится](#что-понадобится)
- [Шаг 1: Создать инстанс на OCTA](#шаг-1-создать-инстанс-на-octa)
- [Шаг 2: Установка зависимостей](#шаг-2-установка-зависимостей)
- [Шаг 3: Установка CUDA](#шаг-3-установка-cuda)
- [Шаг 4: Запуск ноды](#шаг-4-запуск-ноды)
- [Шаг 5: Авторизация](#шаг-5-авторизация)
- [Шаг 6: Бэкап ключей](#шаг-6-бэкап-ключей)
- [Восстановление ключей на новой ноде](#восстановление-ключей-на-новой-ноде)
- [Перезапуск и решение проблем](#перезапуск-и-решение-проблем)
- [Дополнительно: BlockAssist](#дополнительно-blockassist)

---

## Что понадобится

| Компонент | Требование |
|-----------|------------|
| **GPU** | RTX 3060–3090 / 4060–4090 / 5060–5090 / A100 / H100 |
| **VRAM** | **Минимум 12 GB** |
| **RAM** | 16 GB+ (рекомендуется 24 GB) |
| **Диск** | 100 GB+ |
| **Браузер** | **Google Chrome** (обязательно для Web SSH) |

> **Warning**  
> Команды `tsz` для скачивания файлов работают **только в Chrome** через Web SSH на OCTA.

---

## Шаг 1: Создать инстанс на OCTA

1. https://marketplace.octa.space/compute (логин + пополнить баланс, стоимость инстанса от 0.06$ в час)
2. Выбери GPU-инстанс с подходящими характеристиками, образ Ubuntu (select app+ Ubuntu 22.04 LTS), 100gb storage
3. **Важно:** в поле **"Expose HTTP Ports"** укажи `3000`
4. Запусти инстанс
5. После старта в карточке появится:
   ```
   HTTP Services: 3000 → https://xxx.octa...
   ```
   Эта ссылка понадобится для авторизации.

---

## Шаг 2: Установка зависимостей

Подключись к инстансу через **Web SSH в Chrome** и выполни:

```bash
cd root/
apt update && apt install -y sudo
```

```bash
sudo apt update && sudo apt install -y \
  python3 python3-venv python3-pip \
  curl wget screen git lsof nano unzip iproute2 \
  build-essential gcc g++
```
```bash
# Устанавливаем nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Подгружаем nvm в текущую сессию
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

nvm install 20
nvm use 20
nvm alias default 20
```
---

## Шаг 3: Установка CUDA

```bash
[ -f cuda.sh ] && rm cuda.sh
curl -o cuda.sh https://raw.githubusercontent.com/zunxbt/gensyn-testnet/main/cuda.sh
chmod +x cuda.sh
. ./cuda.sh
```

---

## Шаг 4: Запуск ноды

Создай screen-сессию (чтобы нода работала после отключения SSH):

```bash
screen -S gensyn
```

Склонируй репозиторий:

```bash
git clone https://github.com/gensyn-ai/rl-swarm
cd rl-swarm
python3 -m venv .venv
. .venv/bin/activate
nano run_rl_swarm.sh
# Добавь в экспорты export WANDB_MODE=disabled и закомментируй добавив # перед rm -r $ROOT_DIR/modal-login/temp-data/*.json 2> /dev/null || true
./run_rl_swarm.sh
```



---

## Шаг 5: Авторизация

1. Дождись в консоли: `Waiting for modal userData.json to be created…`
2. Открой ссылку из карточки OCTA (та что `HTTP Services: 3000 → ...`)
3. Пройди авторизацию в браузере через почту, а не опцию с Google
4. Начало установки зависимостей
5. Когда спросит про **HuggingFace токен** — нажми `N`, затем `Enter`.

> **Tip**  
> Чтобы выйти из screen без остановки ноды: `Ctrl+A`, затем `D`  
> Вернуться обратно: `screen -r gensyn`

---

## Шаг 6: Бэкап ключей

> **Important**  
> Используй **Chrome** через Web SSH на OCTA — иначе команды `tsz` не сработают!

После успешной авторизации в репо появляются файлы:

```
/root/rl-swarm/swarm.pem
/root/rl-swarm/modal-login/temp-data/userApiKey.json
/root/rl-swarm/modal-login/temp-data/userData.json
```

### 1. Создаём папку `keys` и копируем туда файлы:

```bash
cd /root/rl-swarm

mkdir -p keys

cp swarm.pem keys/
cp modal-login/temp-data/userApiKey.json keys/
cp modal-login/temp-data/userData.json keys/
```

### 2. Скачиваем на компьютер (через Web SSH в Chrome):

```bash
cd /root/rl-swarm/keys
tsz swarm.pem
tsz userApiKey.json
tsz userData.json
```

Каждая команда `tsz` откроет окно «Скачать файл» в браузере → сохраняешь на комп.

> **Note**  
> 👉 **Важно:** Всегда считаем `keys/` главным местом хранения.  
> `tsz` запускаем ТОЛЬКО из этой папки, тогда на компе у тебя лежит ровно то, что в `keys`.

### Что будет если потерять ключи?

Привязка всё равно к почте — не страшно. Но при новом логине будет **новое имя ноды**. Лучше сохранить!

---

## Восстановление ключей на новой ноде

> **Important**  
> Логика обратная: сначала создаём `keys`, потом загружаем через `trz`.

### 1. На новой ноде (Web SSH → Chrome):

```bash
cd /root/rl-swarm
mkdir -p keys
cd keys
```

### 2. Загружаем файлы с компьютера:

```bash
trz
```

В диалоге браузера выбираешь все три файла:
- `swarm.pem`
- `userApiKey.json`
- `userData.json`

После загрузки они лежат тут:

```
/root/rl-swarm/keys/swarm.pem
/root/rl-swarm/keys/userApiKey.json
/root/rl-swarm/keys/userData.json
```

### 3. Раскладываем из `keys` по нужным местам:

```bash
cd /root/rl-swarm

# JSON — в modal-login/temp-data

cp keys/userApiKey.json modal-login/temp-data/
cp keys/userData.json modal-login/temp-data/

# swarm.pem — в корень репо
cp keys/swarm.pem .
```

### 4. Запускаем ноду:

```bash
. .venv/bin/activate
./run_rl_swarm.sh
```

---

## Перезапуск и решение проблем

### Обычный перезапуск

```bash
cd /root/rl-swarm
. .venv/bin/activate
./run_rl_swarm.sh
```

### Полная переустановка (если нода глючит)

```bash
cd /root/rl-swarm

# Сохрани ключи в keys (если ещё не там)
mkdir -p keys
cp swarm.pem keys/ 2>/dev/null || true
cp modal-login/temp-data/*.json keys/ 2>/dev/null || true

# Сброс и обновление
git checkout .
git pull

# Пересоздать venv
deactivate 2>/dev/null || true
rm -rf .venv
python3 -m venv .venv
source .venv/bin/activate

# Вернуть ключи на места
cp keys/swarm.pem . 2>/dev/null || true
mkdir -p modal-login/temp-data
cp keys/*.json modal-login/temp-data/ 2>/dev/null || true

# Запуск
./run_rl_swarm.sh
```

---


## Дополнительно: BlockAssist

Для работы с блокчейном Gensyn можно использовать **BlockAssist**.

На OCTA есть готовый контейнер — запускается в пару кликов:

👉 **[BlockAssist на OCTA Marketplace](https://marketplace.octa.space/compute?app=faed0e0d-0ace-4826-bab6-49870ffbf325)**

> **Note**  
> Для BlockAssist понадобится HuggingFace токен. Получить: [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)

---

<p align="center">
  <b>Удачи! 🚀</b>
</p>
