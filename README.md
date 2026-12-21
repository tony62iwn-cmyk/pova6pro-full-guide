# Tecno Pova 6 Pro — Full Guide

Everything for Tecno Pova 6 Pro (LI9) in one place: check phone, GSI, DSU test, glyph LED, back to stock.

Made by Tony (Sahil). Tested on Tecno Pova 6 Pro.

## Start here

1. **Check your phone first** — slot, patch, Treble, arch
   https://github.com/tony62iwn-cmyk/check-my-phone
2. **Try GSI safely with DSU** — no permanent flash
   https://github.com/tony62iwn-cmyk/android-dsu-helper-windows
3. **Flash GSI permanently** — any GSI / custom ROM
   https://github.com/tony62iwn-cmyk/first-time-gsi
4. **Glyph LED on GSI** — LED control back on custom ROM
   https://github.com/tony62iwn-cmyk/glyph-control
5. **Back to stock HiOS** — when GSI breaks calls/fingerprint
   https://github.com/tony62iwn-cmyk/pova6pro-back-to-stock

## Phone facts

- Model: Tecno Pova 6 Pro, LI9
- Chip: Dimensity 6080
- A/B phone, arm64, Treble yes
- Stock: HiOS, Android 15
- Glyph: Arc Interface LED, needs root on GSI

## Golden rules

- Check slot before flashing. Never guess.
- Backup first. Stock ROM ready before GSI.
- DSU test before permanent flash.
- Never relock bootloader with mixed partitions. Brick risk.
- Never SP Flash Tool Format All. IMEI will wipe.
- Security patch: GSI patch much older than stock can fail DSU boot.
- Jio incoming call and fingerprint can break on GSI. Stock fixes both.

## My tested path

Stock HiOS → Lunaris GSI (Jio incoming + fingerprint broke) → back to stock by fastboot (both fixed) → root KernelSU → Glyph Control works → NothingOS DSU test failed boot, returned to HiOS safely.

That is why this guide exists. Learn from real test, not only theory.

## More tools by Tony (Sahil)

- Unlock bootloader (Tecno/Infinix): https://github.com/tony62iwn-cmyk/unlock-bootloader-guide
- GSI image checker: https://github.com/tony62iwn-cmyk/gsi-image-checker
- Module checker: https://github.com/tony62iwn-cmyk/module-checker
- Safe debloat: https://github.com/tony62iwn-cmyk/safe-debloat
- Backup partitions: https://github.com/tony62iwn-cmyk/backup-partitions
- Root guide KernelSU: https://github.com/tony62iwn-cmyk/root-guide-kernelsu
- VoLTE GSI guide: https://github.com/tony62iwn-cmyk/volte-gsi-guide
- Battery health checker: https://github.com/tony62iwn-cmyk/battery-health-checker
- ADB wireless helper: https://github.com/tony62iwn-cmyk/adb-wireless-helper
- APK backup restore: https://github.com/tony62iwn-cmyk/apk-backup-restore
- Fastboot command helper: https://github.com/tony62iwn-cmyk/fastboot-command-helper
- Recovery flash guide: https://github.com/tony62iwn-cmyk/recovery-flash-guide
- OTA update safety guide: https://github.com/tony62iwn-cmyk/ota-update-safety-guide
- Phone cleanup script: https://github.com/tony62iwn-cmyk/phone-cleanup-script
