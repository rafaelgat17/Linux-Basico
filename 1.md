# 1. Introduccion a Linux

### 1. Introducción

* La elección del sistema operativo es una decisión clave; tradicionalmente Windows era la única opción común y otros sistemas quedaban reservados a usuarios avanzados.


* Hoy en día, gracias a la incorporación de instaladores gráficos, la instalación de Linux se ha simplificado considerablemente.

![texto de ejemplo](img/linux.jpg)

---

### 2. Breve historia de Linux

* **UNIX (1969):** Creado en los laboratorios Bell (AT&T) por Ken Thompson y Dennis Ritchie como un sistema operativo multitarea, multiusuario y con un sistema de archivos fiable. En 1982 se lanzó su primera versión comercial con código fuente cerrado y propietario (ejemplos actuales certificados: AIX, HP-UX, Solaris y derivados como BSD).


* **MINIX:** Variante educativa de UNIX desarrollada por Andrew Tanenbaum sin restricciones de estudio del código.


* **Linux y GNU/Linux (1991–1992):** En 1991, Linus Torvalds creó el núcleo **Linux**, inspirado en UNIX pero reescrito desde cero bajo licencia libre (GPL). En 1992, al integrarse con las herramientas y utilidades del proyecto **GNU** de Richard Stallman, nació **GNU/Linux**.


* Linux no es UNIX en código, sino **Unix-like** (similar a UNIX), compartiendo filosofía, estructura jerárquica de archivos y comandos.



---

### 3. Características del S.O. Linux

* **Capacidades principales:** Es multiusuario, multitarea, multiplataforma (`amd64`, `arm64`, `i386`, `ia64`, `powerpc`, etc.) y soporta múltiples sistemas de ficheros (`ext4`, `ntfs`, etc.).


* **Eficiencia y consolas:** Utiliza bibliotecas compartidas para reducir el espacio ocupado por los ejecutables y permite trabajar con varias consolas virtuales simultáneas desde un mismo equipo.


* **Arquitectura por capas:**
* **Hardware:** Componentes físicos (CPU, memoria, dispositivos).


* **Kernel (Núcleo):** Controla el hardware, gestiona recursos y planifica procesos.


* **Shell:** Intérprete de órdenes (`bash`, `zsh`) que actúa como intermediario entre el usuario y el núcleo.


* **Servidor gráfico:** Capa encargada de gestionar ventanas, gráficos y periféricos mediante **X Window System (X11)** o **Wayland** (más moderno y eficiente).


* **Entorno de escritorio:** Interfaz visual completa con menús, paneles e iconos (GNOME, KDE Plasma, XFCE, Cinnamon).


* **Aplicaciones:** Programas de usuario (Firefox, LibreOffice, terminal).





---

### 4. Distribuciones en Linux

* Una distribución es la combinación de **núcleo + shell + conjunto de aplicaciones** seleccionadas para cubrir necesidades específicas (hogar, empresa, servidores).


* Pueden incluir exclusivamente software libre o incorporar controladores y aplicaciones privativas para mejorar la compatibilidad con el hardware.


* **Ejemplos destacados:** Ubuntu, Debian, Fedora, Kali Linux, Linux Mint, Arch Linux y Red Hat.



---

### 5. Debian

* **Filosofía y comunidad:** Es un proyecto colaborativo global sin fines comerciales gestionado por voluntarios, que ofrece más de **59.000 paquetes** de software precompilado gratuito y libre. Se utiliza como base de muchas otras distribuciones por su estabilidad y carácter universal.


* **Ramas de desarrollo:**
* **Inestable (*Unstable* / "Sid"):** Rama de desarrollo activo con los paquetes más recientes, orientada a desarrolladores y usuarios avanzados.


* **En pruebas (*Testing*):** Paquetes candidatos a la siguiente versión estable; ofrece software más moderno con un ligero riesgo de errores.


* **Estable (*Stable*):** Versión oficial y recomendada para entornos de producción gracias a sus paquetes exhaustivamente probados.




* **Nomenclatura de versiones:** Todas las versiones reciben nombres de personajes de la película *Toy Story* (1995), desde *Debian 1.2 Rex* (1996) hasta *Debian 12.0 Bookworm* (2023) y *Debian 13.0 Trixie* (agosto de 2025).


* **Caso real (NASA):** En 2013, la NASA migró los ordenadores portátiles de la Estación Espacial Internacional (ISS) de Windows XP a Debian GNU/Linux buscando mayor fiabilidad, seguridad y control interno.
