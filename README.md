<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>REGISTRO DE TROQUELES</title>
    <style>
        :root {
            --primary: #007AFF;
            --bg: #F2F2F7;
            --card: #FFFFFF;
            --text: #1C1C1E;
            --border: #C6C6C8;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            height: 100vh;
        }

        header {
            background: var(--card);
            padding: 20px 15px 10px;
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 10;
        }

        h1 {
            font-size: 18px;
            text-align: center;
            margin: 0 0 15px 0;
            color: #000;
        }

        .search-container {
            position: relative;
        }

        #searchInput {
            width: 100%;
            padding: 12px 15px;
            border-radius: 10px;
            border: none;
            background: #E5E5EA;
            font-size: 16px;
            box-sizing: border-box;
            outline: none;
        }

        .container {
            padding: 15px;
            flex: 1;
            overflow-y: auto;
        }

        .card {
            background: var(--card);
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 15px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            border: 1px solid #E5E5EA;
        }

        .card h3 {
            margin: 0 0 10px 0;
            color: var(--primary);
            font-size: 18px;
            border-bottom: 1px solid #F2F2F7;
            padding-bottom: 5px;
        }

        .grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            font-size: 14px;
        }

        .item b {
            display: block;
            color: #8E8E93;
            font-size: 11px;
            text-transform: uppercase;
        }

        .btn-add {
            position: fixed;
            bottom: 30px;
            right: 20px;
            background: var(--primary);
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 30px;
            border: none;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            cursor: pointer;
        }

        /* Modal */
        #modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 20;
            backdrop-filter: blur(5px);
        }

        .modal-content {
            background: var(--bg);
            margin: 10% auto;
            width: 90%;
            max-height: 80vh;
            border-radius: 20px;
            padding: 20px;
            overflow-y: auto;
            position: relative;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            font-size: 13px;
            margin-bottom: 5px;
            margin-left: 5px;
            color: #666;
        }

        input, select {
            width: 100%;
            padding: 12px;
            border-radius: 10px;
            border: 1px solid var(--border);
            font-size: 16px;
            box-sizing: border-box;
        }

        .btn-save {
            background: var(--primary);
            color: white;
            width: 100%;
            padding: 15px;
            border-radius: 12px;
            border: none;
            font-size: 17px;
            font-weight: bold;
            margin-top: 10px;
        }

        .btn-close {
            background: #FF3B30;
            color: white;
            width: 100%;
            padding: 10px;
            border-radius: 12px;
            border: none;
            margin-top: 10px;
        }

        .empty-state {
            text-align: center;
            color: #8E8E93;
            margin-top: 50px;
        }

        .delete-btn {
            color: #FF3B30;
            font-size: 12px;
            margin-top: 15px;
            border: none;
            background: none;
            padding: 0;
            text-decoration: underline;
        }
    </style>
</head>
<body>

<header>
    <h1>REGISTRO DE TROQUELES</h1>
    <div class="search-container">
        <input type="text" id="searchInput" placeholder="Buscar pieza o troquel..." onkeyup="filterData()">
    </div>
</header>

<div class="container" id="listaRegistros">
    <!-- Aquí se cargan los datos -->
</div>

<button class="btn-add" onclick="openModal()">+</button>

