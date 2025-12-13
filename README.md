<div align="center">
<h1><a id="intro">Лабораторная работа №2</a><br></h1>
<a href="https://docs.github.com/en"><img src="https://img.shields.io/static/v1?logo=github&logoColor=fff&label=&message=Docs&color=36393f&style=flat" alt="GitHub Docs"></a>
<a href="https://daringfireball.net/projects/markdown"><img src="https://img.shields.io/static/v1?logo=markdown&logoColor=fff&label=&message=Markdown&color=36393f&style=flat" alt="Markdown"></a> 
<a href="https://symbl.cc/en/unicode-table"><img src="https://img.shields.io/static/v1?logo=unicode&logoColor=fff&label=&message=Unicode&color=36393f&style=flat" alt="Unicode"></a> 
<a href="https://shields.io"><img src="https://img.shields.io/static/v1?logo=shieldsdotio&logoColor=fff&label=&message=Shields&color=36393f&style=flat" alt="Shields"></a>
<a href="https://img.shields.io/badge/Risk_Analyze-2448a2"><img src="https://img.shields.io/badge/Course-Risk_Analysis-2448a2" alt= "RA"></a> <img src="https://img.shields.io/badge/AppSec-2448a2" alt= "RA"></a> <img src="https://img.shields.io/badge/Contributor-Пасько_И._Д.-8b9aff" alt="Contributor Badge"></a></div>

***

Данная лабораторная работа посвещена изучению *nix машин и как они работают, позволяет приобрести навыки для работы с терминалом/ консолью и приобрести знания по работе ОС. В лабоработрной работе описываются материалы по командам, скриптам и подключаемым приложениям.

***

## Задание

- ✔ 1. Выведите на терминале и проанализируйте следующие команды консоли

```bash
$ who | wc -I
$ id
$ whoami
$ hostnamectl
```

- ✔ 2. Выведите утилитой `tree` список вложенности дерева диреторий для каталога своего пользователя. Далее используйте `ls -a` и укажите отличие от `ls -l`.
- ✔ 3. Используйте утилиту `file` и `df` для определения какая файловая система на разделе `/dev/sda1`.
- ✔ 4. Выведите на терминале и проанализируйте следующие команды консоли

```bash
$ which vi
$ locate hello.py
$ sudo updatedb
$ locate hello
$ touch screen
$ find ~ -name screen
$ locate screen
$ sudo updated
$ locate screen
```

- ✔ 5. Используйте конструкцию и вставьте ее в созданный файл ранее. Подключите `pygame` - используем исключительно для стилизации окна.

```py
import pygame
pygame.init()

# Устанавливаем размеры окна
screen_width = 800
screen_height = 600
window_size = (screen_width, screen_height)
pygame.display.set_mode(window_size) # Создаем окно

# Задаем цвет фона
bg_color = (255, 255, 255)
pygame.draw.rect(screen, bg_color, [0, 0, screen_width, screen_height], 1)

# Выводим текст на экран
font = pygame.font.SysFont(None, 75)
text = font.render("Hello appsec world*", True, (0, 255, 0))
text_rect = text.get_rect()
text_rect.center = (400, 300)
screen.blit(text, text_rect)

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            quit()
pygame.display.flip() # Обновляем экран
```

- ✔ 6. Сделайте `commit` и `push` в свой репозиторий с изменениями в `master branch`. На следующих лабораторных работах мы вернемся к этому файлу.
- ✔ 7. Выведите на терминале и проанализируйте следующие команды консоли

```bash
$ groups
$ useradd smallman
$ userdel smallman -rf
$ useradd smallman
$ passwd smallman
$ usermod smallman -c 'Hach Hachov Hacherovich,239,45-67,499-239-45-33'
$ passwd smallman
$ id smallman
$ groupadd -g 1500 readgroup
$ usermod -aG readgroup smallman
$ chmod 666 screen 
```


- ✔ 8. Выведите группу прав для `screen` и измените, что бы файл был доступен только для чтения созданному пользователю и выведите права этого польователя для измененного файла только используя `readgroup`.
- ✔ 9. Используйте `POSIX ACL`. Выведите на терминале и проанализируйте следующие команды консоли

