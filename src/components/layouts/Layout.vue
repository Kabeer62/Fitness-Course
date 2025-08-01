<script setup>
</script>

<template>
  <header class="header">
    <h1 class="text-gradient">SmolGram</h1>
  </header>
  <main>
    <slot/>
  </main>
  <footer>
    <div class="footer-content">
      <span>Created by</span>
      <a href="https://www.github.com/Kabeer62" target="_blank" rel="noopener noreferrer">
        <img
          alt="Kabeer Kumar"
          src="https://images.unsplash.com/photo-1526779259212-939e64788e3c?fm=jpg&q=60&w=3000&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8M3x8ZnJlZSUyMGltYWdlc3xlbnwwfHwwfHx8MA%3D%3D"
        />
        <span class="author-name">Kabeer Kumar</span>
        <i class="fa-brands fa-github"></i>
      </a>
    </div>
  </footer>
</template>

<style scoped>
.header {
  background: #f3f4f6;
  padding: 2rem 0 1.5rem 0;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
}

.text-gradient {
  font-size: 2.5rem;
  font-weight: 800;
  background: linear-gradient(90deg, #6366f1 0%, #06b6d4 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

main {
  min-height: 60vh;
  padding: 2rem 1rem;
  max-width: 900px;
  margin: 0 auto;
}

footer {
  background: #f3f4f6;
  border-top: 1px solid #e5e7eb;
  padding: 1.5rem 0;
  display: flex;
  justify-content: center;
}

.footer-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1rem;
  color: #4b5563;
}

.footer-content span {
  font-size: 0.95rem;
  color: #6b7280;
}

.footer-content a {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  color: #2563eb;
  font-weight: 600;
  transition: color 0.2s, border 0.2s;
  border: 2px solid transparent;
  border-radius: 0.5rem;
  padding: 0.2rem 0.5rem;
}

.footer-content a:hover {
  color: #0ea5e9;
  border: 2px solid #0ea5e9;
}

.footer-content img {
  width: 2.2rem;
  height: 2.2rem;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid #06b6d4;
  box-shadow: 0 2px 8px rgba(6,182,212,0.08);
}

.author-name {
  margin: 0;
  font-size: 1rem;
  font-weight: 500;
}

.fa-github {
  font-size: 1.3rem;
  margin-left: 0.2rem;
}
</style>