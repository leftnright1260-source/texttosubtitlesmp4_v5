Markdown
# 🎬 GABRIEL'S WORK Text to Subtitles MP4 v5.0.0

Create Full HD (16:9) and Vertical (9:16) MP4 subtitle videos with custom text and background color palettes from plain text or direct UI input in 76 languages (including real-time automated language detection and full Right-to-Left / RTL support) with automated reading speed calculations.

**Text-to-Subtitles MP4 Generator** automatically calculates reading time from your text, lets you adjust the reading pace by ±50%, provides a live preview, and exports Full HD 1920×1080 and Vertical 9:16 MP4 videos ready for use in video editors.

The green-screen output can be used with Clipchamp, CapCut, Premiere Pro, DaVinci Resolve, and other video editing software.

---

## 🚀 What's New in v5.0.0

- **Real-Time Automated Language Detection:** Integrated `langdetect` engine to automatically analyze input text on the fly and auto-select the matching font configuration and typography settings from the 76 supported languages.
- **Compact & Fixed-Height Responsive UI:** Re-engineered the main application window with a compact input box (`height=4`) and optimized padding, ensuring all playback, timeline, and MP4 export controls remain perfectly visible and accessible without UI clipping.
- **Dual Text Input Method (Direct Input & TXT File Sync):** Supports both manual text typing/pasting directly into the scrollable UI editor and plain `.txt` file imports with automatic character synchronization and instant timeline calculation.
- **Selective Arabic & Hebrew BiDi Shaping:** Refined the Bidirectional (BiDi) algorithm to distinguish between scripts requiring contextual character reshaping (Arabic, Persian, Urdu, Pashto, Kurdish) and scripts requiring pure BiDi reordering (Hebrew).
- **Pixel-Accurate Word Wrapping Engine:** Dynamic multiline wrap engine powered by Pillow pixel-width measurement, preventing clipped characters across 16:9 and 9:16 aspect ratios.
- **Unified Preview & Local MP4 Renderer:** Synchronized the live frame-by-frame typing simulation engine with the offline OpenCV MP4 exporter for 100% visual and timing consistency.

---

## 📋 Overview

**Text-to-Subtitles MP4 Generator** is a free Windows desktop application designed to automate subtitle video creation. 

Unlike traditional subtitle tools that require pre-recorded audio to synchronize text, this application calculates the subtitle timeline directly from plain text or manual input.

It generates a 30 FPS MP4 video in:
- **Full HD 1920×1080 (16:9)**
- **Vertical 9:16 (1080x1920)**

The application allows you to select custom text and background colors directly from a color palette or Hex inputs.

The background defaults to a green chroma-key color (`#126E47`), allowing you to remove or customize the background quickly in your preferred video editor.

---

## ✨ Key Features

### 🔍 Automatic Language Detection
Instantly detects the language of any typed, pasted, or imported text using `langdetect` and switches to the correct script and font rules without manual selection.

### 🌍 Multilingual Support — 76 Languages
Supports 76 languages and multiple writing systems, including:
- Latin
- Cyrillic
- CJK (Chinese, Japanese, Korean)
- RTL Scripts (Arabic, Persian, Urdu, Hebrew, Pashto, Kurdish, Punjabi-Pakistan)
- Indic scripts
- Thai
- Lao
- Burmese
- Georgian
- Armenian
- Ethiopic (Amharic)

The application automatically selects the appropriate Windows font configuration and text-shaping engine for the selected writing system.

### 🎚️ Dynamic Time Adjustment
Adjust the overall reading pace by ±50% using the speed slider. This allows you to adapt subtitle timing to different voiceovers and video formats without modifying the original text.

### 👀 Live Preview Screen
Preview your subtitle blocks in real time before exporting. The application includes a separate dedicated preview window with:
- Live typing simulation
- Play / Pause / Resume / Reset controls
- Timeline navigation slider
- Block progress indicator

### 🧠 Automatic Reading Pace
The application automatically calculates reading time based on text character count and word density, incorporating additional pauses for:
- Punctuation (periods, question marks, exclamation marks)
- Commas and semicolons
- Line breaks
- Per-block reading time allowance

