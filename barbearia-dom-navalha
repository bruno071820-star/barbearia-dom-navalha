<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Barbearia Dom Navalha | Tradição & Estilo</title>
  <style>
    /* --- VARIÁVEIS E ESTILO VINTAGE --- */
    :root {
      --bg-dark: #121212;
      --card-bg: #1e1b18;
      --wood-dark: #2c1d11;
      --wood-light: #4a321a;
      --gold: #d4af37;
      --leather: #8b4513;
      --text-light: #f4e8c1;
      --text-muted: #a89f91;
      --border-color: #5c4033;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Georgia', 'Times New Roman', serif;
    }

    body {
      background-color: var(--bg-dark);
      color: var(--text-light);
      background-image: radial-gradient(circle, #1a1612 0%, #0a0908 100%);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background: linear-gradient(180deg, var(--wood-dark) 0%, #000 100%);
      border-bottom: 2px solid var(--gold);
      padding: 1.5rem 2rem;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.7);
    }

    header h1 {
      font-size: 2.5rem;
      color: var(--gold);
      letter-spacing: 2px;
      text-transform: uppercase;
      text-shadow: 2px 2px 4px #000;
    }

    header p {
      font-style: italic;
      color: var(--text-muted);
      font-size: 0.9rem;
    }

    nav {
      margin-top: 1rem;
      display: flex;
      justify-content: center;
      gap: 15px;
    }

    nav button {
      background: var(--leather);
      color: var(--text-light);
      border: 1px solid var(--gold);
      padding: 8px 16px;
      cursor: pointer;
      font-size: 0.9rem;
      text-transform: uppercase;
      transition: all 0.3s;
      border-radius: 3px;
    }

    nav button:hover {
      background: var(--gold);
      color: #000;
    }

    .container {
      max-width: 900px;
      margin: 2rem auto;
      padding: 0 1rem;
      width: 100%;
      flex: 1;
    }

    .card {
      background: var(--card-bg);
      border: 1px solid var(--border-color);
      box-shadow: inset 0 0 15px rgba(0,0,0,0.8), 0 5px 15px rgba(0,0,0,0.5);
      padding: 2rem;
      border-radius: 4px;
      margin-bottom: 2rem;
    }

    h2 {
      color: var(--gold);
      border-bottom: 1px dashed var(--gold);
      padding-bottom: 0.5rem;
      margin-bottom: 1.5rem;
      text-transform: uppercase;
      font-size: 1.4rem;
    }

    form {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 0.3rem;
    }

    label {
      font-size: 0.85rem;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    input, select {
      background: #0d0c0b;
      border: 1px solid var(--border-color);
      color: var(--text-light);
      padding: 10px;
      border-radius: 3px;
      font-size: 1rem;
    }

    input:focus, select:focus {
      outline: none;
      border-color: var(--gold);
    }

    .btn-submit {
      background: linear-gradient(180deg, var(--gold) 0%, #997a15 100%);
      color: #000;
      font-weight: bold;
      border: none;
      padding: 12px;
      cursor: pointer;
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-top: 1rem;
      transition: opacity 0.2s;
    }

    .btn-submit:hover {
      opacity: 0.9;
    }

    /* --- PAINEL ADMIN --- */
    .admin-login {
      max-width: 400px;
      margin: 0 auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 1rem;
      font-size: 0.9rem;
    }

    th, td {
      border: 1px solid var(--border-color);
      padding: 10px;
      text-align: left;
    }

    th {
      background-color: var(--wood-dark);
      color: var(--gold);
    }

    tr:nth-child(even) {
      background-color: #161412;
    }

    .badge {
      background: var(--gold);
      color: #000;
      padding: 2px 6px;
      font-size: 0.75rem;
      font-weight: bold;
      border-radius: 2px;
    }

    .hidden {
      display: none;
    }

    footer {
      text-align: center;
      padding: 1rem;
      font-size: 0.8rem;
      color: var(--text-muted);
      border-top: 1px solid var(--wood-dark);
    }
  </style>
</head>
<body>

  <header>
    <h1>Dom Navalha</h1>
    <p>Barbearia Clássica • Desde 1928</p>
    <nav>
      <button onclick="showSection('agendamento')">Agendar Horário</button>
      <button onclick="showSection('admin')">Painel do Barbeiro</button>
    </nav>
  </header>

  <div class="container">

    <!-- ÁREA DO CLIENTE / AGENDAMENTO -->
    <section id="sec-agendamento" class="card">
      <h2>Agende seu Horário</h2>
      <form id="form-agendamento">
        <div class="form-group">
          <label for="nome">Nome Completo</label>
          <input type="text" id="nome" required placeholder="Ex: Carlos Oliveira">
        </div>

        <div style="display: flex; gap: 10px;">
          <div class="form-group" style="flex: 1;">
            <label for="idade">Idade</label>
            <input type="number" id="idade" required min="1" max="120" placeholder="Ex: 30">
          </div>
          <div class="form-group" style="flex: 2;">
            <label for="celular">Celular (WhatsApp)</label>
            <input type="tel" id="celular" required placeholder="(11) 99999-9999">
          </div>
        </div>

        <div class="form-group">
          <label for="servico">Serviço</label>
          <select id="servico" required>
            <option value="Cabelo & Barba (R$ 70)">Cabelo & Barba — R$ 70</option>
            <option value="Corte Clássico (R$ 45)">Corte Clássico — R$ 45</option>
            <option value="Barba Tradicional (R$ 35)">Barba Tradicional — R$ 35</option>
          </select>
        </div>

        <div style="display: flex; gap: 10px;">
          <div class="form-group" style="flex: 1;">
            <label for="data">Data</label>
            <input type="date" id="data" required>
          </div>
          <div class="form-group" style="flex: 1;">
            <label for="hora">Horário</label>
            <input type="time" id="hora" required>
          </div>
        </div>

        <button type="submit" class="btn-submit">Confirmar Agendamento</button>
      </form>
    </section>

    <!-- ÁREA DO ADMIN (LOGIN E PAINEL) -->
    <section id="sec-admin" class="hidden">
      
      <!-- Login Admin -->
      <div id="admin-auth" class="card admin-login">
        <h2>Área Restrita - Barbeiro</h2>
        <form id="form-login">
          <div class="form-group">
            <label for="admin-user">Usuário</label>
            <input type="text" id="admin-user" placeholder="admin" required>
          </div>
          <div class="form-group">
            <label for="admin-pass">Senha</label>
            <input type="password" id="admin-pass" placeholder="1234" required>
          </div>
          <button type="submit" class="btn-submit">Acessar Painel</button>
        </form>
      </div>

      <!-- Dashboard Admin -->
      <div id="admin-dashboard" class="card hidden">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem;">
          <h2>Painel de Agendamentos</h2>
          <button onclick="logoutAdmin()" style="background: transparent; color: var(--gold); border: 1px solid var(--gold); padding: 4px 8px; cursor: pointer;">Sair</button>
        </div>
        
        <table id="tabela-agendamentos">
          <thead>
            <tr>
              <th>Cliente</th>
              <th>Idade</th>
              <th>Contato</th>
              <th>Serviço</th>
              <th>Data/Hora</th>
            </tr>
          </thead>
          <tbody>
            <!-- Preenchido via JavaScript -->
          </tbody>
        </table>
      </div>

    </section>

  </div>

  <footer>
    <p>&copy; 2026 Barbearia Dom Navalha. Estilo e Tradição.</p>
  </footer>

  <script>
    // --- LÓGICA DE NAVEGAÇÃO ENTRE ABAS ---
    function showSection(section) {
      document.getElementById('sec-agendamento').classList.add('hidden');
      document.getElementById('sec-admin').classList.add('hidden');

      if (section === 'agendamento') {
        document.getElementById('sec-agendamento').classList.remove('hidden');
      } else if (section === 'admin') {
        document.getElementById('sec-admin').classList.remove('hidden');
      }
    }

    // --- LÓGICA DE ARMAZENAMENTO E AGENDAMENTO ---
    const formAgendamento = document.getElementById('form-agendamento');
    const barbeiroNumWhatsApp = "5511999999999"; // INSIRA O NÚMERO DA BARBEARIA AQUI

    formAgendamento.addEventListener('submit', function(e) {
      e.preventDefault();

      const agendamento = {
        nome: document.getElementById('nome').value,
        idade: document.getElementById('idade').value,
        celular: document.getElementById('celular').value,
        servico: document.getElementById('servico').value,
        data: document.getElementById('data').value,
        hora: document.getElementById('hora').value
      };

      // Salva no localStorage (banco de dados local do navegador)
      let agendamentos = JSON.parse(localStorage.getItem('agendamentos')) || [];
      agendamentos.push(agendamento);
      localStorage.setItem('agendamentos', JSON.stringify(agendamentos));

      // --- INTEGRACAO WHATSAPP ---
      // Gera o link para notificação via WhatsApp enviando mensagem pronta
      const mensagem = `Olá, *${agendamento.nome}*! Seu agendamento na *Dom Navalha* foi confirmado:%0A%0A` +
                       `✂️ *Serviço:* ${agendamento.servico}%0A` +
                       `📅 *Data:* ${agendamento.data}%0A` +
                       `⏰ *Horário:* ${agendamento.hora}%0A%0A` +
                       `Aguardamos você!`;

      // Limpa os dados do formulário
      formAgendamento.reset();
      alert('Agendamento realizado com sucesso! Você será redirecionado para o WhatsApp para confirmação.');

      // Redireciona para o WhatsApp
      window.open(`https://api.whatsapp.com/send?phone=${barbeiroNumWhatsApp}&text=${mensagem}`, '_blank');
      
      // Atualiza o painel admin
      carregarAgendamentos();
    });

    // --- LÓGICA DO PAINEL ADMIN ---
    const formLogin = document.getElementById('form-login');
    const adminAuth = document.getElementById('admin-auth');
    const adminDashboard = document.getElementById('admin-dashboard');

    // Login Simples (Mockup)
    formLogin.addEventListener('submit', function(e) {
      e.preventDefault();
      const user = document.getElementById('admin-user').value;
      const pass = document.getElementById('admin-pass').value;

      if (user === 'admin' && pass === '1234') {
        adminAuth.classList.add('hidden');
        adminDashboard.classList.remove('hidden');
        carregarAgendamentos();
      } else {
        alert('Usuário ou senha incorretos!');
      }
    });

    function logoutAdmin() {
      adminDashboard.classList.add('hidden');
      adminAuth.classList.remove('hidden');
      document.getElementById('admin-user').value = '';
      document.getElementById('admin-pass').value = '';
    }

    function carregarAgendamentos() {
      const tbody = document.querySelector('#tabela-agendamentos tbody');
      tbody.innerHTML = '';

      const agendamentos = JSON.parse(localStorage.getItem('agendamentos')) || [];

      if (agendamentos.length === 0) {
        tbody.innerHTML = '<tr><td colspan="5" style="text-align:center;">Nenhum agendamento encontrado.</td></tr>';
        return;
      }

      agendamentos.forEach(item => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${item.nome}</td>
          <td>${item.idade} anos</td>
          <td>${item.celular}</td>
          <td><span class="badge">${item.servico}</span></td>
          <td>${item.data} às ${item.hora}</td>
        `;
        tbody.appendChild(tr);
      });
    }
  </script>
</body>
</html>
