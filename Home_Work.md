1. chdir("/tmp")
2. Командой strace -e trace=file file полмотрел все системные вызовы которые касаются файлов
  openat(AT_FDCWD, "/usr/share/misc/magic.mgc", O_RDONLY) = 3
  file /usr/share/misc/magic.mgc
  ../../lib/file/magic.mgc
![image](https://user-images.githubusercontent.com/106968319/178540174-ef13d44c-c3cf-4885-b20f-5bdca152df19.png)

