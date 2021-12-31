Según sys/sem.h
* kern.seminfo.semmni  es número de identificadores de semáforos
* kern.seminfo.semmns es número de semáforos en el sistema
* kern.seminfo.semmnu es número de estructuras para deshacer en el sistema
* kern.seminfo.semmsl es máximo número de semáforos por id
#define»KERN_SEMINFO_SEMOPM»5»/* int: max operations per semop call */           
#define»KERN_SEMINFO_SEMUME»6»/* int: max undo entries per process */            
#define»KERN_SEMINFO_SEMUSZ»7»/* int: size in bytes of struct undo */            
#define»KERN_SEMINFO_SEMVMX»8»/* int: semaphore maximum value */                 
#define»KERN_SEMINFO_SEMAEM»9»/* int: adjust on exit max value */                
#define»KERN_SEMINFO_MAXID»·10»·/* number of valid semaphore sysctls */        

Repasando kern/sysv_sem.c
