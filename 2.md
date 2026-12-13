# 2. Resumen de comandos basicos de Linux

![texto de ejemplo](img/comandos.jpg)

| Comando | Sintaxis | Ejemplo / caso de uso |
|---|---|---|
| `!n` | `!n` | `!25  (ejecuta el comando n.º 25 del historial)` |
| `; y &&` | `comando1 ; comando2`<br>`comando1 && comando2` | `date ; who   (ejecuta ambos)`<br>`mkdir x && cd x   (el 2.º solo si el 1.º no da error)` |
| `\|  (tubería)` | `comando1 \| comando2` | `ls -l / \| wc -l   (cuenta archivos/directorios de /)` |
| `>  >>  2>  2>>  <` | `comando > archivo`<br>`comando >> archivo`<br>`comando 2> archivo`<br>`comando 2>> archivo`<br>`comando < archivo` | `date > informe.txt   (sobrescribe)`<br>`who >> informe.txt   (añade al final)`<br>`ls /xx 2> /dev/null   (descarta errores)` |
| `add-apt-repository` | `sudo add-apt-repository ppa:usuario/repo`<br>`sudo add-apt-repository --remove ppa:usuario/repo` | `sudo add-apt-repository ppa:ubuntuhandbook1/audacity`<br>`sudo apt update ; sudo apt install audacity` |
| `adduser / useradd` | `sudo adduser usuario`<br>`sudo adduser usuario grupo`<br>`sudo useradd -m -s /bin/bash usuario` | `sudo adduser tecnico01`<br>`sudo adduser tecnico01 tecnicos   (añade un usuario existente a un grupo)`<br>`-m crea el home, -s asigna el intérprete (useradd)` |
| `alias` | `alias`<br>`alias nombre='comando'` | `alias limpieza='history -c;clear'`<br>`(permanente: añadir a ~/.bashrc y ejecutar source ~/.bashrc)` |
| `apropos` | `apropos palabra` | `apropos color   (lista comandos relacionados con "color")` |
| `apt -t (backports)` | `sudo apt -t release-backports install paquete` | `Debian: sudo apt -t bookworm-backports install paquete`<br>`Ubuntu 24.04: sudo apt install -t noble-backports paquete` |
| `apt autoclean` | `sudo apt autoclean` | `Borra solo los paquetes descargados obsoletos` |
| `apt autoremove` | `sudo apt autoremove` | `Elimina paquetes que ya no son necesarios` |
| `apt clean` | `sudo apt clean` | `Limpia el repositorio local de paquetes descargados` |
| `apt full-upgrade` | `sudo apt full-upgrade` | `Actualiza el sistema instalando/eliminando paquetes si hace falta` |
| `apt install` | `sudo apt install paquete`<br>`sudo apt install ./archivo.deb` | `sudo apt install openssh-server` |
| `apt list` | `apt list --installed` | `apt list --installed   (paquetes instalados)` |
| `apt policy` | `apt policy paquete` | `apt policy vlc   (versión instalada y candidata)` |
| `apt purge` | `sudo apt purge paquete` | `sudo apt purge 3dchess   (elimina también la configuración)` |
| `apt remove` | `sudo apt remove paquete` | `sudo apt remove 3dchess   (conserva la configuración)` |
| `apt search` | `apt search palabra` | `apt search gimp` |
| `apt show` | `apt show paquete` | `apt show vlc   (detalles del paquete)` |
| `apt update` | `sudo apt update` | `Actualiza la base de datos de paquetes de los repositorios` |
| `apt upgrade` | `sudo apt upgrade` | `Actualiza los paquetes instalados sin eliminar ni instalar otros` |
| `apt-get` | `sudo apt-get update \| upgrade \| install paquete \| remove paquete \| purge paquete \| autoremove` | `sudo apt-get update && sudo apt-get install curl` |
| `awk` | `awk -F separador '[condición] {orden}' fichero`<br>`&&  (Y)    \|\|  (O)` | `awk -F: '{print $5 "-" $4}' fichero   (campos 5 y 4)`<br>`awk -F: '{print $0}' fichero   (todos los campos)`<br>`awk -F: '$1==1000 {print $2}' fichero   (si campo1 = 1000, saca campo2)`<br>`awk -F: '$5>100 && $5<=200 {print $8}' fichero`<br>`awk -F: '$2!="ES" {print $1}' fichero` |
| `blkid` | `blkid -s UUID` | `blkid -s UUID   (UUID de las particiones)` |
| `bunzip2` | `bunzip2 [-v] [-k] fichero.bz2` | `bunzip2 archivo.txt.bz2   (restaura archivo.txt y elimina el .bz2)`<br>`-k conserva el .bz2` |
| `bzip2` | `bzip2 fichero`<br>`bzip2 -d fichero.bz2`<br>`bzip2 -v archivo.bz2` | `bzip2 informe   (crea informe.bz2 y borra el original)`<br>`bzip2 -d informe.bz2   (recupera el original)` |
| `cal` | `cal` | `cal   (calendario del mes)` |
| `cat` | `cat [-n] fichero` | `cat -n prueba   (muestra el archivo con líneas numeradas)`<br>`cat prueba \| grep "agua"` |
| `cd` | `cd [directorio]`<br>`cd ..`<br>`cd .` | `cd /etc   (ruta absoluta)`<br>`cd ../../../etc   (ruta relativa)`<br>`cd ~/../../etc   (ruta mixta)`<br>`cd   (va al directorio de trabajo)` |
| `chgrp` | `chgrp [opciones] grupo fichero` | `chgrp alumnos glaciar`<br>`(equivale a: chown :alumnos glaciar)` |
| `chmod` | `chmod [-R] permisos fichero`<br>`Simbólico: u g o a  +  -  =  r w x`<br>`Numérico: r=4 w=2 x=1 (usuario, grupo, otros)` | `chmod 746 agua`<br>`chmod u=rwx,g+r agua`<br>`chmod g+w agua`<br>`chmod o+t prueba   (sticky bit)`<br>`chmod 1777 prueba   (777 + sticky bit)` |
| `chown` | `chown [opciones] usuario[:grupo] fichero` | `chown -R www-data:www-data *`<br>`chown heidi:heidi fichero` |
| `chroot` | `chroot directorio` | `chroot /mnt   (cambia el directorio raíz)` |
| `clear` | `clear` | `clear   (limpia la pantalla)` |
| `cp` | `cp [opciones] origen destino`<br>`cp -R origen destino` | `cp rosa copias`<br>`cp -R animales/* copias   (copia directorios con contenido)` |
| `curl` | `curl [opciones] URL`<br>`curl -fsSLo destino URL` | `curl -I localhost   (comprueba el servidor web desde ssh)`<br>`sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg URL` |
| `cut` | `cut -d separador -f campos fichero`<br>`cat fichero \| cut -d separador -f campos` | `cat prueba \| cut -d: -f1,3,5   (campos 1, 3 y 5)`<br>`cat prueba \| cut -d: -f3-5   (campos 3, 4 y 5)`<br>`Si el separador es espacio: -d' '` |
| `date` | `date` | `date   (fecha y hora del sistema)`<br>`date +%d-%m-%Y   (formato día-mes-año)` |
| `dd` | `sudo dd if=origen of=destino bs=4M status=progress oflag=sync` | `sudo dd if=debian-12.5.0-amd64-netinst.iso of=/dev/sdb bs=4M status=progress oflag=sync`<br>`(usar el disco, /dev/sdb, no la partición /dev/sdb1)` |
| `df` | `df -hT` | `df -hT   (sistemas de archivos montados, con tipo)` |
| `diff` | `diff [opciones] fichero1 fichero2`<br>`-y (2 columnas)  -w (ignora espacios)`<br>`-q (solo si difieren)  -i (ignora may/min)` | `diff -y fichero1 fichero2` |
| `dmesg` | `dmesg` | `dmesg   (mensajes del arranque del sistema)` |
| `dpkg` | `sudo dpkg -i archivo.deb`<br>`dpkg -l nombre`<br>`sudo dpkg -r nombre`<br>`sudo dpkg -P nombre` | `sudo dpkg -i archivo.deb   (instalar)`<br>`dpkg -l nombre   (ver instalado)`<br>`sudo dpkg -r nombre   (borrar)`<br>`sudo dpkg -P nombre   (purgar)` |
| `du` | `du [-h] [-s] carpeta` | `du -hs /home   (tamaño total de /home)` |
| `echo` | `echo $VARIABLE`<br>`echo "texto" >> archivo` | `echo $SHELL   (/bin/bash)`<br>`echo $HOME`<br>`echo $PATH \| tr : "\n"   (PATH en una línea por directorio)`<br>`echo "export PATH=$PATH:/home/usuario" >> /home/usuario/.bashrc` |
| `exit` | `exit   o   Ctrl+D` | `exit   (cierra la sesión o la consola; también cierra una sesión ssh)` |
| `export` | `export VARIABLE=valor`<br>`export PATH=$PATH:directorio`<br>`export PATH=directorio:$PATH` | `export PATH=$PATH:/home/heidi   (se busca al final)`<br>`export PATH=/opt/Firefox:$PATH   (se busca primero)` |
| `fdisk` | `fdisk -l` | `sudo fdisk -l   (lista discos y particiones)` |
| `file` | `file nombre_archivo` | `file nube.gif   (muestra el tipo real del archivo, sea cual sea la extensión)` |
| `find` | `find [ruta] [criterio] [acción]`<br>`-name "x"  -iname "x"  -user usuario`<br>`-exec comando {} \;` | `find / -iname "joe*" -exec cp {} /home/heidi \;`<br>`find /home/heidi -name fisica1`<br>`find / -user heidi -name "mat*"` |
| `flatpak` | `flatpak install flathub app`<br>`flatpak run app`<br>`flatpak remove app` | `flatpak install flathub org.videolan.VLC` |
| `free` | `free [-m \| -h]` | `free -h   (memoria RAM en formato legible)` |
| `fsck` | `sudo fsck [-f] [-y] dispositivo` | `sudo fsck -fy /dev/sdb1   (comprueba y repara; la partición debe estar desmontada)` |
| `gnome-shell` | `gnome-shell --version` | `gnome-shell --version   (versión de GNOME)` |
| `gpg` | `gpg --dearmor -o fichero.gpg` | `curl -fsSL URL \| sudo gpg --dearmor -o /etc/apt/keyrings/antigravity-repo-key.gpg` |
| `grep` | `grep [opciones] patrón fichero`<br>`cat fichero \| grep [opciones] patrón`<br>`-i  -v  -c  -r  -w`<br>`Patrón: ^cadena  cadena$  .  .*  a\\|b` | `grep -i "barcelona" comerciales`<br>`grep -v "Madrid" comerciales`<br>`grep "^García" comerciales`<br>`grep -v "^#" /etc/nanorc   (sin comentarios)`<br>`cat prueba \| grep "agua\\|bebida"`<br>`grep -r cadena /etc` |
| `groupadd` | `sudo groupadd [-g GID] grupo` | `sudo groupadd tecnicos` |
| `groups` | `groups [usuario]` | `groups tecnico01   (muestra los grupos del usuario)` |
| `gunzip` | `gunzip [-v] [-k] fichero.gz` | `gunzip documento.txt.gz   (restaura documento.txt y elimina el .gz)`<br>`-k conserva el .gz` |
| `gzip` | `gzip fichero`<br>`gzip -l archivo.gz`<br>`gzip -d fichero.gz` | `gzip fisica   (crea fisica.gz y borra el original)`<br>`gzip -d fisica.gz   (descomprime y borra el .gz)`<br>`No comprime varios archivos a la vez` |
| `head` | `head [-n N] fichero` | `head -n 5 prueba   (primeras 5 líneas; por defecto 10)` |
| `history` | `history`<br>`history -c`<br>`history -w` | `history   (muestra el historial)`<br>`history -c   (limpia el historial de la sesión)`<br>`history -c && cat /dev/null > ~/.bash_history && history -w   (borrado completo)`<br>`Ctrl+r   (busca en el historial; otra vez Ctrl+r = siguiente coincidencia)` |
| `hostname` | `hostname [-I] [-f]` | `hostname   (nombre del equipo)`<br>`hostname -I   (direcciones IP)`<br>`hostname -f   (nombre completo, FQDN)` |
| `hostnamectl` | `sudo hostnamectl set-hostname nombre` | `sudo hostnamectl set-hostname debian1   (cambio permanente)` |
| `id` | `id [-u] [-g] [usuario]` | `id heidi   (uid, gid y grupos)`<br>`id -u   (solo uid)` |
| `ifdown` | `sudo ifdown interfaz`<br>`sudo ifdown -a` | `sudo ifdown enp0s3   (desactiva la tarjeta; usa /etc/network/interfaces)` |
| `ifup` | `sudo ifup interfaz`<br>`sudo ifup -a` | `sudo ifup enp0s3   (activa la tarjeta; usa /etc/network/interfaces)` |
| `ip` | `ip a`<br>`ip link`<br>`ip r`<br>`ip a flush dev interfaz` | `ip a   (tarjetas de red y sus IP)`<br>`ip link   (estado de los enlaces)`<br>`ip r   (tabla de rutas y puerta de enlace)`<br>`ip a flush dev enp0s3   (elimina las IP de la interfaz)` |
| `join` | `join -t delimitador -1 campo -2 campo fichero1 fichero2`<br>`(ficheros ordenados por el campo común)` | `join -t: -1 1 -2 1 datos email > resultados` |
| `journalctl` | `journalctl -f`<br>`journalctl -u servicio` | `journalctl -u apache2.service` |
| `last` | `last` | `last   (últimas conexiones realizadas)` |
| `ln` | `ln origen destino   (enlace duro)`<br>`ln -s origen destino   (enlace blando)` | `ln carta cartita`<br>`ln -s /home/heidi/nube /home/heidi/nubecita`<br>`(usar rutas completas)` |
| `ls` | `ls [opciones] [directorio\|fichero]`<br>`-l  -a  -R  -d  -i` | `ls -l   (listado largo: permisos, enlaces...)`<br>`ls -a   (incluye ocultos)`<br>`ls -R   (recursivo)`<br>`ls -d   (directorios como archivos)`<br>`ls -i   (muestra el inodo)` |
| `lsb_release` | `lsb_release -a` | `lsb_release -a   (versión del sistema operativo)` |
| `lsblk` | `lsblk` | `lsblk   (discos y particiones)` |
| `man` | `man [sección] comando` | `man ls`<br>`man 5 passwd   (sección 5)`<br>`Dentro: q salir, /cadena buscar, n siguiente, N anterior, g primera línea, G última, h ayuda` |
| `mkdir` | `mkdir [-p] directorio` | `mkdir -p animales/mamiferos   (crea intermedios)` |
| `mkfs` | `sudo mkfs.ext4 [-L etiqueta] dispositivo`<br>`sudo mkfs.vfat -F 32 dispositivo` | `sudo mkfs.ext4 /dev/sdb1   (formatea en ext4)`<br>`sudo mkfs.vfat -F 32 /dev/sdb1   (formatea en FAT32)` |
| `mount` | `mount`<br>`mount dispositivo punto_de_montaje` | `mount /dev/sda1 /mnt` |
| `mv` | `mv [opciones] origen destino` | `mv pato oviparos   (mover)`<br>`mv carta email   (renombrar)` |
| `nano` | `nano archivo` | `nano prueba   (Ctrl+O guarda, Ctrl+X sale)` |
| `netplan` | `sudo netplan apply` | `Ubuntu Server: tras editar /etc/netplan/50-cloud-init.yaml` |
| `nl` | `nl archivo` | `nl prueba   (muestra el archivo numerado)` |
| `nslookup` | `nslookup dominio` | `nslookup google.com   (IP asociada al dominio)` |
| `passwd` | `passwd [usuario]` | `passwd   (cambia tu contraseña)` |
| `paste` | `paste [-d separador] fichero1 fichero2` | `paste -d: nombres correo dpto > empleados` |
| `poweroff` | `poweroff [-f]` | `poweroff -f   (fuerza el apagado)` |
| `pwd` | `pwd` | `pwd   (directorio actual)` |
| `reboot` | `reboot` | `reboot   (reinicia el equipo)` |
| `resolvectl` | `resolvectl dns`<br>`resolvectl status` | `resolvectl dns   (servidores DNS por interfaz)`<br>`resolvectl status   (estado completo de resolución)` |
| `rm` | `rm [opciones] fichero\|directorio`<br>`-r  -i  -f` | `rm -r directorio   (borra aunque esté lleno)`<br>`rm -rf directorio   (forzado, sin avisos)`<br>`rm -i fichero   (pide confirmación)` |
| `rmdir` | `rmdir [-p] directorio` | `rmdir copias   (solo directorios vacíos)` |
| `scp` | `scp archivo usuario@ip:/ruta/`<br>`scp usuario@ip:/ruta/archivo .`<br>`scp -r directorio/ usuario@ip:/ruta/`<br>`scp -r usuario@ip:/ruta/directorio/ .` | `scp archivo.txt usuario@192.168.0.35:/home/usuario/`<br>`scp -r beachresort/ usuario@192.168.0.35:/tmp/` |
| `sed` | `sed s/cadena1/cadena2/ archivo`<br>`sed s/cadena1/cadena2/g archivo`<br>`sed -i 's/viejo/nuevo/g' archivo` | `sed -i 's/192.168.1/172.26.0/g' red.txt   (cambia y guarda en el mismo fichero)` |
| `sftp` | `sftp [-P puerto] usuario@ip` | `sftp usuario@192.168.1.50   (sesión interactiva para enviar y recibir ficheros)` |
| `sha256sum` | `sha256sum archivo.iso` | `sha256sum debian-12.5.0-amd64-netinst.iso`<br>`(comparar con el valor de SHA256SUMS)` |
| `shutdown` | `shutdown -h now \| -r now`<br>`shutdown -h +minutos [mensaje]`<br>`shutdown -h hora`<br>`shutdown -c` | `shutdown -r now   (reinicia ya)`<br>`shutdown -h +15 El sistema se va a apagar   (apaga en 15 min)`<br>`shutdown -c   (cancela)` |
| `snap` | `sudo snap install nombre`<br>`snap list`<br>`snap remove nombre` | `sudo snap install vlc` |
| `sort` | `sort [-n] [-u] fichero`<br>`sort -t separador -k campo fichero` | `sort -t, -k2 prueba   (por el campo 2)`<br>`sort -t: -k2,4 prueba   (por los campos 2 a 4)`<br>`sort -t: -k2 -k4 prueba   (primero 2, luego 4)`<br>`sort -n -u fichero` |
| `source` | `source ~/.bashrc` | `source ~/.bashrc   (recarga la configuración)` |
| `ssh` | `ssh usuario@ip_servidor`<br>`ssh -p puerto usuario@ip`<br>`ssh usuario@ip comando`<br>`ssh -V` | `ssh usuario@192.168.0.35`<br>`ssh -p 2222 usuario@192.168.0.35`<br>`ssh usuario@192.168.0.35 uptime   (sin abrir sesión)` |
| `ssh-copy-id` | `ssh-copy-id -i ~/.ssh/id_rsa.pub usuario@ip` | `ssh-copy-id -i clavepublica root@IPremota` |
| `ssh-keygen` | `ssh-keygen` | `ssh-keygen   (crea ~/.ssh/id_rsa y id_rsa.pub)`<br>`Permisos en el servidor: ~/.ssh 700, authorized_keys 600` |
| `su` | `su - usuario`<br>`su -` | `su -   (pasa a root con su contraseña)`<br>`sudo su -   (si root no tiene contraseña)` |
| `sudo` | `sudo comando`<br>`sudo -u usuario comando`<br>`sudo -i` | `sudo -u tecnico01 touch prueba.txt   (crea el archivo como tecnico01)`<br>`sudo -i   (shell interactiva como root)` |
| `sync` | `sync` | `sync   (fuerza la escritura en disco antes de retirar el USB)` |
| `systemctl` | `systemctl status\|start\|enable\|restart\|disable servicio`<br>`systemctl reboot \| poweroff` | `systemctl status ssh`<br>`sudo systemctl restart networking.service`<br>`sudo systemctl disable ssh ; sudo systemctl disable ssh.socket` |
| `tail` | `tail [-n N] fichero`<br>`tail -f fichero` | `tail -n 5 prueba   (últimas 5 líneas)`<br>`tail -f archivo   (sigue los cambios en vivo)` |
| `tar` | `tar -cvf archivo.tar archivos`<br>`tar -tvf archivo.tar`<br>`tar -xvf archivo.tar [-C destino]`<br>`.tar.gz: opción -z   .tar.bz2: opción -j` | `tar -cvf estaciones.tar *.bmp`<br>`tar -zcvf ejercicios.tar.gz uno dos tres`<br>`tar -ztvf ejercicios.tar.gz`<br>`tar -zxvf ejercicios.tar.gz -C destino`<br>`tar -jcvf archivo.tar.bz2 archivos`<br>`tar -jxvf archivo.tar.bz2 -C destino` |
| `tee` | `comando \| sudo tee archivo` | `echo "deb [...] URL" \| sudo tee /etc/apt/sources.list.d/antigravity.list` |
| `touch` | `touch [-a] [-m] [-c] fichero` | `touch /tmp/test.txt   (crea el archivo vacío o actualiza su fecha)`<br>`-a solo acceso, -m solo modificación, -c no crea` |
| `tr` | `tr [-s\|-c\|-d] conj1 conj2`<br>`comando \| tr [opciones] conj1 conj2` | `cat datos.txt \| tr -s ' ' ':'`<br>`tr -d ' ' < datos.txt   (quita los espacios)` |
| `tree` | `tree [directorio]` | `tree animales   (estructura de directorios; instalar con apt install tree)` |
| `tty` | `tty` | `tty   (terminal actual)` |
| `umask` | `umask`<br>`umask xxx` | `umask   (muestra la máscara)`<br>`umask 077   (cambio temporal)`<br>`Permanente: línea 'umask 000' en ~/.profile`<br>`Permisos por defecto: archivos 666, directorios 777, menos la máscara` |
| `umount` | `sudo umount dispositivo` | `sudo umount /dev/sdb*   (antes de usar dd)` |
| `unalias` | `unalias nombre_alias` | `unalias limpieza` |
| `uname` | `uname [-a]` | `uname -a   (sistema, núcleo y arquitectura)` |
| `unzip` | `unzip -v archivo.zip`<br>`unzip archivo.zip [-d destino]` | `unzip fotitos.zip -d destino` |
| `uptime` | `uptime` | `ssh usuario@ip_servidor uptime   (tiempo encendido del servidor)` |
| `vi / vim` | `vi [-R] [+N] fichero` | `vi /etc/hosts`<br>`-R solo lectura, +N abre en la línea N` |
| `wc` | `wc [-l] archivo` | `wc archivo   (líneas, palabras y bytes)`<br>`wc -l archivo   (solo líneas)` |
| `wget` | `wget [-O archivo] [-c] [-q] [-P directorio] URL` | `wget -O plantilla.zip https://ejemplo.com/archivo.zip`<br>`-c continúa una descarga interrumpida, -q silencioso` |
| `whatis` | `whatis comando` | `whatis ls   (breve descripción)` |
| `who` | `who` | `who   (usuarios conectados)` |
| `whoami` | `whoami` | `whoami   (usuario actual)` |
| `zip` | `zip [-r] archivo.zip ficheros` | `zip -r fotitos.zip fotos   (comprime carpeta completa; no borra los originales)` |
