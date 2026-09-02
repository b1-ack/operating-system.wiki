[**EN**] [[RU](https://github.com/b1-ack/operating-system/wiki/%D0%9A%D0%B0%D0%BA-%D0%A1%D0%BE%D0%B1%D1%80%D0%B0%D1%82%D1%8C-%D0%A1%D0%B2%D0%BE%D0%B9-ISO)]

You need Debian 13+ based operating system.

1. Install live-build
`sudo apt install -y git live-build`

2. Get build configs
`git clone https://github.com/b1-ack/operating-system/`

3. Choose architecture

`cd operating-system/amd64`
_For x64_

`cd operating-system/i386`
_For x32_

`cd operating-system/arm64`
_For arm_

4. Mark up the configs for assembly

`bash lb.sh`

5. Customize your configs ([Help](https://live-team.pages.debian.net/live-manual/html/live-manual/index.en.html))

6. Build ISO

`sudo lb build`

7. When complete, you'll receive a `live-image-amd64.hybrid.iso` `live-image-i386.hybrid.iso` or `live-image-arm64.hybrid.iso` file.
