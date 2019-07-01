Cuando se realizan operaciones con ratón en ocasiones deja de responder a las pulsaciones de botones del ratón y al teclado (como si tuviera una capa encima de todas las ventanas que capturara todos los eventos de teclado y ratón).
Incluso si hay ventanas donde se reproduce un video, la reproducción continúa, el cursos del mouse  se mueve --con el mismo icono de cuando quedó pegado.

Hemos notado que si permite pasar a las consolas virtuales Ctrl-Alt-F1
Hemos notado que si se ejecuta desde una consola virtual `doas pkill -USR1 fluxbox` vuelve a operar.
Hemos notado que si fluxbox se inica con -sync (para facilitar depuración según manual), al ejecutar el pkill recién presentado suele cerrar la sesión de X (vuelve a pantalla de login de xenodm).
Hemos notado que el problema no desparace cuando se ejecuta sin aceleración X-Window, en particular con /etc/xorg.conf con:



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
