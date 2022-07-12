1. chdir("/tmp")

2. Командой strace -e trace=file file полмотрел все системные вызовы которые касаются файлов
  openat(AT_FDCWD, "/usr/share/misc/magic.mgc", O_RDONLY) = 3
  file /usr/share/misc/magic.mgc
  ../../lib/file/magic.mgc

3. запустил пинг в фоне ping 8.8.8.8 > logfile &,
 затем удалил logfile - rm logfile
 увидел что файл (deleted) и дескриптор 1w командой sudo lsof -p 2244
 и перезаписал содержимое командой echo '1' > /proc/2244/fd/1
![image](https://user-images.githubusercontent.com/106968319/178539460-315b2c18-dda4-477e-bc6c-6cec9550e2e6.png)
