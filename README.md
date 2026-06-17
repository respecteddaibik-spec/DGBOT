# 🤖 DGBOT - AI Chatbot App

A modern, free Progressive Web App (PWA) for an AI Chatbot with a sleek dark interface and gold accents.

## ✨ Features

- 🌙 **Dark Mode UI** - Easy on the eyes with elegant design
- 📱 **Responsive Design** - Works perfectly on mobile, tablet, and desktop
- ⚡ **PWA Ready** - Install as a native app on any device
- 🔌 **Offline Support** - Service Worker for offline functionality
- ⌨️ **Smooth Interactions** - Animated messages and typing indicators
- 🎨 **Customizable** - Easy to style and modify
- 🚀 **Free Hosting** - Ready for GitHub Pages

## 🚀 Quick Start

### Option 1: GitHub Pages (Recommended)

1. Go to repository settings
2. Navigate to **Pages** section
3. Select **Deploy from a branch**
4. Choose `main` branch and `/root` directory
5. Click **Save**
6. Your app will be live at: `https://respecteddaibik-spec.github.io/DGBOT/`

### Option 2: Local Development

```bash
# Clone the repository
git clone https://github.com/respecteddaibik-spec/DGBOT.git

# Open in browser (any local server)
# Using Python 3:
python -m http.server 8000

# Using Node.js (http-server):
npx http-server

# Then visit: http://localhost:8000
```

## 📝 Customization

### Change Bot Responses

Edit the `getAIResponse()` function in `index.html` to add custom responses or integrate with an AI API:

```javascript
async function getAIResponse(userMessage) {
  // Replace with your API endpoint
  const response = await fetch('YOUR_API_ENDPOINT', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ message: userMessage })
  });
  
  const data = await response.json();
  return data.reply;
}
```

### Change Colors

Modify the color scheme in the `<style>` section:
- `#8B0000` - Dark Red
- `#B8860B` - Gold
- `#0f0f0f` - Background Black

### Integrate with APIs

#### OpenAI API
```javascript
const response = await fetch('https://api.openai.com/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'gpt-3.5-turbo',
    messages: [{ role: 'user', content: userMessage }]
  })
});
```

#### Hugging Face API
```javascript
const response = await fetch('https://api-inference.huggingface.co/models/facebook/blenderbot-400M-distill', {
  method: 'POST',
  headers: { Authorization: `Bearer YOUR_API_KEY` },
  body: JSON.stringify({ inputs: userMessage })
});
```

## 📱 Install as App

### On Mobile:
1. Open the app in your browser
2. Tap the menu (three dots) or share button
3. Select "Add to Home Screen" or "Install"
4. The app appears as a native app on your home screen

### On Desktop:
1. Open the app in Chrome/Edge
2. Click the install icon in the address bar
3. Or press Ctrl+Shift+M (Windows) or Cmd+Shift+M (Mac)

## 🎨 Theme

**London Eye Inspired**
- Dark Red: `#8B0000` (Majesty and power)
- Gold: `#B8860B` (Elegance and prestige)
- Black: `#0f0f0f` (Modern and sleek)

## 📦 File Structure

```
DGBOT/
├── index.html          # Main app file
├── manifest.json       # PWA configuration
├── service-worker.js   # Offline support
└── README.md          # This file
```

## 🔧 Browser Support

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

Free to use and modify!

## 🤝 Contributing

Feel free to fork and improve!

---

**Made with ❤️ by respecteddaibik-spec**
