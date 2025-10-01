# Projeto-Alura
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lugares Turísticos pelo Mundo</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #fdfdfd;
      color: #222;
    }
    header {
      background-color: #004080;
      color: white;
      padding: 1rem;
      text-align: center;
    }
    nav a {
      margin: 0 1rem;
      color: #FFD700;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:focus, nav a:hover {
      text-decoration: underline;
    }
    main {
      padding: 2rem;
    }
    section {
      margin-bottom: 2rem;
    }
    .card {
      border: 1px solid #ccc;
      border-radius: 8px;
      padding: 1rem;
      margin: 1rem 0;
    }
    .card img {
      width: 100%;
      border-radius: 8px;
    }
    footer {
      background-color: #004080;
      color: white;
      text-align: center;
      padding: 1rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>🌍 Lugares Turísticos pelo Mundo</h1>
    <nav aria-label="Menu principal">
      <a href="#lugares">Destinos</a>
      <a href="#contato">Contato</a>
    </nav>
  </header>

  <main>
    <section id="lugares">
      <h2>Destinos Incríveis</h2>

      <article class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/e/e3/Eiffel_Tower_from_the_Trocad%C3%A9ro_%28cropped%29.jpg" alt="Torre Eiffel em Paris ao entardecer">
        <h3>Torre Eiffel — França</h3>
        <p>O monumento mais famoso de Paris, símbolo da cidade luz e um dos destinos mais visitados do mundo.</p>
      </article>

      <article class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/e/e1/Machu_Picchu%2C_Peru.jpg" alt="Ruínas de Machu Picchu no alto das montanhas do Peru">
        <h3>Machu Picchu — Peru</h3>
        <p>Antiga cidade inca localizada no topo das montanhas, considerada uma das sete maravilhas do mundo moderno.</p>
      </article>

      <article class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/1/16/Taj_Mahal_in_March_2004.jpg" alt="Taj Mahal na Índia em um dia ensolarado">
        <h3>Taj Mahal — Índia</h3>
        <p>Mausoléu de mármore branco construído no século XVII, famoso por sua beleza arquitetônica e história de amor.</p>
      </article>
    </section>

  <footer>
    <p>&copy; 2025 Lugares Turísticos — Todos os direitos reservados.</p>
  </footer>
</body>
</html>
```
