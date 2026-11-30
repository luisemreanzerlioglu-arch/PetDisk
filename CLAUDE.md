# PETdisk (USB Tamagotchi Keychain)

A pocket keychain virtual pet that is also a USB memory stick. The pet is "fed" the files stored on its SD card: the fuller the card, the chunkier the pet. Planned: two pets link side by side and swap files (send folder → partner's inbox), with hearts on screen during the link. Full idea list: `USB Tamagochi.txt`.

## Working rules
- **Tell the user what will change before making large or behaviour-changing edits**, then wait for their OK. Small, obviously safe fixes can be explained after.
- Build with `~/.platformio/penv/bin/pio run` (`pio` is not on PATH). Check that it builds after every change.
- Don't touch the pet bitmap arrays (`epd_bitmap_*`) unless asked; they were drawn by the user.

## Hardware (actually in use)
- MCU: Seeed XIAO RP2040, Arduino core = earlephilhower (arduino-pico)
- Display: **0.96" blue monochrome SSD1306 OLED, 128x64, I2C 0x3C** on D4 (SDA) / D5 (SCL). `USB Tamagochi.txt` mentions an ST7735 TFT, but the user confirmed the SSD1306 is the real part.
- SD card module on SPI0: SCK D8, MISO D9, MOSI D10, CS D3. Card is 256 GB. The SD library (SdFat, SDFAT_FILE_TYPE 3) reads FAT16/FAT32 **and exFAT**.
- Buttons (INPUT_PULLUP, active LOW): `BTN_LEFT` D1, `BTN_OK` D2, `BTN_RIGHT` D0
- Buzzer: `BUZZER` D6
- Planned parts: TP4056 LiPo charger, PN532 or magnetic pogo pins for linking, USB-A plug.

## Firmware layout (`src/main.cpp`, single file)
- **Core 0** (`setup`/`loop`): runs the first-boot setup screens, then `inputListen()` handles buttons and buzzer and sets volatile flags (`scene`, `navUp/navDown/navSelect`, `triggerDisplay`).
- **Core 1** (`setup1`/`loop1`): waits for `setupDone`, then `renderScreen()` every `FRAME_MS` (50 ms). After setup, **only core 1 touches the display and the SD card.**
- Scenes: 0 = pet/clock screen, 1 = SD file browser (`fileDisplay()` blocks while scene == 1). Holding OK for 2 s toggles scenes.
- Setup flow: `welcome` → `nameSelect` (3 letters A–Z) → `petSelect` (0 = slime, 1 = cat) → `initDate` (birth DD/MM, validated) → `initDate` (time hh:mm, validated) → `startClock` (RP2040 RTC, year fixed by `CLOCK_YEAR` = 2026).
- `melodicPrint(text, x, y, font)`: y is the TOP of the text for both fonts (TomThumb is baseline-based in GFX, so it is offset internally). It word-wraps and returns the Y of the next line.
- With no SD card the device continues (`sdReady = false`); the browser retries `SD.begin` each time it is opened.

## Known gaps / TODO
- No battery-backed RTC: time and setup are lost on power-off. Planned: save setup to `memory.conf` on the SD card.
- Pet scene not drawn yet (`petDisplay`, `batteryDisplay`, `MemoryDisplay` are commented out). Pet size should scale with card usage.
- USB mass-storage, linking/file exchange, and battery reading are not implemented.
- The file viewer prints raw bytes (text files only make sense).
- `playHarryPotter` / `playMegalovania` are unused.
