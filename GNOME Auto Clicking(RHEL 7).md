<br />

## <font color=SkyBlue>[Automatically click on a certain place after logging into a GNOME session]</font>

Solution: Python 3 + libXtst (all included with RHEL)

Python 3, libX11, and libXtst are all basic RHEL packages. Use ctypes to directly call the X11 API to simulate clicks:

1.
~~~
mkdir -p ~/.config/autostart
~~~

2.
~~~
cat > ~/auto_click.py << 'PYEOF'
import ctypes, time, os

time.sleep(5)

X11 = ctypes.cdll.LoadLibrary("libX11.so.6")
Xtst = ctypes.cdll.LoadLibrary("libXtst.so.6")

X11.XOpenDisplay.restype = ctypes.c_void_p
display = X11.XOpenDisplay(None)
if not display:
raise RuntimeError("Cannot open X display")

root = X11.XDefaultRootWindow(display)
# Move the mouse to (960, 540) and adjust the coordinates as needed
X11.XWarpPointer(display, 0, root, 0, 0, 0, 0, 960, 540)
X11.XFlush(display)

time.sleep(0.1)

# Simulate left-click press and release
Xtst.XTestFakeButtonEvent(display, 1, True, ctypes.c_ulong(0))
Xtst.XTestFakeButtonEvent(display, 1, False, ctypes.c_ulong(0))
X11.XFlush(display)

X11.XCloseDisplay(display)
PYEOF
~~~

3.
~~~
chmod +x ~/auto_click.py
~~~

4.
~~~
cat > ~/.config/autostart/auto-click.desktop << EOF
[Desktop Entry]
Type=Application
Name=AutoClick
Exec=python3 $HOME/auto_click.py
X-GNOME-Autostart-enabled=true
EOF
~~~

Key Notes:
- `sleep(5)` controls the number of seconds to wait after login.
- `XWarpPointer` moves the mouse to the specified coordinates.
- `XTestFakeButtonEvent` simulates a key press; parameter 1 is the left button (3 is the right button).
- Only applicable to X11 sessions. For Wayland, `WaylandEnable=false` needs to be set in `/etc/gdm/custom.conf`.
<br />

If you need to obtain the target coordinates, you can run (xwininfo is also included in RHEL):
~~~
python3 -c "
import ctypes
X11 = ctypes.cdll.LoadLibrary('libX11.so.6')
X11.XOpenDisplay.restype = ctypes.c_void_p
d = X11.XOpenDisplay(None)
root = X11.XDefaultRootWindow(d)
rx, ry = ctypes.c_int(), ctypes.c_int()
wx, wy = ctypes.c_int(), ctypes.c_int()
mask = ctypes.c_uint()
child = ctypes.c_ulong()
win = ctypes.c_ulong()
X11.XQueryPointer(d, root, ctypes.byref(win), ctypes.byref(child),
ctypes.byref(rx), ctypes.byref(ry), ctypes.byref(wx), ctypes.byref(wy), ctypes.byref(mask))
print(f'Current mouse position: ({rx.value}, {ry.value})')
X11.XCloseDisplay(d)
"
~~~

Place the mouse over the target location, run the command above, and then fill the output coordinates into the XWarpPointer parameter in auto_click.py.
<br />

Deploy using root instead of testuser:
~~~
mkdir -p /home/testuser/.config/autostart
cp auto_click.py /home/testuser/auto_click.py
cp auto-click.desktop /home/testuser/.config/autostart/
chown -R testuser:testuser /home/testuser/.config/autostart
chown testuser:testuser /home/testuser/auto_click.py
~~~
<br />

PS:

After a user logs into GNOME, autostart will automatically execute the script as that user, and the DISPLAY and XAUTHORITY environment variables will be set automatically.

If you want to directly manipulate a logged-in user's X session as root, you can do so, but you need to manually specify the environment variables:
~~~
# Find target users DISPLAY 和 Xauthority
export DISPLAY=:0
export XAUTHORITY=/home/testuser/.Xauthority
python3 /home/testuser/auto_click.py
~~~
Root has permission to read any user's .Xauthority file, so this is feasible.

In summary: It doesn't matter where the script is placed or who deploys it; root can handle it. The key is that it must be able to access the target user's X session at runtime. The autostart method is the easiest because environment variables are automatically configured.
<br />

## <font color=SkyBlue>[How do I write a program to automatically click on a specific area in the GDM interface, and where do I put it?]</font>

1. The GDM login interface is a separate X session run by the gdm user, requiring a different handling approach.

   Script Placement

   GDM provides a hook script directory, which executes during GDM interface initialization:
  ~~~
  /etc/gdm/Init/Default
  ~~~  

2. Create a click script:
  ~~~
  cat > /usr/local/bin/gdm_auto_click.sh << 'EOF'
  #!/bin/bash
  (
      sleep 5
      # Find GDM's Xauthority
      GDM_XAUTH=$(find /var/run/gdm -name "database" -type f 2>/dev/null | head -1)
      export DISPLAY=:0
      export XAUTHORITY="$GDM_XAUTH"
      python3 - << 'PYEOF'
  import ctypes, time
  X11 = ctypes.cdll.LoadLibrary("libX11.so.6")
  Xtst = ctypes.cdll.LoadLibrary("libXtst.so.6")
  X11.XOpenDisplay.restype = ctypes.c_void_p
  display = X11.XOpenDisplay(None)
  if not display:
      exit(1)
  root = X11.XDefaultRootWindow(display)
  # Modify the coordinates to be clicked on the GDM interface as needed.
  X11.XWarpPointer(display, 0, root, 0, 0, 0, 0, 960, 540)
  X11.XFlush(display)
  time.sleep(0.1)
  Xtst.XTestFakeButtonEvent(display, 1, True, ctypes.c_ulong(0))
  Xtst.XTestFakeButtonEvent(display, 1, False, ctypes.c_ulong(0))
  X11.XFlush(display)
  X11.XCloseDisplay(display)
  PYEOF
  ) &
  EOF
  ~~~

3. 
~~~
chmod +x /usr/local/bin/gdm_auto_click.sh
~~~

4. Add this line into the /etc/gdm/Init/Default:
  ~~~
  /usr/local/bin/gdm_auto_click.sh
  ~~~

5. 
~~~
chmod +x /etc/gdm/Init/Default
~~~
<br />

PS:

The file `/etc/gdm/Init/Default` already contains the content, and it starts with "#!/bin/sh". Therefore, the line `/usr/local/bin/gdm_auto_click.sh` can be directly added to the end. However, note that if the file ends with `exit 0`, it must be added before `exit 0`.

Running as root works without issue, as root has permission to access any X display.