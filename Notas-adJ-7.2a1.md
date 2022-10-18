En OpenBSD 7.2 hicieron un cambio a la estructura `runetype` de `lib/libc/locale/runetype.h`, quitaron el campo `_WCTypeEntry rl_wctype[_WCTYPE_NINDEXES];`

En cambio de esto agregaron un nuevo archivo `lib/libc/locale/wctype.c` con una estructura estática en que parece apropiada para UTF-8 y ASCII.

Además en la estructura `_WCTypeEntry` cambiaron `char *te_name;` por `char te_name[8];`.
 
Es decir en OpenBSD 7.2 un locale sólo puede tener la tabla de clases de caracteres estándar que es consecuente con la limitación de OpenBSD de manejar únicamente codificaciones ASCII y UTF-8.  

En adJ no hemos dejado esa limitación, permitiendo otros locales con otras codificaciones (aunque fuera de POSIX y UTF-8 hemos soportado y probado extensivamente sólo con ISO8859-1).  Mientras no cambie el estándar de C (digamos para limitar sólo a UTF-8) preferimos dejar abierta la posibilidad de más locales manteniendo las estructuras `runetype` y `_WCTypeEntry` originales. 

