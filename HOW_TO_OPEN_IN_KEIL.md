# Line Following Robot v2 – CubeMX + Keil uVision 5 + ST-Link Utility

## 1. STM32CubeMX – generate the Keil project
1. Open `Line following robot v2.ioc` in STM32CubeMX (allow it to download the STM32F1 package if asked).
2. Project Manager → Project: check **Toolchain / IDE = MDK-ARM**, Min Version **V5** (already set in this file).
3. Click **GENERATE CODE**.
   CubeMX creates the `MDK-ARM/` folder with `Line following robot v2.uvprojx` and the Keil startup file.
   All code inside `/* USER CODE BEGIN ... END */` in `main.c` is kept.

## 2. Keil uVision 5 – build
1. Pack Installer → install **Keil::STM32F1xx_DFP**.
2. Open `MDK-ARM/Line following robot v2.uvprojx`.
3. Add the OLED driver (CubeMX does not add it automatically):
   right-click group **Application/User/Core** → *Add Existing Files* →
   `Core/Src/ssd1306.c` and `Core/Src/ssd1306_fonts.c`.
   (Headers are in `Core/Inc`, which is already an include path.)
4. Options for Target (Alt+F7):
   - **Target**: tick *Use MicroLIB*
   - **Output**: tick *Create HEX File*
   - **Debug**: *ST-Link Debugger* → Settings → Port **SW**; Flash Download → tick *Reset and Run*
5. Build with **F7** → 0 errors. The `.hex` is in `MDK-ARM/Line following robot v2/`.

## 3. ST-Link Utility – flash
1. Wire ST-Link → Blue Pill: SWDIO, SWCLK, GND, 3.3V.
2. Target → Connect (if it fails: Target → Settings → Mode **Connect Under Reset**, hold RESET while connecting).
3. Target → Program & Verify → choose the `.hex` → Start.
4. Disconnect, press RESET on the board.

Close any Keil debug session before connecting with ST-Link Utility (only one program can use the ST-Link at a time).
