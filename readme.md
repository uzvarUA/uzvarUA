# Сід:
```
1692320351158173418
```
# Координати
```
/tp 182 100 -762
```

---
# Minecraft Bedrock Patch World Backup & Restore (aShell + Shizuku)

Прості команди для резервного копіювання та відновлення світів Minecraft Bedrock Edition за допомогою aShell і Shizuku без root-доступу.

## Вимоги

- Minecraft Bedrock Edition Patch
- Shizuku
- aShell
- Доступ до `Android/data`

---

## Дозвіл
```
appops set com.mojang.minecraftpe.morphe MANAGE_EXTERNAL_STORAGE allow
```

---

## Шлях до світів

```text
/sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds
```

---

## Перегляд списку світів

```sh
ls /sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds
```

---

## Резервне копіювання всіх світів

```sh
mkdir -p /sdcard/Download/Minecraft_Backup
cp -r /sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds /sdcard/Download/Minecraft_Backup/
```

Резервна копія буде створена в:

```text
/sdcard/Download/Minecraft_Backup/
```

---

## Резервне копіювання одного світу

```sh
cp -r "/sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds/ІМЯ_СВІТУ" /sdcard/Download/
```

---

## Відновлення одного світу

```sh
cp -r /sdcard/Download/ІМЯ_СВІТУ /sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds/
```

---

## Відновлення всіх світів

```sh
cp -r /sdcard/Download/Minecraft_Backup/minecraftWorlds/* /sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds/
```

---

## Заміна існуючого світу

Видалити старий світ:

```sh
rm -rf /sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds/ІМЯ_СВІТУ
```

Скопіювати резервну копію:

```sh
cp -r /sdcard/Download/ІМЯ_СВІТУ /sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds/
```

---

## Перевірка результату

```sh
ls /sdcard/Android/data/com.mojang.minecraftpe.morphe/files/games/com.mojang/minecraftWorlds
```

---

## Ліцензія

Вільне використання та поширення.

---
# FFmpeg
## Аудіо + ffmpeg
```bash
#!/data/data/com.termux/files/usr/bin/bash

while true; do
    clear
    echo "===================="
    echo "      MP3 MENU"
    echo "===================="
    echo "1. Обробити MP3"
    echo "2. Створити list.txt"
    echo "3. Об'єднати MP3 із list.txt"
    echo "4. Вийти"
    echo
    read -p "Вибір: " choice

    case "$choice" in
        1)
            read -p "Шлях до MP3-файлу: " INPUT

            if [ ! -f "$INPUT" ]; then
                echo "Файл не знайдено!"
                read -p "Enter..."
                continue
            fi

            if [[ ! "$INPUT" =~ \.mp3$ ]]; then
                echo "Помилка: потрібен файл .mp3"
                read -p "Enter..."
                continue
            fi

            OUTPUT="bill_$(basename "$INPUT" .mp3).mp3"

            ffmpeg -y -i "$INPUT" \
                -af "asetrate=44100*1.3,aresample=44100,atempo=0.92,aecho=0.8:0.88:60:0.4" \
                "$OUTPUT"

            echo
            echo "Готово: $OUTPUT"
            read -p "Enter..."
            ;;
        2)
            LIST="list.txt"
            > "$LIST"

            echo "Перевірка MP3..."

            find . -type f -iname "*.mp3" | sort | while IFS= read -r file; do
                if ffmpeg -v error -i "$file" -f null - 2>/dev/null; then
                    echo "file '$file'" >> "$LIST"
                    echo "[OK] $file"
                else
                    echo "[BAD] $file"
                fi
            done

            echo
            echo "Готово. Список справних MP3 збережено у $LIST"
            read -p "Enter..."
            ;;
        3)
            if [ ! -f list.txt ]; then
                echo "Файл list.txt не знайдено!"
                read -p "Enter..."
                continue
            fi

            read -p "Назва вихідного файлу [merged.mp3]: " OUT

            if [ -z "$OUT" ]; then
                OUT="merged.mp3"
            fi

            ffmpeg -y -f concat -safe 0 -i list.txt -c copy "$OUT"

            if [ $? -eq 0 ]; then
                echo "Готово: $OUT"
            else
                echo "Помилка об'єднання!"
            fi

            read -p "Enter..."
            ;;
        4)
            echo "Вихід..."
            exit 0
            ;;
        *)
            echo "Невірний вибір!"
            sleep 1
            ;;
    esac
done
```

---
# Скрипт цілодобового стрімінгу на Twitch
*(Termux + FFmpeg)*

Код скрипта та опис того, що він робить.

## 1. Код скрипта

```sh
#!/data/data/com.termux/files/usr/bin/sh
trap 'echo; echo "stop"; termux-wake-unlock; exit 0' INT
termux-wake-lock

if [ ! -f twitch.key ]; then
  echo "Помилка: файл twitch.key не знайдено!"
  exit 1
fi

KEY=$(cat twitch.key)

if ! ls *.mp4 >/dev/null 2>&1; then
  echo "Помилка: MP4-файли не знайдені!"
  exit 1
fi

VIDEO=$(ls *.mp4 | head -n 1)
echo "Знайдено файл: $VIDEO"

while true; do
  ffmpeg -stream_loop -1 \
    -re \
    -i "$VIDEO" \
    -c:v libx264 \
    -preset veryfast \
    -b:v 6000k \
    -maxrate 6000k \
    -bufsize 12000k \
    -c:a aac \
    -b:a 160k \
    -ar 44100 \
    -f flv "rtmp://live.twitch.tv/app/$KEY"
  echo
  echo "FFmpeg завершився. Перезапуск через 10 секунд..."
  sleep 10
done
```

