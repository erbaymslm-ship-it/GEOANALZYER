# ELIXIR TECHNOLOGY

## Overview
ELIXIR TECHNOLOGY is a Python + Kivy geophysical data analysis and visualization application. Designed as an Android app for reading ELIXIR sensor data via Bluetooth Classic, it provides 2D heatmap with 10 filters, 4D voxel visualization with isosurface rendering, real-time pointer mode with buzzer feedback, compass, and sensor calibration for underground data analysis.

## Project Architecture

### Language & Framework
- **Language**: Python 3.11
- **UI Framework**: Kivy 2.3.0
- **Dependencies**: numpy, Pillow, plyer (see buildozer.spec)
- **Build System**: Buildozer (for Android APK generation, see buildozer.spec)

### Directory Structure
```
src/
├── main.py              # App entry point (ElixirApp class)
├── assets/
│   ├── elixir_logo.png  # App logo
│   ├── icon_*.png       # UI icons
│   ├── ornek_veri.csv   # Example geophysical data (10x10 grid)
│   └── sounds/          # Generated WAV beep sounds
├── screens/
│   ├── splash_screen.py # Animated splash with logo fade-in and glow
│   ├── main_menu.py     # Main menu with ScrollView, mode selection + settings
│   ├── underground.py   # Underground imaging (heatmap, filters, grid, 4D voxel, CSV import/export)
│   ├── pointer.py       # Real-time pointer/gauge with buzzer sounds
│   └── settings_screen.py # Bluetooth management, auto-connect, calibration, compass
├── components/
│   ├── bluetooth_manager.py  # BT Classic with singleton, calibration, auto-connect
│   ├── grid_manager.py       # Grid creation and scan management
│   ├── heatmap.py            # 2D heatmap widget with cell tap support
│   ├── voxel_view.py         # 4D voxel visualization with isosurface rendering
│   ├── compass.py            # Compass widget (real heading on Android, demo on desktop)
│   ├── depth_calculator.py   # Magnetic gradiometer depth calculation
│   ├── data_io.py            # CSV import/export with file selection
│   ├── filters.py            # 10 data filters including Muslum Erbay
│   ├── sound_manager.py      # Buzzer/beep sound generator
│   └── surface3d.py          # 3D surface visualization (placeholder)
├── utils/
│   ├── constants.py
│   ├── helpers.py
│   └── theme.py
arduino/
└── sensor_code/
    └── sensor_code.ino
buildozer.spec
```

### Key Features
- **Sensor Calibration**: First 23 samples averaged as baseline (matches Arduino code)
- **10 Data Filters**: Filtre Yok, Muslum Erbay (min/max focus), Termal, Toprak Katmani, Metal Dedektoru, Su Tabakasi, Gradyan, Kontrast, Anomali, Derinlik
- **Underground Imaging**: Grid scanning with "Ornek Al" button, filter selector with color legend
- **4D Voxel Visualization**: Isosurface-style 3D cubes with shading, threshold/transparency/wireframe controls, axis labels, focus mode
- **Cell Tap -> 4D Focus**: Tap any heatmap cell to see its value and open focused 4D view
- **CSV Import/Export**: File selection popup listing available CSVs, bundled example data
- **Pointer Mode**: Real-time gauge with continuous buzzer beeps based on value
- **Sound Feedback**: Low value = thin beep, high value = thick beep
- **Compass**: Real compass on Android (plyer magnetometer), demo rotation on desktop
- **Settings Screen**: ELIXIR device connect/disconnect, auto-connect, calibration, compass
- **Battery Indicator**: Top-left corner on all screens (Android only)
- **Bluetooth Permissions**: Requested on app startup
- **Auto-Connect**: Saves last device, reconnects on app launch
- **Auto-fit Grid**: Heatmap cells auto-scale to fit screen regardless of grid size

### Theme
- **Background**: Pure black (#0A0A0A) with dark card surfaces (#1A1A1A)
- **Primary Color**: Gold (#FFD700) for text, borders, accents
- **Status Colors**: Green (#00E676) success, Red (#FF5252) danger, Blue (#448AFF) info

### Running the App
```
cd /home/runner/workspace/src && python main.py
```

### Building APK
```
cd /path/to/project && buildozer android debug
```

## User Preferences
- Turkish language UI (all text in Turkish)
- "ELIXIR Goruntuleme Cihazi" branding (not "Arduino" or generic "Bluetooth")
- Modern dark theme with black background and gold accents
- Icon-enriched UI with descriptive labels
- Eye-friendly color scheme
