# ISBN Barcode Scanner Web Application

## Overview
A standalone web application that uses your laptop's camera to scan ISBN barcodes from books and display the ISBN number on screen.

## Features
- ✅ Real-time barcode scanning using laptop camera
- ✅ Supports ISBN-10 and ISBN-13 formats
- ✅ Accurate detection for various barcode sizes
- ✅ Two-button interface: "Start Scan" and "Re-scan"
- ✅ Visual scanning guide with animated overlay
- ✅ Automatic ISBN number display upon detection
- ✅ Beautiful, responsive design optimized for laptops
- ✅ No server required - runs directly in browser

## How to Run

### Method 1: Direct File Opening (Simplest)
1. Open the file `isbn-scanner.html` directly in your web browser
2. Double-click the file, or right-click and select "Open with" → Your browser (Chrome, Firefox, Edge, etc.)
3. Allow camera permissions when prompted

### Method 2: Using a Local Server (Recommended for best performance)
If you need to run it with a local server later:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (if you have http-server installed)
npx http-server -p 8000
```

Then open: `http://localhost:8000/isbn-scanner.html`

## How to Use

1. **Start Scanning**
   - Click the "Start Scan" button
   - Allow camera access when your browser prompts you
   - The camera view will appear

2. **Position the Barcode**
   - Hold the book with the ISBN barcode facing the camera
   - Position the barcode within the green frame overlay
   - Keep the book steady and ensure good lighting
   - The barcode should be clear and in focus

3. **Automatic Detection**
   - The app will automatically detect and read the barcode
   - Once detected, the ISBN number will be displayed on screen
   - The camera will stop automatically

4. **Scan Another Book**
   - Click the "Re-scan" button to scan another book
   - This will reset the scanner and allow you to scan again

## Technical Details

### Technologies Used
- **HTML5**: Structure and camera access
- **CSS3**: Modern, responsive styling with animations
- **JavaScript**: Barcode detection logic
- **QuaggaJS**: Powerful barcode scanning library (loaded via CDN)

### Supported Barcode Formats
- EAN-13 (most common for ISBN)
- EAN-8
- UPC
- UPC-E
- Code 128
- Code 39

### Browser Compatibility
Works on modern browsers that support:
- WebRTC (for camera access)
- HTML5 Canvas
- ES6 JavaScript

**Recommended Browsers:**
- Google Chrome (v60+)
- Mozilla Firefox (v55+)
- Microsoft Edge (v79+)
- Safari (v11+)

### Camera Requirements
- Laptop must have a working webcam
- Camera permissions must be granted to the browser
- Adequate lighting for clear barcode visibility

## Troubleshooting

### Camera Not Working
- Ensure your browser has permission to access the camera
- Check if another application is using the camera
- Try refreshing the page
- Check browser console for error messages

### Barcode Not Detected
- Ensure good lighting conditions
- Hold the book steady
- Try different distances from the camera (6-12 inches usually works best)
- Make sure the barcode is clean and not damaged
- Ensure the barcode is within the green frame

### Performance Issues
- Close other applications using the camera
- Try using a different browser
- Ensure your laptop meets minimum requirements
- Check internet connection (needed to load QuaggaJS library on first load)

## File Structure
```
isbn-scanner.html          # Main application file (standalone)
ISBN_SCANNER_README.md     # This documentation file
```

## Privacy & Security
- All processing happens locally in your browser
- No data is sent to external servers
- Camera feed is not recorded or stored
- The app only uses the QuaggaJS library from CDN for barcode detection

## License
This is a standalone application created for personal use.

## Support
For issues or questions, refer to the QuaggaJS documentation:
https://github.com/ericblade/quagga2

---

**Enjoy scanning your book collection! 📚**
