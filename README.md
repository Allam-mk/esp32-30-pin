# ESP32 30 Pin

Custom Fritzing part for the ESP32 DevKit-style board shown in the project photos.

## Downloads

- [Download the Fritzing part (.fzpz)](https://github.com/Allam-mk/esp32-30-pin/raw/refs/heads/main/ESP32-30pin-Custom.fzpz)
- [Download the STEP source model](https://github.com/Allam-mk/esp32-30-pin/raw/refs/heads/main/ESP32-30pin.step)

Import the .fzpz file into Fritzing's Parts Library. It includes Breadboard, Schematic, and PCB views.

## Board details

- 30 pins: 15 per side
- USB-C, CP2102, ESP-WROOM-32, EN and BOOT buttons
- Board outline: 51.60 × 28.55 mm
- Header pitch: 2.54 mm
- Row-center spacing: 25.40 mm, taken from the supplied STEP model

Pin names follow the board silkscreen (USB-C side to antenna):

| Row | Pin names |
|---|---|
| A | VIN, GND, D13, D12, D14, D27, D26, D25, D33, D32, D35, D34, VN, VP, EN |
| B | 3V3, GND, D15, D2, D4, RX2, TX2, D5, D18, D19, D21, RX0, TX0, D22, D23 |

The board dimensions come from the supplied measurements; header spacing comes from the STEP model. Connector names and order were matched to the photos. Check the part in Fritzing and verify it against your exact board before using it in a final design.

## بالعربية

قطعة Fritzing مخصصة للوحة ESP32 DevKit ذات 30 دبوساً. تشمل مناظر Breadboard وSchematic وPCB.

- [تنزيل ملف Fritzing (.fzpz)](https://github.com/Allam-mk/esp32-30-pin/raw/refs/heads/main/ESP32-30pin-Custom.fzpz)
- [تنزيل ملف STEP للمصدر الهندسي](https://github.com/Allam-mk/esp32-30-pin/raw/refs/heads/main/ESP32-30pin.step)

استورد ملف .fzpz إلى مكتبة الأجزاء في Fritzing. أبعاد اللوحة 51.60 × 28.55 مم، وخطوة الأرجل 2.54 مم، والمسافة بين مركزي الصفين 25.40 مم حسب ملف STEP. راجع ترتيب أسماء الأرجل على لوحتك قبل استخدام القطعة في تصميم نهائي.
