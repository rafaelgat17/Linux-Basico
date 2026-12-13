# Práctica: Administración de Sistemas.

## 1.- Instalación de Debian

### 1.1.- Procede a la instalación de Debian gráfico. Le vamos a llamar Debian-Hanoi.
Se crea la máquina virtual **Debian-Hanoi** en VirtualBox usando la imagen de instalación gráfica de Debian 13 (`debian-13.6.0-amd64-netinst.iso`) y configurando el hardware y el disco virtual (`VDI`) antes de iniciar el asistente.

![Características de la máquina creada Debian](/img/1.png)

### 1.2.- Crea los usuarios: usuario (usuario) y root (peque).
Durante el instalador se establece la contraseña del superusuario **`root`** (`peque`) y se crea el usuario estándar **`usuario`** (con contraseña `usuario`).

![Creación del superusuario peque](/img/2.png)

![Creación del usuario normal](/img/3.png)

### 1.3.- Debe existir al menos tres particiones: /, /home y Swap o intercambio
En el particionado manual del disco virtual se configuran las tres particiones solicitadas:
- **`/`** (raíz del sistema, en `ext4`).
- **`/home`** (directorios personales de usuario, en `ext4`).
- **`swap`** (área de intercambio).

![Creación de las 3 particiones](/img/4.png)

### 1.4.- Instala el servidor ssh. ¿Sabes para qué se utiliza?
En la selección de software del instalador se marcan el entorno de escritorio (**XFCE**), el **servidor SSH** y las **utilidades estándar del sistema**, completando la instalación y arrancando el sistema.

El servidor **SSH** (*Secure Shell*) se utiliza para administrar y conectarse de forma **remota y cifrada** a la máquina a través de la red (por ejemplo, abrir una terminal remota o transferir archivos de forma segura), evitando que las credenciales y comandos viajen en texto plano.

![Selección de los programas a instalar](/img/5.png)

### 1.5.- ¿Cuántos usuarios se crean en la instalación? ¿Cuáles?
Se crean **2 usuarios** principales durante la instalación: **`root`** (el superusuario o administrador del sistema, con contraseña `peque`) y **`usuario`** (el usuario normal de trabajo, con contraseña `usuario`). *(Además, el sistema crea cuentas internas del sistema para servicios y demonios).*

### 1.6.- Cambia el nombre del host por TuNombre.
Una vez iniciado el sistema, se cambia el nombre de equipo de `Debian-Hanoi` a **`Rafael`** desde la terminal como `root` mediante `hostnamectl set-hostname Rafael` y se comprueba el resultado con `hostname`.

![Cambio de hostname a Rafael y comprobación con hostname](/img/6.png)

---

## 2.- Acceso remoto

### 2.1.- Desde tu host (máquina Windows o Ubuntu) accede a la máquina virtual.
Desde el CMD de Windows se establece una conexión remota por SSH hacia la cuenta `usuario` de la máquina virtual Debian (`Rafael`).

![Conexión desde CMD hacia usuario de Debian](/img/7.png)

### 2.2.- Crea un nuevo usuario llamado heidi.
Con `su -` se pasa a `root` y mediante `adduser heidi` se crea el nuevo usuario con su directorio personal y contraseña.

![Comando su - para root y creación del usuario heidi con adduser](/img/8.png)

### 2.3.- Averigua los usuarios que están actualmente conectados (who).
Ejecutando `who` dentro de la sesión SSH de `usuario` se comprueban los usuarios activos y su terminal asignada (`sshd` en `pts/1`).

![Comando who desde la conexión SSH de usuario mostrando sshd pts/1](/img/9.png)

### 2.4.- Sal de la sesión actual, y entra como heidi.
Se sale de la sesión anterior y se entra como `heidi` con `su - heidi` introduciendo su contraseña, cambiando el *prompt* a `heidi@Rafael`.

![Comando su - heidi iniciando sesión como heidi@Rafael](/img/10.png)

### 2.5.- En qué terminal te encuentras (tty).
Con `tty` desde la sesión de `heidi` se muestra la ruta de la pseudoterminal activa (`/dev/pts/1`).

