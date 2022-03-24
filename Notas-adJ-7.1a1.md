# Notas sobre dificultades y tal vez soluciones sobre adJ 7.1alfa1

## Estructura dh_st de OpenSSL

OpenBSD 7.1 actualizó `libcrypt` pero en `/usr/include/openssl/ossl_typ.h` quedó:
```
typedef struct dh_st DH;
```
sin definición de `dh_st`.
Se encuentra una en `/usr/src/lib/libcrypto/dh/dh_local.h` aunque está en una sección
```
__BEGIN_HIDDEN_DECLS
...
__END_HIDDEN_DECLS
```
Por lo que es para uso interno y tal vez por implementar (tal vez por libressl?)


Esto produce por ejemplo con puma el error:
mini_ssl.c:102:5: error: incomplete definition of type 'struct dh_st'

Una solución parcial es compilar puma sin soporte de SSL:
DISABLE_SSL=1 doas gem install puma

