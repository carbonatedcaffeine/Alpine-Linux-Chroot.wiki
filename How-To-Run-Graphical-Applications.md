## Run graphical applications from the chroot
If you have an X server running on your outside/host system, you can start graphical applications from inside the chroot. To allow the chroot environment to connect to the X server, you have to do this in the host system (either before chrooting, or in a terminal other than the one you performed the chroot in):

`xhost +local:`

Then, to direct applications from the chroot to the X server, set the DISPLAY environment variable inside the chroot to match its value in the host environment (for the user who owns the X server). So for example, inside the chroot you might say:

`export DISPLAY=:0`

If you're running a Grsec enabled kernel and the graphical application fails to connect, you may need to allow abstract unix domain sockets outside of chroot.

Run the following command on the host as root user:

`sysctl -w kernel.grsecurity.chroot_deny_unix=0`