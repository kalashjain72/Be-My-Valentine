# 💝 Be My Valentine

An interactive, animated Valentine's Day card web application with beautiful animations and customizable messages.

## ✨ Features

- 🎬 **Smooth Animations**: Powered by GSAP (GreenSock Animation Platform) for fluid, professional animations
- 💌 **Personalized Messages**: Easy customization through JSON configuration
- 🎈 **Interactive Elements**: Animated balloons, hearts, and decorative elements
- 📱 **Responsive Design**: Works on desktop and mobile devices
- 🎨 **Beautiful UI**: Modern, eye-catching design with smooth transitions
- 🔄 **Replay Functionality**: Watch the animation again with a single click
- 📄 **Multi-page Experience**: Includes a second page for additional interactions

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Installation

1. Clone or download this repository:
   ```bash
   git clone <repository-url>
   cd Be-My-Valentine
   ```

2. Open `index.html` in your web browser, or use a local server:
   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Node.js (with http-server)
   npx http-server

   # Using PHP
   php -S localhost:8000
   ```

3. Navigate to `http://localhost:8000` in your browser

## 🎨 Customization

Customize the Valentine's Day card by editing `customize.json`:

```json
{
  "name": "Your Name",
  "greetingText": "Your custom greeting message",
  "wishText": "Your Valentine's Day wish message",
  "imagePath": "img/your-image.jpg"
}
```

### Customization Options

- **name**: The recipient's name (appears in the greeting)
- **greetingText**: A personalized greeting message
- **wishText**: Your Valentine's Day wish message
- **imagePath**: Path to the image you want to display (place images in the `img/` folder)

### Adding Your Own Images

1. Place your images in the `img/` folder
2. Update the `imagePath` in `customize.json` to point to your image
3. Ensure the image is in a web-friendly format (JPG, PNG, GIF, SVG)

## 📁 Project Structure

```
Be-My-Valentine/
├── index.html          # Main HTML file
├── page2.html          # Second page for additional interactions
├── customize.json      # Configuration file for personalization
├── LICENSE             # GNU GPL v3 License
├── README.md           # This file
├── img/                # Image assets
│   ├── balloon.svg
│   ├── heart.svg
│   ├── happy.svg
│   ├── smiling.svg
│   ├── music-note.svg
│   ├── valentine.jpg
│   ├── vector.jpg
│   └── image1-7.gif   # Animated GIFs
├── style/
│   └── style.css       # Main stylesheet
└── script/
    └── main.js         # Animation logic and timeline
```

## 🛠️ Technologies Used

- **HTML5**: Structure and markup
- **CSS3**: Styling and visual effects
- **JavaScript (ES6)**: Animation logic and interactivity
- **GSAP (GreenSock Animation Platform)**: Professional animation library
- **Babel Standalone**: JavaScript transpilation

## 🎯 How It Works

The application uses GSAP's TimelineMax to create a sequence of animations:

1. **Greeting Phase**: Personalized greeting with the recipient's name
2. **Message Phase**: Animated text message with character-by-character reveal
3. **Story Phase**: Sequential text animations telling a story
4. **Wish Phase**: Final Valentine's Day wish with image
5. **Celebration Phase**: Animated balloons and decorative elements
6. **Conclusion**: Option to replay or proceed to the next page

## 📝 License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## 💡 Tips

- For best results, use images with dimensions around 400x400 pixels or larger
- Test your customizations in a browser before sharing
- The animation timeline can be adjusted in `script/main.js` if you want to modify timing
- Ensure all image paths in `customize.json` are correct relative to the project root

## 🤝 Contributing

Feel free to fork this project and customize it for your own Valentine's Day messages!

## 📧 Support

If you encounter any issues or have questions, please open an issue in the repository.

---

Made with ❤️ for Valentine's Day
