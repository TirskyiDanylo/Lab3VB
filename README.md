# Lab 3: BeagleBone Black Platform Bring Up & ARM Linux in QEMU

Конфигурационные файлы и скрипты инициализации для сборки загрузчика U-Boot (`v2019.07`), ядра Linux (`linux-4.19.y`) и корневой файловой системы BusyBox (`1_31_stable`) под архитектуру ARMv7:

* `kernel/bbb.cfg` — фрагмент конфигурации ядра Linux для BeagleBone Black (USB, сетевой мост, Device Tree Overlays).
* `rootfs/etc/init.d/rcS` — скрипт начальной инициализации (`/sys`, `/proc`, `/sys/kernel/debug`, горячее подключение через `mdev`).
* `rootfs/etc/mdev.conf` — правила диспетчера устройств `mdev` для автозагрузки модулей ядра.
* `rootfs/etc/{passwd,group,shadow,resolv.conf}` — системные файлы учётных записей и DNS.