```bash
$ touch nmapres.txt
$ setfacl -m u:smallman:rw nmapres.txt
$ setfacl -m g:readgroup:r nmapres.txt
$ getfacl nmapres.txt
```

- ✔ 10. Сохраните файл внутри локального репозитория, так как следующая работа будет подразумевать запись в нее данных о nmap.
- ✔ 11. Для закрепления выведите все списки групп пользователей на вашей ОС и права на верхнеуровневые каталоги.
- ✔ 12. Выведите все права для файлов и директорий локального репозитория которые имеют различные пользователи  (без использования длинных путей)
- ✔ 13. Выведите процессы которые у вас запущены в термине и вне его.
- ✔ 14. Оформить `README.md` по аналогии и использовать `shield`, etc.
- ✔ 15. Составить `gist` отчет и отправить ссылку личным сообщением

## Выполнение задания

- ✔ 1. Выведите на терминале и проанализируйте следующие команды консоли

```bash
$ who | wc -l # who показывает активные интерактивные сессии, wc -l считает строки → сколько пользователей "в системе" сейчас
# wc — word count, считает строки/слова/байты."-l" — выводит количество строк.

i@i8:~/Desktop/lab01$ who | wc -l
2
i@i8:~/Desktop/lab01$ who
i        seat0        2025-12-10 08:06 (login screen)
i        tty2         2025-12-10 08:06 (tty2)

$ id # показывает uid/gid текущего пользователя и его группы
i@i8:~/Desktop/lab01$ id
uid=1000(i) gid=1000(i) groups=1000(i),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),114(lpadmin)

$ whoami # выводит имя текущего пользователя
i@i8:~/Desktop/lab01$ whoami
i

$ hostnamectl # подробная инфа о хосте: имя, ОС, ядро, архитектура, тип машины
i@i8:~/Desktop/lab01$ hostnamectl
 Static hostname: i8
       Icon name: computer-vm
         Chassis: vm 🖴
      Machine ID: 7f523d73fc39486a965cad5cdefba9f0
         Boot ID: 44582eb5dd3f44f7826d7be15841955c
  Virtualization: oracle
Operating System: Ubuntu 24.04.3 LTS              
          Kernel: Linux 6.14.0-37-generic
    Architecture: x86-64
 Hardware Vendor: innotek GmbH
  Hardware Model: VirtualBox
Firmware Version: VirtualBox
   Firmware Date: Fri 2006-12-01
    Firmware Age: 19y 1w 3d

```

