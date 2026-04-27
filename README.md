# مجلس (Majlis) - Arabic Majlis 3D Configurator

A browser-based 3D configurator for traditional Arabic Majlis furniture, enabling upholsterers and customers to visualize custom orders before production.

## 🎯 Purpose

Traditional Majlis cushions (Takka/مساند, Tand/تند, Mahad/مهود) are custom-ordered in Souq Waqif (Doha), Downtown Dubai, and across the Gulf. This tool provides:
- Real-time 3D visualization
- Accurate fabric consumption calculations
- Exportable cut lists for production
- Client approval workflows

## ✨ Features

- **3D Visualization**: Interactive Three.js-based 3D model viewer
- **Multiple Majlis Types**: Takka (back cushions), Tand (floor cushions), Mahad (full set)
- **Configurable Dimensions**: Length (100-400cm), Width (50-150cm), Height (30-70cm)
- **Fabric Selection**: Sadu patterns, Velvet, Cotton, Silk
- **Fill Density Control**: Adjustable cushion fill density (20-100%)
- **Color Customization**: Full color picker for fabric
- **Cut List Generation**: Automatic calculation of fabric requirements
- **Export Options**: JSON model export and text-based cut lists

## 🛠 Tech Stack

- **3D Engine**: Three.js
- **UI Framework**: Bootstrap 5
- **Language**: HTML5, CSS3, JavaScript (ES6+)
- **Font**: Amiri (Arabic typography)

## 🚀 Usage

### Running the Application

Simply open `index.html` in a modern web browser. No server required!

```bash
# Option 1: Direct file open
open index.html

# Option 2: Local server (recommended for full functionality)
python -m http.server 8000
# Then visit http://localhost:8000
```

### Using the Configurator

1. **Select Majlis Type**: Choose between Takka, Tand, or Mahad
2. **Adjust Dimensions**: Use sliders to set length, width, and height
3. **Choose Fabric**: Select fabric type (Sadu, Velvet, Cotton, Silk)
4. **Set Fill Density**: Adjust cushion fill density
5. **Pick Color**: Use color picker for fabric color
6. **View 3D Model**: Rotate and zoom the 3D preview
7. **Export**: Download 3D model configuration or cut list

## 📐 Cut List Features

The cut list automatically calculates:
- Fabric consumption in cm² and m²
- Fill material volume in liters
- Individual piece dimensions with seam allowances
- Total material requirements

## 🌍 Target Regions

- KSA (Saudi Arabia)
- Qatar
- UAE (United Arab Emirates)
- Kuwait

## 🤝 Contributing

This project welcomes contributions from:
- 3D web developers (Three.js expertise)
- Fabric pattern designers (Sadu, Shmaq textures)
- UI/UX designers (Arabic RTL interfaces)
- Upholstery professionals (production workflows)

## 🎨 Customization

### Adding New Fabric Patterns

To add new fabric patterns, modify the `addSaduPattern()` function in `index.html`:

```javascript
function addCustomPattern(length, width, height, group) {
    // Your custom pattern logic here
}
```

### Adding New Majlis Types

Extend the majlis type selector and add corresponding geometry in the `updateMajlis()` function.

## 📄 License

MIT License - Open source for the Gulf craftsmanship community

## 🔮 Future Enhancements

- [ ] Export to STL/OBJ for 3D printing
- [ ] Integration with upholstery production software
- [ ] AR preview using WebXR
- [ ] Multi-language support (English, Arabic)
- [ ] Price estimation based on materials
- [ ] Save/load configurations
- [ ] Share via URL
- [ ] Integration with fabric suppliers
