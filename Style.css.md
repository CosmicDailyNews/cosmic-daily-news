# Style.css  
  
/* ===== Cosmic Daily News - style.css ===== */  
  
/* General Reset */  
* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
  font-family: Arial, Helvetica, sans-serif;  
}  
  
body {  
  background-color: var(--bg);  
  color: var(--text);  
  transition: background-color 0.3s, color 0.3s;  
}  
  
/* Light & Dark Theme Variables */  
:root {  
  --bg: #ffffff;  
  --text: #222222;  
  --card-bg: #f9f9f9;  
  --button-bg: #0055ff;  
  --button-text: #ffffff;  
}  
  
body.dark-mode {  
  --bg: #121212;  
  --text: #e5e5e5;  
  --card-bg: #1e1e1e;  
  --button-bg: #3399ff;  
  --button-text: #ffffff;  
}  
  
/* Header */  
header {  
  background-color: var(--card-bg);  
  padding: 15px 20px;  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
  border-bottom: 2px solid var(--button-bg);  
}  
  
header h1 {  
  font-size: 1.4rem;  
}  
  
nav a {  
  text-decoration: none;  
  color: var(--text);  
  margin: 0 10px;  
  font-weight: bold;  
}  
  
nav a.active {  
  color: var(--button-bg);  
}  
  
nav a:hover {  
  text-decoration: underline;  
}  
  
/* Theme Toggle Button */  
#theme-toggle {  
  background: none;  
  border: 2px solid var(--button-bg);  
  border-radius: 8px;  
  padding: 5px 10px;  
  cursor: pointer;  
  font-size: 1rem;  
  color: var(--button-bg);  
}  
  
#theme-toggle:hover {  
  background-color: var(--button-bg);  
  color: var(--button-text);  
}  
  
/* Main Content */  
main {  
  padding: 20px;  
}  
  
.intro {  
  margin-bottom: 30px;  
}  
  
.intro h2 {  
  margin-bottom: 10px;  
  color: var(--button-bg);  
}  
  
.intro p {  
  font-size: 1.05rem;  
  line-height: 1.6;  
}  
  
/* Cards for homepage & lists */  
.card {  
  background-color: var(--card-bg);  
  border-radius: 8px;  
  padding: 20px;  
  margin: 15px 0;  
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);  
}  
  
.card h3 {  
  margin-bottom: 10px;  
  color: var(--button-bg);  
}  
  
.btn {  
  display: inline-block;  
  margin-top: 10px;  
  background-color: var(--button-bg);  
  color: var(--button-text);  
  text-decoration: none;  
  padding: 8px 14px;  
  border-radius: 5px;  
  font-size: 0.95rem;  
}  
  
.btn:hover {  
  opacity: 0.85;  
}  
  
/* News Articles */  
.news-article {  
  background-color: var(--card-bg);  
  border-left: 5px solid var(--button-bg);  
  padding: 15px;  
  margin: 15px 0;  
  border-radius: 6px;  
}  
  
.news-article h3 {  
  margin-bottom: 5px;  
  color: var(--button-bg);  
}  
  
.news-article p {  
  line-height: 1.5;  
}  
  
/* Footer */  
footer {  
  text-align: center;  
  padding: 15px;  
  background-color: var(--card-bg);  
  border-top: 2px solid var(--button-bg);  
  margin-top: 40px;  
  font-size: 0.9rem;  
}  
  
/* Responsive Design */  
@media (max-width: 600px) {  
  header {  
    flex-direction: column;  
    text-align: center;  
  }  
  
  nav {  
    margin-top: 10px;  
  }  
  
  .btn {  
    display: block;  
    margin: 10px auto;  
    text-align: center;  
  }  
}  
