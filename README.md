<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>_cartasdeoxum | Consultas de Cartomancia</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Raleway:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #d4af37;
            --purple-deep: #4b0082;
            --dark-bg: #0a0a0a;
        }
        body {
            font-family: 'Raleway', sans-serif;
            background-color: var(--dark-bg);
            color: #f3f4f6;
            scroll-behavior: smooth;
        }
        h1, h2, h3, .font-cinzel {
            font-family: 'Cinzel', serif;
        }
        .gold-text { color: var(--gold); }
        .gold-border { border-color: var(--gold); }
        .bg-purple-mystic { background-color: var(--purple-deep); }
        .gradient-bg {
            background: linear-gradient(135deg, #0a0a0a 0%, #1a0b2e 100%);
        }
        .service-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(212, 175, 55, 0.2);
            transition: all 0.3s ease;
        }
        .service-card:hover {
            border-color: var(--gold);
            transform: translateY(-5px);
            background: rgba(75, 0, 130, 0.1);
        }
    </style>
</head>
<body class="gradient-bg">

    <!-- Navegação -->
    <nav class="fixed w-full z-50 bg-black/80 backdrop-blur-lg border-b border-[#d4af37]/30">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-xl md:text-2xl font-cinzel gold-text font-bold tracking-widest text-lowercase">_cartasdeoxum</div>
            <a href="#contato" class="text-xs uppercase gold-text border border-[#d4af37] px-4 py-2 rounded hover:bg-[#d4af37] hover:text-black transition font-bold">Agendar</a>
        </div>
    </nav>

    <!-- Cabeçalho -->
    <header class="pt-32 pb-16 px-6 text-center">
        <div class="max-w-4xl mx-auto">
            <h1 class="text-4xl md:text-6xl mb-6 gold-text font-cinzel lowercase">_cartasdeoxum</h1>
            <p class="text-lg text-gray-300 italic mb-10">"As cartas não mentem, elas iluminam o seu caminho."</p>
            
            <!-- Áreas de Atuação -->
            <div class="flex flex-wrap justify-center gap-4 text-sm md:text-base mb-12">
                <span class="px-4 py-2 rounded-full border border-purple-500/50 bg-purple-900/20"><i class="fas fa-heart mr-2 gold-text"></i>Amor</span>
                <span class="px-4 py-2 rounded-full border border-purple-500/50 bg-purple-900/20"><i class="fas fa-coins mr-2 gold-text"></i>Financeiro</span>
                <span class="px-4 py-2 rounded-full border border-purple-500/50 bg-purple-900/20"><i class="fas fa-dove mr-2 gold-text"></i>Espiritual</span>
                <span class="px-4 py-2 rounded-full border border-purple-500/50 bg-purple-900/20"><i class="fas fa-question mr-2 gold-text"></i>Dúvidas</span>
                <span class="px-4 py-2 rounded-full border border-purple-500/50 bg-purple-900/20"><i class="fas fa-comment-dots mr-2 gold-text"></i>Conselhos</span>
                <span class="px-4 py-2 rounded-full border border-purple-500/50 bg-purple-900/20"><i class="fas fa-map-signs mr-2 gold-text"></i>Caminhos</span>
            </div>
        </div>
    </header>

    <!-- Tabela de Preços -->
    <section id="valores" class="py-12 px-6">
        <div class="container mx-auto">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 max-w-6xl mx-auto">
                
                <!-- Card 1 -->
                <div class="service-card p-6 rounded-xl">
                    <h3 class="font-cinzel text-xl mb-2 gold-text">1 Pergunta Objetiva</h3>
                    <p class="text-3xl font-bold mb-4">R$ 10,00</p>
                    <p class="text-xs text-gray-400 mb-6 uppercase tracking-widest">Ideal para dúvidas rápidas e diretas.</p>
                </div>

                <!-- Card 2 -->
                <div class="service-card p-6 rounded-xl">
                    <h3 class="font-cinzel text-xl mb-2 gold-text">1 Pergunta Aprofundada</h3>
                    <p class="text-3xl font-bold mb-4">R$ 15,00</p>
                    <p class="text-xs text-gray-400 mb-6 uppercase tracking-widest">Resposta detalhada com conselhos.</p>
                </div>

                <!-- Card 3 -->
                <div class="service-card p-6 rounded-xl bg-purple-900/10">
                    <h3 class="font-cinzel text-xl mb-2 gold-text">3 Perguntas</h3>
                    <p class="text-3xl font-bold mb-4">R$ 20,00</p>
                    <p class="text-xs text-gray-400 mb-6 uppercase tracking-widest">As dúvidas mais urgentes resolvidas.</p>
                </div>

                <!-- Card 4 -->
                <div class="service-card p-6 rounded-xl">
                    <h3 class="font-cinzel text-xl mb-2 gold-text">5 Perguntas</h3>
                    <p class="text-3xl font-bold mb-4">R$ 35,00</p>
                    <p class="text-xs text-gray-400 mb-6 uppercase tracking-widest">Visão ampla sobre diferentes temas.</p>
                </div>

                <!-- Card 5 (Destaque) -->
                <div class="service-card p-6 rounded-xl border-2 border-[#d4af37] bg-purple-900/20 shadow-xl shadow-purple-500/10">
                    <div class="absolute top-0 right-0 bg-[#d4af37] text-black text-[10px] font-bold px-3 py-1 uppercase">Completo</div>
                    <h3 class="font-cinzel text-xl mb-2 gold-text">Tiragem Completa</h3>
                    <p class="text-3xl font-bold mb-4">R$ 60,00</p>
                    <p class="text-xs text-gray-300 mb-6 uppercase tracking-widest">Análise profunda de todas as áreas (Amor, Financeiro, Espiritual).</p>
                </div>

                <!-- Card 6 (Emergência) -->
                <div class="service-card p-6 rounded-xl border-dashed border-red-500/50 flex flex-col justify-center items-center text-center">
                    <div class="text-red-500 text-2xl mb-2"><i class="fas fa-bolt"></i></div>
                    <h3 class="font-cinzel text-lg mb-1 uppercase">Emergência</h3>
                    <p class="text-sm text-gray-400">+ R$ 20,00 em qualquer tiragem</p>
                    <p class="text-[10px] text-gray-500 mt-2 italic">Atendimento prioritário imediato.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Formulário -->
    <section id="contato" class="py-20 px-6 bg-black/40">
        <div class="container mx-auto max-w-2xl">
            <div class="bg-[#150a26] border border-[#d4af37]/30 p-8 rounded-2xl shadow-2xl">
                <h2 class="text-3xl font-cinzel text-center gold-text mb-8">Agendar com _cartasdeoxum</h2>
                
                <form onsubmit="sendToWhatsApp(event)" class="space-y-6">
                    <div>
                        <label class="block text-xs uppercase text-gray-400 mb-2 tracking-widest">Seu Nome</label>
                        <input type="text" id="userName" required class="w-full bg-black/50 border border-white/10 rounded-lg p-3 text-white focus:border-[#d4af37] outline-none">
                    </div>

                    <div>
                        <label class="block text-xs uppercase text-gray-400 mb-2 tracking-widest">Escolha a Consulta</label>
                        <select id="tiragemSelect" onchange="updateTotal()" class="w-full bg-black/50 border border-white/10 rounded-lg p-3 text-white focus:border-[#d4af37] outline-none">
                            <option value="10">1 Pergunta Objetiva (R$ 10)</option>
                            <option value="15">1 Pergunta Aprofundada (R$ 15)</option>
                            <option value="20">3 Perguntas (R$ 20)</option>
                            <option value="35">5 Perguntas (R$ 35)</option>
                            <option value="60" selected>Tiragem Completa (R$ 60)</option>
                        </select>
                    </div>

                    <div class="flex items-center space-x-3 p-4 bg-red-900/10 border border-red-500/20 rounded-lg">
                        <input type="checkbox" id="emergencyCheck" onchange="updateTotal()" class="w-5 h-5 accent-[#d4af37]">
                        <div>
                            <label for="emergencyCheck" class="text-sm font-bold text-red-400 cursor-pointer uppercase">Urgência / Emergência (+ R$ 20,00)</label>
                        </div>
                    </div>

                    <div class="pt-4 border-t border-white/10 text-center">
                        <p class="text-gray-400 text-sm uppercase mb-1">Valor Total</p>
                        <div id="displayTotal" class="text-4xl font-bold gold-text">R$ 60,00</div>
                    </div>

                    <button type="submit" class="w-full py-4 bg-[#d4af37] text-black font-bold rounded-lg hover:bg-yellow-500 transition uppercase tracking-widest flex items-center justify-center">
                        <i class="fab fa-whatsapp mr-2 text-xl"></i> Enviar Pedido
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 border-t border-white/5 text-center px-6">
        <div class="mb-6 font-cinzel gold-text text-xl lowercase">_cartasdeoxum</div>
        <p class="text-xs text-gray-500 uppercase tracking-widest max-w-md mx-auto">Amor • Financeiro • Espiritual • Dúvidas • Conselhos • Caminhos</p>
        <div class="mt-8 flex justify-center space-x-6 text-xl text-gray-400">
            <a href="#" class="hover:text-[#d4af37]"><i class="fab fa-instagram"></i></a>
            <a href="#" class="hover:text-[#d4af37]"><i class="fab fa-whatsapp"></i></a>
        </div>
    </footer>

    <script>
        function updateTotal() {
            const tiragemValue = parseInt(document.getElementById('tiragemSelect').value);
            const isEmergency = document.getElementById('emergencyCheck').checked;
            let total = tiragemValue;
            if (isEmergency) total += 20;
            document.getElementById('displayTotal').innerText = `R$ ${total},00`;
        }

        function sendToWhatsApp(event) {
            event.preventDefault();
            const name = document.getElementById('userName').value;
            const tiragem = document.getElementById('tiragemSelect').options[document.getElementById('tiragemSelect').selectedIndex].text;
            const emergency = document.getElementById('emergencyCheck').checked ? "SIM (Emergência)" : "Não";
            const total = document.getElementById('displayTotal').innerText;
            
            const message = `Olá _cartasdeoxum! Gostaria de agendar uma consulta.%0A%0A*Nome:* ${name}%0A*Escolha:* ${tiragem}%0A*Emergência:* ${emergency}%0A*Valor Total:* ${total}%0A%0AAguardo seu retorno!`;
            
            // Lembre-se de colocar o seu número aqui:
            const seuNumero = "5500000000000"; 
            window.open(`https://wa.me/${seuNumero}?text=${message}`, '_blank');
        }
    </script>
</body>
</html>