![Comando tty desde heidi devolviendo /dev/pts/1](/img/11.png)

---

## 3.- Características del servidor remoto

### 3.1.- Fecha actual en formato Día-mes-año.
Se obtiene la fecha actual del sistema con el formato solicitado (`dd-mm-aaaa`).

![Fecha actual en formato Día-mes-año](/img/12.png)

### 3.2.- Versión de Debian.
Se consulta la versión exacta de Debian instalada en la máquina remota.

![Versión de Debian instalada](/img/13.png)

### 3.3.- Núcleo.
Se muestra la versión del núcleo Linux que está ejecutando el sistema.

![Versión del núcleo del sistema](/img/14.png)

### 3.4.- Memoria RAM libre.
Se revisa la tabla de memoria (`Mem` y `Inter` / intercambio) para comprobar la memoria libre y disponible.

![Tabla de memoria RAM e intercambio](/img/15.png)

### 3.5.- Tipo de CPU y núcleos.
Se consultan las características del procesador y el número de núcleos mediante `lscpu`.

![Información de CPU y núcleos con lscpu](/img/16.png)

### 3.6.- Disco duro y capacidad.
Se listan los dispositivos de bloque y sus capacidades con `lsblk`.

![Discos y particiones con lsblk](/img/17.png)

### 3.7.- Capacidad libre del punto de montaje `/` y `/home`.
Se comprueba el espacio libre y utilizado en los puntos de montaje `/` y `/home` ejecutando `df -h /` y `df -h /home` por separado.

![Capacidad libre de la raíz / y de /home con df -h](/img/18.png)

### 3.8.- Tamaño ocupado de los usuarios que hay /home (usuario y heidi).
Se calcula el espacio ocupado por las carpetas de los usuarios dentro de `/home` mediante `du -sh`.

![Tamaño ocupado por los usuarios en /home con du -sh](/img/19.png)

---

## 4.- Red

### 4.1.- Dirección IP y ver si es estática o dinámica.
Mediante `ip -4 addr show` se comprueba que la interfaz `enp0s3` tiene asignada la IP **`192.168.1.45/24`** de forma **dinámica** (`dynamic` por DHCP, no estática ni fija).

![Salida de ip -4 addr show mostrando IP 192.168.1.45/24 y asignación dinámica](/img/20.png)

### 4.2.- Puerta de enlace.
Con `ip route show default` se identifica la puerta de enlace predeterminada de la red.

![Salida de ip route show default con la puerta de enlace](/img/21.png)

### 4.3.- Servidores DNS.
Con `cat /etc/resolv.conf` se consultan los servidores DNS configurados en el sistema.

![Salida de cat /etc/resolv.conf mostrando los DNS](/img/22.png)

### 4.4.- Ping a la puerta de enlace.
Se comprueba la conectividad en la red local enviando paquetes `ping` a la puerta de enlace.

![Resultado del ping a la puerta de enlace](/img/23.png)

### 4.5.- Ping a `8.8.8.8`.
Se comprueba la salida a Internet por IP mediante `ping` a `8.8.8.8` (DNS público de Google).

![Resultado del ping a 8.8.8.8](/img/24.png)

### 4.6.- Ping a `google.es`.
Se comprueba la resolución de nombres DNS y la conectividad externa haciendo `ping` a `google.es`.

![Resultado del ping a google.es](/img/25.png)

---

## 5.- Directorios, ficheros y permisos

### 5.1.- Muestra todos los archivos, incluidos los ocultos de tu directorio de trabajo.
Desde el directorio de trabajo de `heidi` (`/home/heidi`) se listan todos los archivos, incluidos los ocultos (`.bash_logout`, `.bashrc`, `.profile`), con `ls -la`.

![Ejecución de ls -la en el directorio de heidi](/img/26.png)

**Comenta lo que observas en el arranque de sesión:**
Al iniciar sesión en Bash se lee primero `/etc/profile` (configuración global) y luego `~/.profile` (configuración de inicio de sesión del usuario), que habitualmente carga `~/.bashrc` para las shells interactivas (alias, colores y *prompt*); al cerrar la sesión se ejecuta `~/.bash_logout`.

