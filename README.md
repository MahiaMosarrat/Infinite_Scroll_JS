# 📸 Infinite Scroll App 

A smooth and interactive **Infinite Scroll Photo Gallery** built with JavaScript, HTML, and CSS. This project fetches random photos from the **Unsplash API**, displays them beautifully, and continues loading more images as the user scrolls — creating a seamless infinite scrolling experience.

Through this project, several essential JavaScript concepts have been practiced:

- DOM Manipulation  
- Asynchronous JavaScript (Promises, Async/Await)  
- Fetch API  
- JSON Parsing  
- Functions (arrow functions, callbacks)  
- Variables and Scopes  
- HTTP GET Request Handling  

---

## 🚀 Live Demo  
[Visit](https://infinity-photos-scroll-app.netlify.app/)

---

## 📂 Project Structure

- `index.html` — main structure & layout  
- `style.css` — styling, loader design, image grid  
- `script.js` — core JavaScript logic  
  - API fetching  
  - Infinite scrolling logic  
  - DOM updates  
  - Loader visibility handling  

---

## 📘 Features

### 🔄 1. Infinite Scrolling
- As you scroll near the bottom of the page, more images automatically load.
- Smooth and seamless experience without manual refresh.

### 🖼️ 2. Random Photos from Unsplash API
- Uses **Unsplash Random Photo API**.
- Fetches photos in batches.
- Displays images dynamically on the page.

### ⏳ 3. Loader Animation
- A loading spinner appears while images are being fetched.
- Loader hides once images finish loading.

### 🔗 4. Clickable Photos
- Clicking any image redirects the user to its **original Unsplash page**.
- This is implemented through the API-provided links.

### 🧠 5. JavaScript Concepts Reinforced
- DOM selection and manipulation  
- Event handling for scroll detection  
- HTTP GET requests  
- Async/Await handling for network requests  
- JSON parsing via `response.json()`  
- Arrow functions  
- Callback functions  
- Handling variables and scopes in asynchronous operations  

---

## 🧠 JavaScript Concepts Covered (Detailed)

| Concept | Description |
|--------|-------------|
| **DOM Manipulation** | Creating elements, setting attributes, appending images |
| **Asynchronous JS** | Loading photos without blocking UI |
| **Promises** | Fetch API returns promises for handling async data |
| **Async/Await** | Used for cleaner asynchronous code |
| **Fetch()** | API requests to Unsplash |
| **JSON Parse** | Parsing JSON from API response |
| **Functions** | Arrow functions & callbacks used throughout |
| **Variables & Scopes** | Block scopes, global counters, load tracking |
| **HTTP GET Request** | API call structure using GET |

---

## 🎨 UI & Styling
- Image grid layout using flex + responsive sizing  
- Clean and minimal design  
- Loader spinner animation for visual feedback  
- Smooth transitions for images  

---

## 📦 Installation & Usage

1. Clone the repository  
2. Open the project folder  
3. Add your Unsplash API key (if required in your version)  
4. Open `index.html` directly in any browser  
5. Scroll and watch infinite images appear!  

---

## 🛠️ Technologies Used

- HTML5  
- CSS3  
- JavaScript (ES6+)  
- Unsplash Developer API  

---

## 🎉 Summary

This project demonstrates how to build a fully functional **infinite scrolling experience** using JavaScript.  
It combines API handling, async programming, dynamic DOM updates, and user interaction — making it a great practice project for anyone improving their JavaScript skills.

