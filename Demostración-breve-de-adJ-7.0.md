# 1. Apariencia Inicial

* `xenodm` presenta el logo de adJ
* Cuando está completamente instalado usa fluxbox
* Hay instrucciones para usar tmux, zsh y neovim

# 2. Chequeos rápidos para saber que corró  adJ:

* `/var/log/daemon` en adJ no existe sino que es `/var/log/servicio`
* `vmstat -s` en OpenBSD dice `pagedaemon` mientras que en adJ dice `pageservice`

# 3. Diferencia más compleja respecto a OpenBSD: xlocale

Hay varias diferencias que hemos resumido en <https://github.com/pasosdeJesus/adJ/blob/main/Novedades_OpenBSD.md> pero sin duda la más profunda hasta el momento es que adJ incluye locale y xlocale en la librería de C adaptados de FreeBSD para español e inglés, mientras que OpenBSD ha decidido no soportar esos componentes de POSIX.

En consecuencia los programas que usan la librería de C para manejar locale presentarán en el locale elegido por el usuario las fechas, las cantidades monetarias, los números y las comparaciones o cotejaciones (del inglés collations) y por ende el ordenamiento será correcto para locales en español.

Por ejemplo en adJ si se usa el locale de español de Colombia con codificación UTF-8 con:
```
export LANG=es_CO.UTF-8
```

* Con el paquete `colorls` modificado de adJ si en la terminal se ejecuta:
```
touch a
touch í
touch o
ls -l
```
producirá
```
a í o
```
es decir el ordenamiento correcto en español, mientras que en OpenBSD el mismo paquete producirá el ordenamiento en inglés:
```
a o í
```

* Los portes de PostgreSQL estándar para OpenBSD al compilarse en adJ soportan buenas cotejaciones en español. Por ejemplo en el PostgreSQL estándar de OpenBSD lo siguiente
```
SELECT 'Á' < 'B' COLLATE "es_CO.UTF-8";
```
produce falso, mientras que lo análogo en adJ (cambiando el locale) produce verdadero:
```
SELECT 'Á' < 'B' COLLATE "es_co_utf_8";
```

* Si abrimos un archivo con gimp (sin recompilar) y ordenamos el listado de archivos por nombre, el ordenamiento será en inglés con OpenBSD
![image](https://user-images.githubusercontent.com/701221/158939993-4ccf7444-4ee5-4e02-944a-0aa3cda4ff47.png)
mientras que será es en español en adJ
![ordadJgimp](https://user-images.githubusercontent.com/701221/159474332-a61caedc-21ca-4ff7-9252-31c9eb330f61.png)

* Si en gnumeric (sin recompilar) ingresamos en 3 celdas ñoño, mamá y papá y ordenamos, quedarán ordenados en inglés en OpenBSD
![image](https://user-images.githubusercontent.com/701221/158939901-bfff583a-4176-4b8f-976e-8af9b2857fca.png)
pero en adJ quedan en español 
![ordgnumeric](https://user-images.githubusercontent.com/701221/159476307-46e5fae1-3668-4e0f-a485-06bf46faa80e.png)

A la mayoría de programas del sistema base OpenBSD les ha venido quitando el soporte para locale que tenían, por lo que no cambiará su comportamiento al cambiar la variable de ambiente `LANG`.  Algunos portes no usan la librería de C para manejar el locale sino ICU (como libreoffice) o su propia librería (como chromium) así que en estos el locale opera bien incluso en OpenBSD.

En adJ casí todo lo de locale y xlocale de la libraría de C opera para los locales de todos los países hispanohablantes tanto en C como en perl, aunque falta al menos:
* En libc implementar algoritmo de comparación UNICODE para soportar otros idiomas
* En libc implementar Thread Local Storage
* Ampliar soporte para C++ --estamos trabajando en eso.
* Verificar soporte de otros lenguajes de programación.


# 4. Demostración extra-breve de SIVeL

Es un sistema para recolectar y presentar casos de violencia socio política.

Revisamos el mapa de casos recolectados por la Red de Bancos de Datos y disponible en el sitio del Banco de Datos del CINEP:
https://base.nocheyniebla.org/casos/mapaosm
(Poner como fecha inicial 2020-01-01 y presionar Filtrar).

También vimos muy rápido el formulario de recolección de información (usado por varias ONGs a lo largo y ancho de Colombia).


# 5. Demostración muy breve de IPv6

Ingresé a un servidor que tiene IPv6 pública mostramos que tenía configuración de doble pila IPv4 e IPv6 y que se le habían configurado 3 IPv6 al mismo:
* Una dirección local única que puede usarse en la red local (mientras los switches soporten IPv6)
* Una dirección local de enalce que puede usarse en la red local 
* Una dirección pública suministrada por el proveedor (que puede usarse en Internet con IPv).

Hicimos ping6 a aprendieno.pasosdeJesus.org que resultó en:
```
% ping6 aprendiendo.pasosdeJesus.org
PING aprendiendo.pasosdeJesus.org (2800:e8:8321::3): 56 data bytes
64 bytes from 2800:e8:8321::3: icmp_seq=0 hlim=64 time=0.289 ms
64 bytes from 2800:e8:8321::3: icmp_seq=1 hlim=64 time=0.277 ms
64 bytes from 2800:e8:8321::3: icmp_seq=2 hlim=64 time=0.282 ms
^C
--- aprendiendo.pasosdeJesus.org ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/std-dev = 0.277/0.283/0.289/0.005 ms
```