### 5.2.- Realiza una copia del archivo .bashrc y llámale .bashrc.ORIGINAL.
Se realiza una copia de respaldo del archivo `.bashrc` original llamada `.bashrc.ORIGINAL`.

![Ejecución de cp ~/.bashrc ~/.bashrc.ORIGINAL](/img/27.png)

### 5.3.- Saludo y fecha en .bashrc:
Se edita `~/.bashrc` con `nano` para mostrar un saludo con el usuario, el nombre del servidor y la fecha actual al cargar la configuración.

![Edición de .bashrc con nano añadiendo los comandos echo](/img/28.png)

### 5.4.- Añade un alias en el .bashrc:
Se añaden en `~/.bashrc` los alias `Fecha` (para mostrar la fecha) y `Limpiar` (para limpiar pantalla e historial), y se comprueba el funcionamiento de `Fecha`.

![Alias Fecha y Limpiar configurados en .bashrc con nano](/img/29.png)

![Comprobación del alias Fecha](/img/30.png)

### 5.5.- Cierra la sesión y vuelve a loguearte. Vuelve a visualizar los ficheros incluidos los ocultos. ¿Han aparecido alguno más? ¿Cuáles?
Se sale de la sesión de `heidi`, se vuelve a entrar y se ejecuta `ls -la` para comprobar los ficheros ocultos presentes (como `.bash_history` o `.local`).

![Salida de heidi, reentrada y ejecución de ls -la](/img/31.png)

### 5.6.- Visualiza el historial con history y lo que hay dentro del fichero .bash_history.
Se consulta el historial de la sesión actual con `history` y el archivo persistente en disco con `cat ~/.bash_history`.

![Ejecución de history y cat de .bash_history](/img/32.png)

### 5.7.- Ejecuta el comando history -c y history -w.
Se prueba `history -c` saliendo y volviendo a entrar en `heidi` para ver el historial, y se comprueba el uso de `history -w` al entrar de nuevo en `heidi`.

![Ejecución de history -c, salida, reentrada y history](/img/33.png)

![Entrada en heidi y comprobación de history tras usar -w](/img/34.png)

### 5.8.- Escribe tu prompt y coméntalo:
Muestra el usuario activo, el nombre del equipo, el directorio actual (`~` como abreviatura de `/home/heidi`) y el símbolo `$` correspondiente a un usuario sin privilegios de `root`.

### 5.9.- Para cambiar el prompt, hay que cambiar una variable que se llama PS1. Pero no sabemos dónde está, utilizando el grep –rn, indica en que fichero y línea se encuentra esa variable.
Se observa el *prompt* actual y se localiza dónde está definida o referenciada la variable `PS1` mediante `grep -rn`.

![Captura del prompt actual de la terminal](/img/35.png)

![Búsqueda de PS1 con grep -rn](/img/36.png)

### 5.10.- Vamos a modificar el prompt, accede al fichero .bashrc y escribe en la última línea:
Se edita `~/.bashrc` para establecer el nuevo formato de `PS1` y se aplica al instante con `source ~/.bashrc`.

![Edición de .bashrc para PS1, ejecución de source y cambio de prompt](/img/37.png)

### 5.11.- Crea la siguiente estructura de directorios y archivos. Introduce algo de texto en los archivos:
Como `root`, se crean los directorios `basesDatos` y `CopiasSeguridad`, se añaden contenidos a los archivos `.sql` y se comprueba con `ls -la`.

![Creación de basesDatos y CopiasSeguridad, archivos sql y ls -la](/img/38.png)

### 5.12.- Crea un pequeño script: crearCopias.sh que realice la copia de los archivos que estén en basesDatos y lo guarde en CopiasSeguridad, en formato .tar.gz (empaquetado y comprimido), añadiéndole la fecha en formato día-mes-año.
Se crea `crearCopias.sh` para empaquetar y comprimir en `.tar.gz` con fecha el contenido de `basesDatos` dentro de `CopiasSeguridad`, se ejecuta con `sh` y se ajustan permisos con `chmod 764` comprobando con `ls -lh`.

![Edición de crearCopias.sh con el comando tar -czvf](/img/39.png)

![Ejecución de sh crearCopias.sh](/img/40.png)