- ✔ 2. Выведите утилитой `tree` список вложенности дерева директорий для каталога своего пользователя. Далее используйте `ls -a` и укажите отличие от `ls -l`.
```bash
i@i8:~/Desktop/lab01$ cd ~
i@i8:~$ tree
.
├── Desktop
│   ├── gist_token.txt
│   └── lab01
│       ├── hello.py
│       └── README.md
├── Documents
├── Downloads
├── Music
├── Pictures
├── Public
├── snap
│   ├── curl
│   │   ├── 2369
│   │   ├── common
│   │   └── current -> 2369
│   ├── firefox
│   │   ├── 6565
│   │   ├── common
│   │   └── current -> 6565
│   ├── firmware-updater
│   │   ├── 167
│   │   ├── 210
│   │   ├── common
│   │   └── current -> 210
│   ├── snapd-desktop-integration
│   │   ├── 315
│   │   │   ├── Desktop
│   │   │   ├── Documents
│   │   │   ├── Downloads
│   │   │   ├── Music
│   │   │   ├── Pictures
│   │   │   ├── Public
│   │   │   ├── Templates
│   │   │   └── Videos
│   │   ├── common
│   │   └── current -> 315
│   └── snap-store
│       ├── 1270
│       ├── common
│       └── current -> 1270
├── Templates
└── Videos

40 directories, 3 files

i@i8:~$ ls -a
.              Desktop        .local            .snap
..             Documents      Music             snap
.bash_history  Downloads      .pam_environment  .ssh
.bash_logout   .gitconfig     Pictures          .sudo_as_admin_successful
.bashrc        .github_token  .profile          Templates
.cache         .gnupg         Public            Videos
.config        .lesshst       .python_history   .viminfo
                                                                                                     
i@i8:~$ ls -l
total 36
drwxr-xr-x 3 i i 4096 Dec 10 06:55 Desktop
drwxr-xr-x 2 i i 4096 Dec  9 20:28 Documents
drwxr-xr-x 2 i i 4096 Dec  9 20:28 Downloads
drwxr-xr-x 2 i i 4096 Dec  9 20:28 Music
drwxr-xr-x 2 i i 4096 Dec  9 20:28 Pictures
drwxr-xr-x 2 i i 4096 Dec  9 20:28 Public
drwx------ 7 i i 4096 Dec 10 06:34 snap
drwxr-xr-x 2 i i 4096 Dec  9 20:28 Templates
drwxr-xr-x 2 i i 4096 Dec  9 20:28 Videos

#ls: показывает содержимое каталога. Отличие: ls -a показывает содержимое и скрытые файлы, ls -l: выводит в формате: права, владелец, группа, размер, дата, имя
```
- ✔ 3. Используйте утилиту `file` и `df` для определения какая файловая система на разделе `/dev/sda1`.
```bash
i@i8:~/Desktop/lab02$ sudo file -s /dev/sda1
[sudo] password for i: 
/dev/sda1: data

i@i8:~/Desktop/lab02$ df -Th /dev/sda1
Filesystem     Type      Size  Used Avail Use% Mounted on
udev           devtmpfs  7.8G     0  7.8G   0% /dev

```
- ✔ 4. Выведите на терминале и проанализируйте следующие команды консоли

```bash
$ which vi # показывает путь к vi
i@i8:~/Desktop/lab02$ which vi
/usr/bin/vi

$ locate hello.py # ищет hello.py в locate
i@i8:~/Desktop/lab02$ locate hello.py
/home/i/Desktop/lab01/hello.py
/snap/gnome-42-2204/202/usr/lib/x86_64-linux-gnu/peas-demo/plugins/pythonhello/pythonhello.py

$ sudo updatedb # обновляет базу locate
$ locate hello # ищет все файлы/пути где встречается hello
i@i8:~/Desktop/lab02$ sudo updatedb
i@i8:~/Desktop/lab02$ locate hello.py
/home/i/Desktop/lab01/hello.py
/snap/gnome-42-2204/202/usr/lib/x86_64-linux-gnu/peas-demo/plugins/pythonhello/pythonhello.py
# ничего нового не нашлось, бд и так была актуальна

# $ touch предназначена для установки времени последнего изменения файла, 
# также часто используется просто для создания пустого файла
$ find ~ -name screen  # поиск по файловой системе в ~
i@i8:~/Desktop/lab02$ touch screen
i@i8:~/Desktop/lab02$ find ~ -name screen
/home/i/Desktop/lab02/screen

i@i8:~/Desktop/lab02$ locate screen # ищет screen в locate
/home/linuxbrew/.linuxbrew/Cellar/ncurses/6.5/share/man/man3/delscreen.3ncurses
/home/linuxbrew/.linuxbrew/Cellar/ncurses/6.5/share/man/man3/use_screen.3ncurses
/home/linuxbrew/.linuxbrew/Cellar/ncurses/6.5/share/ncurses/test/savescreen.c...
# дальше огромный вывод

```

- ✔ 5. Используйте конструкцию и вставьте ее в созданный файл ранее. Подключите `pygame` - используем исключительно для стилизации окна.

```py
import pygame
pygame.init()

# Устанавливаем размеры окна
screen_width = 800
screen_height = 600
window_size = (screen_width, screen_height)
pygame.display.set_mode(window_size) # Создаем окно

# Задаем цвет фона
bg_color = (255, 255, 255)
pygame.draw.rect(screen, bg_color, [0, 0, screen_width, screen_height], 1)

# Выводим текст на экран
font = pygame.font.SysFont(None, 75)
text = font.render("Hello appsec world*", True, (0, 255, 0))
text_rect = text.get_rect()
text_rect.center = (400, 300)
screen.blit(text, text_rect)

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            quit()
pygame.display.flip() # Обновляем экран
```

