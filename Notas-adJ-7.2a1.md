Durante el desarrollo de OpenBSD 7.2, Mark Kettenis (famoso por portar OpenBSD a M1 muy rapidamente casi al tiempo con los primeros portes de Linux) recomendó portar `xlocale` de FreeBSD a OpenBSD para sobrellevar los problemas con C++ en portes: https://marc.info/?l=openbsd-tech&m=164737959423240&w=2

Sin embargo nadie asumió la tarea --que sería simple con los parches de adJ y que hace tiempo enviamos a OpenBSD, que en su momento fueron auditados y mejorados pero rechazados-- por el contrario en las fuentes de OpenBSD 7.2 hicieron un cambio a la estructura `runetype` de `lib/libc/locale/runetype.h`, quitando el campo `_WCTypeEntry rl_wctype[_WCTYPE_NINDEXES];`

A cambio agregaron un nuevo archivo `lib/libc/locale/wctype.c` con una estructura estática en que parece apropiada para UTF-8 y ASCII.

Además en la estructura `_WCTypeEntry` cambiaron `char *te_name;` por `char te_name[8];`.
 
Es decir en OpenBSD 7.2 un locale sólo puede tener la tabla de clases de caracteres estándar que es consecuente con la limitación de OpenBSD (como desde 6.5) de manejar únicamente codificaciones ASCII y UTF-8.  

En adJ no hemos dejado esa limitación, permitiendo otros locales con otras codificaciones como en FreeBSD (aunque fuera de POSIX y UTF-8 hemos soportado y probado extensivamente sólo con ISO8859-1).  Mientras no cambie el estándar de C (digamos para limitar sólo a UTF-8) preferimos dejar abierta la posibilidad de más locales manteniendo las estructuras `runetype` y `_WCTypeEntry` originales. 

