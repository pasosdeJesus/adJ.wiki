Un semáforo previene el uso simultaneo de un recurso compartido por varios hilos de ejecución.  Por ejemplo el acceso a una base de datos por parte de varios usuarios requiere Suponga que tiene una base de datos con el balance en banco, y que se intenta debitar de la cuenta desde dos cajeros automáticos simultaneamente.  Es necesario un mecanismo que asegure que se hagan de manera atómica: 1) examinar el balance, 2) si hay suficiente permitir el retiro, 3) descontar lo retirado del balance.

 con una base de datos las escrituras por parte de dos usuarios
Hay 2 grandes APIs para usar semáforos en OpenBSD

1. System V:  `semctl`, `semget`, `semop`
2. POSIX: `sem_init`, `sem_wait`, `sem_post`  y además `sem_timedwait`, `sem_trywait`.  Otras para semáforos con nombre: `sem_open`, `sem_close`, `sem_destroy` y `sem_unlink`, 


Según sys/sem.h
* kern.seminfo.semmni  es número de identificadores de semáforos
* kern.seminfo.semmns es número de semáforos en el sistema
* kern.seminfo.semmnu es número de estructuras para deshacer en el sistema
* kern.seminfo.semmsl es máximo número de semáforos por id
* kern.seminfo.semopm es máximo de operaciones por llamada a semop
* kern.seminfo.semum es máximo número de entradas para deshacer por proceso
* kern.seminfo.semusz es tamaño en bytes de la estructura para deshacer
* kern.seminfo.semvmx es máximo valor del semáforo
* kern.seminfo.semaem es máximo valor para ajustar a la salida
* kern.seminfo.maxid es el número válido de sysctls de semáforos


Repasando kern/sysv_sem.c

Por su parte PostgreSQL implementa PGSemaphore de diversas maneras en cada
plataforma, en OpenBSD/adJ con el API de POSIX.  La implementación de PGSemaphore
localiza un máximo de semaforos usables.
