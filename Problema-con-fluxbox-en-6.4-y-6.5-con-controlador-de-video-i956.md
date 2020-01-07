El problema que se describe a continuación fue resuelto en OpenBSD 6.6 y por tanto en adJ 6.6


Video reconocido por Kernel:

        $ dmesg | grep drm
        inteldrm0 at pci0 dev 2 function 0 "Intel UHD Graphics 620" rev 0x07
        drm0 at inteldrm0
        inteldrm0: msi
        error: [drm:pid0:i915_firmware_load_error_print] *ERROR* failed to load firmware i915/kbl_dmc_ver1.bin (-22)
        inteldrm0: 1366x768, 32bpp
        wsdisplay0 at inteldrm0 mux 1: console (std, vt100 emulation)

Controlador de video usado por Xorg:

Cuando se realizan operaciones con ratón en ocasiones deja de responder a las pulsaciones de botones del ratón y al teclado (como si tuviera una capa encima de todas las ventanas que capturara todos los eventos de teclado y ratón).
Incluso si hay ventanas donde se reproduce un video, la reproducción continúa, el cursor del mouse  se mueve --con el mismo icono de cuando quedó pegado.

* Hemos notado que si permite pasar a las consolas virtuales Ctrl-Alt-F1
* Hemos notado que si se ejecuta desde una consola virtual `doas pkill -USR1 fluxbox` vuelve a operar.
* Hemos notado que si fluxbox se inica con -sync (para facilitar depuración según manual), al ejecutar el `pkill` recién presentado suele cerrar la sesión de X (vuelve a pantalla de login de `xenodm`).
* Hemos notado que el problema no desparace cuando se ejecuta sin aceleración X-Window, en particular con `/etc/xorg.conf` con:

```
Section "ServerLayout"
        Identifier     "x"
        Screen      0  "Screen0" 0 0
EndSection

Section "Device"
        Identifier  "Card0"
        Driver      "intel"
        Option "NoAccel" "true"
EndSection

Section "Screen"     
        Identifier "Screen0"
        Device     "Card0"
        DefaultDepth     24
        SubSection "Display"
                Viewport   0 0
                Depth     24
                Modes    "1366x768"
        EndSubSection
EndSection
```