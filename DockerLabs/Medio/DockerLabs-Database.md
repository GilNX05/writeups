
![[Pasted image 20261219211021.png]]


**Autor:** El Pingüino de Mario
**Dificultad:** Medio
**Fecha de creación:** 27/05/2024

**Escrito por:** G1lnxs 

----
## Resumen ejecutivo

En esta máquina de DockerLabs se consigue comprometer el sistema mediante una cadena de vulnerabilidades que permite avanzar desde el acceso inicial hasta obtener privilegios de `root`.

El proceso comienza con la identificación de servicios expuestos y el reconocimiento de la aplicación web, donde se descubre una vulnerabilidad de SQL Injection que permite acceder a información de la base de datos y obtener credenciales.

A partir de estas credenciales se inicia una cadena de movimientos laterales entre los usuarios `augustus`, `dylan` y `bob`, aprovechando configuraciones y permisos que permiten finalmente escalar privilegios hasta `root`.

Además, se documenta una vía alternativa de escalada de privilegios mediante un binario con permisos SUID.

---

## Índice

A continuación, se detalla el proceso de resolución de la máquina, desde la fase de reconocimiento y enumeración hasta la obtención de acceso inicial, los movimientos laterales entre usuarios y la escalada final de privilegios a `root`.

- [Reconocimiento y escaneo de puertos](#reconocimiento-y-escaneo-de-puertos)
- [Enumeración y reconocimiento web](#enumeración-y-reconocimiento-web)
- [Acceso inicial: SQL Injection y obtención de credenciales](#acceso-inicial-sql-injection-y-obtención-de-credenciales)
- [Movimiento lateral: de augustus a dylan](#movimiento-lateral-de-augustus-a-dylan)
- [Movimiento lateral: de dylan a bob](#movimiento-lateral-de-dylan-a-bob)
- [Escalada de privilegios: de bob a root](#escalada-de-privilegios-de-bob-a-root)
- [Método alternativo de escalada a root](#método-alternativo-de-escalada-a-root)



---

## Reconocimiento y escaneo de puertos

Arrancamos con un barrido completo de puertos sobre el objetivo:

![[Pasted image 20261219113014.png]]

Y después lanzamos una detección de versiones y scripts por defecto sobre los puertos localizados:

![[Pasted image 20261219113339.png]]

Con esto confirmamos cuatro servicios abiertos: SSH, un sitio web en Apache, y Samba expuesto tanto en el puerto clásico como en el de Microsoft-DS.

## Enumeración y reconocimiento web

Entramos al sitio que corre en el puerto 80 para echarle un vistazo:

![[Pasted image 20261219205621.png]]

En paralelo lanzamos `gobuster` en segundo plano para rastrear rutas y ficheros ocultos en el servidor, aunque esta vez no aparece nada de interés:

```shell
┌──(g1lnxs㉿kalilinux)-[~/Maquina//Database/]
└─$ gobuster dir -u "http://172.17.0.2" -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -x php,html,txt
===============================================================
Gobuster v3.8
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:          http://172.17.0.2
[+] Method:       GET
[+] Threads:      200
[+] Wordlist:     /usr/share/seclists/Discovery/Web-Content/directory
[+] Negative Status codes: 404
[+] User Agent:   gobuster/3.8
[+] Extensions:   php,html,txt
[+] Timeout:      10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/index.php            (Status: 200) [Size: 2921]
/config.php           (Status: 200) [Size: 0]
/server-status        (Status: 403) [Size: 275]
Progress: 882228 / 882228 (100.00%)
===============================================================
Finished
===============================================================
```

Decidimos comprobar si el formulario de acceso es vulnerable a inyección SQL probando algunos payloads sencillos, y confirmamos que con la siguiente cadena entramos sin más:

```shell
'OR 1=1-- -
```

![[Pasted image 20261219210709.png]]


Tras revisar la página interna a la que llegamos al saltarnos el login ("Bienvenido Dylan! Has accedido correctamente."), no encontramos nada reseñable, así que seguimos enumerando el resto de la máquina.

![[Pasted image 20261219210815.png]]

## Acceso inicial: SQL Injection y obtención de credenciales

El escaneo de nmap ya nos había mostrado que Samba estaba activo, así que probamos a sacar más datos con `nxc` 

![[Pasted image 20261219115156.png]]

Usamos también `enum4linux` para profundizar en la enumeración de SMB, y así aparecen varios nombres de usuario adicionales:

![[Pasted image 20261219115640.png]]

Para conseguir la contraseña del usuario `augustus` nos apoyamos en que el formulario de login del sitio web del puerto 80 es vulnerable a **SQLi** (inyección SQL), y lo explotamos para extraer información de la base de datos.

Primero interceptamos una petición de login con **Caido** (método POST) y la exportamos a un fichero:
![[Pasted image 20261219120519.png]]

Con esa petición guardada, lanzamos `sqlmap` para que nos liste las bases de datos disponibles:

![[Pasted image 20261219122253.png]]

La base `register` es la que más pinta tiene de contener algo útil, así que vamos a por sus tablas:

![[Pasted image 20261219122537.png]]

Ahora identificamos las columnas de la tabla `users` dentro de `register`:

![[Pasted image 20261219122743.png]]

Con las columnas identificadas, volcamos el contenido almacenado:


![[Pasted image 20261219123052.png]]

Así obtenemos una credencial del usuario `dylan`, aunque en realidad corresponde a su acceso por SMB:

![[Pasted image 20261219123316.png]]

Dentro del recurso compartido hay un fichero `augustus.txt`, así que lo descargamos para revisar qué contiene:

![[Pasted image 20261219123407.png]]

El nombre coincide con uno de los usuarios que nos había dado `enum4linux`, y su contenido tiene toda la pinta de ser un hash MD5:

![[Pasted image 20261219123527.png]]

```
Al analizarlo con `hash-identifier`, la herramienta nos indica que se trata de un hash MD5, aunque también lo clasifica dentro de otros formatos compatibles con esa misma longitud
```

![[Pasted image 20261219124053.png]]

Lo probamos en **Crackstation.net**, que nos confirma que efectivamente es MD5 y además nos devuelve la contraseña original en texto plano.

![[Pasted image 20261219193241.png]]

Esa misma contraseña nos sirve para entrar como `augustus` por SSH:

![[Pasted image 20261219193959.png]]


Revisamos qué usuarios del sistema tienen shell asignada consultando `/etc/passwd`:


![[Pasted image 20261219194106.png]]
## Movimiento lateral: de augustus a dylan

Comprobando los permisos de `augustus` descubrimos que puede ejecutar Java vía sudo como el usuario `dylan`:


![[Pasted image 20261219194215.png]]
GTFOBins nos muestra cómo sacar una shell cuando se cuenta con permisos sudo sobre `java` como otro usuario:

https://gtfobins.org/gtfobins/java/#shell

![[Pasted image 20261219194511.png]]
```java
cat >Shell.java <<EOF
public class Shell {
    public static void main(String[] args) throws Exception {
        new ProcessBuilder("/bin/sh").inheritIO().start().waitFor();
    }
}
EOF

javac Shell.java
java Shell
```

Para lograr la consola como `dylan` primero nos movemos a un directorio al que este usuario tenga acceso, como `/tmp`, y desde ahí aplicamos el método anterior (cambiando `sh` por `bash` y adaptando el comando sudo a nuestro caso):

![[Pasted image 20261219195110.png]]


## Movimiento lateral: de dylan a bob

En el directorio personal de `dylan` encontramos un archivo `.kdbx`, formato propio de KeePass (el gestor de contraseñas de código abierto).

Para inspeccionarlo lo transferimos a nuestra máquina levantando un servidor HTTP rápido con `python3`:

![[Pasted image 20261219195341.png]]

Y lo bajamos desde nuestro equipo:

![[Pasted image 20261219195533.png]]

Al abrirlo con **KeePass** (instalable en Linux con `sudo apt install keepass2`) nos pide una contraseña maestra que de entrada desconocemos.

![[Pasted image 20261219200235.png]]

Probamos la misma contraseña que usamos para entrar por SSH como `augustus`, y resulta ser la correcta.

![[Pasted image 20261219200324.png]]

Si no contáramos con ninguna contraseña de partida, también podríamos generar el hash correspondiente con `keepass2john` y guardarlo en un fichero.

Teniendo ese hash, se podría intentar romperlo por fuerza bruta con herramientas como `john` o `hashcat`:

![[Pasted image 20261219200620.png]]

Dentro de KeePass el único registro guardado se llama **"Contraseña B bob"**; al copiar su contraseña nos damos cuenta de que en realidad es otro hash.

![[Pasted image 20261219201127.png]]

Lo pasamos por una herramienta que compara hashes contra bases ya conocidas, y confirma que coincide con la misma contraseña con la que desbloqueamos `Database.kdbx`.

![[Pasted image 20261219201519.png]]

También se podría romper por fuerza bruta de nuevo con `john` o `hashcat` guardando el hash en un fichero:

![[Pasted image 20261219202103.png]]


Dado que ese hash estaba guardado como si fuese una contraseña normal, probamos directamente a usarlo como clave del usuario `bob`, y efectivamente funciona:

![[Pasted image 20261219204027.png]]
## Escalada de privilegios: de bob a root

Al revisar los permisos sudo de `bob` vemos que puede ejecutar PHP con privilegios de `root`:

![[Pasted image 20261219204142.png]]

Consultamos GTFOBins para sacarle partido a este permiso, y nos propone invocar una shell privilegiada así:

![[Pasted image 20261219204230.png]]


Antes de lanzarlo hacemos un par de ajustes: cambiamos la shell por `bash` y anteponemos `sudo` al comando:

![[Pasted image 20261219204405.png]]
## Método alternativo de escalada a root

Hay otra vía directa para escalar privilegios aprovechando el binario `/usr/bin/env`, que tiene el bit **SUID** activo (es decir, se ejecuta con los permisos de su propietario):

![[Pasted image 20261219204605.png]]

GTFOBins indica que, con `env` en SUID, podemos obtener una consola de esta manera:

![[Pasted image 20261219204918.png]]

Al ejecutarlo, obtenemos la sesión como `root`:

![[Pasted image 20261219204700.png]]
----

**Etiquetas:** `medio` `sqli` `smb` `ssh` `filtración de credenciales` `sudo` `java` `keepass` `php` `env`

Esta publicación tiene licencia CC BY 4.0 del autor.
