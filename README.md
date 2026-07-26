# 🎵 DJ Light Play - Sound-Reactive Light Show

An interactive web-based DJ light controller that responds to music with dynamic animations, color-changing visualizations, and immersive visual effects. Perfect for parties, events, or just having fun with music.

## ✨ Features

- **Sound-Reactive Animations** - Visualizations respond in real-time to audio frequencies and beats
- **Dynamic Light Effects** - Colors shift with the music using HSL color spectrum
- **Circular Frequency Display** - 360° frequency bars radiating from center
- **Particle System** - Animated particles orbit and pulse with the music
- **Wave Circles** - Concentric sound waves expand with audio intensity
- **Reflection Effect** - One-click mirror/reflection effect for artistic visuals
- **Full-Screen Canvas** - Immersive full-screen visualization experience
- **Audio Upload** - Upload any MP3, WAV, or audio file
- **Responsive** - Works on all screen sizes
- **No External Dependencies** - Pure HTML5, Canvas, Web Audio API, and React

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/dj-light-play.git
cd dj-light-play

# Install dependencies
npm install

# Start the development server
npm start
```

The app will open at `http://localhost:3000`

## 📖 Usage

1. **Upload Audio**: Click "Upload Audio File" and select an MP3, WAV, or other audio format
2. **Play Music**: Click the "Play" button to start the music and light show
3. **Pause**: Click "Pause" to stop the visualization
4. **Reflection Effect**: Click "Reflection" button to enable/disable the mirror effect
5. **Full Screen**: Press `F11` for full-screen immersive experience

## 🎨 How It Works

### Web Audio API
The application uses the Web Audio API's `AnalyserNode` to extract frequency data from the playing audio in real-time.

### Visualizations

- **Frequency Bars**: 128 frequency bins are displayed as radiating bars around the center circle
- **Color Spectrum**: Each bar uses a dynamic hue calculated from its position and time
- **Particle Effects**: 20 particles orbit the center, scaling with audio amplitude
- **Wave Rings**: 5 concentric circles pulse outward with sound intensity
- **Reflection**: A semi-transparent vertical mirror creates symmetry when enabled

### Animation Loop
The canvas updates at 60 FPS using `requestAnimationFrame` for smooth animations.

## 🛠️ Technical Stack

- **React 18+** - Component framework
- **HTML5 Canvas** - Graphics rendering
- **Web Audio API** - Audio analysis and frequency extraction
- **CSS3** - Styling and effects
- **JavaScript ES6+** - Modern JavaScript

## 📁 Project Structure

```
dj-light-play/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   └── DJLightPlay.jsx
│   ├── App.js
│   └── index.js
├── package.json
├── README.md
└── .gitignore
```

## ⚙️ Configuration

### Analyzer Settings
Modify these in the component to customize the visualization:

```javascript
analyzerRef.current.fftSize = 256;  // Frequency bins (128, 256, 512, 1024...)
```

### Color Schemes
Edit the color values in the drawing functions:
- `ctx.fillStyle` - Fill colors
- `ctx.strokeStyle` - Line colors
- HSL values for dynamic hues

### Performance
Adjust for your system:
- Reduce particle count (change `20` in particle loop)
- Lower FFT size for faster processing
- Adjust canvas clear opacity for motion blur effect

## 🎯 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

Requires Web Audio API support and modern Canvas capabilities.

## 📱 Mobile Support

Works on mobile browsers with audio upload support:
- iOS Safari (iOS 14.5+)
- Android Chrome

Note: Some audio formats may not be supported on all devices.

## 🎓 Learning Resources

### Web Audio API
- [MDN Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
- [Web Audio API Spec](https://www.w3.org/TR/webaudio/)

### Canvas Graphics
- [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [Canvas Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)

### React
- [React Documentation](https://react.dev)
- [React Hooks](https://react.dev/reference/react)

## 🔧 Customization

### Add More Visualizations

Edit `DJLightPlay.jsx` to add new effects:

```javascript
// Add new animated element
ctx.fillStyle = `rgba(200, 100, 255, ${average / 255 * 0.5})`;
ctx.fillRect(x, y, width, height);
```

### Change Colors

Modify the color calculations:
```javascript
const hue = (i / barCount * 360 + Date.now() / 50) % 360;
ctx.strokeStyle = `hsl(${hue}, 100%, 50%)`;
```

### Adjust Sensitivity

Control how responsive visualizations are to audio:
```javascript
const radius = baseRadius + (value / 255) * 150;  // Change multiplier
```

## 🐛 Troubleshooting

### No Audio Playing
- Check browser console for errors
- Ensure audio file is in a supported format (MP3, WAV, OGG)
- Verify Web Audio API is supported in your browser
- Check browser permissions for audio access

### Visualizations Not Responding
- Ensure audio is actually playing (not paused)
- Check if browser has autoplay restrictions
- Try a different audio file
- Refresh the page and try again

### Performance Issues
- Reduce FFT size or particle count
- Close other tabs using audio
- Try a different browser
- Use smaller audio file

## 📝 License

MIT License - Feel free to use this in your projects!

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Development
```bash
npm run dev      # Start dev server
npm run build    # Build for production
npm run test     # Run tests
```

## 🎉 Future Enhancements

- [ ] Preset animations/themes
- [ ] Microphone input support
- [ ] Recording feature
- [ ] More shape variations
- [ ] Frequency band visualization
- [ ] Keyboard shortcuts
- [ ] Settings persistence
- [ ] Multiple color palettes
- [ ] Beat detection algorithm
- [ ] Playlist support

## 💡 Ideas & Feedback

Have ideas for new features? Found a bug? Open an issue or reach out!

## 🎵 Have Fun!

Enjoy creating amazing light shows with your favorite music! 🎶✨

---

Made with ❤️ for music lovers and visual artists.
