[[EN](https://github.com/b1-ack/operating-system/wiki/How-Build-Custom-ISO)] [**RU**]

Вам понадобится операционная система на базе Debian 13+.

1. Установите live-build
`sudo apt install -y git live-build`

2. Получите конфигурации сборки
`git clone https://github.com/b1-ack/operating-system/`

3. Выберите архитектуру

`cd operating-system/amd64`
_Для x64_

`cd operating-system/i386`
_Для x32_

`cd operating-system/arm64`
_Для arm_

4. Разметьте конфигурации для сборки

`bash lb.sh`

5. Настройте конфигурации под себя ([[Справка](https://live-team.pages.debian.net/live-manual/html/live-manual/index.en.html)](https://live-team.pages.debian.net/live-manual/html/live-manual/index.en.html))

6. Соберите ISO

`sudo lb build`

7. По завершении вы получите файл `live-image-amd64.hybrid.iso`, `live-image-i386.hybrid.iso` или `live-image-arm64.hybrid.iso`.