## 2. Що робить скрипт

Скрипт призначений для безперервної трансляції відеофайлу на Twitch з телефона на Android через термінал Termux. Він бере перший знайдений у папці MP4-файл, зациклює його й у режимі реального часу надсилає на сервер Twitch як живий стрім. Якщо трансляція раптово обривається, скрипт сам запускає її знову.

## 3. Покроковий розбір

| Команда / блок | Призначення |
|---|---|
| `trap '...' INT` | Перехоплює сигнал переривання (Ctrl+C). Перед виходом виводить «stop», знімає блокування сну (`termux-wake-unlock`) і завершує скрипт. |
| `termux-wake-lock` | Не дає Android «присипляти» процесор, щоб стрім не зупинявся при вимкненому екрані. |
| `[ ! -f twitch.key ]` | Перевіряє, чи є поруч файл `twitch.key`. Якщо його немає — виводить помилку й виходить із кодом 1. |
| `KEY=$(cat twitch.key)` | Зчитує ключ трансляції (Stream Key) з файла в змінну `KEY`. Ключ не зберігається прямо в коді. |
| `ls *.mp4` | Перевіряє, чи є в поточній папці хоча б один MP4-файл. Якщо немає — помилка та вихід. |
| `VIDEO=$(ls *.mp4 \| head -n 1)` | Обирає перший MP4-файл за алфавітом і виводить його назву на екран. |
| `while true; do ... done` | Нескінченний цикл: після завершення FFmpeg скрипт чекає 10 секунд (`sleep 10`) і запускає його знову. Це захист від розривів зв'язку чи збоїв сервера. |

## 4. Параметри FFmpeg

| Параметр | Значення |
|---|---|
| `-stream_loop -1` | Зациклює вхідне відео нескінченно (`-1` = без обмежень). |
| `-re` | Читає файл зі швидкістю відтворення (реальний час), а не якнайшвидше. Обов'язково для лайв-стріму. |
| `-i "$VIDEO"` | Вхідний файл — знайдений MP4. |
| `-c:v libx264` | Кодує відео в H.264 — формат, який вимагає Twitch. |
| `-preset veryfast` | Баланс між швидкістю кодування та якістю; зменшує навантаження на процесор телефона. |
| `-b:v 6000k` | Цільовий бітрейт відео — 6000 кбіт/с (максимум, рекомендований Twitch). |
| `-maxrate 6000k` | Верхня межа бітрейта, щоб не перевищувати ліміт. |
| `-bufsize 12000k` | Розмір буфера (зазвичай удвічі більший за бітрейт) для рівномірнішого потоку. |
| `-c:a aac` | Кодує звук у AAC. |
| `-b:a 160k` | Бітрейт звуку — 160 кбіт/с. |
| `-ar 44100` | Частота дискретизації звуку — 44,1 кГц. |
| `-f flv` | Формат контейнера FLV, який використовується для RTMP. |
| `rtmp://live.twitch.tv/app/$KEY` | Адреса сервера Twitch із підставленим ключем трансляції. |

## 5. Як користуватися

1. Встановіть у Termux потрібні пакети: `pkg install ffmpeg termux-api` (також має бути встановлений додаток Termux:API).
2. Покладіть у одну папку: скрипт, файл `twitch.key` (тільки ключ, без пробілів і зайвих рядків) та MP4-відео.
3. Надайте права на запуск: `chmod +x stream.sh`.
4. Запустіть: `./stream.sh`. Зупинити — Ctrl+C.

## 6. Важливі зауваження

- Ключ трансляції — секретний. Нікому його не показуйте й не публікуйте разом зі скриптом.
- Відео перекодовується (`libx264`), тому телефон помітно навантажується й може грітися. Якщо відео вже у форматі H.264/AAC з потрібним бітрейтом, можна замінити кодування на `-c copy` — це майже не навантажує процесор (але зациклення може давати короткі збої на стику).
- Бітрейт 6000k потребує стабільного інтернету зі швидкістю віддачі щонайменше 8–10 Мбіт/с. При слабкому з'єднанні зменште `-b:v` (наприклад, до `3000k`) та `-maxrate`.
- Якщо в папці кілька MP4, використовується лише перший за алфавітом.
- Назви файлів із пробілами можуть заважати конструкції `ls *.mp4`; краще використовувати назви без пробілів.
- Повторювана трансляція одного відео має відповідати правилам Twitch щодо контенту й авторських прав.

# Termux boot
```bash
#!/data/data/com.termux/files/usr/bin/sh

PIDFILE="$HOME/.stream.pid"

if [ -f "$PIDFILE" ]; then
    PID=$(cat "$PIDFILE")

    if kill -0 "$PID" 2>/dev/null; then
        echo "Stream already running (PID $PID)"
        exit 0
    else
        rm -f "$PIDFILE"
    fi
fi

termux-wake-lock

cd "$HOME/stream"

nohup ./start.sh > stream.log 2>&1 &

echo $! > "$PIDFILE"
```
