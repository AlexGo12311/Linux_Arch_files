  
# Arch Linux — установка и настройка красивой загрузки Plymouth  
В этом руководстве все действия выполняются готовыми командами. Не нужно вручную открывать конфигурационные файлы и редактировать строки через nano.  
Поддерживаются:  
* Arch Linux x86_64 и ARM64;    
* systemd-boot;    
* GRUB;    
* rEFInd;    
* initramfs на основе systemd и udev.    
++[GitHub - farsil/monoarch: Monochrome Arch Linux theme for Plymouth](https://images.openai.com/static-rsc-4/P1VJ_JXiUJEAqYDuZgbsnGlIK66drST1jWWz_OfCqA_BEL2zV7oukJTuNlNGNbsywoZ4Ktxq6-C__-YAxoEOFBjUtuvpLOqgeNmbNdqOKF1FpMwrXutg_MOPAmab4Jj4ZTaFLXUGb3lAtXsAsL0fd3i0mBIFuWckmwhcPvvnpXw?purpose=inline)++  
  
  
  
++[Sweet Arch Plymouth Theme - KDE Store](https://images.openai.com/static-rsc-4/y892YJHHnicI4mcAmlrohsLoJwBIowVsuKaiozm16MeGq_MgfbWFyaEVM53O-9UJ-XnXscm-xVW1fS_APQghnL2L-FAV8JENPTAN5EVJv7Q11ec9zcTNQ54vQJO5U827MMyE9CeGqrjGO2UNLogqxbqef87PyLm5cTwY8ybLLKo?purpose=inline)++  
  
  
  
++[GitHub - nandgator/plymouth-theme-aregression: A plymouth theme for Arch Linux · GitHub](https://images.openai.com/static-rsc-4/-p-u-0nqRBZ3YCk8lenTKWlcIwtAPecwllkHXuQFYrVk3SJ6hNw1fXen19OohNMtUw630Snlm7BsDCXbwtyFuBLJFJP1OQJ1q1-YUlmCIyWKyRRKui5Yp_OAsRDm6D5WuRYgfEeDwfF1dFw7AWVHX14Hgf2lgP4u2k8egibQIQw?purpose=inline)++  
  
7  
  
## 1. Определение конфигурации  
Выполни одну команду:  
```
echo "========== ARCHITECTURE ==========" && uname -m
echo "========== BOOTLOADER ==========" && bootctl status 2>/dev/null | head -20
echo "========== GRUB ==========" && command -v grub-mkconfig
echo "========== REFIND ==========" && find /boot /efi -name refind.conf 2>/dev/null
echo "========== INITRAMFS ==========" && grep '^HOOKS=' /etc/mkinitcpio.conf
echo "========== KERNEL PARAMETERS ==========" && cat /proc/cmdline
echo "========== BOOT PARTITIONS ==========" && findmnt /boot /efi
echo "========== BOOT FILES ==========" && ls -lah /boot
```
По результатам определи загрузчик и тип initramfs.  
## 2. Установка Plymouth  
Готовая команда:  
```
sudo pacman -S --needed plymouth
```
Проверка доступных хуков:  
```
mkinitcpio -L | grep -i plymouth
```
## 3. Создание резервных копий  
Выполни:  
```
sudo cp -n /etc/mkinitcpio.conf /etc/mkinitcpio.conf.backup && if [ -f /etc/default/grub ]; then sudo cp -n /etc/default/grub /etc/default/grub.backup; fi && if [ -d /boot/loader/entries ]; then sudo cp -an /boot/loader/entries /boot/loader/entries.backup; fi && if [ -f /boot/refind_linux.conf ]; then sudo cp -n /boot/refind_linux.conf /boot/refind_linux.conf.backup; fi && echo "Резервные копии созданы"
```
## 4. Выбор темы  
Устанавливаем стандартную анимированную тему:  
```
sudo plymouth-set-default-theme spinner
```
Проверяем:  
```
plymouth-set-default-theme && ls /usr/share/plymouth/themes/spinner/
```
++[Plymouth - SteamOS/SteamDeck - KDE Store](https://images.openai.com/static-rsc-4/aWUT6iGA8YvWR8_wvk4KpTl0tHAD1i1rkLyQNpG771YpQ1EdV4xqmfnutfRlvpVFkvSIvdprljwkSgpXRhM9Y28tJLL1bLbavL-R6zVoYGcHVC44rEHKZWpbcm6iLuiJWL0pmkL-qELh0fj18ZZCYoDGHfDctU6nVUg-2WnCmA4?purpose=inline)++  
  
  
  
++[store.kde.org](https://store.kde.org/p/2328730?utm_source=chatgpt.com)++  
## 5. Автоматическая настройка mkinitcpio  
Команда сама определит тип initramfs и добавит Plymouth, сохранив остальные хуки:  
```
sudo python -c 'import re,pathlib,sys; p=pathlib.Path("/etc/mkinitcpio.conf"); s=p.read_text(); m=re.search(r"(?m)^HOOKS=\(([^)]*)\)",s); sys.exit("HOOKS not found") if not m else None; h=m.group(1).split(); anchor="systemd" if "systemd" in h else "udev" if "udev" in h else None; sys.exit("Не найден поддерживаемый systemd/udev hook") if not anchor else None; h.insert(h.index(anchor)+1,"plymouth") if "plymouth" not in h else None; p.write_text(s[:m.start()]+ "HOOKS=("+" ".join(h)+")"+s[m.end():]); print("HOOKS обновлён:", " ".join(h))'
```
Например, для systemd получится:  
```
HOOKS=(systemd plymouth autodetect microcode modconf kms keyboard sd-vconsole block filesystems fsck)
```
Для udev:  
```
HOOKS=(base udev plymouth autodetect microcode modconf kms keyboard keymap consolefont block filesystems fsck)
```
Порядок остальных хуков сохраняется.  
## 6. Настройка systemd-boot  
++[How to make systemd-boot remember the last selected entry](https://images.openai.com/static-rsc-4/GdF-49a7pPDK1Mlczb8IAyTG2kjVvpl93yESu9Z6_AsPXc-9zqRknrP5meXSDeaMdgii7V2zUOfy2YVR3UR30YLh4nGvsvGpL9IBLQu4EOu_3dV7PPvlXNtzVaxRoOv7emDu1wjLNg3RIkbHCYIjxbv8oiNHgg90hSqQr5jz6Yw?purpose=inline)++  
  
  
  
++[blog.moroz.cc](https://blog.moroz.cc/post/how-to-make-systemd-boot-remember-the-last-selected-entry/?utm_source=chatgpt.com)++  
Если у тебя systemd-boot, используй команду:  
```
sudo python -c 'import pathlib,re,sys; d=pathlib.Path("/boot/loader/entries"); fs=list(d.glob("*.conf")); print("\n".join(f"{i+1}. {p}" for i,p in enumerate(fs))); p=next((x for x in fs if re.search(r"(?m)^options\s",x.read_text())),None); sys.exit("Не найдена загрузочная запись с options") if not p else None; s=p.read_text(); s=re.sub(r"(?m)^(title\s+.*?)(?:\s+quiet\s+splash)?$",r"\1",s); s=re.sub(r"(?m)^(options\s+.*)$",lambda m: re.sub(r"\s+(quiet|splash|loglevel=\d+|vt\.global_cursor_default=\d+)","",m.group(1))+" quiet splash",s); p.write_text(s); print("\nОбновлена:",p,"\n",s)'
```
Команда сохраняет существующие пути ядра, initramfs и параметры root.  
## 7. Настройка GRUB  
Если используется GRUB, выполни:  
```
sudo python -c 'import pathlib,re,sys; p=pathlib.Path("/etc/default/grub"); s=p.read_text(); pattern=r"(?m)^GRUB_CMDLINE_LINUX_DEFAULT=.*$"; m=re.search(pattern,s); sys.exit("GRUB_CMDLINE_LINUX_DEFAULT не найден") if not m else None; old=re.search(r"\"(.*)\"",m.group()); args=old.group(1).split() if old else []; args=[x for x in args if x not in ("quiet","splash")]; args += ["quiet","splash"]; s=re.sub(pattern,"GRUB_CMDLINE_LINUX_DEFAULT=\""+" ".join(args)+"\"",s); p.write_text(s); print("GRUB параметры обновлены:",args)' && sudo grub-mkconfig -o /boot/grub/grub.cfg
```
Если конфигурация GRUB находится не по стандартному пути, сначала проверь расположение файла.  
## 8. Настройка rEFInd  
Если используешь rEFInd с файлом /boot/refind_linux.conf:  
```
sudo python -c 'import pathlib,re,sys; p=pathlib.Path("/boot/refind_linux.conf"); sys.exit("refind_linux.conf не найден") if not p.exists() else None; lines=p.read_text().splitlines(); out=[]; pattern=r"\"([^\"]*)\""; 
for line in lines:
 m=re.search(pattern,line)
 if not m: out.append(line); continue
 args=m.group(1).split()
 args=[x for x in args if x not in ("quiet","splash")]
 args += ["quiet","splash"]
 out.append(line[:m.start(1)]+" ".join(args)+line[m.end(1):])
p.write_text("\n".join(out)+"\n"); print("rEFInd параметры обновлены")'
```
Если rEFInd использует параметры непосредственно в refind.conf, эту команду применять не нужно.  
## 9. Пересборка initramfs  
После настройки темы, хуков и загрузчика:  
```
sudo mkinitcpio -P
```
Проверка наличия Plymouth в initramfs:  
```
sudo lsinitcpio /boot/initramfs-linux.img | grep -i plymouth | head -20
```
Если у тебя другое имя initramfs, используй его вместо initramfs-linux.img.  
Готово к проверке  
## 10. Перезагрузка  
```
sudo reboot
```
После перезагрузки должна появиться графическая заставка.  
## 11. Дополнительное оформление  
Можно добавить скрытие текстового курсора и уменьшить количество сообщений ядра.  
Для systemd-boot с обычной записью:  
```
sudo sed -i '/^options /s/$/ loglevel=3 vt.global_cursor_default=0/' /boot/loader/entries/*.conf
```
Для GRUB:  
```
sudo sed -i 's/quiet splash/quiet splash loglevel=3 vt.global_cursor_default=0/' /etc/default/grub && sudo grub-mkconfig -o /boot/grub/grub.cfg
```
После изменения обязательно пересобери initramfs не требуется, поскольку меняются только параметры ядра.  
## 12. Восстановление исходной конфигурации  
Если что-то пошло не так, можно вернуть исходный mkinitcpio.conf:  
```
sudo cp /etc/mkinitcpio.conf.backup /etc/mkinitcpio.conf && sudo mkinitcpio -P
```
Для systemd-boot (пример для нашей конфигурации):  
```
sudo cp /boot/loader/entries/archlinux-core-main.conf.backup /boot/loader/entries/archlinux-core-main.conf
```
Для GRUB:  
```
sudo cp /etc/default/grub.backup /etc/default/grub && sudo grub-mkconfig -o /boot/grub/grub.cfg
```
Для rEFInd:  
```
sudo cp /boot/refind_linux.conf.backup /boot/refind_linux.conf
```
  
## Итоговая конфигурация  
**Plymouth**  
Работает  
Тема  
**spinner**  
Initramfs  
**mkinitcpio**  
Параметры  
**quiet splash**  
Архитектуры  
**x86_64 / ARM64**  
Загрузчики  
**systemd-boot / GRUB / rEFInd**  
**Важное замечание:** команды настройки загрузчиков выше рассчитаны на стандартные конфигурации. Перед запуском выбирай только раздел своего загрузчика. Для UKI, нестандартных путей, нескольких загрузочных записей и нестандартных схем /boot нужна отдельная настройка. Не запускай команды восстановления для загрузчика, резервную копию которого ты не создавал.  
  
