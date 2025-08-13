# PLANDEPRODUCCION
PLAN DE PRODUCCION PP
<!-- Creado por Felipe Morales --> 
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Control de Producción</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        h1 { color: #2a4d69; display: flex; align-items: center; gap: 10px; justify-content: space-between; }
        h1 img { height: 50px; }
        .fecha-hora { 
            text-align: right; 
            color: #333; 
            font-weight: bold; 
            font-size: 20px;  /* Tamaño más grande */
            line-height: 1.4;
        }
        table { border-collapse: collapse; width: 100%; margin-top: 10px; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: center; }
        th { background-color: #4CAF50; color: white; }
        input, select { padding: 5px; margin: 3px; }
        .btn { background-color: #4CAF50; color: white; border: none; padding: 6px 8px; cursor: pointer; border-radius: 4px; }
        .btn:hover { background-color: #45a049; }
        .btn-danger { background-color: #f44336; }
        .btn-secondary { background-color: #607d8b; }
        .progress-container { width: 100%; background-color: #eee; border-radius: 5px; margin-top: 4px; }
        .progress-bar { height: 18px; border-radius: 5px; }
        .small-input { width: 80px; }
    </style>
</head>
<body>

<h1>
    <span style="display:flex; align-items:center; gap:10px;">
        <img src="logo.png" alt="Logo">
        Control de Producción
    </span>
    <div class="fecha-hora">
        <div id="fecha"></div>
        <div id="hora"></div>
    </div>
</h1>

<h3>Agregar Plan de Trabajo</h3>
<select id="producto">
    <option value="" disabled selected>Seleccione un producto</option>
    <option value="212112607">PECHUGA DESHUESADA</option>
    <option value="000000000">TRUTRO ENTERO</option>
    <option value="000000000">TRUTRO CUARTO</option>
    <option value="000000000">PECHUGA ENTERA</option>
    <option value="000000000">ALA TRUTRO</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>
    <option value="000000000">OTROS</option>	
</select>
<input type="number" id="meta" placeholder="Meta en kg">
<button class="btn" onclick="agregarPlan()">Agregar Plan</button>

<table id="tabla">
    <tr>
        <th>Producto</th>
        <th>Código</th>
        <th>Meta (kg)</th>
        <th>Producido (kg)</th>
        <th>Cumplimiento (%)</th>
        <th>Faltante (kg)</th>
        <th>Acciones</th>
    </tr>
</table>

<script>
// Función para actualizar fecha y hora en tiempo real
function actualizarFechaHora() {
    const fechaEl = document.getElementById("fecha");
    const horaEl = document.getElementById("hora");

    const ahora = new Date();

    const opcionesFecha = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
    fechaEl.textContent = ahora.toLocaleDateString('es-ES', opcionesFecha);

    const opcionesHora = { hour: '2-digit', minute: '2-digit', second: '2-digit' };
    horaEl.textContent = ahora.toLocaleTimeString('es-ES', opcionesHora);
}
setInterval(actualizarFechaHora, 1000);
actualizarFechaHora();

let planes = [];
let editingIndex = -1;

function agregarPlan() {
    const select = document.getElementById("producto");
    const codigo = select.value;
    const nombre = select.options[select.selectedIndex]?.text || "";
    const meta = parseFloat(document.getElementById("meta").value);

    if (!codigo || !nombre || isNaN(meta) || meta <= 0) {
        alert("Seleccione un producto y una meta válida.");
        return;
    }

    planes.push({ nombre, codigo, meta, producido: 0 });
    select.selectedIndex = 0;
    document.getElementById("meta").value = "";
    mostrarPlanes();
}

function mostrarPlanes() {
    const tabla = document.getElementById("tabla");
    tabla.innerHTML = `
        <tr>
            <th>Producto</th>
            <th>Código</th>
            <th>Meta (kg)</th>
            <th>Producido (kg)</th>
            <th>Cumplimiento (%)</th>
            <th>Faltante (kg)</th>
            <th>Acciones</th>
        </tr>
    `;

    planes.forEach((plan, index) => {
        const cumplimiento = plan.meta > 0 ? (plan.producido / plan.meta) * 100 : 0;
        const cumplimientoDisplay = cumplimiento.toFixed(1);
        const faltante = Math.max(plan.meta - plan.producido, 0);
        const color = cumplimiento < 50 ? '#f44336' : cumplimiento < 80 ? '#ff9800' : '#4CAF50';
        const barWidth = Math.max(0, Math.min(cumplimiento, 100));

        if (editingIndex === index) {
            tabla.innerHTML += `
                <tr>
                    <td><input type="text" id="editName${index}" value="${escapeHtml(plan.nombre)}"></td>
                    <td><input type="text" id="editCode${index}" value="${escapeHtml(plan.codigo)}"></td>
                    <td><input type="number" id="editMeta${index}" value="${plan.meta}" step="0.1"></td>
                    <td><input type="number" id="editProd${index}" value="${plan.producido}" step="0.1"></td>
                    <td>
                        <div class="progress-container">
                            <div class="progress-bar" style="width:${barWidth}%; background-color:${color};"></div>
                        </div>
                        ${cumplimientoDisplay}%
                    </td>
                    <td><strong>${faltante.toLocaleString()}</strong></td>
                    <td>
                        <button class="btn" onclick="guardarEdicion(${index})">Guardar</button>
                        <button class="btn btn-secondary" onclick="cancelarEdicion()">Cancelar</button>
                    </td>
                </tr>
            `;
        } else {
            tabla.innerHTML += `
                <tr>
                    <td>${escapeHtml(plan.nombre)}</td>
                    <td>${escapeHtml(plan.codigo)}</td>
                    <td><strong>${plan.meta.toLocaleString()}</strong></td>
                    <td>${plan.producido.toLocaleString()}</td>
                    <td>
                        <div class="progress-container">
                            <div class="progress-bar" style="width:${barWidth}%; background-color:${color};"></div>
                        </div>
                        ${cumplimientoDisplay}%
                    </td>
                    <td><strong>${faltante.toLocaleString()}</strong></td>
                    <td>
                        <input class="small-input" type="number" id="avance${index}" placeholder="kg">
                        <button class="btn" onclick="actualizarProducido(${index})">➕</button>
                        <button class="btn" onclick="iniciarEdicion(${index})">Editar</button>
                        <button class="btn btn-danger" onclick="eliminarPlan(${index})">Eliminar</button>
                    </td>
                </tr>
            `;
        }
    });
}

function actualizarProducido(index) {
    const avanceInput = document.getElementById(`avance${index}`);
    const avance = parseFloat(avanceInput.value);

    if (isNaN(avance) || avance <= 0) {
        alert("Ingrese un valor válido para el avance.");
        return;
    }

    planes[index].producido += avance;
    avanceInput.value = "";
    mostrarPlanes();
}

function iniciarEdicion(index) {
    editingIndex = index;
    mostrarPlanes();
    setTimeout(() => {
        const el = document.getElementById(`editName${index}`);
        if (el) el.focus();
    }, 10);
}

function guardarEdicion(index) {
    const nombre = document.getElementById(`editName${index}`).value.trim();
    const codigo = document.getElementById(`editCode${index}`).value.trim();
    const meta = parseFloat(document.getElementById(`editMeta${index}`).value);
    const producido = parseFloat(document.getElementById(`editProd${index}`).value);

    if (!nombre || !codigo || isNaN(meta) || meta <= 0 || isNaN(producido) || producido < 0) {
        alert('Valores inválidos. Nombre, código, meta (>0) y producido (>=0) son requeridos.');
        return;
    }

    planes[index] = { nombre, codigo, meta, producido };
    editingIndex = -1;
    mostrarPlanes();
}

function cancelarEdicion() {
    editingIndex = -1;
    mostrarPlanes();
}

function eliminarPlan(index) {
    if (!confirm(`¿Eliminar "${planes[index].nombre}"? Esto no se puede deshacer.`)) return;
    planes.splice(index, 1);
    if (editingIndex === index) editingIndex = -1;
    mostrarPlanes();
}

function escapeHtml(text) {
    return String(text)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
}

mostrarPlanes();
</script>

</body>
</html>
