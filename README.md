<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Infografía IA Inclusiva</title>
  <link rel="stylesheet" href="styles.css">

  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #ff7a7a, #ff4da6, #ff914d);
      color: #fff;
      padding: 20px;
    }

    .infografia {
      max-width: 900px;
      margin: auto;
      background: rgba(0,0,0,0.2);
      padding: 25px;
      border-radius: 20px;
      backdrop-filter: blur(10px);
    }

    h1 {
      text-align: center;
      margin-bottom: 10px;
    }

    .intro {
      text-align: center;
      font-size: 15px;
      margin-bottom: 25px;
      color: #ffe4f0;
    }

    .lista {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .lista li {
      display: flex;
      align-items: center;
      gap: 20px;
      padding: 20px;
      background: rgba(255,255,255,0.1);
      border-radius: 15px;
      transition: all 0.4s ease-in-out;
      cursor: pointer;
    }

    .lista li:hover {
      transform: translateY(-5px) scale(1.02);
      background: rgba(255,255,255,0.2);
    }

    /* ICONO */
    .icono {
      position: relative;
      width: 60px;
      height: 60px;
      font-weight: bold;
      font-size: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 1;
    }

    .icono::before,
    .icono::after {
      content: "";
      position: absolute;
      width: 100%;
      height: 100%;
      border-radius: 50%;
      background: linear-gradient(135deg, #ff4da6, #ff914d);
      z-index: -1;
    }

    .icono::before {
      clip-path: inset(0 50% 0 0);
    }

    .icono::after {
      clip-path: inset(0 0 0 50%);
      transform: rotate(180deg);
      transition: all 0.4s ease-in-out;
    }

    .lista li:hover .icono::after {
      transform: rotate(0deg);
    }

    .contenido h3 {
      font-size: 18px;
      margin-bottom: 5px;
      position: relative;
      display: inline-block;
    }

    .contenido p {
      font-size: 14px;
      color: #ffe4f0;
    }

    /* LÍNEA ONDULADA */
    .contenido h3::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -5px;
      width: 100%;
      height: 6px;
      opacity: 0;
      background-repeat: repeat-x;
      background-image: url("data:image/svg+xml,%3Csvg width='100' height='6' viewBox='0 0 100 6' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 3 Q5 0 10 3 T20 3 T30 3 T40 3 T50 3 T60 3 T70 3 T80 3 T90 3 T100 3' stroke='%23ffffff' fill='transparent'/%3E%3C/svg%3E");
      transition: all 0.4s ease-in-out;
    }

    @keyframes wave {
      from { background-position: 0 0; }
      to { background-position: 100px 0; }
    }

    .lista li:hover h3::after {
      opacity: 1;
      animation: wave 2s linear infinite;
    }

    /* BOTÓN */
    .btn {
      display: block;
      margin: 30px auto;
      padding: 12px 25px;
      background: linear-gradient(135deg, #ff4da6, #ff914d);
      border: none;
      border-radius: 30px;
      color: white;
      font-weight: bold;
      cursor: pointer;
      transition: all 0.4s ease-in-out;
    }

    .btn:hover {
      transform: scale(1.1);
      box-shadow: 0 0 20px rgba(255,255,255,0.5);
    }

    /* FOOTER */
    .footer {
      margin-top: 30px;
      font-size: 13px;
      text-align: center;
      color: #ffe4f0;
    }

    .credito {
      margin-top: 10px;
      font-weight: bold;
      color: #fff;
    }

    @media (max-width: 600px) {
      .lista li {
        padding: 25px;
      }
    }

  </style>
</head>

<body>

<section class="infografia">
  
  <h1>Impacto de la IA en estudiantes con discapacidad visual</h1>

  <p class="intro">
    La inteligencia artificial está transformando la educación superior al facilitar el acceso al aprendizaje para estudiantes con discapacidad visual. 
    A continuación, se presentan los principales hallazgos sobre cómo estas tecnologías influyen en su rendimiento académico.
  </p>

  <ul class="lista">

    <li>
      <div class="icono">1</div>
      <div class="contenido">
        <h3>Mejora del rendimiento académico</h3>
        <p>La IA permite acceder a contenidos y mejorar el desempeño educativo.</p>
      </div>
    </li>

    <li>
      <div class="icono">2</div>
      <div class="contenido">
        <h3>Intención de uso clave</h3>
        <p>La motivación de uso influye directamente en el éxito académico.</p>
      </div>
    </li>

    <li>
      <div class="icono">3</div>
      <div class="contenido">
        <h3>Influencia social</h3>
        <p>El apoyo del entorno impulsa el uso de estas tecnologías.</p>
      </div>
    </li>

    <li>
      <div class="icono">4</div>
      <div class="contenido">
        <h3>Usabilidad no determinante</h3>
        <p>La facilidad de uso no impacta directamente el rendimiento.</p>
      </div>
    </li>

    <li>
      <div class="icono">5</div>
      <div class="contenido">
        <h3>Inclusión y autonomía</h3>
        <p>La IA fomenta independencia y educación accesible.</p>
      </div>
    </li>

  </ul>

  <button class="btn">Explorar más</button>

  <div class="footer">
    <p>
      Elshaer, I. A., AlNajdi, S. M., & Salem, M. A. (2025). 
      Sustainable AI solutions for empowering visually impaired students: The role of assistive technologies in academic success. 
      Sustainability, 17, 5609. https://doi.org/10.3390/su17125609
    </p>

    <p class="credito">
      Diseñado por: Camila Enciso Fuentes
    </p>
  </div>

</section>

</body>
</html>