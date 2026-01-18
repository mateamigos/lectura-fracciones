<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>🍫 Chocolatería Los Mateamigos</title>
    <style>
        :root {
            --primario: #6d4c41;
            --secundario: #f06292;
            --chocolate: #3e2723;
            --borde-oro: #ffd700;
        }

        body { 
            margin: 0; padding: 0; overflow: hidden; 
            font-family: 'Arial Rounded MT Bold', 'Helvetica', sans-serif;
            background: url('https://lh3.googleusercontent.com/u/0/d/15MSishJQyNLMIgbzb10PYLPj6l7NXtwr') no-repeat center center fixed; 
            background-size: cover;
        }

        /* Pantalla de Inicio Estilo "Pop-up" */
        #pantalla-inicio {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(62, 39, 35, 0.85);
            backdrop-filter: blur(5px);
            color: white; display: flex; flex-direction: column;
            align-items: center; justify-content: center; z-index: 1000;
            text-align: center;
        }

        .contenedor-instrucciones {
            background: white; color: var(--chocolate);
            padding: 40px; border-radius: 30px; border: 8px solid var(--secundario);
            box-shadow: 0 20px 0 rgba(0,0,0,0.2); max-width: 500px;
        }

        .btn-inicio {
            padding: 15px 40px; font-size: 24px; cursor: pointer;
            background: #4caf50; color: white; border: none; border-radius: 50px;
            box-shadow: 0 6px #2e7d32; transition: 0.2s; font-weight: bold;
            margin-top: 25px; text-transform: uppercase;
        }
        .btn-inicio:hover { transform: scale(1.1) rotate(-2deg); background: #66bb6a; }

        /* Interfaz con bordes perfilados y relieve */
        #interfaz {
            position: absolute; top: 20px; left: 50%; transform: translateX(-50%);
            width: 85%; max-width: 700px;
            background: #fff9f0; padding: 15px 25px; border-radius: 25px;
            box-shadow: 0 8px 0 #d7ccc8, 0 15px 25px rgba(0,0,0,0.2);
            z-index: 100; border: 4px solid var(--primario);
        }

        #info-superior { 
            display: flex; justify-content: space-between; align-items: center;
            margin-bottom: 12px; font-weight: bold; font-size: 1.1em; color: var(--primario); 
        }

        #objetivo-texto { 
            background: var(--secundario); color: white; 
            padding: 5px 20px; border-radius: 15px; font-size: 1.4em;
            text-shadow: 2px 2px 0px rgba(0,0,0,0.2);
            border: 3px solid #fff; box-shadow: 0 4px 0 rgba(0,0,0,0.1);
        }

        #contenedor-barra {
            width: 100%; height: 20px; background: #e0e0e0;
            border-radius: 20px; overflow: hidden; border: 3px solid var(--primario);
            box-shadow: inset 0 2px 5px rgba(0,0,0,0.2);
        }

        #barra-tiempo {
            width: 100%; height: 100%; background: #4caf50;
            transition: width 0.1s linear;
        }

        /* Chocolatinas "Premium" */
        .chocolatina {
            position: absolute; display: flex; cursor: pointer;
            border: 4px solid var(--chocolate); border-radius: 12px; padding: 6px;
            background: #fff; box-shadow: 0 10px 0 rgba(0,0,0,0.15), 0 15px 20px rgba(0,0,0,0.1);
        }
        
        .onza { 
            width: 32px; height: 50px; border: 2px solid var(--chocolate); 
            margin: 2px; border-radius: 6px; background: #f5f5f5;
            box-shadow: inset 2px 2px 0px white;
        }

        .llena { 
            background: #795548; 
            background-image: radial-gradient(circle at 50% 50%, #8d6e63 10%, transparent 20%);
            background-size: 8px 8px;
            box-shadow: inset 2px 2px 4px rgba(0,0,0,0.4);
        }

        /* Estilo para los números de puntos */
        .puntos-badge { background: #ff9800; color: white; padding: 2px 10px; border-radius: 10px; }
    </style>
</head>
<body>

    <div id="pantalla-inicio">
        <div class="contenedor-instrucciones">
            <h1 style="margin-top:0; color: var(--secundario);">🍫 CHOCOLATERÍA <br>LOS MATEAMIGOS</h1>
            <p style="font-size: 1.1em; line-height: 1.5;">
                ¡Bienvenido, Maestro Chocolatero!<br><br>
                Observa la fracción que pide el cliente. <br>
                <b>¡Date prisa!</b> Conforme baja la barra de tiempo, bajan los puntos que consigues.<br><br>
                ⭐ Máximo: <b>10 puntos</b><br>
                ❌ Error: <b>-1 punto</b>
            </p>
            <button class="btn-inicio" onclick="comenzarJuego()">¡ABRIR TIENDA!</button>
        </div>
    </div>

    <div id="interfaz">
        <div id="info-superior">
            <div>PUNTOS: <span id="puntos" class="puntos-badge">0</span></div>
            <div id="objetivo-texto">---</div>
            <div>BONUS: <span id="bonus-valor" style="color: #e91e63">10</span></div>
        </div>
        <div id="contenedor-barra">
            <div id="barra-tiempo"></div>
        </div>
    </div>

    <div id="escenario"></div>

    <script>
        const escenario = document.getElementById('escenario');
        const objetivoTexto = document.getElementById('objetivo-texto');
        const puntosTexto = document.getElementById('puntos');
        const bonusValor = document.getElementById('bonus-valor');
        const barra = document.getElementById('barra-tiempo');
        
        let fraccionCorrecta = { n: 0, d: 0 };
        let puntos = 0;
        let elementos = [];
        let juegoActivo = false;
        let tiempoMaximo = 30000; 
        let momentoInicio;

        function comenzarJuego() {
            document.getElementById('pantalla-inicio').style.display = 'none';
            juegoActivo = true;
            nuevaRonda();
            requestAnimationFrame(bucleJuego);
        }

        function nombreFraccion(n, d) {
            const nombres = ["", "", "MEDIOS", "TERCIOS", "CUARTOS", "QUINTOS", "SEXTOS", "SÉPTIMOS", "OCTAVOS", "NOVENOS"];
            const nTexto = ["", "UN", "DOS", "TRES", "CUATRO", "CINCO", "SEIS", "SIETE", "OCHO", "NUEVE"];
            return `${nTexto[n]} ${nombres[d]}`;
        }

        function crearChocolatina(esCorrecta = false) {
            const d = Math.floor(Math.random() * 8) + 2;
            const n = Math.floor(Math.random() * (d - 1)) + 1;
            const f = esCorrecta ? fraccionCorrecta : {n, d};
            
            const div = document.createElement('div');
            div.className = 'chocolatina';
            
            for (let i = 0; i < f.d; i++) {
                const onza = document.createElement('div');
                onza.className = i < f.n ? 'onza llena' : 'onza';
                div.appendChild(onza);
            }

            const obj = {
                el: div,
                x: Math.random() * (window.innerWidth - 220),
                y: Math.random() * (window.innerHeight - 320) + 180,
                dx: (Math.random() - 0.5) * 3,
                dy: (Math.random() - 0.5) * 3,
                n: f.n, d: f.d
            };

            div.onclick = (e) => {
                e.stopPropagation();
                if (obj.n === fraccionCorrecta.n && obj.d === fraccionCorrecta.d) {
                    puntos += parseInt(bonusValor.innerText);
                    puntosTexto.innerText = puntos;
                    div.style.transform = "scale(1.2)";
                    div.style.boxShadow = "0 0 30px #4caf50";
                    setTimeout(nuevaRonda, 200);
                } else {
                    puntos = Math.max(0, puntos - 1);
                    puntosTexto.innerText = puntos;
                    div.style.background = "#ffcdd2";
                    div.style.transform = "translateX(5px)";
                    setTimeout(() => {
                        div.style.background = "#fff";
                        div.style.transform = "translateX(0)";
                    }, 100);
                }
            };

            escenario.appendChild(div);
            elementos.push(obj);
        }

        function bucleJuego() {
            if (!juegoActivo) return;

            const transcurrido = Date.now() - momentoInicio;
            const porcentaje = Math.max(0, 100 - (transcurrido / tiempoMaximo * 100));
            
            barra.style.width = porcentaje + "%";
            const bonus = Math.max(1, Math.ceil(porcentaje / 10));
            bonusValor.innerText = bonus;

            if (porcentaje > 60) barra.style.background = "#4caf50";
            else if (porcentaje > 30) barra.style.background = "#ffc107";
            else barra.style.background = "#f44336";

            elementos.forEach(obj => {
                obj.x += obj.dx;
                obj.y += obj.dy;
                if (obj.x <= 10 || obj.x >= window.innerWidth - obj.el.offsetWidth - 10) obj.dx *= -1;
                if (obj.y <= 160 || obj.y >= window.innerHeight - obj.el.offsetHeight - 10) obj.dy *= -1;
                obj.el.style.left = obj.x + 'px';
                obj.el.style.top = obj.y + 'px';
                obj.el.style.transform = `rotate(${obj.dx * 6}deg)`;
            });

            requestAnimationFrame(bucleJuego);
        }

        function nuevaRonda() {
            escenario.innerHTML = '';
            elementos = [];
            
            const d = Math.floor(Math.random() * 8) + 2;
            const n = Math.floor(Math.random() * (d - 1)) + 1;
            fraccionCorrecta = { n, d };
            
            objetivoTexto.innerText = nombreFraccion(n, d);
            momentoInicio = Date.now();
            
            crearChocolatina(true);
            for (let i = 0; i < 5; i++) {
                crearChocolatina(false);
            }
        }
    </script>
</body>
</html>
