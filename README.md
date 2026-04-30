git add .
git commit -m "Primer version: Mi App para ganar BTC"
git branch -M main
git remote add origin https://github.com/TUUSUARIO/TuProyecto.git
git push -u origin main
<!DOCTYPE html>
<html>
<head>
    <title>GANAR BTC GRATIS | TU MARCA</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>🎤 GANA SATOSHIS CADA HORA ⏰</h1>
        <input type="text" id="walletAddress" placeholder="Pega tu Wallet aquí">
        <button onclick="ganarBTC()">¡RECLAMAR AHORA!</button>
        <div id="resultado"></div>
    </div>
    <script src="script.js"></script>


// 🎤 STREET BTC - SCRIPT PRINCIPAL

let totalGanado = 0;
const mensajeDiv = document.getElementById('mensaje');
const btn = document.getElementById('claimBtn');

// Función principal
function reclamarBTC() {
    const wallet = document.getElementById('walletInput').value;
    
    // Validación simple
    if (!wallet || wallet.length < 20) {
        mostrarMensaje("❌ Pon una dirección válida compa!", "error");
        return;
    }

    // Simulación de proceso
    btn.disabled = true;
    btn.innerText = "⏳ MINANDO...";
    mostrarMensaje("🔄 Procesando transacción en la Blockchain...", "info");

    // Simulación de tiempo de espera
    setTimeout(() => {
        // Ganancia aleatoria entre 10 y 100 satoshis
        const ganancia = Math.floor(Math.random() * 90) + 10;
        totalGanado += ganancia;

        document.getElementById('total').innerText = totalGanado;
        
        // AQUÍ ES DONDE LUEGO CONECTARÁS LA API REAL
        // Ejemplo: fetch('TU_API_URL?wallet='+wallet+'&amount='+ganancia)
        
        mostrarMensaje(`✅ ¡ÉXITO! Te llegaron ${ganancia} sats 🚀`, "success");
        
        btn.disabled = false;
        btn.innerText = "🔄 VOLVER A GANAR";

        // Temporizador (Cooldown de 1 minuto)
        let tiempo = 60;
        const cuenta = setInterval(() => {
            btn.innerText = `⏳ ${tiempo}s`;
            tiempo--;
            if(tiempo < 0) {
                clearInterval(cuenta);
                btn.innerText = "🚀 RECLAMAR SATOSHIS";
            }
        }, 1000);

    }, 2000);
}

function mostrarMensaje(texto, tipo) {
    mensajeDiv.innerHTML = texto;
    mensajeDiv.className = "mensaje " + tipo;
}

console.log("%c🎤 STREET BTC CARGADO", "font-size:20px; color:gold; font-weight:bold");
console.log("Listo para generar y acumular sats 💸");
