<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DUAR Bros - Misión VCP</title>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background-color: #0f172a; 
            color: #f8fafc;
            font-family: 'JetBrains Mono', monospace;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            overflow: hidden;
        }
        h1 { font-size: 1.8rem; margin-bottom: 5px; color: #38bdf8; text-shadow: 2px 2px #0284c7; }
        .info { font-size: 0.9rem; color: #94a3b8; margin-bottom: 15px; text-align: center;}
        .highlight-duar { color: #3b82f6; font-weight: bold; }
        .highlight-bondi { color: #facc15; font-weight: bold; }
        .highlight-fuego { color: #ef4444; font-weight: bold; }
        
        canvas {
            background: linear-gradient(to bottom, #1e293b, #334155); 
            border: 4px solid #475569;
            border-radius: 8px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.8);
        }
    </style>
</head>
<body>

    <h1>DUAR BROS: OPERATIVO SIERRAS</h1>
    <div class="info">
        Sos de la <span class="highlight-duar">Unidad DUAR</span>. Esquivá los <span class="highlight-fuego">Incendios</span> y llegá al <span class="highlight-bondi">Colectivo</span>.<br>
        [A / D] Moverse | [ESPACIO] Saltar Alto
    </div>

    <canvas id="gameCanvas" width="800" height="450"></canvas>

    <script>
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");

        const gravedad = 0.6;
        let juegoTerminado = false;
        
        // JUGADOR: Agente del DUAR
        const duar = {
            x: 30, y: 300, width: 30, height: 40,
            velX: 0, velY: 0, velocidad: 5, fuerzaSalto: 13,
            enSuelo: false, color: "#1e3a8a" 
        };

        const teclas = { right: false, left: false, up: false };

        // MAPA
        const plataformas = [
            { x: 0, y: 420, width: 300, height: 30, color: "#4ade80" }, 
            { x: 400, y: 420, width: 400, height: 30, color: "#94a3b8" }, 
            { x: 150, y: 320, width: 100, height: 20, color: "#64748b" }, 
            { x: 300, y: 250, width: 80, height: 20, color: "#64748b" },
            { x: 450, y: 180, width: 100, height: 20, color: "#64748b" },
            { x: 650, y: 280, width: 120, height: 20, color: "#64748b" }
        ];

        // OBSTÁCULOS
        const fuegos = [
            { x: 220, y: 390, width: 40, height: 30 }, 
            { x: 480, y: 150, width: 30, height: 30 }  
        ];

        // META
        const bondi = { x: 700, y: 340, width: 80, height: 50, color: "#facc15" };

        window.addEventListener("keydown", (e) => {
            if (e.code === "ArrowRight" || e.code === "KeyD") teclas.right = true;
            if (e.code === "ArrowLeft" || e.code === "KeyA") teclas.left = true;
            if (e.code === "Space") teclas.up = true;
        });

        window.addEventListener("keyup", (e) => {
            if (e.code === "ArrowRight" || e.code === "KeyD") teclas.right = false;
            if (e.code === "ArrowLeft" || e.code === "KeyA") teclas.left = false;
            if (e.code === "Space") teclas.up = false;
        });

        function dibujarRect(obj, color) {
            ctx.fillStyle = color;
            ctx.fillRect(obj.x, obj.y, obj.width, obj.height);
        }

        function actualizar() {
            if (juegoTerminado) return;

            // Lógica Movimiento
            if (teclas.right) duar.velX = duar.velocidad;
            else if (teclas.left) duar.velX = -duar.velocidad;
            else duar.velX = 0;

            duar.velY += gravedad;

            if (teclas.up && duar.enSuelo) {
                duar.velY = -duar.fuerzaSalto;
                duar.enSuelo = false;
            }

            duar.x += duar.velX;
            duar.y += duar.velY;

            if (duar.x < 0) duar.x = 0;
            if (duar.x + duar.width > canvas.width) duar.x = canvas.width - duar.width;

            // Caer al lago San Roque
            if (duar.y > canvas.height) {
                terminarJuego("¡TE CAÍSTE AL LAGO SAN ROQUE! Misión Fallida.", "#ef4444");
                return;
            }

            // Colisiones Plataformas
            duar.enSuelo = false;
            plataformas.forEach(plat => {
                if (duar.x < plat.x + plat.width && duar.x + duar.width > plat.x &&
                    duar.y < plat.y + plat.height && duar.y + duar.height > plat.y) {
                    
                    if (duar.velY > 0 && duar.y + duar.height - duar.velY <= plat.y) {
                        duar.y = plat.y - duar.height;
                        duar.velY = 0;
                        duar.enSuelo = true;
                    } else if (duar.velY < 0 && duar.y - duar.velY >= plat.y + plat.height) {
                        duar.y = plat.y + plat.height;
                        duar.velY = 0;
                    }
                }
            });

            // Colisiones Fuego
            fuegos.forEach(fuego => {
                if (duar.x < fuego.x + fuego.width && duar.x + duar.width > fuego.x &&
                    duar.y < fuego.y + fuego.height && duar.y + duar.height > fuego.y) {
                    terminarJuego("¡TE QUEMASTE EN LAS SIERRAS! Rescate abortado.", "#ef4444");
                }
            });

            // Colisión Colectivo
            if (duar.x < bondi.x + bondi.width && duar.x + duar.width > bondi.x &&
                duar.y < bondi.y + bondi.height && duar.y + duar.height > bondi.y) {
                terminarJuego("¡LLEGASTE AL COLECTIVO! Operativo Exitoso.", "#22c55e");
                return;
            }

            // RENDER
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Lago
            ctx.fillStyle = "#0369a1";
            ctx.fillRect(300, 420, 100, 30);

            // Plataformas
            plataformas.forEach(plat => dibujarRect(plat, plat.color));

            // Fuego animado
            fuegos.forEach(fuego => {
                ctx.fillStyle = Math.random() > 0.5 ? "#ef4444" : "#f97316";
                ctx.fillRect(fuego.x, fuego.y, fuego.width, fuego.height);
            });

            // Colectivo
            dibujarRect(bondi, bondi.color);
            ctx.fillStyle = "#000";
            ctx.fillRect(bondi.x + 10, bondi.y + 10, 20, 15); 
            ctx.fillRect(bondi.x + 40, bondi.y + 10, 20, 15); 
            
            // Personaje DUAR
            dibujarRect(duar, duar.color);
            ctx.fillStyle = "#e2e8f0"; 
            ctx.fillRect(duar.x, duar.y, duar.width, 10);
            ctx.fillStyle = "#fff"; 
            let ojoX = (duar.velX >= 0) ? duar.x + 20 : duar.x + 5;
            ctx.fillRect(ojoX, duar.y + 12, 6, 6);

            requestAnimationFrame(actualizar);
        }

        function terminarJuego(mensaje, color) {
            juegoTerminado = true;
            ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            ctx.fillStyle = color;
            ctx.font = "24px 'JetBrains Mono'";
            ctx.textAlign = "center";
            ctx.fillText(mensaje, canvas.width / 2, canvas.height / 2);
            
            ctx.fillStyle = "#fff";
            ctx.font = "16px 'JetBrains Mono'";
            ctx.fillText("Presioná F5 para reiniciar", canvas.width / 2, canvas.height / 2 + 40);
        }

        actualizar();
    </script>
</body>
</html>
