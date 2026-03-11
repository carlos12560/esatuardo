ods hambre cero <!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ODS 2 - Hambre Cero</title>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<link rel="stylesheet" href="https://unpkg.com/aos@2.3.1/dist/aos.css"/>
<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>

<style>

body{
font-family:'Segoe UI',sans-serif;
margin:0;
background:#f0f2f5;
}

header{
background:linear-gradient(135deg,#d4a017,#f7c948);
color:white;
text-align:center;
padding:40px;
}

nav{
background:#222;
display:flex;
justify-content:center;
flex-wrap:wrap;
}

nav a{
color:white;
padding:15px;
text-decoration:none;
font-weight:bold;
}

nav a:hover{
background:#d4a017;
}

.container{
max-width:1100px;
margin:auto;
padding:20px;
}

.card{
background:white;
border-radius:12px;
padding:30px;
margin-top:25px;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
}

h2{
color:#d4a017;
}

img{
width:100%;
border-radius:10px;
margin-top:15px;
}

footer{
background:#222;
color:white;
text-align:center;
padding:20px;
margin-top:40px;
}

#game{
text-align:center;
margin-top:20px;
}

button{
padding:10px 20px;
margin:10px;
border:none;
border-radius:8px;
background:#d4a017;
color:white;
font-size:16px;
cursor:pointer;
}

button:hover{
background:#b88b13;
}

</style>
</head>

<body>

<header>
<h1>ODS 2: Hambre Cero</h1>
<p>Objetivo de Desarrollo Sostenible de la ONU</p>
</header>

<nav>
<a href="#quees">¿Qué es?</a>
<a href="#causas">Causas</a>
<a href="#soluciones">Soluciones</a>
<a href="#grafica">Datos</a>
<a href="#juego">Mini Juego</a>
</nav>

<div class="container">

<section id="quees" class="card" data-aos="fade-up">

<h2>¿Qué es el Hambre Cero?</h2>

<p>
El <b>ODS 2: Hambre Cero</b> es uno de los 17 Objetivos de Desarrollo Sostenible de la ONU. 
Su objetivo es acabar con el hambre en el mundo, mejorar la nutrición y promover una agricultura sostenible.
</p>

<p>
Millones de personas en el mundo todavía no tienen acceso a alimentos suficientes. 
Este objetivo busca garantizar que todas las personas tengan alimentos nutritivos y seguros durante todo el año.
</p>

<img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d">

</section>

<section id="causas" class="card" data-aos="fade-right">

<h2>Causas del Hambre</h2>

<ul>
<li>🌍 Pobreza extrema</li>
<li>⚔️ Conflictos y guerras</li>
<li>🌦️ Cambio climático</li>
<li>🚜 Falta de recursos agrícolas</li>
<li>📉 Desigualdad económica</li>
</ul>

<img src="https://images.unsplash.com/photo-1560493676-04071c5f467b">

</section>

<section id="soluciones" class="card" data-aos="fade-left">

<h2>Soluciones para el Hambre</h2>

<ul>
<li>🌱 Agricultura sostenible</li>
<li>👨‍🌾 Apoyo a agricultores</li>
<li>🥗 Mejorar la nutrición infantil</li>
<li>🌎 Reducir el desperdicio de alimentos</li>
<li>📚 Educación alimentaria</li>
</ul>

<img src="https://images.unsplash.com/photo-1500937386664-56d1dfef3854">

</section>

<section id="grafica" class="card" data-aos="zoom-in">

<h2>Datos del Hambre en el Mundo</h2>

<canvas id="grafica"></canvas>

</section>

<section id="juego" class="card" data-aos="fade-up">

<h2>Mini Juego Educativo</h2>

<div id="game">

<p id="question">¿Cuál acción ayuda a reducir el hambre?</p>

<button onclick="correct()">Apoyar la agricultura sostenible</button>
<button onclick="wrong()">Desperdiciar comida</button>

<p id="result"></p>

</div>

</section>

</div>

<footer>

<p>Proyecto escolar ODS Hambre Cero</p>
<p>Carlos Martínez | 6to Perito</p>

</footer>

<script>

AOS.init();

const ctx = document.getElementById('grafica');

new Chart(ctx,{
type:'bar',
data:{
labels:['África','Asia','América Latina','Europa'],
datasets:[{
label:'Millones de personas con hambre',
data:[278,425,56,14]
}]
},
options:{
animation:{duration:2000},
responsive:true
}
});

/* juego */

function correct(){
document.getElementById("result").innerHTML="✅ ¡Correcto! Esa acción ayuda a reducir el hambre.";
}

function wrong(){
document.getElementById("result").innerHTML="❌ Incorrecto. Desperdiciar comida empeora el problema.";
}

</script>

</body>
</html>
