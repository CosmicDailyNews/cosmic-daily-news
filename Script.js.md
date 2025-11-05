# Script.js  
  
// ===== Cosmic Daily News - script.js =====  
  
// Select the theme toggle button  
const themeToggle = document.getElementById("theme-toggle");  
  
// Check if the user already selected a theme before  
if (localStorage.getItem("theme") === "dark") {  
  document.body.classList.add("dark-mode");  
  themeToggle.textContent = "☀️";  
} else {  
  themeToggle.textContent = "🌙";  
}  
  
// When user clicks the toggle button  
themeToggle.addEventListener("click", () => {  
  document.body.classList.toggle("dark-mode");  
  
  // If dark mode is active  
  if (document.body.classList.contains("dark-mode")) {  
    themeToggle.textContent = "☀️";  
    localStorage.setItem("theme", "dark");  
  } else {  
    themeToggle.textContent = "🌙";  
    localStorage.setItem("theme", "light");  
  }  
});  
