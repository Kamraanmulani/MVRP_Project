# 🔬 IMAGE SEGMENTATION & MORPHOLOGICAL PROCESSING OBJECT DETECTION

Advanced image analysis platform for object detection through classical computer vision pipelines, featuring morphological operations and precise feature extraction.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![Flask](https://img.shields.io/badge/Flask-2.0%2B-green?style=flat-square&logo=flask)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

---

## 📋 Overview

This project implements a professional-grade **image segmentation and morphological processing system** that provides:

1. **🔬 Image Segmentation Pipeline** - 8-step morphological analysis for precise object detection and measurement
2. **📊 Feature Extraction** - Detailed morphological and geometric analysis of detected objects

Perfect for scientific research, quality control, image analysis, and automated visual inspection tasks.

---

## ✨ Key Features

### Image Segmentation & Processing
- ✅ **8-Step Processing Pipeline**: Grayscale → Histogram Equalization → Median Filter → Otsu Thresholding → Noise Removal → Morphology → Labeling → Feature Extraction
- 📊 **Detailed Metrics**: Area, perimeter, eccentricity, solidity, Euler number per object
- 📐 **Real-world Measurement**: Calibration support for physical unit conversion (cm, mm, inches, µm)
- 🎨 **Full Visualization**: Step-by-step processing visualization with morphological comparisons
- 📥 **CSV Export**: Download feature data for further analysis
- 🔧 **Morphological Operations**: Erosion, dilation, opening, closing

### Web Interface
- 🎨 **Modern UI**: Clean, responsive design
- 📤 **Drag & Drop**: Easy image upload with preview
- ⚙️ **Real-time Settings**: Adjust thresholds and parameters on-the-fly
- 📱 **Mobile Compatible**: Responsive layout for all devices
- 🔍 **Interactive Lightbox**: Zoom and inspect details
- 📊 **Live Statistics**: Animated counters and result cards

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip or conda
- ~500MB disk space

### Installation

```bash
# Clone the repository
git clone https://github.com/Kamraanmulani/MVRP_Project.git
cd MVRP_Project

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```

Open your browser and navigate to: **http://localhost:5000**

---

## 📖 Usage Guide

### Image Processing & Segmentation

1. **Upload Image** - Drag & drop or click to upload PNG, JPG, BMP, or TIFF
2. **Configure Settings**:
   - **Min Object Size**: Filter out noise (default: 100 px²)
   - **SE Radius**: Structuring element size for morphology (1-10)
   - **Calibration**: Optional - measure known objects for real-world units
3. **Run Analysis** - Click "Analyse Image"
4. **View Results**:
   - 📊 Summary statistics
   - 🔬 8 processing steps visualization
   - 🧬 Morphological operations comparison
   - 📋 Sortable feature table with export to CSV

---

## 🏗️ Project Architecture

```
VisionPipe/
├── app.py                      # Flask web server & API routes
├── pipeline_api.py             # 8-step image processing pipeline
├── program1_preprocessing.py   # Histogram equalization & filtering
├── program2_thresholding.py    # Otsu & manual thresholding
├── program3_region_labeling.py # Connected component analysis
├── program4_morphology.py      # Morphological operations
├── program5_feature_extraction.py  # Feature extraction
├── program6_full_pipeline.py   # Complete pipeline
├── requirements.txt            # Python dependencies
├── templates/
│   └── index.html             # Main UI template
├── static/
│   ├── style.css              # Styling & animations
│   └── script.js              # Frontend interactivity
└── uploads/                   # Temporary image storage
```

---

## 📦 Dependencies

| Package | Purpose | Version |
|---------|---------|---------|
| **Flask** | Web framework | 2.0+ |
| **OpenCV (cv2)** | Image processing & segmentation | 4.5+ |
| **scikit-image** | Advanced image analysis | 0.18+ |
| **NumPy** | Numerical computing | 1.19+ |
| **Matplotlib** | Visualization | 3.3+ |
| **Pillow** | Image handling | 8.0+ |
| **SciPy** | Scientific computing | 1.5+ |

For full details, see `requirements.txt`

---

## 🎯 Use Cases

### Scientific Research
- Cell counting and morphological analysis
- Particle detection in microscopy
- Grain size analysis
- Morphological measurements
- Statistical analysis of samples

### Quality Control
- Manufacturing inspection
- Defect detection
- Product counting & sizing
- Consistency verification

### Image Analysis
- Medical image pre-processing
- Histology slide analysis
- Particle analysis
- Biological specimen inspection
- Surface defect detection

### Computer Vision Projects
- Feature extraction pipelines
- Image segmentation benchmarking
- ML model training data preparation
- Binary image analysis

---

## 🔧 API Reference

### POST `/api/process`
Run image segmentation and feature extraction pipeline

**Parameters:**
```json
{
  "image": "file",
  "min_size": 100,
  "se_radius": 3,
  "pixels_per_unit": null,
  "unit": "cm"
}
```

**Response:**
```json
{
  "success": true,
  "steps": [...],
  "features": [...],
  "stats": {...},
  "morphology": {...}
}
```

### POST `/api/sample`
Run pipeline on built-in sample image

**Parameters:**
```json
{
  "min_size": 100,
  "se_radius": 3
}
```

**Response:**
```json
{
  "success": true,
  "steps": [...],
  "features": [...],
  "stats": {...}
}
```

---

## 📊 The 8-Step Pipeline Explained

1. **Grayscale Conversion** - Convert RGB to grayscale for processing
2. **Histogram Equalization** - Enhance contrast for better segmentation
3. **Median Filtering** - Remove salt-and-pepper noise
4. **Otsu Thresholding** - Automatic binary segmentation
5. **Noise Removal** - Filter small objects using morphology
6. **Morphological Closing** - Fill holes and connect regions
7. **Connected Component Labeling** - Identify individual objects
8. **Feature Extraction** - Calculate morphological properties

---

## 📐 Feature Measurements

For each detected object, the system extracts:

- **Area (px²)** - Object pixel count
- **Perimeter (px)** - Object boundary length
- **Eccentricity** - Circularity measure (0-1)
- **Solidity** - Fill ratio (0-1)
- **Euler Number** - Topology measure
- **Real-world Units** - Calibrated measurements

---

## 🎨 Customization

### Modify Pipeline Steps
Edit `pipeline_api.py` to adjust:
- Threshold values
- Morphological operations
- Feature extraction metrics
- Image processing parameters

### Adjust Processing Parameters
Edit individual program files:
- `program1_preprocessing.py` - Histogram & filter settings
- `program2_thresholding.py` - Threshold values
- `program4_morphology.py` - Morphological operations

### Customize Frontend
Edit `templates/index.html` and `static/` files to:
- Change colors and themes
- Add new UI elements
- Modify layouts
- Adjust form parameters

---

## 🚀 Performance Tips

| Task | Optimization |
|------|--------------|
| **Faster Processing** | Reduce image size or increase SE radius |
| **Better Segmentation** | Adjust min_size parameter |
| **Cleaner Results** | Increase SE radius for morphology |
| **Real-world Accuracy** | Calibrate with known object size |

---

## 📊 Results & Output

### Pipeline Results Include:
- ✅ 8 processing step visualizations
- ✅ Feature measurements (area, perimeter, etc.)
- ✅ Morphological operation comparisons
- ✅ CSV export for data analysis
- ✅ Real-world unit conversions
- ✅ Object statistics (count, sizes, etc.)

### Visualizations Provided:
- ✅ Original image
- ✅ Grayscale conversion
- ✅ Histogram equalized
- ✅ Filtered image
- ✅ Binary segmentation
- ✅ Noise removed
- ✅ Morphology applied
- ✅ Labeled objects with boundaries

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Poor segmentation | Adjust Otsu threshold or min_size |
| Fragmented objects | Increase SE radius for morphology |
| Over-segmentation | Increase min_size parameter |
| Memory error | Reduce image size |
| Port 5000 in use | Change port in `app.py`: `app.run(port=5001)` |

---

## 📚 Documentation

- 🏗️ [Architecture Details](./ARCHITECTURE_DIAGRAMS.html)
- 📖 [Program Documentation](./IMPLEMENTATION_SUMMARY.md)
- 🚀 [Getting Started Guide](./GETTING_STARTED.md)

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contributing Guidelines:
- Follow PEP 8 style guide
- Add docstrings to functions
- Test changes locally
- Update README for new features

---

## 📄 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

MIT License allows:
- ✅ Commercial use
- ✅ Modification
- ✅ Distribution
- ✅ Private use

---

## 👤 Author

**Kamraan Mulani**
- GitHub: [@Kamraanmulani](https://github.com/Kamraanmulani)
- Email: [your-email@example.com]

---

## 🙏 Acknowledgments

- **OpenCV** - Image processing library
- **scikit-image** - Advanced image analysis
- **Flask** - Web framework
- **NumPy & SciPy** - Numerical computing
- Community for feedback and features

---

## 📞 Support & Contact

Have questions or found a bug?

- 🐛 [Open an Issue](https://github.com/Kamraanmulani/MVRP_Project/issues)
- 💬 [Discussions](https://github.com/Kamraanmulani/MVRP_Project/discussions)
- 📧 Email: [your-email@example.com]

---

## 🗺️ Roadmap

### v2.0 (Planned)
- [ ] Batch processing API
- [ ] Real-time video stream processing
- [ ] Advanced filtering options
- [ ] Custom kernel support
- [ ] WebSocket for live updates
- [ ] 3D morphological operations

### v1.5 (Current)
- [x] Web-based interface
- [x] Multi-step pipeline visualization
- [x] Export to CSV
- [x] Real-world calibration
- [x] Morphological operations

---

## 📈 Statistics

```
Lines of Code:        ~1500+
Processing Steps:     8
Supported Formats:    6 (PNG, JPG, BMP, TIFF, WEBP, GIF)
Feature Metrics:      7+ per object
Execution Time:       1-3 seconds
Max Upload Size:      32 MB
```

---

**Made with ❤️ for Image Processing & Computer Vision**

*Last Updated: April 2026*

---

## ✨ Key Features

### Pipeline Mode
- ✅ **8-Step Processing Pipeline**: Grayscale → Histogram Equalization → Median Filter → Otsu Thresholding → Noise Removal → Morphology → Labeling → Feature Extraction
- 📊 **Detailed Metrics**: Area, perimeter, eccentricity, solidity, Euler number per object
- 📐 **Real-world Measurement**: Calibration support for physical unit conversion (cm, mm, inches, µm)
- 🎨 **Full Visualization**: Step-by-step processing visualization with morphological comparisons
- 📥 **CSV Export**: Download feature data for further analysis

### YOLO Detection Mode
- ⚡ **Fast Mode**: 416px resolution, ~50ms inference (optimized for speed)
- 🎯 **Accurate Mode**: 640px resolution, ~100ms inference (optimized for precision)
- 🏆 **80+ Object Classes**: Detect people, cars, animals, household items, etc.
- 🖼️ **Annotated Results**: Bounding boxes with confidence scores
- 📊 **Class Distribution**: Automatic object counting by class
- 🚀 **GPU Acceleration**: Automatic GPU support with fallback to CPU

### Frontend
- 🎨 **Modern UI**: Clean, responsive design with dark mode ready
- 📤 **Drag & Drop**: Easy image upload with preview
- ⚙️ **Real-time Settings**: Adjust thresholds and parameters on-the-fly
- 📱 **Mobile Compatible**: Responsive layout for all devices
- 🔍 **Interactive Lightbox**: Zoom and inspect details
- 📊 **Live Statistics**: Animated counters and result cards

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip or conda
- ~1.5GB disk space (for YOLOv8 model)

### Installation

```bash
# Clone the repository
git clone https://github.com/Kamraanmulani/MVRP_Project.git
cd MVRP_Project

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```

Open your browser and navigate to: **http://localhost:5000**

---

## 📖 Usage Guide

### Pipeline Mode (Classical Computer Vision)

1. **Upload Image** - Drag & drop or click to upload PNG, JPG, BMP, or TIFF
2. **Configure Settings**:
   - **Min Object Size**: Filter out noise (default: 100 px²)
   - **SE Radius**: Structuring element size for morphology (1-10)
   - **Calibration**: Optional - measure known objects for real-world units
3. **Run Analysis** - Click "Analyse Image"
4. **View Results**:
   - 📊 Summary statistics
   - 🔬 8 processing steps visualization
   - 🧬 Morphological operations comparison
   - 📋 Sortable feature table with export to CSV

### YOLO Mode (Deep Learning)

1. **Upload Image** - Same as pipeline mode
2. **Select Detection Mode**:
   - ⚡ **Fast**: Prioritizes speed (default)
   - 🎯 **Accurate**: Prioritizes precision
3. **Run Detection** - Click "Detect Objects"
4. **View Results**:
   - 🖼️ Annotated image with bounding boxes
   - 📊 Detection statistics (total objects, classes found, inference time)
   - 📊 Class distribution chart
   - 🔍 Detailed detection table with confidence scores

---

## 🏗️ Project Architecture

```
VisionPipe/
├── app.py                      # Flask web server & API routes
├── pipeline_api.py             # 8-step image processing pipeline
├── yolo_detector.py            # YOLOv8 object detection module
├── requirements.txt            # Python dependencies
├── templates/
│   └── index.html             # Main UI template
├── static/
│   ├── style.css              # Styling & animations
│   └── script.js              # Frontend interactivity
└── uploads/                   # Temporary image storage
```

---

## 📦 Dependencies

| Package | Purpose | Version |
|---------|---------|---------|
| **Flask** | Web framework | 2.0+ |
| **OpenCV (cv2)** | Image processing | 4.5+ |
| **scikit-image** | Advanced analysis | 0.18+ |
| **NumPy** | Numerical computing | 1.19+ |
| **Ultralytics** | YOLOv8 models | Latest |
| **Matplotlib** | Visualization | 3.3+ |
| **Pillow** | Image handling | 8.0+ |

For full details, see `requirements.txt`

---

## 🎯 Use Cases

### Scientific Research
- Cell counting and analysis
- Particle detection in microscopy
- Morphological measurements
- Statistical analysis of samples

### Quality Control
- Manufacturing inspection
- Defect detection
- Product counting
- Consistency verification

### Computer Vision Projects
- Object detection benchmarking
- Feature extraction pipelines
- Real-time analysis systems
- ML model training data preparation

### Image Analysis
- Medical imaging pre-processing
- Satellite image analysis
- Document scanning & OCR preparation
- Biological specimen analysis

---

## 🔧 API Reference

### POST `/api/process`
Run classical image pipeline

**Parameters:**
```json
{
  "image": "file",
  "min_size": 100,
  "se_radius": 3,
  "pixels_per_unit": null,
  "unit": "cm"
}
```

**Response:**
```json
{
  "success": true,
  "steps": [...],
  "features": [...],
  "stats": {...},
  "morphology": {...}
}
```

### POST `/api/yolo`
Run YOLO object detection

**Parameters:**
```json
{
  "image": "file",
  "mode": "fast"  // or "accurate"
}
```

**Response:**
```json
{
  "success": true,
  "detections": [...],
  "image_annotated": "data:image/png;base64,...",
  "stats": {
    "total_objects": 5,
    "classes_found": 2,
    "inference_time_ms": 45.23
  },
  "class_counts": {"person": 3, "dog": 2}
}
```

---

## 🎨 Customization

### Modify Pipeline Steps
Edit `pipeline_api.py` to adjust:
- Threshold values
- Morphological operations
- Feature extraction metrics

### Adjust YOLO Parameters
Edit `yolo_detector.py` to change:
- Confidence thresholds
- IoU thresholds
- Input image sizes
- Line widths and colors

### Customize Frontend
Edit `templates/index.html` and `static/` files to:
- Change colors and themes
- Add new UI elements
- Modify layouts
- Add keyboard shortcuts

---

## 🚀 Performance Tips

| Task | Optimization |
|------|--------------|
| **Fast Detection** | Use YOLO fast mode (416px) |
| **Better Accuracy** | Use YOLO accurate mode (640px) |
| **Large Images** | Use smaller image sizes in settings |
| **Batch Processing** | Call API multiple times |
| **GPU Usage** | Ensure CUDA drivers installed |

---

## 📊 Results & Output

### Pipeline Results Include:
- ✅ Processing step visualizations
- ✅ Feature measurements (area, perimeter, etc.)
- ✅ Morphological comparisons
- ✅ CSV export for analysis
- ✅ Real-world unit conversions

### YOLO Results Include:
- ✅ Annotated image with bounding boxes
- ✅ Detection list with confidence scores
- ✅ Class distribution statistics
- ✅ Per-object position and size data

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Model not downloading | Check internet, clear `.cache/yolo` folder |
| Slow inference | Use fast mode or smaller image size |
| Memory error | Reduce image size or restart server |
| CUDA not found | Falls back to CPU automatically |
| Port 5000 in use | Change port in `app.py` line: `app.run(port=5001)` |

---

## 📚 Documentation

- 📖 [Full API Documentation](./API.md)
- 🏗️ [Architecture Details](./ARCHITECTURE_DIAGRAMS.html)
- 🚀 [Deployment Guide](./DEPLOYMENT.md)
- 🎯 [YOLO Model Cards](https://github.com/ultralytics/yolov8)

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contributing Guidelines:
- Follow PEP 8 style guide
- Add docstrings to functions
- Test changes locally
- Update README for new features

---

## 📄 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

MIT License allows:
- ✅ Commercial use
- ✅ Modification
- ✅ Distribution
- ✅ Private use

---

## 👤 Author

**Kamraan Mulani**
- GitHub: [@Kamraanmulani](https://github.com/Kamraanmulani)
- Email: [your-email@example.com]

---

## 🙏 Acknowledgments

- **OpenCV** - Image processing library
- **scikit-image** - Advanced image analysis
- **Ultralytics** - YOLOv8 framework
- **Flask** - Web framework
- Community for feedback and features

---

## 📞 Support & Contact

Have questions or found a bug?

- 🐛 [Open an Issue](https://github.com/Kamraanmulani/MVRP_Project/issues)
- 💬 [Discussions](https://github.com/Kamraanmulani/MVRP_Project/discussions)
- 📧 Email: [your-email@example.com]

---

## 🗺️ Roadmap

### v2.0 (Planned)
- [ ] Batch processing API
- [ ] Real-time video stream processing
- [ ] Advanced filtering options
- [ ] Custom model support
- [ ] WebSocket for live updates

### v1.5 (Current)
- [x] YOLO object detection
- [x] Multi-mode analysis
- [x] Export to CSV
- [x] GPU acceleration

---

## 📈 Statistics

```
Lines of Code:        ~1500+
Processing Steps:     8
Supported Formats:    6 (PNG, JPG, BMP, TIFF, WEBP, GIF)
YOLO Classes:         80+
Execution Time:       1-3 seconds (pipeline), 50-100ms (YOLO)
Max Upload Size:      32 MB
```

---

**Made with ❤️ for Computer Vision Enthusiasts**

*Last Updated: April 2026*
