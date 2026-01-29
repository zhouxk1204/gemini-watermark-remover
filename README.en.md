# Gemini Watermark Remover

English | [中文](README.md)

A clean and elegant web tool for automatically removing the semi-transparent white watermark from the bottom-right corner of Gemini AI-generated images.

> 🌟 **Project Name:** `gemini-watermark-remover`

## ✨ Features

- 🎨 **Clean & Fresh Interface** - Modern gradient design with user-friendly experience
- 🚀 **Ready to Use** - No installation required, just double-click the HTML file
- 📱 **Responsive Design** - Perfect for both desktop and mobile devices
- 🖱️ **Drag & Drop Upload** - Support direct drag and drop images to upload area
- 🔧 **Precise Algorithm** - Based on Alpha Map technology for lossless watermark removal
- 📦 **Zero Dependencies** - All resources embedded, no external files needed

## 🚀 Quick Start

```bash
# Clone the project
git clone https://github.com/your-username/gemini-watermark-remover.git

# Enter project directory
cd gemini-watermark-remover

# Open index.html directly in browser
open index.html
```

## 📖 How to Use

1. Download the `index.html` file
2. Double-click to open in browser
3. Click upload area to select image, or drag image directly to the page
4. Click "Remove Watermark" button
5. Click "Download Result" to save the processed image after completion

## 🎯 Project Highlights

- **🎨 Modern Interface** - Clean and fresh design style
- **⚡ Ready to Use** - No dependencies installation needed, just double-click to use
- **🔒 Privacy & Security** - All processing done locally, no data uploaded
- **📱 Cross-platform Compatible** - Support all modern browsers and mobile devices
- **🎯 Precise Algorithm** - Lossless watermark removal based on Alpha Map technology
- **📦 Zero Configuration** - All resources embedded, no external file dependencies

## 🛠️ Technical Implementation

### Core Algorithm

This tool uses precise Alpha Map calculation logic:

- **Smart Detection** - Automatically identify image dimensions and select corresponding watermark template (48x48 or 96x96)
- **Alpha Calculation** - Calculate watermark transparency based on pre-trained Alpha channel data
- **Pixel Inversion** - Use mathematical algorithms to recover original pixels covered by watermark
- **Lossless Processing** - Complete watermark removal while ensuring image quality is not affected

### Tech Stack

- **Frontend Technology** - Pure HTML5 + CSS3 + JavaScript
- **Image Processing** - Canvas API + ImageData manipulation
- **Algorithm Implementation** - Custom Alpha Map pixel inversion algorithm
- **UI Design** - Responsive design + modern gradient effects

## 📋 Supported Formats

- **Input Formats**: JPG, PNG, WebP and other common image formats
- **Output Format**: PNG (ensuring lossless quality)
- **Image Dimensions**: Auto-adaptive, supporting various resolutions

## 🖼️ Interface Preview

- **Fresh Design** - Blue-white gradient background, visually comfortable
- **Frosted Glass Effect** - Modern card design with clear hierarchy
- **Drag & Drop Upload** - Intuitive file upload interaction
- **Real-time Feedback** - Processing status and progress indicators
- **Elegant Animations** - Smooth loading and transition effects

## ⚠️ Usage Notes

- This tool is specifically designed for removing watermarks from Gemini AI-generated images
- If the image doesn't have a Gemini watermark, the processing effect may not be obvious
- Recommended to use in modern browsers for the best experience

## 🤝 Contributing

Welcome to submit Issues and Pull Requests to improve this project!

### Development Environment

```bash
# Clone the project
git clone https://github.com/your-username/gemini-watermark-remover.git

# Enter project directory
cd gemini-watermark-remover

# Open in browser for development
open index.html
```

### Project Structure

```
gemini-watermark-remover/
├── index.html          # Main program file
├── README.md          # Project documentation (Chinese)
├── README.en.md       # Project documentation (English)
```

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

### Disclaimer

- This tool is for learning and research purposes only
- Please comply with relevant laws, regulations and platform terms of use
- Users must ensure they have legal rights to process the images

---

<div align="center">

**⭐ If this project helps you, please give it a Star!**

</div>