### 5.13.- Ahora visualiza sus permisos e interprétalos:
El primer guion `-` indica que es un archivo regular; los siguientes tres caracteres (`rw-`) son los permisos del propietario (lectura y escritura), los tres siguientes (`rw-`) los del grupo (lectura y escritura) y los tres últimos (`r--`) los de otros usuarios (solo lectura).

![Cambio de permisos con chmod 764 a crearCopias.sh y ls -lh](/img/41.png)

### 5.14.- Borra los archivos que se encuentran en basesDatos y recupera los archivos borrados desde la ultima copia realizada. Comprueba que archivos contiene.
Se borran los archivos de `basesDatos`, se revisa el contenido del archivo `.tar.gz` más reciente sin extraerlo (`tar -tzvf`) y se restaura sobre la raíz (`tar -xzvf ... -C /`) comprobando con `ls -la`.

![Borrado de archivos en basesDatos y comprobación con ls -la](/img/42.png)

![Listado de CopiasSeguridad con ls -lh y contenido del tar con tar -tzvf](/img/43.png)

![Restauración con tar -xzvf y comprobación final con ls -la en basesDatos](/img/44.png)

---

## 6.- Filtros

### 6.1.- Muestra las cinco primeras y las cinco últimas líneas del archivo.
Se usan `head` y `tail` sobre `registros.log.txt` para ver rápidamente el principio y el final del archivo de registros.

![Comandos head y tail sobre registros.log.txt para ver los primeros y últimos 5 registros](/img/57.png)

### 6.2.- Averigua cuántos registros de tipo INFO, WARNING y ERROR existen.
Se emplea `grep` para contar cuántas líneas corresponden a cada nivel de registro dentro de `registros.log.txt`.

![Uso de grep para contar registros INFO, WARNING y ERROR en registros.log.txt](/img/58.png)

### 6.3.- Muestra únicamente los registros relacionados con errores de conexión SSH.
Se filtra con `grep -i` para localizar las líneas vinculadas a SSH y errores de conexión.

![Uso de grep -i para filtrar errores relacionados con SSH](/img/59.png)

### 6.4.- Extrae los mensajes de error, sin incluir la fecha, la hora ni el tipo de registro. Ordénalos alfabéticamente y elimina los duplicados.
Se extraen únicamente los textos de los errores sin fecha, hora ni nivel, ordenados alfabéticamente y sin repeticiones.

![Comando awk, cut y sort -u para extraer mensajes de error ordenados y sin duplicados](/img/60.png)

**Explicación de cada parte del comando:**
* `awk -F" " '$3=="ERROR" {print $0}' registros.log.txt`: separa los campos por espacio (`-F" "`) y se queda solo con las líneas donde el tercer campo (`$3`) es `ERROR`.
* `cut -d" " -f4-`: corta por espacios (`-d" "`) y toma desde el cuarto campo hasta el final (`-f4-`), quitando fecha, hora y `ERROR` para dejar solo el mensaje.
* `sort -u`: ordena las líneas alfabéticamente y elimina los mensajes duplicados.

### 6.5.- Genera un archivo llamado informe_errores.txt que contenga la fecha actual, el número total de errores y el listado de mensajes de error sin duplicados.
Se vuelca en `informe_errores.txt` la fecha actual, el total de errores y el listado de mensajes de error sin duplicados.

![Ejecución de los tres comandos para generar informe_errores.txt](/img/61.png)

**Explicación de cada parte:**
* `date +%d-%m-%Y > informe_errores.txt`: saca la fecha actual con formato día-mes-año y la guarda en `informe_errores.txt` sobrescribiendo (`>`).
* `awk -F" " '$3=="ERROR"' registros.log.txt | wc -l >> informe_errores.txt`: filtra las líneas de `ERROR` y `wc -l` cuenta cuántas son, añadiendo el total al archivo con `>>`.
* `awk -F" " '$3=="ERROR" {print $0}' registros.log.txt | cut -d" " -f4- | sort -u >> informe_errores.txt`: saca los mensajes de error limpios, ordenados y sin duplicados, y los añade al final de `informe_errores.txt` con `>>`.

