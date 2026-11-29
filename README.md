# ASCII Studio Pro 🎨

A browser-based photo-to-ASCII art generator built using **HTML, CSS, and JavaScript**. Transform ordinary photographs into detailed ASCII artwork using different character palettes, image-enhancement controls, and color modes.

The application processes images directly in the browser using the HTML Canvas API, without requiring a backend or external libraries.

## ✨ Features

- **Photo Upload** – Upload images from your local device.
- **Drag & Drop** – Drag images directly into the upload area.
- **Live ASCII Conversion** – Convert images into ASCII characters.
- **Original Photo Preview** – View the uploaded image alongside the generated output.
- **Adjustable Character Width** – Control the level of ASCII detail.
- **Multiple Character Palettes**
  - Ultra Detail
  - Classic
  - Block Shades
  - Minimal
  - Binary
  - Custom Characters
- **Image Enhancement**
  - Brightness adjustment
  - Contrast adjustment
  - Sharpness control
- **Color Modes**
  - Monochrome
  - Original Photo Colors
  - Terminal Green
- **Display Controls**
  - Character size adjustment
  - Brightness inversion
  - Colored character rendering
- **Multiple Preview Modes**
  - Split View
  - ASCII Only
  - Photo Only
- **Export Options**
  - Copy ASCII artwork to clipboard
  - Download artwork as `.txt`
  - Export artwork as `.png`
- **Responsive Design** – Works on desktop, tablet, and mobile screens.
- **Privacy Focused** – Images are processed locally in the browser.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling, layout, responsiveness, and UI design |
| JavaScript | Image processing and interactive functionality |
| Canvas API | Pixel analysis and image manipulation |
| FileReader API | Reading uploaded images locally |
| DOM API | Updating previews and application controls |

## 📸 How It Works

The application converts images into ASCII characters using pixel brightness.

### 1. Image Upload

The user selects an image or drags it into the upload area. JavaScript reads the image using the `FileReader` API.

### 2. Canvas Processing

The image is drawn onto an HTML Canvas and resized according to the selected character width.

### 3. Pixel Analysis

The application analyzes individual pixels and calculates their brightness using a weighted luminance formula:

```javascript
const luminance =
    (0.2126 * r +
     0.7152 * g +
     0.0722 * b) / 255;
```

### 4. Character Mapping

Brightness values are mapped to ASCII characters.

- Dark pixels → Dense characters
- Medium brightness → Intermediate characters
- Bright pixels → Lighter characters

### 5. ASCII Rendering

The generated characters are displayed using a monospace font to maintain consistent spacing and preserve the image's proportions.

## 🚀 Getting Started

### Prerequisites

- A modern web browser
- Visual Studio Code (recommended)

No additional frameworks, libraries, or package installations are required.

### Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/ascii-studio-pro.git
```

2. Navigate to the project directory:

```bash
cd ascii-studio-pro
```

3. Open the project in Visual Studio Code:

```bash
code .
```

4. Open `index.html` using Live Server, or open the file directly in your browser.

## 🎮 How to Use

1. Open ASCII Studio Pro in your browser.
2. Click **Choose Photo** or drag and drop an image.
3. View the original image in the preview panel.
4. Adjust character width for more or less detail.
5. Select a character palette.
6. Adjust brightness, contrast, and sharpness.
7. Choose your preferred color mode.
8. Switch between Split View, ASCII Only, or Photo Only.
9. Copy or export your finished ASCII artwork.

## ⚙️ Recommended Settings

| Setting | Recommended Value |
|---|---|
| Character Width | 280–360 |
| Palette | Ultra Detail |
| Color Mode | Original Photo Colors |
| Sharpness | 1 |
| Contrast | 1.20 |
| Character Size | 4–5 px |

For portrait photographs, higher character widths generally help preserve facial features and details.

## 📁 Project Structure

```text
ascii-studio-pro/
│
├── index.html
└── README.md
```

The entire application is contained in a single HTML file, including its CSS styling and JavaScript logic.

## 🔒 Privacy

ASCII Studio Pro is designed to process images locally in the user's browser.

- Images are not intentionally sent to an external server.
- No backend server is required.
- No account registration is required.
- Uploaded images are processed using browser APIs.

## 🎯 Project Objective

The goal of this project is to demonstrate how image processing, pixel brightness analysis, character mapping, and front-end technologies can be combined to create an interactive visual application.

It also provides practical experience with JavaScript DOM manipulation, Canvas rendering, event handling, responsive layouts, and browser-based file processing.

## 👨‍💻 Author

**Your Name**

Front-End Development Project

## 📄 License

This project is open source and available for personal learning and modification. You may add an appropriate license, such as the MIT License, if you intend to distribute it publicly.