### 🎬 Full HD & Vertical MP4 Export
Export your subtitles locally as:
- 1920 × 1080 (16:9)
- Vertical (9:16)
- 30 FPS
- MP4 (H.264 / AVC or MP4V)

The generated video uses a customizable background color selected through the color picker, with green-screen as the default option for chroma-key workflows. No cloud processing, subscription, watermark, or online rendering service is required.

### 🎨 Custom Text & Background Colors
Choose your preferred text color and background color directly from the built-in color palette or by typing explicit Hex codes (`#RRGGBB`).
- Default background color: `#126E47`
- Default text color: `#FFFFFF`

This green chroma-key color is suitable for removing the background in video editing software.

---

## 🛠️ How It Works

1. **Enter Text or Load a File:** Type or paste text directly into the text box, or click **📂 Load TXT File** to import a document.
2. **Automatic Language Detection:** The application auto-detects the text language and applies the corresponding typography settings (or select manually from the dropdown).
3. **Select Video Output Format:** Choose between **16:9 Horizontal (1920x1080)** or **9:16 Vertical (1080x1920)**. Font sizing and pixel-width wrapping update automatically.
4. **Customize Colors:** Choose your background and text colors using the **🎨 Palette** buttons or by entering Hex strings directly.
5. **Adjust the Pace:** Use the **±50% speed adjustment slider** if you need to accelerate or slow down the reading duration.
6. **Preview:** Click **▶ Live Preview** to review the animation, typing simulation, and block timing.
7. **Export:** Click **🎬 EXPORT TO MP4 FILE** to render your video locally.

---

## 💻 Requirements & Dependencies

- **Operating System:** Windows 10 / 11
- **Python:** Version 3.8+ (only if running from source code)

### Required Python Libraries

To run the source code directly, install the required dependencies:

```bash
pip install opencv-python pillow numpy langdetect arabic-reshaper python-bidi
Library Breakdown:
opencv-python: Used for writing and encoding 30 FPS MP4 video files (cv2.VideoWriter).

Pillow (PIL): Provides image drawing capabilities, pixel-width text measurement, and font rendering.

numpy: Handles array manipulations and frame conversions between PIL images and OpenCV matrix formats.

langdetect: Performs real-time language identification on input text strings.

arabic-reshaper: Reshapes Arabic, Persian, Urdu, Pashto, and Kurdish text so contextual letter glyphs connect correctly.

python-bidi: Implements the Unicode Bidirectional Algorithm to properly order Right-to-Left text lines before rendering.

Note: The standalone compiled executable (.exe) for Windows does not require Python or any manual library installation.

🔤 Font Requirements
The application relies on native fonts available in Windows for different writing systems (e.g., Segoe UI, Malgun Gothic, Microsoft YaHei, Leelawadee UI, Myanmar Text, Nirmala UI, Sylfaen, Ebrima).

The application checks C:\Windows\Fonts automatically and gracefully falls back to system defaults if a specific font file is missing.

🌐 Supported Languages (76)
Spanish, English, Italian, French, Portuguese, German, Polish, Ukrainian, Russian, Dutch, Chinese, Japanese, Korean, Arabic, Turkish, Persian, Indonesian, Bengali, Urdu, Filipino, Vietnamese, Hindi, Swahili, Romanian, Punjabi-Pakistan, Punjabi-India, Telugu, Malay, Tamil, Hausa, Thai, Greek, Yoruba, Pashto, Sundanese, Kurdish, Burmese, Amharic, Nepali, Zulu, Afrikaans, Hungarian, Serbian, Czech, Swedish, Hebrew, Bulgarian, Albanian, Belarusian, Armenian, Croatian, Danish, Mongolian, Finnish, Slovak, Norwegian, Lombard, Bosnian, Lithuanian, Pangasinan, Macedonian, Slovenian, Galician, Irish, Estonian, Latin, Catalan, Marathi, Sinhala, Gujarati, Quechua, Georgian, Azerbaijani, Lao, Kazakh, and Malayalam.

📄 Copyright & Credits
© 2026 José Galindo. All rights reserved.

Developed as a professional tool for subtitle automation and multilingual content creation.

Developer: José Galindo

Website: GABRIELS.WORK
