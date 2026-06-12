 <!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>O Equilíbrio do Agronegócio no Brasil</title>
    <link rel="stylesheet" href="style.css">
    <!-- Biblioteca Chart.js para o gráfico interativo -->
    <script src="https://jsdelivr.net"></script>
</head>
<body>

    <header>
        <div class="container">
            <h1>Desafios do Agronegócio no Século XXI</h1>
            <p>O equilíbrio entre a força econômica, a agricultura familiar e a preservação ambiental.</p>
        </div>
    </header>

    <main class="container">
        
        <!-- Seção de Dados Estatísticos (Censo 2017) -->
        <section class="stats-section">
            <h2>Dados da Agricultura Familiar (Censo 2017)</h2>
            <div class="cards-grid">
                <div class="card bg-green">
                    <h3>77%</h3>
                    <p>Dos terrenos agropecuários brasileiros são da agricultura familiar.</p>
                </div>
                <div class="card bg-blue">
                    <h3>67%</h3>
                    <p>Das pessoas ocupadas no campo trabalham nesse setor.</p>
                </div>
                <div class="card bg-orange">
                    <h3>Até 4</h3>
                    <p>Módulos fiscais é o limite do terreno (fiscalizado pelo INCRA).</p>
                </div>
            </div>
        </section>

        <!-- Seção do Gráfico Interativo -->
        <section class="chart-section">
            <h2>Visualização dos Dados de Ocupação e Terras</h2>
            <div class="chart-container">
                <canvas id="agroChart"></canvas>
            </div>
        </section>

        <!-- Seção de Políticas Públicas e Desafios -->
        <section class="content-section">
            <div class="text-block">
                <h2>O Desafio da Sustentabilidade</h2>
                <p>O governo pode equilibrar a força do agronegócio com a conservação ambiental por meio de políticas públicas integradas. Clique nos botões abaixo para ver as principais frentes de ação:</p>
                
                <div class="tabs">
                    <button class="tab-btn active" onclick="showTab('credito')">Crédito Verde</button>
                    <button class="tab-btn" onclick="showTab('assistencia')">Assistência Técnica</button>
                    <button class="tab-btn" onclick="showTab('bioinsumos')">Bioinsumos</button>
                    <button class="tab-btn" onclick="showTab('fiscalizacao')">Fiscalização Rigorosa</button>
                </div>

                <div id="tab-content" class="tab-content-box">
                    Financiamentos com taxas reduzidas para produtores que adotam práticas de conservação e recuperação de áreas degradadas.
                </div>
            </div>
        </section>

    </main>

    <footer>
        <div class="container">
            <p>&copy; 2026 - Desenvolvimento Sustentável no Campo. Dados: IBGE / Jornal da USP.</p>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>

// Configuração do Gráfico Interativo usando Chart.js
document.addEventListener('DOMContentLoaded', () => {
    const ctx = document.getElementById('agroChart').getContext('2d');
    
    new Chart(ctx, {
        type: 'bar',
        data: {
            labels: ['Terrenos Agrícolas (%)', 'Mão de Obra no Campo (%)'],
            datasets: [{
                label: 'Agricultura Familiar',
                data:,
                backgroundColor: ['#2c5e3b', '#1a365d'],
                borderWidth: 1,
                borderRadius: 5
            }]
        },
        options: {
            responsive: true,
            scales: {
                y: {
                    beginAtZero: true,
                    max: 100,
                    title: {
                        display: true,
                        text: 'Porcentagem (%)'
                    }
                }
            },
            plugins: {
                legend: {
                    display: false // Esconde a legenda pois os eixos já explicam
                }
            }
        }
    });
});

// Textos das Abas Interativas (Políticas Públicas)
const tabData = {
    credito: "Financiamentos com taxas reduzidas para produtores que adotam práticas de conservação, agricultura regenerativa e recuperação de áreas degradadas.",
    assistencia: "Orientação profissional gratuita para pequenos produtores aplicarem técnicas sustentáveis de manejo do solo, evitando erosão e desperdício de água.",
    bioinsumos: "Investimento tecnológico e incentivo ao uso de fertilizantes orgânicos e defensores biológicos, reduzindo a dependência de defensivos químicos.",
    fiscalizacao: "Monitoramento por satélite e ações de campo eficientes para combater o desmatamento ilegal e punir crimes ambientais de forma célere."
};

// Função para alternar o conteúdo das abas
function showTab(tabKey) {
    // Atualiza o texto explicativo
    document.getElementById('tab-content').innerText = tabData[tabKey];
    
    // Atualiza o estado visual dos botões
    const buttons = document.querySelectorAll('.tab-btn');
    buttons.forEach(btn => btn.classList.remove('active'));
    
    // Adiciona classe ativa apenas ao botão clicado
    event.currentTarget.classList.add('active');
}

/* Configurações Gerais e Cores */
:root {
    --primary-color: #2c5e3b; /* Verde Agro */
    --secondary-color: #1a365d; /* Azul Econômico */
    --accent-color: #dd6b20; /* Laranja Destaque */
    --bg-light: #f7fafc;
    --text-dark: #2d3748;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: var(--bg-light);
    color: var(--text-dark);
    line-height: 1.6;
}

.container {
    width: 90%;
    max-width: 1100px;
    margin: 0 auto;
}

/* Header */
header {
    background: linear-gradient(135deg, var(--primary-color), #4a7c59);
    color: white;
    padding: 3rem 0;
    text-align: center;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

header h1 {
    font-size: 2.2rem;
    margin-bottom: 0.5rem;
}

/* Grid de Cartões */
section {
    margin: 3rem 0;
}

h2 {
    color: var(--secondary-color);
    margin-bottom: 1.5rem;
    font-size: 1.6rem;
    border-bottom: 2px solid #e2e8f0;
    padding-bottom: 0.5rem;
}

.cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
}

.card {
    padding: 2rem;
    border-radius: 8px;
    color: white;
    box-shadow: 0 4px 6px rgba(0,0,0,0.05);
    transition: transform 0.2s;
}

.card:hover {
    transform: translateY(-5px);
}

.bg-green { background-color: var(--primary-color); }
.bg-blue { background-color: var(--secondary-color); }
.bg-orange { background-color: var(--accent-color); }

.card h3 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
}

/* Área do Gráfico */
.chart-container {
    background: white;
    padding: 1.5rem;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.05);
    max-width: 600px;
    margin: 0 auto;
}

/* Abas Interativas (Tabs) */
.tabs {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1rem;
}

.tab-btn {
    background-color: #edf2f7;
    border: none;
    padding: 0.75rem 1.2rem;
    border-radius: 5px;
    cursor: pointer;
    font-weight: bold;
    color: var(--text-dark);
    transition: all 0.2s;
}

.tab-btn.active, .tab-btn:hover {
    background-color: var(--primary-color);
    color: white;
}

.tab-content-box {
    background: white;
    padding: 1.5rem;
    border-left: 4px solid var(--primary-color);
    border-radius: 0 8px 8px 0;
    box-shadow: 0 2px 4px rgba(0,0,0,0.05);
    min-height: 80px;
}

/* Footer */
footer {
    background-color: #2d3748;
    color: #a0aec0;
    text-align: center;
    padding: 1.5rem 0;
    font-size: 0.9rem;
    margin-top: 4rem;
}

/* Responsividade */
@media (max-width: 600px) {
    header h1 { font-size: 1.6rem; }
    .tab-btn { width: 100%; text-align: left; }
}

