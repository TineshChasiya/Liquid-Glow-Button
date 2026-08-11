# ✨ Liquid Glow Button

A modern **Liquid Glow Button** built using pure **HTML and CSS**.

This project features a smooth glowing effect, glassmorphism-style design, hover animation, and a breathing glow effect — without JavaScript.

## 🎨 Preview

A beautiful animated button with:

* 💎 Glassmorphism effect
* ✨ Cyan and purple glow
* 🖱️ Smooth hover animation
* 🌊 Liquid-style visual effect
* 💡 Breathing glow animation
* ⚡ Pure HTML & CSS
* 🚫 No JavaScript required

## 🚀 Technologies Used

* HTML5
* CSS3
* CSS Animations
* CSS Transitions
* CSS Box Shadow
* Backdrop Filter

## 📁 Project Structure

```text
Liquid-Glow-Button/
│
├── index.html
└── style.css
```

## 🛠️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/Liquid-Glow-Button.git
```

2. Open the project folder.

3. Open `index.html` in your browser.

That's it! 🎉

## 💻 HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Liquid Glow Button</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <button class="liquid-btn">Hover Me</button>

</body>
</html>
```

## 🎨 CSS

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: #0d0d1a;
    font-family: "Segoe UI", sans-serif;
}

.liquid-btn {
    position: relative;
    padding: 18px 40px;
    font-size: 1.2rem;
    font-weight: 600;
    color: #ffffff;
    background: rgba(255, 255, 255, 0.05);
    border: 2px solid rgba(0, 243, 255, 0.4);
    border-radius: 50px;
    cursor: pointer;
    outline: none;
    letter-spacing: 1px;
    backdrop-filter: blur(10px);

    box-shadow:
        0 0 15px rgba(0, 243, 255, 0.2),
        inset 0 0 15px rgba(0, 243, 255, 0.1);

    animation: liquidGlow 2s infinite ease-in-out;
    transition: all 0.4s ease;
}

.liquid-btn:hover {
    background: rgba(0, 243, 255, 0.15);
    border-color: rgba(0, 243, 255, 0.9);
    transform: translateY(-3px);

    box-shadow:
        0 0 35px rgba(0, 243, 255, 0.6),
        inset 0 0 25px rgba(0, 243, 255, 0.4);
}

@keyframes liquidGlow {
    0% {
        box-shadow:
            0 0 15px rgba(0, 243, 255, 0.2),
            inset 0 0 15px rgba(0, 243, 255, 0.1);
    }

    50% {
        box-shadow:
            0 0 30px rgba(138, 43, 226, 0.5),
            inset 0 0 20px rgba(0, 243, 255, 0.3);

        border-color: rgba(138, 43, 226, 0.6);
    }

    100% {
        box-shadow:
            0 0 15px rgba(0, 243, 255, 0.2),
            inset 0 0 15px rgba(0, 243, 255, 0.1);
    }
}
```

## 🔥 How It Works

### 1. Glass Effect

The button uses a semi-transparent background with:

```css
background: rgba(255, 255, 255, 0.05);
backdrop-filter: blur(10px);
```

This creates a subtle glassmorphism appearance.

### 2. Glow Effect

`box-shadow` creates the outer and inner glow around the button.

```css
box-shadow:
    0 0 15px rgba(0, 243, 255, 0.2),
    inset 0 0 15px rgba(0, 243, 255, 0.1);
```

### 3. Hover Animation

When the cursor moves over the button, the glow becomes stronger and the button moves slightly upward.

```css
.liquid-btn:hover {
    transform: translateY(-3px);
}
```

### 4. Breathing Animation

The `@keyframes liquidGlow` animation continuously changes the glow intensity and border color.

```css
animation: liquidGlow 2s infinite ease-in-out;
```

This creates the breathing effect.

## 🎯 Features

| Feature          | Status |
| ---------------- | ------ |
| Responsive       | ✅      |
| Pure HTML/CSS    | ✅      |
| JavaScript       | ❌      |
| Hover Effect     | ✅      |
| Glow Animation   | ✅      |
| Glassmorphism    | ✅      |
| Purple/Cyan Glow | ✅      |

## 📱 Browser Support

Works in modern browsers that support CSS animations, transitions, and `backdrop-filter`.

Recommended browsers:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari

## 📌 Use Cases

You can use this button effect in:

* Landing pages
* Portfolio websites
* SaaS websites
* Gaming websites
* AI websites
* Modern UI designs
* Login/Register pages
* CTA sections

## ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub.

## 📜 License

This project is free to use for learning and personal projects.

---

**Built with ❤️ using HTML & CSS**
~