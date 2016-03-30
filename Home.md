Registering an org-protocol handler
===================================

## In linux

``` bash
cat > "${HOME}/.local/share/applications/org-protocol.desktop" << EOF
[Desktop Entry]
Name=org-protocol
Exec=emacsclient %u
Type=Application
Terminal=false
Categories=System;
MimeType=x-scheme-handler/org-protocol;
EOF
```

And then (for non-kde)
``` bash
update-desktop-database ~/.local/share/applications/
```