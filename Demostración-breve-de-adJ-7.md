# Diferencias con OpenBSD

Hemos resumido las diferencias en: https://github.com/pasosdeJesus/adJ/blob/main/Novedades_OpenBSD.md

Vamos a demostrar sólo la más compleja que es el soporte de xlocale.
1. Chequeos rápidos para saber si corro OpenBSD o adJ:
* `/var/log/daemon` en adJ no existe sino que es `/var/log/servicio`
* `vmstat -s` en OpenBSD dice pagedaemon pero 

2. Cotejaciones o comparaciones (del inglés collate)
2.1 Efectos en programas con los que se interactuan como usuario final
* En general funciona la ordenación en español.
* Con el paquete colorls modificado de adJ, en la terminal ejecutar:
```
touch a
touch í
touch o
ls -l
```
* En PostgreSQL opera bien la cotejación (collate en ingleś). Por ejemplo en el PostgreSQL estándar de OpenBSD lo siguiente
```
SELECT 'Á' < 'B' COLLATE "es_CO.UTF-8";
```
produce falso, mientras que lo análogo en adJ (cambiando el locale) produce verdadero:
```
SELECT 'Á' < 'B' COLLATE "es_co_utf_8";
```


*  (hace mucho no uso LibreOffice en OpenBSD si alguno puede probar ordenar 3 palabras en Calc: ñoño, mamá, papá debería dejar ñoño en medio de papá y mamá).
*