- ✔ 6. Сделайте `commit` и `push` в свой репозиторий с изменениями в `master branch`. На следующих лабораторных работах мы вернемся к этому файлу.
- ✔ 7. Выведите на терминале и проанализируйте следующие команды консоли

```bash
$ groups # показывает группы текущего пользователя
i@i8:~/Desktop/lab02$ groups
i adm cdrom sudo dip plugdev users lpadmin

$ useradd smallman # создаёт пользователя smallman
$ userdel smallman -rf # удаляет пользователя
i@i8:~/Desktop/lab02$ sudo useradd smallman
[sudo] password for i: 
i@i8:~/Desktop/lab02$ sudo userdel smallman -rf
userdel: smallman mail spool (/var/mail/smallman) not found

$ passwd smallman # задает пароль пользователю
i@i8:~/Desktop/lab02$ sudo useradd smallman
i@i8:~/Desktop/lab02$ sudo passwd smallman
New password: 
Retype new password: 
passwd: password updated successfully

$ usermod smallman -c 'Hach Hachov Hacherovich,239,45-67,499-239-45-33' # -c записывает GECOS-комментарий
$ id smallman # выводит uid/gid и группы smallman
i@i8:~/Desktop/lab02$ sudo usermod smallman -c 'Hach Hachov Hacherovich,239,45-67,499-239-45-33'
[sudo] password for i: 
i@i8:~/Desktop/lab02$ sudo passwd smallman
New password: 
BAD PASSWORD: The password fails the dictionary check - it is based on a dictionary word
Retype new password: 
passwd: password updated successfully
i@i8:~/Desktop/lab02$ id smallman
uid=1001(smallman) gid=1001(smallman) groups=1001(smallman)

$ groupadd -g 1500 readgroup # создает группу readgroup с gid=1500. -g — задать GID группы
$ usermod -aG readgroup smallman  # добавляет smallman в readgroup
# -a — append (добавить, а не заменить группы)
# -G — добавить в группы
$ chmod 666 screen # ставит права rw-rw-rw- (читать/писать всем)
i@i8:~/Desktop/lab02$ sudo groupadd -g 1500 readgroup
[sudo] password for i: 
i@i8:~/Desktop/lab02$ sudo usermod -aG readgroup smallman
i@i8:~/Desktop/lab02$ chmod 666 screen

Права: 7 = rwx (полный доступ), 
6 = rw- (чтение + запись),
5 = r-x (чтение + исполнение), 
4 = r-- (только чтение), 
3 = -wx (запись + исполнение), 
2 = -w- (только запись), 
1 = --x (только исполнение), 
0 = --- (нет доступа).

666 → rw-rw-rw- (владелец/группа/все)

```

- ✔ 8. Выведите группу прав для `screen` и измените, что бы файл был доступен только для чтения созданному пользователю и выведите права этого польователя для измененного файла только используя `readgroup`.
```bash
i@i8:~/Desktop/lab02$ ls -l screen.py 
-rw-rw-rw- 1 i i 790 Dec 11 18:26 screen.py
i@i8:~/Desktop/lab02$ sudo chgrp readgroup screen.py # меняем группу файла на readgroup
[sudo] password for i: 
i@i8:~/Desktop/lab02$ sudo chmod 640 screen.py # меняем права: владелец rw, группа r
i@i8:~/Desktop/lab02$ ls -l screen.py
-rw-r----- 1 i readgroup 790 Dec 11 18:26 screen.py

```
- ✔ 9. Используйте `POSIX ACL`. Выведите на терминале и проанализируйте следующие команды консоли

```bash
i@i8:~/Desktop/lab02$ touch nmapres.txt
i@i8:~/Desktop/lab02$ setfacl -m u:smallman:rw nmapres.txt # -m (modify) — изменить/добавить ACL запись. -x удаляет ACL
i@i8:~/Desktop/lab02$ setfacl -m g:readgroup:r nmapres.txt
i@i8:~/Desktop/lab02$ getfacl nmapres.txt
# file: nmapres.txt
# owner: i
# group: i
user::rw-
user:smallman:rw-
group::rw-
group:readgroup:r--
mask::rw-
other::r--
```

