# iPhone 13 Pro Max - Interactive Landing Page

A responsive and interactive landing page for the **iPhone 13 Pro Max**. This project allows users to dynamically switch the phone image and the background color by clicking on different color options available at the bottom.

---

## Features

* **Dynamic Theme & Image Switcher:** Clicking on any phone icon at the bottom changes both the main phone image and the background color accordingly (e.g., Red, Blue, Gold, etc.).
* **Responsive Layout:** Designed to work smoothly across desktops, tablets, and mobile devices using CSS Flexbox and Media Queries.

---

## Technologies Used

* **HTML5:** Page structure and content markup.
* **CSS3:** Styling, layout positioning, responsive design, and smooth transitions.
* **JavaScript:** Event handling (`onclick`) to change images and background colors dynamically.

---

## How It Works

Each small phone icon is connected to a JavaScript function via an `onclick` event listener:

1. When a user clicks an icon, the function receives the new image path and the background color value.
2. The function updates the `src` attribute of the main phone image and changes the `backgroundColor` style of the container/body.

```javascript
function changePhone(imageSrc, color) {
    document.querySelector('.phone-img').src = imageSrc;
    document.querySelector('.container').style.background = color;
}
