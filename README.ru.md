# Omalauncher (chroot)

[English](README.md)

Форк [SimonSchubert/omalauncher](https://github.com/SimonSchubert/omalauncher). С root Arch Linux запускается через chroot, без root через proot, как раньше.

**Экспериментально: на телефоне ещё не проверено.**

## Как пользоваться

1. Нужны arm64, Android 10+ и KernelSU, Magisk или APatch.
2. Скачайте APK: Actions → apk → последний запуск → `omalauncher-chroot`. Если не ставится поверх версии из Play, сначала удалите её (данные пропадут).
3. Выдайте приложению root в менеджере root.
4. Остановите приложение принудительно, откройте снова и установите Linux.

Проверка: в терминале Linux выполните `cat /proc/self/status | grep TracerPid`. `0` значит, что работает chroot.

## Чем chroot лучше proot

- proot перехватывает системные вызовы через ptrace, chroot нет. Поэтому он быстрее, особенно на множестве мелких файлов (pacman, git, npm).
- Настоящий root и настоящие монтирования вместо эмуляции.
- strace и gdb могут работать: процесс никем не занят.

Минус: root в Linux это настоящий root на телефоне. Неудачная команда может сломать Android.

## Известные ограничения

- SELinux может заблокировать сокет Wayland или скрыть новые программы от лаунчера.
- Часть фоновых процессов может пережить закрытие терминала.
- Если pacman не скачивает пакеты, закомментируйте `DownloadUser` в `/etc/pacman.conf`.

Лицензия MIT, как у оригинала.
