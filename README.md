<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Definite Integration Calculator</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/11.8.0/math.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body class="bg-gray-50 min-h-screen flex flex-col items-center justify-center p-4">

    <div class="bg-white rounded-2xl shadow-xl p-6 w-full max-w-4xl grid grid-cols-1 md:grid-cols-3 gap-6">
        
        <div class="md:col-span-1 flex flex-col justify-between space-y-6">
            <div>
                <h1 class="text-2xl font-bold text-gray-800 mb-2">Integration Calc</h1>
                <p class="text-sm text-gray-500 mb-6">Calculate and visualize the definite integral $\int_{a}^{b} f(x) \, dx$.</p>
                
                <div class="space-y-4">
                    <div>
                        <label class="block text-sm font-semibold text-gray-700 mb-1">Function $f(x)$</label>
                        <input id="functionInput" type="text" value="x^2 - 2x" 
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 font-mono"
                            placeholder="e.g., sin(x), x^2 + 2">
                    </div>
                    
                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-1">Lower Bound ($a$)</label>
                            <input id="boundA" type="number" value="0" step="any"
                                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-1">Upper Bound ($b$)</label>
                            <input id="boundB" type="number" value="3" step="any"
                                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                        </div>
                    </div>

                    <button id="calculateBtn" 
                        class="w-full bg-blue-600 hover:bg-blue-700 text-white font-medium py-2.5 rounded-lg transition-colors cursor-pointer mt-2">
                        Calculate & Plot
                    </button>
                </div>
            </div>

            <div class="bg-blue-50 border border-blue-100 rounded-xl p-4 mt-4">
                <span class="text-xs font-bold uppercase tracking-wider text-blue-600 block mb-1">Result Area</span>
                <div id="resultValue" class="text-3xl font-mono font-bold text-blue-900">0.00</div>
                <div id="errorMessage" class="text-sm text-red-600 hidden mt-2"></div>
            </div>
        </div>

        <div class="md:col-span-2 relative min-h-[350px] bg-gray-50 rounded-xl p-2 border border-gray-100 flex items-center justify-center">
            <canvas id="graphCanvas"></canvas>
        </div>

    </div>

    <script>
        let chartInstance = null;

        // Numerical Integration using Simpson's Rule
        function simpsonsRule(f, a, b, n = 1000) {
            if (n % 2 !== 0) n++; // n must be even
            const h = (b - a) / n;
            let sum = f(a) + f(b);

            for (let i = 1; i < n; i++) {
                const x = a + i * h;
                sum += i % 2 === 0 ? 2 * f(x) : 4 * f(x);
            }
            return (h / 3) * sum;
        }

        function updateCalculator() {
            const exprString = document.getElementById('functionInput').value;
            const a = parseFloat(document.getElementById('boundA').value);
            const b = parseFloat(document.getElementById('boundB').value);
            const errorDiv = document.getElementById('errorMessage');
            const resultDiv = document.getElementById('resultValue');

            errorDiv.classList.add('hidden');

            try {
                // Compile the math expression using math.js
                const compiledExpr = math.compile(exprString);
                const f = (x) => compiledExpr.evaluate({ x: x });

                // Basic validation
                if (isNaN(a) || !isFinite(a) || isNaN(b) || !isFinite(b)) {
                    throw new Error("Please enter valid numerical bounds.");
                }

                // 1. Calculate the Integral
                const integralResult = simpsonsRule(f, a, b);
                resultDiv.textContent = Number(integralResult.toFixed(5)).toString();

                // 2. Generate Graph Data
                // Dynamic padding around bounds for viewport framing
                const margin = Math.abs(b - a) * 0.5 || 2; 
                const minX = Math.min(a, b) - margin;
                const maxX = Math.max(a, b) + margin;
                
                const labels = [];
                const lineData = [];
                const fillData = [];
                
                const steps = 200;
                const stepSize = (maxX - minX) / steps;

                for (let i = 0; i <= steps; i++) {
                    const x = minX + i * stepSize;
                    let y;
                    try { y = f(x); } catch(e) { y = null; }

                    if (typeof y === 'number' && isFinite(y)) {
                        labels.push(x);
                        lineData.push({ x: x, y: y });
                        
                        // Fill data only inside [a, b] interval
                        if (x >= Math.min(a, b) && x <= Math.max(a, b)) {
                            fillData.push({ x: x, y: y });
                        }
                    }
                }

                // 3. Render Chart.js Graph
                renderGraph(lineData, fillData, a, b);

            } catch (error) {
                errorDiv.textContent = error.message || "Invalid expression.";
                errorDiv.classList.remove('hidden');
                resultDiv.textContent = "Error";
            }
        }

        function renderGraph(lineData, fillData, a, b) {
            const ctx = document.getElementById('graphCanvas').getContext('2d');
            
            if (chartInstance) {
                chartInstance.destroy();
            }

            chartInstance = new Chart(ctx, {
                type: 'scatter',
                data: {
                    datasets: [
                        {
                            label: 'f(x)',
                            data: lineData,
                            showLine: true,
                            borderColor: '#2563eb', // Blue-600
                            borderWidth: 2,
                            pointRadius: 0,
                            fill: false
                        },
                        {
                            label: 'Integrated Area',
                            data: fillData,
                            showLine: true,
                            borderColor: 'transparent',
                            pointRadius: 0,
                            fill: 'origin',
                            backgroundColor: 'rgba(37, 99, 235, 0.2)', // Translucent Blue
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false }
                    },
                    scales: {
                        x: {
                            type: 'linear',
                            position: 'bottom',
                            grid: { color: '#e5e7eb' },
                            title: { display: true, text: 'x', font: { weight: 'bold' } }
                        },
                        y: {
                            type: 'linear',
                            grid: { color: '#e5e7eb' },
                            title: { display: true, text: 'y', font: { weight: 'bold' } }
                        }
                    }
                }
            });
        }

        // Event Listeners
        document.getElementById('calculateBtn').addEventListener('click', updateCalculator);
        
        // Initial build on load
        window.addEventListener('DOMContentLoaded', updateCalculator);
    </script>
</body>
</html>
