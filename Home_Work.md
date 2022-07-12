1. chdir("/tmp")
2. Командой strace -e trace=file file полмотрел все системные вызовы которые касаются файлов
  openat(AT_FDCWD, "/usr/share/misc/magic.mgc", O_RDONLY) = 3
  file /usr/share/misc/magic.mgc
  ../../lib/file/magic.mgc
![image](https://user-images.githubusercontent.com/106968319/178540174-ef13d44c-c3cf-4885-b20f-5bdca152df19.png)

5. vagrant@vagrant:/usr/sbin$ sudo /usr/sbin/opensnoop-bpfcc
PID    COMM               FD ERR PATH
633    irqbalance          6   0 /proc/interrupts
633    irqbalance          6   0 /proc/stat
633    irqbalance          6   0 /proc/irq/20/smp_affinity
633    irqbalance          6   0 /proc/irq/0/smp_affinity
633    irqbalance          6   0 /proc/irq/1/smp_affinity
633    irqbalance          6   0 /proc/irq/8/smp_affinity
633    irqbalance          6   0 /proc/irq/12/smp_affinity
633    irqbalance          6   0 /proc/irq/14/smp_affinity
633    irqbalance          6   0 /proc/irq/15/smp_affinity
930    vminfo              4   0 /var/run/utmp
629    dbus-daemon        -1   2 /usr/local/share/dbus-1/system-services
629    dbus-daemon        20   0 /usr/share/dbus-1/system-services
629    dbus-daemon        -1   2 /lib/dbus-1/system-services
629    dbus-daemon        20   0 /var/lib/snapd/dbus-1/system-services/
