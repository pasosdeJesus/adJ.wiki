# 1. Apariencia Inicial

* `xenodm` presenta el logo de adJ
* Cuando está completamente instalado usa fluxbox
* Hay instrucciones para usar tmux, zsh y neovim

# 2. Chequeos rápidos para saber que corró  adJ:

* `/var/log/daemon` en adJ no existe sino que es `/var/log/servicio`
* `vmstat -s` en OpenBSD dice `pagedaemon` mientras que en adJ dice `pageservice`

# 3. Diferencia más compleja respecto a OpenBSD: xlocale

Hay varias diferencias que hemos resumido en <https://github.com/pasosdeJesus/adJ/blob/main/Novedades_OpenBSD.md> pero sin duda la más profunda hasta el momento es que adJ incluye locale y xlocale en la librería de C adaptados de FreeBSD, mientras que OpenBSD ha decidido no soportar esos componentes de POSIX.

En consecuencias las comparaciones o cotejaciones (en inglés collations) funcionan en muchos programas por ejemplo:

* Con el paquete `colorls` modificado de adJ, en la terminal ejecutar:
```
export LANG=es_CO.UTF-8
touch a
touch í
touch o
ls -l
```
que producirá
```
a í o
```
es decir el ordenamiento correcto en español, mientras que en OpenBSD producirá el ordenamiento en inglés:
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
* Hace mucho no uso LibreOffice en OpenBSD si alguno puede probar ordenar 3 palabras en Calc: ñoño, mamá, papá.  En adJ, Libreoffice da el ordenamiento correcto en español dejando ñoño en medio de papá y mamá.

Casí todo lo de xlocale opera para los locales de todos los paises hispanohablantes tanto en C como en perl, aunque falta:
* En libc implementar algoritmo de comparación UNICODE
* En libc implementar Thread Local Storage
* Ampliar soporte para C++
* Verificar soporte de otros lenguajes

