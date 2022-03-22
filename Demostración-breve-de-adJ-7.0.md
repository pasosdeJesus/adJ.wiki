# 1. Apariencia Inicial

* `xenodm` presenta el logo de adJ
* Cuando está completamente instalado usa fluxbox
* Hay instrucciones para usar tmux, zsh y neovim

# 2. Chequeos rápidos para saber que corró  adJ:

* `/var/log/daemon` en adJ no existe sino que es `/var/log/servicio`
* `vmstat -s` en OpenBSD dice `pagedaemon` mientras que en adJ dice `pageservice`

# 3. Diferencia más compleja respecto a OpenBSD: xlocale

Hay varias diferencias que hemos resumido en <https://github.com/pasosdeJesus/adJ/blob/main/Novedades_OpenBSD.md> pero sin duda la más profunda hasta el momento es que adJ incluye locale y xlocale en la librería de C adaptados de FreeBSD, mientras que OpenBSD ha decidido no soportar esos componentes de POSIX.

En consecuencias las comparaciones o cotejaciones (en inglés collations) funcionan en muchos programas, por ejemplo:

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
* Si examinamos un directorio con firefox, el ordenamiento de los archivos será en inglés con OpenBSD..
![image](https://user-images.githubusercontent.com/701221/158939000-5af31053-ec13-4bf0-bd5b-cc31cdd45a8a.png)
pero en adJ queda en español

* Si abrimos un archivo con gimp (sin recompilar) y ordenamos el listado de archivos por nombre, el ordenamiento será en inglés con OpenBSD
![image](https://user-images.githubusercontent.com/701221/158939993-4ccf7444-4ee5-4e02-944a-0aa3cda4ff47.png)
mientras que es en español en adJ
![ordadJgimp](https://user-images.githubusercontent.com/701221/159474332-a61caedc-21ca-4ff7-9252-31c9eb330f61.png)

* Si en gnumeric (sin recompilar) ingresamos en 3 celdas ñoño, mamá y papá y ordenamos, quedarán ordenados en inglés en OpenBSD
![image](https://user-images.githubusercontent.com/701221/158939901-bfff583a-4176-4b8f-976e-8af9b2857fca.png)
pero en adJ quedan en español 
![ordgnumeric](https://user-images.githubusercontent.com/701221/159476307-46e5fae1-3668-4e0f-a485-06bf46faa80e.png)

Casí todo lo de xlocale opera para los locales de todos los países hispanohablantes tanto en C como en perl, aunque falta al menos:
* En libc implementar algoritmo de comparación UNICODE para soportar otros idiomas
* En libc implementar Thread Local Storage
* Ampliar soporte para C++
* Verificar soporte de otros lenguajes

