```javascript
document.body.innerHTML = "";

document.body.style.backgroundColor = "#282c34";

let heading = document.createElement("h1");
heading.textContent = "Welcome to My Dynamic Page";
heading.style.color = "white";
heading.style.textAlign = "center";
heading.style.fontSize = "clamp(1.4rem, 5vw, 2.5rem)";
heading.style.margin = "16px 0 8px";
document.body.appendChild(heading);

let para = document.createElement("p");
para.textContent =
  "This page is fully created using JavaScript in the console!";
para.style.color = "#ddd";
para.style.fontSize = "clamp(0.95rem, 3.5vw, 1.2rem)";
para.style.textAlign = "center";
para.style.maxWidth = "600px";
para.style.margin = "12px auto";
para.style.lineHeight = "1.6";
document.body.appendChild(para);

let button = document.createElement("button");
button.textContent = "Click Me";
button.style.display = "block";
button.style.margin = "16px auto";
button.style.padding = "12px 24px";
button.style.fontSize = "clamp(1rem, 3.5vw, 1.2rem)";
button.style.border = "none";
button.style.borderRadius = "8px";
button.style.cursor = "pointer";
button.style.backgroundColor = "#ff9800";
button.style.color = "white";
button.style.boxShadow = "2px 2px 10px rgba(0,0,0,0.3)";
document.body.appendChild(button);

button.addEventListener("mouseover", () => {
  button.style.backgroundColor = "#e65100";
});

button.addEventListener("mouseout", () => {
  button.style.backgroundColor = "#ff9800";
});

let img = document.createElement("img");
img.src =
  "[https://images.unsplash.com/photo-1462331940025-496dfbfc7564?auto=format&fit=crop&w=1200&q=80](https://images.unsplash.com/photo-1462331940025-496dfbfc7564?auto=format&fit=crop&w=1200&q=80)";
img.alt = "Space image";
img.style.width = "min(92vw, 900px)";
img.style.height = "auto";
img.style.maxHeight = "60vh";
img.style.objectFit = "cover";
img.style.borderRadius = "12px";
img.style.display = "block";
img.style.margin = "16px auto";
img.onerror = () => {
  img.src = "[https://picsum.photos/900/450](https://picsum.photos/900/450)";
};
document.body.appendChild(img);

let card = document.createElement("div");
card.style.boxSizing = "border-box";
card.style.width = "min(300px, 100%)";
card.style.margin = "16px auto";
card.style.padding = "20px";
card.style.borderRadius = "12px";
card.style.boxShadow = "0 5px 15px rgba(0,0,0,0.2)";
card.style.backgroundColor = "#333";
card.style.textAlign = "center";
document.body.appendChild(card);

let cardTitle = document.createElement("h2");
cardTitle.textContent = "JavaScript Rocks!";
cardTitle.style.color = "#ff9800";
cardTitle.style.fontSize = "clamp(1.15rem, 4vw, 1.5rem)";
cardTitle.style.margin = "0";
card.appendChild(cardTitle);

let cardText = document.createElement("p");
cardText.textContent = "This card was created using JavaScript!";
cardText.style.color = "white";
cardText.style.fontSize = "clamp(0.9rem, 3.2vw, 1rem)";
cardText.style.marginTop = "10px";
cardText.style.marginBottom = "0";
card.appendChild(cardText);

document.documentElement.style.boxSizing = "border-box";
document.body.style.boxSizing = "border-box";
document.body.style.display = "flex";
document.body.style.flexDirection = "column";
document.body.style.alignItems = "center";
document.body.style.justifyContent = "flex-start";
document.body.style.minHeight = "100vh";
document.body.style.margin = "0";
document.body.style.padding = "24px 16px";
document.body.style.overflowX = "hidden";
document.body.style.fontFamily = "Arial, sans-serif";
```
