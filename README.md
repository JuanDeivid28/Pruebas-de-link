<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Brillo Mágico - Maquillaje</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      background: #ffe6f2;
      color: #333;
      text-align: center;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #ff80aa;
      color: white;
      padding: 20px;
    }
    h1 {
      margin: 0;
    }
    main {
      padding: 40px;
    }
    button {
      background-color: #ff4d94;
      color: white;
      border: none;
      padding: 15px 25px;
      margin: 10px;
      border-radius: 10px;
      font-size: 16px;
      cursor: pointer;
      transition: background 0.3s;
    }
    button:hover {
      background-color: #e60073;
    }
    footer {
      margin-top: 40px;
      padding: 15px;
      background: #ff80aa;
      color: white;
    }
  </style>
</head>
<body>
  <header>
    <h1>💋 Brillo Mágico</h1>
    <p>Tu tienda de maquillaje y diversión</p>
  </header>

  <main>
    <h2>Bienvenida a nuestra página</h2>
    <p>Descubre nuestros productos, juega y regístrate para más sorpresas.</p>

    <button onclick="window.location.href='juego.html'">🎮 Jugar Sopa de Letras</button>
    <button onclick="window.location.href='registro.html'">📝 Registrarte</button>
  </main>

  <footer>
    <p>© 2025 Brillo Mágico - Todos los derechos reservados</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sopa de Letras - Brillo Mágico</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      background: #fff0f5;
      text-align: center;
      color: #333;
      margin: 0;
      padding: 0;
    }
    h1 {
      margin-top: 30px;
    }
    #grid {
      display: grid;
      grid-template-columns: repeat(6, 40px);
      justify-content: center;
      gap: 5px;
      margin-top: 30px;
    }
    .cell {
      width: 40px;
      height: 40px;
      background: white;
      border: 1px solid #ff99cc;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      cursor: pointer;
      user-select: none;
      border-radius: 6px;
      transition: background 0.2s;
    }
    .selected {
      background: #ffb3d9;
    }
    .found {
      background: #ff4d94;
      color: white;
    }
    button {
      background-color: #ff4d94;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 10px;
      cursor: pointer;
      margin-top: 20px;
    }
    button:hover {
      background-color: #e60073;
    }
    p {
      font-size: 18px;
    }
  </style>
</head>
<body>
  <h1>🎯 Sopa de Letras de Maquillaje</h1>
  <p>Encuentra las palabras: <strong>labial, base, rubor, sombra, brocha</strong></p>

  <div id="grid"></div>

  <button onclick="window.location.href='index.html'">🏠 Volver al inicio</button>

  <script>
    const palabras = ["LABIAL", "BASE", "RUBOR", "SOMBRA", "BROCHA"];
    const letras = [
      ["L","A","B","I","A","L"],
      ["R","U","B","O","R","A"],
      ["S","O","M","B","R","A"],
      ["B","A","S","E","X","Y"],
      ["B","R","O","C","H","A"]
    ];

    const grid = document.getElementById("grid");

    let seleccionadas = [];
    let encontradas = [];

    // Crear celdas
    letras.forEach((fila, y) => {
      fila.forEach((letra, x) => {
        const cell = document.createElement("div");
        cell.classList.add("cell");
        cell.textContent = letra;
        cell.dataset.x = x;
        cell.dataset.y = y;

        cell.addEventListener("click", () => seleccionar(cell));
        grid.appendChild(cell);
      });
    });

    function seleccionar(cell) {
      const id = `${cell.dataset.x},${cell.dataset.y}`;
      if (seleccionadas.includes(id)) {
        cell.classList.remove("selected");
        seleccionadas = seleccionadas.filter(s => s !== id);
      } else {
        cell.classList.add("selected");
        seleccionadas.push(id);
      }

      comprobarPalabra();
    }

    function comprobarPalabra() {
      const letrasSeleccionadas = seleccionadas.map(id => {
        const [x, y] = id.split(",").map(Number);
        return letras[y][x];
      }).join("");

      for (let palabra of palabras) {
        if (letrasSeleccionadas.includes(palabra)) {
          marcarEncontrada(palabra);
        }
      }
    }

    function marcarEncontrada(palabra) {
      if (encontradas.includes(palabra)) return;
      encontradas.push(palabra);

      document.querySelectorAll(".selected").forEach(cell => {
        cell.classList.remove("selected");
        cell.classList.add("found");
      });

      seleccionadas = [];

      if (encontradas.length === palabras.length) {
        setTimeout(() => alert("🎉 ¡Has encontrado todas las palabras!"), 200);
      }
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Registro - Brillo Mágico</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      background: #ffe6f2;
      text-align: center;
      padding: 40px;
      margin: 0;
    }
    form {
      background: white;
      padding: 20px;
      display: inline-block;
      border-radius: 15px;
      box-shadow: 0 0 10px #ffb6c1;
      width: 300px;
    }
    input {
      display: block;
      width: 90%;
      margin: 10px auto;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
    }
    button {
      background-color: #ff4d94;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 10px;
      cursor: pointer;
    }
    button:hover {
      background-color: #e60073;
    }
  </style>
</head>
<body>
  <h1>📝 Registro en Brillo Mágico</h1>

  <form onsubmit="event.preventDefault(); alert('¡Registro exitoso! 🎉');">
    <input type="text" placeholder="Nombre completo" required />
    <input type="email" placeholder="Correo electrónico" required />
    <input type="password" placeholder="Contraseña" required />
    <button type="submit">Registrarme</button>
  </form>

  <br><br>
  <button onclick="window.location.href='index.html'">🏠 Volver al inicio</button>
</body>
</html>