<!-- Modal de Registro -->
<div id="modal">
    <div class="modal-content">
        <h2 style="text-align:center">Nuevo Registro</h2>
        <form id="registroForm">
            <div class="form-group">
                <label>Nombre de la Pieza</label>
                <input type="text" id="pieza" required>
            </div>
            <div class="form-group">
                <label>Nombre del Troquel</label>
                <input type="text" id="troquel" required>
            </div>
            <div class="form-group">
                <label>Tope del Troquel (1-5)</label>
                <select id="tope">
                    <option value="1">1</option>
                    <option value="2">2</option>
                    <option value="3">3</option>
                    <option value="4">4</option>
                    <option value="5">5</option>
                </select>
            </div>
            <div class="form-group">
                <label>Número de Acero</label>
                <input type="text" id="acero">
            </div>
            <div class="form-group">
                <label>Altura del RAM</label>
                <input type="text" id="ram">
            </div>
            <div class="form-group">
                <label>Progresión</label>
                <input type="text" id="progresion">
            </div>
            <div class="form-group">
                <label>Presión del Enderezador</label>
                <input type="text" id="pEnderezador">
            </div>
            <div class="form-group">
                <label>Presión del Alimentador</label>
                <input type="text" id="pAlimentador">
            </div>
            <div class="form-group">
                <label>Alineación de la Lámina</label>
                <input type="text" id="alineacion">
            </div>
            <button type="button" class="btn-save" onclick="saveData()">GUARDAR</button>
            <button type="button" class="btn-close" onclick="closeModal()">CANCELAR</button>
        </form>
    </div>
</div>

<script>
    let registros = JSON.parse(localStorage.getItem('troqueles')) || [];

    function openModal() {
        document.getElementById('modal').style.display = 'block';
    }

    function closeModal() {
        document.getElementById('modal').style.display = 'none';
        document.getElementById('registroForm').reset();
    }

    function saveData() {
        const data = {
            id: Date.now(),
            pieza: document.getElementById('pieza').value,
            troquel: document.getElementById('troquel').value,
            tope: document.getElementById('tope').value,
            acero: document.getElementById('acero').value,
            ram: document.getElementById('ram').value,
            progresion: document.getElementById('progresion').value,
            pEnderezador: document.getElementById('pEnderezador').value,
            pAlimentador: document.getElementById('pAlimentador').value,
            alineacion: document.getElementById('alineacion').value
        };

        if(data.pieza === "" || data.troquel === "") {
            alert("Por favor llena Nombre de Pieza y Troquel");
            return;
        }

        registros.push(data);
        localStorage.setItem('troqueles', JSON.stringify(registros));
        renderData();
        closeModal();
    }

    function deleteRecord(id) {
        if(confirm('¿Seguro que quieres borrar este registro?')) {
            registros = registros.filter(r => r.id !== id);
            localStorage.setItem('troqueles', JSON.stringify(registros));
            renderData();
        }
    }

    function renderData(filter = "") {
        const lista = document.getElementById('listaRegistros');
        lista.innerHTML = "";

        const filtered = registros.filter(r => 
            r.pieza.toLowerCase().includes(filter.toLowerCase()) || 
            r.troquel.toLowerCase().includes(filter.toLowerCase())
        );

        if(filtered.length === 0) {
            lista.innerHTML = `<div class="empty-state">No hay registros guardados</div>`;
            return;
        }

        filtered.reverse().forEach(r => {
            lista.innerHTML += `
                <div class="card">
                    <h3>${r.pieza}</h3>
                    <div class="grid">
                        <div class="item"><b>Troquel</b>${r.troquel}</div>
                        <div class="item"><b>Tope</b>${r.tope}</div>
                        <div class="item"><b>No. Acero</b>${r.acero || '-'}</div>
                        <div class="item"><b>Alt. RAM</b>${r.ram || '-'}</div>
                        <div class="item"><b>Progresión</b>${r.progresion || '-'}</div>
                        <div class="item"><b>P. Enderezador</b>${r.pEnderezador || '-'}</div>
                        <div class="item"><b>P. Alimentador</b>${r.pAlimentador || '-'}</div>
                        <div class="item"><b>Alineación</b>${r.alineacion || '-'}</div>
                    </div>
                    <button class="delete-btn" onclick="deleteRecord(${r.id})">Eliminar</button>
                </div>
            `;
        });
    }

    function filterData() {
        const query = document.getElementById('searchInput').value;
        renderData(query);
    }

    // Cargar datos al iniciar
    renderData();
</script>

</body>
</html>