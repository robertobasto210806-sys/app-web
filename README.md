<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Estadística & Probabilidad Master</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    <style>
        :root { --accent: #00d2ff; --bg: #121212; --card: #1e1e1e; }
        body { background-color: var(--bg); color: #e0e0e0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        .card { background: var(--card); border: 1px solid #333; color: white; border-radius: 15px; margin-bottom: 20px; }
        .btn-primary { background: linear-gradient(45deg, #00d2ff, #3a7bd5); border: none; }
        .stat-val { color: var(--accent); font-size: 1.5rem; font-weight: bold; }
        .table { color: #ccc; }
        .nav-tabs .nav-link { color: #aaa; border: none; }
        .nav-tabs .nav-link.active { background: transparent; color: var(--accent); border-bottom: 2px solid var(--accent); }
    </style>
</head>
<body>

<div class="container-fluid py-4">
    <header class="text-center mb-5">
        <h1 class="display-5 fw-bold text-gradient" style="color: var(--accent)">Análisis Estadístico Avanzado</h1>
        <p class="text-muted">Calculadora Integral de Probabilidad y Representación Gráfica</p>
    </header>

    <div class="row">
        <div class="col-lg-4">
            <div class="card p-4 shadow">
                <h4 class="mb-3">📥 Entrada de Datos</h4>
                <div class="mb-3">
                    <label class="form-label text-muted">Ingresa valores separados por coma:</label>
                    <textarea id="rawInput" class="form-control bg-dark text-white border-secondary" rows="5" placeholder="Ej: 12, 15, 12, 18, 20, 22, 25, 12, 15..."></textarea>
                </div>
                <div class="d-grid gap-2">
                    <button onclick="analizarManual()" class="btn btn-primary">Analizar Datos</button>
                    <button onclick="generarAleatorios()" class="btn btn-outline-info">Generar 30 Datos Aleatorios</button>
                </div>
                <hr class="my-4 border-secondary">
                <h5>🧮 Combinatoria</h5>
                <div class="row g-2">
                    <div class="col-6">
                        <input type="number" id="nVal" class="form-control bg-dark text-white" placeholder="n">
                    </div>
                    <div class="col-6">
                        <input type="number" id="rVal" class="form-control bg-dark text-white" placeholder="r">
                    </div>
                </div>
                <button onclick="calcCombinatoria()" class="btn btn-sm btn-secondary mt-2 w-100">Calcular nPr y nCr</button>
                <div id="combRes" class="mt-2 text-center small text-info"></div>
            </div>
        </div>

        <div class="col-lg-8">
            <ul class="nav nav-tabs mb-4" id="myTab" role="tablist">
                <li class="nav-item"><button class="nav-link active" data-bs-toggle="tab" data-bs-target="#stats">Estadística</button></li>
                <li class="nav-item"><button class="nav-link" data-bs-toggle="tab" data-bs-target="#charts">Gráficos</button></li>
                <li class="nav-item"><button class="nav-link" data-bs-toggle="tab" data-bs-target="#probability">Probabilidad y Conjuntos</button></li>
            </ul>

            <div class="tab-content">
                <div class="tab-pane fade show active" id="stats">
                    <div class="row mb-4">
                        <div class="col-md-3 text-center"><div class="card p-3"><small>Media</small><div id="m-media" class="stat-val">-</div></div></div>
                        <div class="col-md-3 text-center"><div class="card p-3"><small>Mediana</small><div id="m-mediana" class="stat-val">-</div></div></div>
                        <div class="col-md-3 text-center"><div class="card p-3"><small>Moda</small><div id="m-moda" class="stat-val">-</div></div></div>
                        <div class="col-md-3 text-center"><div class="card p-3"><small>Rango</small><div id="m-rango" class="stat-val">-</div></div></div>
                    </div>
                    <div class="card p-4">
                        <h5>Tabla de Frecuencias Completa</h5>
                        <div class="table-responsive">
                            <table class="table table-dark table-hover mt-3">
                                <thead>
                                    <tr>
                                        <th>x<sub>i</sub></th>
                                        <th>f<sub>i</sub> (Abs)</th>
                                        <th>f<sub>r</sub> (Rel)</th>
                                        <th>F<sub>i</sub> (Acum)</th>
                                        <th>F<sub>r</sub> (Acum Rel)</th>
                                    </tr>
                                </thead>
                                <tbody id="tableBody"></tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <div class="tab-pane fade" id="charts">
                    <div class="row">
                        <div class="col-md-6"><div class="card p-2"><h6>Histograma y Polígono</h6><canvas id="chartHist"></canvas></div></div>
                        <div class="col-md-6"><div class="card p-2"><h6>Ojiva</h6><canvas id="chartOjiva"></canvas></div></div>
                        <div class="col-12"><div class="card p-2"><h6>Diagrama de Pareto</h6><canvas id="chartPareto"></canvas></div></div>
                    </div>
                </div>

                <div class="tab-pane fade" id="probability">
                    <div class="card p-4">
                        <h5>Teoría de Conjuntos y Regla Multiplicativa</h5>
                        <div class="row mt-3">
                            <div class="col-md-6">
                                <label>P(A):</label><input type="number" id="pA" class="form-control mb-2" value="0.6" step="0.1">
                                <label>P(B):</label><input type="number" id="pB" class="form-control mb-2" value="0.4" step="0.1">
                                <button onclick="operarConjuntos()" class="btn btn-primary btn-sm">Calcular Operaciones</button>
                                <ul class="mt-3 list-unstyled">
                                    <li>Unión P(A∪B): <b id="resUnion">-</b></li>
                                    <li>Intersección P(A∩B): <b id="resInter">-</b></li>
                                    <li>Complemento P(A'): <b id="resComp">-</b></li>
                                </ul>
                            </div>
                            <div class="col-md-6 border-start border-secondary">
                                <h6>Esquema de Diagrama de Árbol (2 Niveles)</h6>
                                <div id="treeVisual" class="p-3 bg-dark rounded text-center" style="min-height: 150px;">
                                    <div class="small">P(A) ➔ P(B|A) = <span id="treeVal">-</span></div>
                                    <div class="mt-2 text-muted">Diagrama generado para eventos independientes.</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<script>
    let activeCharts = {};

    function generarAleatorios() {
        const d = Array.from({length: 30}, () => Math.floor(Math.random() * 100));
        document.getElementById('rawInput').value = d.join(', ');
        analizarManual();
    }

    function analizarManual() {
        const input = document.getElementById('rawInput').value;
        const data = input.split(',').map(n => parseFloat(n.trim())).filter(n => !isNaN(n)).sort((a,b) => a-b);
        
        if(data.length < 20) {
            Swal.fire('Atención', 'Se requieren al menos 20 datos para un análisis válido.', 'warning');
            return;
        }

        // Estadísticos básicos
        const n = data.length;
        const media = data.reduce((a,b) => a+b, 0) / n;
        const mediana = n % 2 === 0 ? (data[n/2 - 1] + data[n/2]) / 2 : data[Math.floor(n/2)];
        
        const freqs = data.reduce((acc, val) => { acc[val] = (acc[val] || 0) + 1; return acc; }, {});
        const maxFreq = Math.max(...Object.values(freqs));
        const moda = Object.keys(freqs).filter(k => freqs[k] === maxFreq);

        document.getElementById('m-media').innerText = media.toFixed(2);
        document.getElementById('m-mediana').innerText = mediana;
        document.getElementById('m-moda').innerText = moda.join(', ');
        document.getElementById('m-rango').innerText = data[n-1] - data[0];

        renderizarTablasYGraficos(data, freqs);
    }

    function renderizarTablasYGraficos(data, freqs) {
        const n = data.length;
        const labels = Object.keys(freqs).sort((a,b) => a-b);
        let Fi = 0;
        let html = '';
        
        const fiData = [], FiData = [], frData = [];

        labels.forEach(x => {
            const fi = freqs[x];
            const fr = fi / n;
            Fi += fi;
            const Fr = Fi / n;

            fiData.push(fi);
            FiData.push(Fi);
            frData.push(fr);

            html += `<tr>
                <td>${x}</td><td>${fi}</td><td>${fr.toFixed(3)}</td>
                <td>${Fi}</td><td>${Fr.toFixed(3)}</td>
            </tr>`;
        });
        document.getElementById('tableBody').innerHTML = html;

        // Histogram + Polígono
        initChart('chartHist', 'bar', labels, [
            { label: 'fi', data: fiData, backgroundColor: '#3a7bd5' },
            { label: 'Polígono', data: fiData, type: 'line', borderColor: '#00d2ff', tension: 0.3 }
        ]);

        // Ojiva
        initChart('chartOjiva', 'line', labels, [
            { label: 'Frec. Acumulada', data: FiData, borderColor: '#00d2ff', fill: true, backgroundColor: 'rgba(0, 210, 255, 0.1)' }
        ]);

        // Pareto
        const paretoSorted = labels.map((l, i) => ({l, f: fiData[i]})).sort((a,b) => b.f - a.f);
        let cumP = 0;
        initChart('chartPareto', 'bar', paretoSorted.map(o => o.l), [
            { label: 'Frecuencia', data: paretoSorted.map(o => o.f), backgroundColor: '#3a7bd5', yAxisID: 'y' },
            { label: '% Acumulado', data: paretoSorted.map(o => { cumP += (o.f/n*100); return cumP; }), type: 'line', borderColor: '#ff4b2b', yAxisID: 'y1' }
        ], { scales: { y1: { position: 'right', max: 100 } } });
    }

    function initChart(id, type, labels, datasets, options = {}) {
        if(activeCharts[id]) activeCharts[id].destroy();
        activeCharts[id] = new Chart(document.getElementById(id), {
            type, data: { labels, datasets }, options
        });
    }

    // Funciones de Probabilidad
    const fact = n => (n <= 1 ? 1 : n * fact(n - 1));
    
    function calcCombinatoria() {
        const n = parseInt(document.getElementById('nVal').value);
        const r = parseInt(document.getElementById('rVal').value);
        if(r > n) return;
        const p = fact(n) / fact(n-r);
        const c = p / fact(r);
        document.getElementById('combRes').innerHTML = `nPr: ${p.toLocaleString()} | nCr: ${c.toLocaleString()}`;
    }

    function operarConjuntos() {
        const a = parseFloat(document.getElementById('pA').value);
        const b = parseFloat(document.getElementById('pB').value);
        const inter = a * b; // Asumiendo independencia para el ejemplo
        const union = a + b - inter;
        
        document.getElementById('resUnion').innerText = union.toFixed(2);
        document.getElementById('resInter').innerText = inter.toFixed(2);
        document.getElementById('resComp').innerText = (1 - a).toFixed(2);
        document.getElementById('treeVal').innerText = inter.toFixed(2);
    }
</script>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