---

## 7.- Filtros

### 7.1.- Combina los archivos nombres.txt y correos.txt para obtener un listado con el nombre y el correo electrónico de cada trabajador, separados por “:”. Guarda el resultado en empleados.txt.
Se unen línea a línea los archivos `nombres.txt` y `correos.txt` utilizando `:` como delimitador y guardando el resultado en `empleados.txt`.

![Ejecución de paste -d ":" nombres.txt correos.txt > empleados.txt](/img/62.png)

### 7.2.- Combina los archivos trabajadores.txt y salarios.txt, relacionando los registros mediante el identificador común. Guarda el resultado en trabajadores_salarios.txt.
Se relacionan ambos archivos mediante el identificador común (`ID`, primer campo) y se guarda el resultado combinado en `trabajadores_salarios.txt`.

![Ejecución de join -t ":" -1 1 -2 1 trabajadores.txt salarios.txt > trabajadores_salarios.txt](/img/63.png)

### 7.3.- A partir del archivo anterior, muestra únicamente los nombres y salarios de los trabajadores, sin incluir sus identificadores.
A partir de `trabajadores_salarios.txt`, se extraen únicamente el nombre y el salario omitiendo el campo del identificador.

![Ejecución de awk -F":" '{print $2 ":" $3}' trabajadores_salarios.txt](/img/64.png)

### 7.4.- Ordena los trabajadores por salario, de mayor a menor.
Se ordenan los registros de `trabajadores_salarios.txt` tomando el campo del salario (`-k3`) como criterio de ordenación.

![Ejecución de sort -t":" -k3 trabajadores_salarios.txt](/img/65.png)

### 7.5.- Muestra únicamente los nombres y salarios de los trabajadores que cobran más de 1750 €.
Se filtran los registros cuyo salario supera `1750` y se muestran únicamente su nombre y su salario.

![Ejecución de awk -F":" '$3 > 1750 {print $2 ":" $3}' trabajadores_salarios.txt](/img/66.png)

---

## 8.- Instalación y puesta en marcha de un servidor web

### 8.1.- Localiza los archivos de configuración de los repositorios de tu sistema e identifica los repositorios configurados.
Se revisan los archivos de configuración de repositorios (`sources.list`, `sources.list.d` y demás configuraciones de APT) para identificar los repositorios configurados en el sistema.

![Ejecución de revisión de sources.list.d y archivos de repositorios](/img/45.png)

### 8.2.- Actualiza la información de los paquetes disponibles y comprueba si existen actualizaciones pendientes.
Se actualizan los índices de paquetes disponibles con `apt update` y se aplican las actualizaciones pendientes mediante `apt upgrade`.

![Ejecución de apt update](/img/46.png)

![Ejecución de apt upgrade](/img/47.png)

### 8.3.- Antes de instalar Apache, consulta la descripción del paquete, versión disponible, repositorio de procedencia, dependencias y estado actual.
Antes de instalar el servidor web, se consulta la información del paquete `apache2` (descripción, versión, repositorio de procedencia, dependencias y estado) con `apt show apache2`.

![Salida de apt show apache2](/img/48.png)

### 8.4.- Instala el servidor web Apache, comprueba que el servicio se encuentra activo y accede a la página web por defecto desde el navegador de tu equipo anfitrión.
Se instala `apache2`, se verifica que el servicio se encuentra activo con `systemctl status` y se comprueba el acceso a la página inicial.

![Instalación de apache2 con apt install -y apache2](/img/49.png)

![Estado del servicio Apache con systemctl status apache2](/img/50.png)

### 8.5.- Localiza el archivo HTML correspondiente a la página web por defecto y personaliza la página de inicio reutilizando algún archivo que hayáis creado en Lenguaje de Marcas.
Se sustituye el archivo `index.html` por defecto por una página HTML personalizada básica y se comprueba en el navegador del equipo anfitrión.

![Sustitución del index.html original por un HTML personalizado básico](/img/51.png)

![Captura del navegador mostrando el index.html personalizado cargado](/img/52.png)

