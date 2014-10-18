# Korora

https://kororaproject.org/

## Gnome

### Extensions

* https://extensions.gnome.org/extension/779/clipboard-indicator/
* https://extensions.gnome.org/extension/844/maximus-two/
* https://extensions.gnome.org/extension/10/windownavigator/

### Cursor Size

Open dconf-editor.
Go to folder ORG > GNOME > DESKTOP > INTERFACE > CURSOR-SIZE.
Change the cursor-size as desired, and then set scaling-factor to 1.

## Simulate Control C

    xdotool key --delay 0 ctrl+c

## Mousetweaks

### Double Click
    gdbus call --session --dest org.gnome.Mousetweaks --object-path /org/gnome/Mousetweaks --method org.freedesktop.DBus.Properties.Set org.gnome.Mousetweaks ClickType <2>

### Hold Click
    gdbus call --session --dest org.gnome.Mousetweaks --object-path /org/gnome/Mousetweaks --method org.freedesktop.DBus.Properties.Set org.gnome.Mousetweaks ClickType <1>

### Right Click
    gdbus call --session --dest org.gnome.Mousetweaks --object-path /org/gnome/Mousetweaks --method org.freedesktop.DBus.Properties.Set org.gnome.Mousetweaks ClickType <0>

### Middle Click
    gdbus call --session --dest org.gnome.Mousetweaks --object-path /org/gnome/Mousetweaks --method org.freedesktop.DBus.Properties.Set org.gnome.Mousetweaks ClickType <4>