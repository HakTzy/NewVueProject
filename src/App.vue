
<template>
  <div>
    <nav>
      <h2>My Vue Website</h2>

      <div class="links">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
        <RouterLink to="/contact">Contact</RouterLink>
      </div>
    </nav>

    <RouterView />
    
    <footer>
      <p>© 2026 My Vue Website. All Rights Reserved.</p>
    </footer>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f4f6f9;
  color: #333;
}

nav {
  background: #2563eb;
  color: white;
  padding: 20px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.links {
  display: flex;
  gap: 25px;
}

.links a {
  color: white;
  text-decoration: none;
  font-size: 16px;
}

.links a:hover {
  color: #bfdbfe;
}

.links a.router-link-active {
  font-weight: bold;
  border-bottom: 2px solid white;
  padding-bottom: 5px;
}

footer {
  text-align: center;
  background: #1e293b;
  color: white;
  padding: 20px;
  margin-top: 60px;
}
</style>