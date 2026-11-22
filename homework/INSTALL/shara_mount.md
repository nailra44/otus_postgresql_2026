#!/bin/bash

# Точка монтирования
MOUNT_POINT="/home/gorskiy_nn/shared_win"

# Имя общей папки в VirtualBox
SHARE_NAME="SHARA"

# UID и GID пользователя
USER_UID=1001
USER_GID=1002

# Создаём точку монтирования, если её нет
if [ ! -d "$MOUNT_POINT" ]; then
    mkdir -p "$MOUNT_POINT"
    echo "Создана точка монтирования: $MOUNT_POINT"
fi

# Размонтируем, если уже смонтировано
sudo umount "$MOUNT_POINT" 2>/dev/null

# Монтируем общую папку
sudo mount -t vboxsf -o rw,uid=$USER_UID,gid=$USER_GID,fmode=0777,dmode=0777 "$SHARE_NAME" "$MOUNT_POINT"

# Проверяем результат
if mount | grep -q "$MOUNT_POINT"; then
    echo "Общая папка успешно смонтирована в: $MOUNT_POINT"
    echo "Содержимое папки:"
    ls -la "$MOUNT_POINT"
else
    echo "Ошибка монтирования общей папки"
    exit 1
fi