### 8.6.- Detén el servicio Apache y comprueba qué ocurre al intentar acceder a la página web. Vuelve a iniciarlo y verifica su funcionamiento.
Se detiene el servicio `apache2` y se comprueba su estado y el fallo de acceso en el navegador; después se vuelve a iniciar y se verifica que la página vuelve a responder.

![Detención del servicio con systemctl stop apache2 y comprobación de estado](/img/53.png)

![Error en el navegador al intentar acceder con Apache detenido](/img/54.png)

![Reinicio del servicio con systemctl start apache2 y comprobación de estado](/img/55.png)

![Navegador cargando de nuevo la página web tras iniciar Apache](/img/56.png)

---

## 10.- Instalación de software desde repositorios externos

### 10.1.- Accede a la página oficial de Brave y localiza las instrucciones de instalación para Linux.
Se localizan en la web oficial de Brave los pasos para instalar el navegador en distribuciones basadas en Debian.

![Instrucciones oficiales de instalación de Brave para Linux](/img/67.png)

### 10.2.- Sigue las instrucciones de instalación para Debian, identificando la función de cada uno de los comandos ejecutados.
Se instalan `curl`, se descargan la clave pública GPG y la definición del repositorio `.sources` de Brave, se actualizan los índices y se instala `brave-browser`, comprobando finalmente su versión.

![Instalación de Brave y comprobación con brave-browser --version](/img/68.png)

**Función de cada comando ejecutado:**
* `sudo apt install curl`: instala `curl` para poder descargar archivos desde la terminal.
* `sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg`: descarga y guarda la clave pública GPG del repositorio de Brave para verificar la firma de los paquetes.
* `sudo curl -fsSLo /etc/apt/sources.list.d/brave-browser-release.sources https://brave-browser-apt-release.s3.brave.com/brave-browser.sources`: descarga y guarda el archivo de configuración del repositorio externo en `/etc/apt/sources.list.d/`.
* `sudo apt update`: actualiza la lista de paquetes disponibles incluyendo los del nuevo repositorio.
* `sudo apt install brave-browser`: descarga e instala el paquete `brave-browser` y sus dependencias.
* `brave-browser --version`: comprueba que el navegador quedó instalado y muestra su versión.

### 10.3.- Localiza la clave pública GPG descargada y el archivo de configuración del nuevo repositorio.
Se comprueba la existencia tanto de la clave GPG en `/usr/share/keyrings/` como del archivo de repositorio en `/etc/apt/sources.list.d/`.

![Comprobación de la clave GPG y del archivo de repositorio de Brave](/img/69.png)

### 10.4.- Comprueba desde qué repositorio se ha instalado el paquete y qué versión tienes instalada.
Se revisa la política de APT del paquete para verificar desde qué repositorio se ha instalado y se comprueba la versión instalada con `dpkg -l`.

![Política de APT para brave-browser](/img/70.png)

![Comprobación de versión y estado con dpkg -l](/img/71.png)

### 10.5.- Elimina el repositorio de Brave y actualiza la información de los repositorios del sistema. ¿Continúa instalado el navegador?
Se elimina el archivo de repositorio de Brave, se ejecuta `apt update` para refrescar las fuentes y se comprueba si el navegador sigue instalado.

![Eliminación del repositorio, apt update y comprobación de brave-browser](/img/72.png)

Sí, continúa instalado. Eliminar el repositorio evita que APT consulte o actualice paquetes desde esa fuente externa, pero no desinstala los programas ya presentes en el sistema.

### 10.6.- Desinstala Brave eliminando también los archivos de configuración gestionados por el paquete y elimina la clave pública añadida.
Se purga `brave-browser` para borrar también sus archivos de configuración gestionados por el paquete y se elimina la clave pública GPG del sistema.

![Desinstalación con apt purge -y brave-browser](/img/73.png)

![Eliminación de la clave GPG y comprobación con dpkg -l](/img/74.png)

### 10.7.- Comprueba si existen dependencias que ya no sean necesarias y, tras revisar el listado, elimínalas. Finalmente, limpia la caché de paquetes descargados.
Se eliminan las dependencias huérfanas que ya no hacen falta y se limpia la caché de paquetes descargados.

![Ejecución de apt autoremove y sudo apt clean](/img/75.png)
