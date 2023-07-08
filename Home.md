Interfiber's personal SDL2 fork

Changes:
* Use YAD for wayland dialogs, since zenity does not support removing the default buttons and YAD does
* Prefer x11 over wayland for dialogs, this allows the native x11 dialog to be used when xorg is active