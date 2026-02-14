You need Debian 12+ based operating system.

1. Install live-build
`sudo apt install -y live-build`

2. Get build configs
`git clone https://github.com/b1-ack/operating-system/`

3. Create a directory for work
`mkdir custom.iso
cd custom.iso`

4. Mark up the configs for assembly
_For x64_
`bash ../operating-system/amd64.sh`
_For x32_
`bash ../operating-system/i386.sh`

5. Apply the configs
_For x64_
`cp -r ../operating-system/amd64 ./config`
_For x32_
`cp -r ../operating-system/amd64 ./config && cp -r ../operating-system/i386 ./config`

6. Customize your configs ([Help](https://live-team.pages.debian.net/live-manual/html/live-manual/index.en.html))


7. Build ISO
`sudo lb build`

During the build, you'll be asked if you're sure about the bootloader settings. To confirm, enter the requested passphrase.
When complete, you'll receive a live-image-amd64.iso or live-image-i386.iso file.