- ✔ 10. Сохраните файл внутри локального репозитория, так как следующая работа будет подразумевать запись в нее данных о nmap.
```bash
i@i8:~/Desktop/lab02$ git add .
i@i8:~/Desktop/lab02$ git commit -m "for nmap"
[master 190706f] for nmap
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 nmapres.txt
i@i8:~/Desktop/lab02$ git push
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 466 bytes | 233.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:timoonnovi/lab02.git
   fc8e4c6..b6778b2  master -> master

```
- ✔ 11. Для закрепления выведите все списки групп пользователей на вашей ОС и права на верхнеуровневые каталоги.
```bash
i@i8:~/Desktop/lab02$ ls -ld /*
lrwxrwxrwx   1 root root          7 Apr 22  2024 /bin -> usr/bin
drwxr-xr-x   2 root root       4096 Feb 26  2024 /bin.usr-is-merged
drwxr-xr-x   3 root root       4096 Dec 10 06:44 /boot
dr-xr-xr-x   2 root root       4096 Aug  5 21:17 /cdrom
drwxr-xr-x  19 root root       4180 Dec 11 22:47 /dev
drwxr-xr-x 143 root root      12288 Dec 13 18:01 /etc
drwxr-xr-x   4 root root       4096 Dec 10 06:34 /home
lrwxrwxrwx   1 root root          7 Apr 22  2024 /lib -> usr/lib
lrwxrwxrwx   1 root root          9 Apr 22  2024 /lib64 -> usr/lib64
drwxr-xr-x   2 root root       4096 Apr  8  2024 /lib.usr-is-merged
drwx------   2 root root      16384 Dec  9 20:08 /lost+found
drwxr-xr-x   2 root root       4096 Aug  5 19:48 /media
drwxr-xr-x   2 root root       4096 Aug  5 19:48 /mnt
drwxr-xr-x   2 root root       4096 Aug  5 19:48 /opt
dr-xr-xr-x 303 root root          0 Dec 10 08:06 /proc
drwx------   5 root root       4096 Dec  9 20:20 /root
drwxr-xr-x  36 root root        940 Dec 13 15:10 /run
lrwxrwxrwx   1 root root          8 Apr 22  2024 /sbin -> usr/sbin
drwxr-xr-x   2 root root       4096 Mar 31  2024 /sbin.usr-is-merged
drwxr-xr-x  14 root root       4096 Dec 10 06:33 /snap
drwxr-xr-x   2 root root       4096 Aug  5 19:48 /srv
-rw-------   1 root root 4294967296 Dec  9 20:14 /swap.img
dr-xr-xr-x  13 root root          0 Dec 10 08:06 /sys
drwxrwxrwt  19 root root       4096 Dec 13 18:24 /tmp
drwxr-xr-x  12 root root       4096 Aug  5 19:48 /usr
drwxr-xr-x  14 root root       4096 Dec  9 20:20 /var
# ls — показать информацию о файлах/каталогах
# -l — длинный формат
# -d выводит информацию о самих каталогах, а не содержимое

i@i8:~/Desktop/lab02$ cat /etc/group
root:x:0:
daemon:x:1:
bin:x:2:
sys:x:3:
adm:x:4:syslog,i
tty:x:5:
disk:x:6:
lp:x:7:
mail:x:8:
news:x:9:
uucp:x:10:
man:x:12:
proxy:x:13:
kmem:x:15:
dialout:x:20:
fax:x:21:
voice:x:22:
cdrom:x:24:i
floppy:x:25:
tape:x:26:
sudo:x:27:i
audio:x:29:
dip:x:30:i
www-data:x:33:
backup:x:34:
operator:x:37:
list:x:38:
irc:x:39:
src:x:40:
shadow:x:42:
utmp:x:43:
video:x:44:
sasl:x:45:
plugdev:x:46:i
staff:x:50:
games:x:60:
users:x:100:i
nogroup:x:65534:
systemd-journal:x:999:
systemd-network:x:998:
crontab:x:997:
systemd-timesync:x:996:
input:x:995:
sgx:x:994:
kvm:x:993:
render:x:992:
messagebus:x:101:
syslog:x:102:
systemd-resolve:x:991:
uuidd:x:103:
_ssh:x:104:
tss:x:105:
ssl-cert:x:106:
systemd-oom:x:990:
bluetooth:x:107:
rdma:x:108:
whoopsie:x:109:
netdev:x:110:
avahi:x:111:
tcpdump:x:112:
sssd:x:113:
lpadmin:x:114:i
fwupd-refresh:x:989:
scanner:x:115:saned
saned:x:116:
geoclue:x:117:
pipewire:x:118:
gnome-remote-desktop:x:988:
polkitd:x:987:
rtkit:x:119:
colord:x:120:
gdm:x:121:
nm-openvpn:x:122:
lxd:x:123:
gamemode:x:986:
gnome-initial-setup:x:985:
i:x:1000:
plocate:x:124:
smallman:x:1001:
readgroup:x:1500:smallman

```
- ✔ 12. Выведите все права для файлов и директорий локального репозитория которые имеют различные пользователи  (без использования длинных путей)
```bash
i@i8:~/Desktop/lab02$ ls -l
total 4
-rw-rw-r-- 1 i i           0 Dec 13 18:23 nmapres.txt
-rw-r----- 1 i readgroup 790 Dec 11 18:26 screen.py

```
- ✔ 13. Выведите процессы которые у вас запущены в термине и вне его.
```bash
ps [option] # список процессов в всистеме
    -a # список всех процессов привязанных к терминалу
    -x # ... не привязанных к терминалу
    —е # показывает все процессы системы
    -f # показывает дерево процессов
    -u user # список процессов пользователя

i@i8:~/Desktop/lab02$ ps -a
    PID TTY          TIME CMD
   1889 tty2     00:00:00 gnome-session-b
  28015 pts/0    00:00:00 ps
                                                                                                     
i@i8:~/Desktop/lab02$ ps -x
    PID TTY      STAT   TIME COMMAND
   1805 ?        Ss     0:05 /usr/lib/systemd/systemd --user
   1807 ?        S      0:00 (sd-pam)
   1816 ?        S<sl   0:04 /usr/bin/pipewire
   1817 ?        Ssl    0:00 /usr/bin/pipewire -c filter-chain.conf
   1821 ?        S<sl   0:02 /usr/bin/wireplumber
   1825 ?        S<sl   0:01 /usr/bin/pipewire-pulse
   1832 ?        SLsl   0:00 /usr/bin/gnome-keyring-daemon --foreground --compon
   1836 ?        Ss     0:07 /usr/bin/dbus-daemon --session --address=systemd: -
   1880 tty2     Ssl+   0:00 /usr/libexec/gdm-wayland-session env GNOME_SHELL_SE
   1885 ?        Ssl    0:00 /usr/libexec/xdg-document-portal
   1889 tty2     Sl+    0:00 /usr/libexec/gnome-session-binary --session=ubuntu
   1900 ?        Ssl    0:00 /usr/libexec/xdg-permission-store
   1981 ?        Ssl    0:00 /usr/libexec/gcr-ssh-agent --base-dir /run/user/100
   1982 ?        Ssl    0:00 /usr/libexec/gnome-session-ctl --monitor
   1997 ?        Ssl    0:00 /usr/libexec/gvfsd
   2013 ?        Sl     0:00 /usr/libexec/gvfsd-fuse /run/user/1000/gvfs -f
   2021 ?        Ssl    0:00 /usr/libexec/gnome-session-binary --systemd-service
   2059 ?        Sl     0:00 /usr/libexec/at-spi-bus-launcher --launch-immediate
   2075 ?        S      0:00 /usr/bin/dbus-daemon --config-file=/usr/share/defau
   2076 ?        Ssl   76:02 /usr/bin/gnome-shell
   2128 ?        Sl     0:00 /usr/libexec/at-spi2-registryd --use-gnome-session
   2144 ?        Sl     0:00 /usr/libexec/gnome-shell-calendar-server
   2151 ?        Ssl    0:00 /usr/libexec/evolution-source-registry
   2162 ?        Sl     0:00 /usr/bin/gjs -m /usr/share/gnome-shell/org.gnome.Sh
   2163 ?        S      0:01 /usr/bin/Xwayland :0 -rootless -noreset -accessx -c
   2173 ?        Ssl    0:29 /usr/bin/ibus-daemon --panel disable
   2174 ?        Ssl    0:00 /usr/libexec/gsd-a11y-settings
   2177 ?        Ssl    0:00 /usr/libexec/gsd-color
   2178 ?        Ssl    0:00 /usr/libexec/gsd-datetime
   2179 ?        Ssl    0:01 /usr/libexec/gsd-housekeeping
   2180 ?        Ssl    0:00 /usr/libexec/gsd-keyboard
   2182 ?        Ssl    0:00 /usr/libexec/gsd-media-keys
   2183 ?        Ssl    0:00 /usr/libexec/gsd-power
   2185 ?        Ssl    0:00 /usr/libexec/gsd-print-notifications
   2186 ?        Ssl    0:00 /usr/libexec/gsd-rfkill
   2187 ?        Ssl    0:00 /usr/libexec/gsd-screensaver-proxy
   2188 ?        Ssl    0:00 /usr/libexec/gsd-sharing
   2189 ?        Ssl    0:00 /usr/libexec/gsd-smartcard
   2191 ?        Ssl    0:00 /usr/libexec/gsd-sound
   2192 ?        Ssl    0:00 /usr/libexec/gsd-wacom
   2234 ?        Sl     0:00 /usr/libexec/evolution-data-server/evolution-alarm-
   2237 ?        Sl     0:00 /usr/libexec/gsd-disk-utility-notify
   2283 ?        Sl     0:00 /usr/libexec/goa-daemon
   2324 ?        Ssl    0:00 /usr/libexec/evolution-calendar-factory
   2347 ?        Sl     0:00 /usr/libexec/gsd-printer
   2351 ?        Ssl    0:00 /usr/libexec/gvfs-udisks2-volume-monitor
   2355 ?        Sl     0:00 /usr/libexec/ibus-dconf
   2357 ?        Sl     0:08 /usr/libexec/ibus-extension-gtk3
   2370 ?        Sl     0:00 /usr/libexec/goa-identity-service
   2377 ?        Sl     0:00 /usr/libexec/ibus-portal
   2418 ?        Ssl    0:00 /usr/libexec/evolution-addressbook-factory
   2435 ?        Ssl    0:00 /usr/libexec/gvfsd-metadata
   2441 ?        Ssl    0:05 /usr/libexec/gvfs-afc-volume-monitor
   2451 ?        Ssl    0:00 /usr/libexec/gvfs-goa-volume-monitor
   2457 ?        Ssl    0:00 /usr/libexec/gvfs-gphoto2-volume-monitor
   2466 ?        Ssl    0:00 /usr/libexec/gvfs-mtp-volume-monitor
   2483 ?        Sl     0:08 /usr/libexec/ibus-engine-simple
   2487 ?        Ssl    0:00 /usr/libexec/dconf-service
   2511 ?        Ss     0:00 /snap/snapd-desktop-integration/315/usr/bin/snapd-d
   2553 ?        Sl     0:00 /usr/libexec/gvfsd-trash --spawner :1.20 /org/gtk/g
   2569 ?        Sl     0:00 /snap/snapd-desktop-integration/315/usr/bin/snapd-d
   2635 ?        Ssl    0:02 /usr/libexec/xdg-desktop-portal
   2637 ?        SNsl   0:02 /usr/libexec/tracker-miner-fs-3
   2652 ?        Ssl    0:02 /usr/libexec/xdg-desktop-portal-gnome
   2681 ?        Sl     0:00 /usr/bin/gjs -m /usr/share/gnome-shell/org.gnome.Sc
   2695 ?        Ssl    0:00 /usr/libexec/gsd-xsettings
   2718 ?        Ssl    0:00 /usr/libexec/xdg-desktop-portal-gtk
   2726 ?        Sl     0:00 /usr/libexec/ibus-x11
   2731 ?        Sl     0:01 /usr/libexec/mutter-x11-frames
   2940 ?        Sl     0:00 /usr/libexec/gvfsd-recent --spawner :1.20 /org/gtk/
   2968 ?        Sl    36:35 /snap/firefox/6565/usr/lib/firefox/firefox
   3189 ?        Sl     0:00 /snap/firefox/6565/usr/lib/firefox/crashhelper 2968
   3276 ?        S      0:00 /snap/firefox/6565/usr/lib/firefox/firefox -content
   3281 ?        Sl     0:00 /snap/firefox/6565/usr/lib/firefox/firefox -content
   3300 ?        Sl     1:11 /snap/firefox/6565/usr/lib/firefox/firefox -content
   3310 ?        Sl     0:01 /snap/firefox/6565/usr/lib/firefox/firefox -content
   3353 ?        Sl     0:02 /usr/bin/snap userd
   3658 ?        Sl     0:05 /snap/firefox/6565/usr/lib/firefox/firefox -content
   3843 ?        Sl     0:01 /snap/firefox/6565/usr/lib/firefox/firefox -content
   3856 ?        Sl     6:39 /snap/firefox/6565/usr/lib/firefox/firefox -content
   4027 ?        Sl     3:16 /snap/firefox/6565/usr/lib/firefox/firefox -content
   4070 ?        Sl     0:02 /usr/bin/update-notifier
   5334 ?        Ss     0:00 /usr/libexec/bluetooth/obexd
   9910 ?        Sl     1:08 /snap/firefox/6565/usr/lib/firefox/firefox -content
  10214 ?        Ssl    1:42 /usr/libexec/gnome-terminal-server
  10221 pts/0    Ss     0:00 bash
  10267 ?        SLsl   0:05 /usr/bin/gpg-agent --supervised
  10372 ?        S      0:00 /usr/bin/ssh-agent -D -a /run/user/1000/keyring/.ss
  10441 ?        Sl     0:46 /snap/firefox/6565/usr/lib/firefox/firefox -content
  16292 ?        Sl     1:56 /snap/firefox/6565/usr/lib/firefox/firefox -content
  19320 ?        Sl     1:28 /snap/firefox/6565/usr/lib/firefox/firefox -content
  21270 ?        Sl     0:01 /snap/firefox/6565/usr/lib/firefox/firefox -content
  21304 ?        Sl     0:04 /snap/firefox/6565/usr/lib/firefox/firefox -content
  21339 ?        Sl     0:06 /snap/firefox/6565/usr/lib/firefox/firefox -content
  27185 ?        Sl     0:01 gjs /usr/share/gnome-shell/extensions/ding@rasterso
  28019 pts/0    R+     0:00 ps -x

# + pstree 
i@i8:~/Desktop/lab02$ pstree
systemd─┬─ModemManager───3*[{ModemManager}]
        ├─NetworkManager───3*[{NetworkManager}]
        ├─accounts-daemon───3*[{accounts-daemon}]
        ├─avahi-daemon───avahi-daemon
        ├─colord───3*[{colord}]
        ├─cron
        ├─cups-browsed───3*[{cups-browsed}]
        ├─cupsd
        ├─dbus-daemon
        ├─fwupd───5*[{fwupd}]
        ├─gdm3─┬─gdm-session-wor─┬─gdm-wayland-ses─┬─gnome-session-b───3*[{gnom+
        │      │                 │                 └─3*[{gdm-wayland-ses}]
        │      │                 └─3*[{gdm-session-wor}]
        │      └─3*[{gdm3}]
        ├─gnome-remote-de───3*[{gnome-remote-de}]
        ├─2*[kerneloops]
        ...
```
- ✔ 14. Оформить `README.md` по аналогии и использовать `shield`, etc.
- ✔ 15. Составить `gist` отчет и отправить ссылку личным сообщением

***
