<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MercosurLex & Docs Hub — Sistema Online Integrado (Supabase)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- SDK Oficial do Supabase -->
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif; }
    .tab-panel { display: none; }
    .tab-panel.active { display: block; }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen flex flex-col">

  <!-- TOAST DE NOTIFICAÇÃO -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden items-center gap-3 bg-slate-900 text-white px-5 py-3.5 rounded-xl shadow-2xl border border-emerald-500/40 text-sm font-medium">
    <span class="text-emerald-400 font-bold">✓</span>
    <span id="toast-msg"></span>
  </div>

  <!-- =====================================================================
       PORTAL DE LOGIN & CADASTRO REAL (SUPABASE AUTH)
  ====================================================================== -->
  <div id="login-portal" class="min-h-screen bg-slate-950 flex flex-col justify-center items-center px-4 py-10">
    <div class="w-full max-w-4xl grid grid-cols-1 lg:grid-cols-12 bg-white rounded-3xl shadow-2xl overflow-hidden border border-slate-800">

      <!-- COLUNA ESQUERDA -->
      <div class="lg:col-span-5 bg-slate-900 text-white p-8 flex flex-col justify-between">
        <div class="space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 text-xs font-semibold">
            ⚖ BR • UY • AR • PY — NUVEM ATIVA
          </div>
          <h1 class="text-2xl font-extrabold tracking-tight">MercosurLex & Docs Hub</h1>
          <p class="text-xs text-slate-300 leading-relaxed">
            Portal conectado em nuvem para contratação, acompanhamento de dossiês, upload real de documentos, planilhas colaborativas e controle financeiro no Mercosul.
          </p>

          <div class="pt-3 border-t border-slate-800 space-y-2">
            <p class="text-[11px] font-bold uppercase tracking-wider text-amber-400">Regra de Ouro Mercosul</p>
            <ul class="text-[11px] text-slate-300 space-y-1.5 list-disc pl-4">
              <li>Sem assinatura de peças privativas de advogado.</li>
              <li>Diagnóstico técnico/documental (sem parecer jurídico vinculante).</li>
              <li>Respeito à fé pública de tabeliães/escribanos e registradores.</li>
            </ul>
          </div>
        </div>
        <div class="pt-6 border-t border-slate-800 text-[11px] text-slate-400">
          LGPD (BR) • Ley 18.331 (UY) • Ley 25.326 (AR) • Ley 6.534/20 (PY)
        </div>
      </div>

      <!-- COLUNA DIREITA: LOGIN E CRIAÇÃO DE CONTA -->
      <div class="lg:col-span-7 p-8 sm:p-10 flex flex-col justify-center space-y-5">
        <div class="flex items-center justify-between">
          <div>
            <h2 id="auth-heading" class="text-xl font-bold text-slate-900">Entrar no Portal</h2>
            <p class="text-xs text-slate-500 mt-0.5">Autenticação real para Clientes, Parceiros e Equipe</p>
          </div>
          <button type="button" onclick="toggleAuthMode()" id="auth-mode-switch" class="text-xs font-bold text-emerald-700 hover:underline">
            Criar Nova Conta →
          </button>
        </div>

        <!-- SELEÇÃO DE PERFIL -->
        <div class="grid grid-cols-3 gap-2 bg-slate-100 p-1.5 rounded-xl text-xs font-semibold">
          <button type="button" onclick="selectLoginRole('client')" id="login-tab-client" class="py-2 px-3 rounded-lg bg-white text-slate-900 shadow-sm">👤 Cliente</button>
          <button type="button" onclick="selectLoginRole('partner')" id="login-tab-partner" class="py-2 px-3 rounded-lg text-slate-600">💼 Parceiro</button>
          <button type="button" onclick="selectLoginRole('team')" id="login-tab-team" class="py-2 px-3 rounded-lg text-slate-600">🛡 Equipe</button>
        </div>

        <form onsubmit="handleSupabaseAuth(event)" class="space-y-4">
          <div id="signup-extra-fields" class="hidden space-y-3">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nome Completo / Razão Social</label>
              <input type="text" id="auth-fullname" placeholder="Ex.: Dreice Lucila Muller / Escritório" class="w-full text-sm border border-slate-300 rounded-xl px-3.5 py-2" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">E-mail de Backup (Contingência LGPD)</label>
              <input type="email" id="auth-backup-email" placeholder="backup@seudominio.com" class="w-full text-sm border border-slate-300 rounded-xl px-3.5 py-2" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">E-mail de Acesso</label>
            <input type="email" id="login-email" required placeholder="seuemail@dominio.com" class="w-full text-sm border border-slate-300 rounded-xl px-3.5 py-2.5 focus:outline-none focus:border-emerald-500" />
          </div>

          <div>
            <div class="flex items-center justify-between mb-1">
              <label class="block text-xs font-semibold text-slate-700">Senha (mínimo 6 caracteres)</label>
              <button type="button" onclick="sendPasswordReset()" class="text-[11px] font-semibold text-emerald-700 hover:underline">Esqueci minha senha</button>
            </div>
            <input type="password" id="login-password" required minlength="6" placeholder="••••••••" class="w-full text-sm border border-slate-300 rounded-xl px-3.5 py-2.5 focus:outline-none focus:border-emerald-500" />
          </div>

          <button type="submit" id="auth-submit-btn" class="w-full py-3 px-4 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm rounded-xl shadow-md transition">
            Acessar Sistema Online →
          </button>
        </form>

        <p id="connection-status" class="text-[11px] text-slate-500 text-center">
          Conectado ao Supabase Cloud • Sincronização multiusuário ativa
        </p>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       APLICAÇÃO PRINCIPAL (APÓS LOGIN REAL NO SUPABASE)
  ====================================================================== -->
  <div id="main-app" class="hidden flex-col min-h-screen">
    <header class="bg-slate-900 text-white border-b border-slate-800 sticky top-0 z-40">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <div class="flex items-center gap-3">
          <div class="p-2.5 bg-emerald-500/15 border border-emerald-400/30 rounded-xl text-emerald-400 font-bold text-xl">⚖</div>
          <div>
            <div class="flex items-center gap-2">
              <h1 class="text-xl font-bold tracking-tight">MercosurLex & Docs Hub</h1>
              <span class="text-[11px] font-semibold uppercase bg-emerald-500/20 text-emerald-300 px-2 py-0.5 rounded-full border border-emerald-400/30">ONLINE • CLOUD</span>
            </div>
            <p class="text-xs text-slate-400 mt-0.5">Gestão Jurídica, Notarial, Pericial, Imobiliária & Legal Ops — Mercosul</p>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-3">
          <div class="flex items-center gap-2 bg-slate-800 border border-slate-700 px-3 py-1.5 rounded-lg text-xs">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span id="logged-user-display" class="font-semibold text-slate-200">—</span>
            <span id="logged-role-pill" class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[10px] font-bold uppercase">CLIENTE</span>
          </div>

          <button onclick="logoutSupabase()" class="px-3 py-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 text-rose-200 border border-rose-500/30 text-xs font-semibold">
            Sair
          </button>
        </div>
      </div>

      <nav class="max-w-7xl mx-auto px-4 sm:px-6 flex overflow-x-auto gap-1 border-t border-slate-800/80 text-xs sm:text-sm font-medium">
        <button onclick="switchTab('hire')" id="nav-hire" class="nav-btn px-4 py-3 border-b-2 border-emerald-400 text-emerald-300 bg-slate-800/40 whitespace-nowrap">Contratação & Custas</button>
        <button onclick="switchTab('workflow')" id="nav-workflow" class="nav-btn px-4 py-3 border-b-2 border-transparent text-slate-400 hover:text-slate-200 whitespace-nowrap">Andamento & Equipe</button>
        <button onclick="switchTab('drive')" id="nav-drive" class="nav-btn px-4 py-3 border-b-2 border-transparent text-slate-400 hover:text-slate-200 whitespace-nowrap">Drive Real & Planilhas</button>
        <button onclick="switchTab('finance')" id="nav-finance" class="nav-btn px-4 py-3 border-b-2 border-transparent text-slate-400 hover:text-slate-200 whitespace-nowrap">Pagamentos</button>
        <button onclick="switchTab('register')" id="nav-register" class="nav-btn px-4 py-3 border-b-2 border-transparent text-slate-400 hover:text-slate-200 whitespace-nowrap">Meu Cadastro & Backup</button>
        <button onclick="switchTab('compliance')" id="nav-compliance" class="nav-btn px-4 py-3 border-b-2 border-transparent text-slate-400 hover:text-slate-200 whitespace-nowrap">Guia Mercosul</button>
      </nav>
    </header>

    <!-- BANNER REGRA DE OURO -->
    <div class="bg-amber-50 border-b border-amber-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-2.5 text-xs text-amber-900 flex flex-col md:flex-row md:items-center justify-between gap-2">
        <span><strong>⚠ Regra de Ouro Mercosul:</strong> Sem peticionamento privativo de advogado • Sem parecer jurídico vinculante • Sem lavratura/autenticação notarial.</span>
        <button onclick="switchTab('compliance')" class="font-semibold underline shrink-0">Ver Legislação 4 Países →</button>
      </div>
    </div>

    <main class="max-w-7xl mx-auto px-4 sm:px-6 py-8 flex-1 w-full">

      <!-- ABA 1: CONTRATAÇÃO -->
      <section id="tab-hire" class="tab-panel active space-y-6">
        <div>
          <h2 class="text-2xl font-bold text-slate-900">Contratação de Serviços & Cotação de Custas Mercosul</h2>
          <p class="text-sm text-slate-600 mt-1">Ao contratar, a Ordem de Serviço é gravada imediatamente no banco de dados online para sua equipe e parceiros.</p>
        </div>

        <div id="category-filters" class="flex flex-wrap gap-2"></div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <div id="services-list" class="lg:col-span-7 space-y-3"></div>

          <div class="lg:col-span-5">
            <div class="bg-white rounded-2xl border border-slate-200 shadow-lg p-6 sticky top-28 space-y-4">
              <div class="border-b border-slate-100 pb-3">
                <span class="text-xs font-bold uppercase text-emerald-600">Cotação Online</span>
                <h3 id="calc-service-badge" class="text-lg font-bold text-slate-900 mt-0.5">—</h3>
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">País / Jurisdição</label>
                  <select id="calc-jurisdiction" onchange="recalculateQuote()" class="w-full text-xs border border-slate-300 rounded-lg px-3 py-2 bg-slate-50">
                    <option value="1.0" data-code="BR">Brasil (BR)</option>
                    <option value="1.15" data-code="UY">Uruguai (UY)</option>
                    <option value="1.10" data-code="AR">Argentina (AR)</option>
                    <option value="0.95" data-code="PY">Paraguai (PY)</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Moeda</label>
                  <select id="calc-currency" onchange="recalculateQuote()" class="w-full text-xs border border-slate-300 rounded-lg px-3 py-2 bg-slate-50">
                    <option value="BRL">BRL (R$)</option>
                    <option value="USD">USD (US$)</option>
                    <option value="UYU">UYU ($U)</option>
                    <option value="ARS">ARS (ARS$)</option>
                  </select>
                </div>
              </div>

              <label class="flex items-center gap-2 text-xs text-slate-700">
                <input type="checkbox" id="calc-official" checked onchange="recalculateQuote()" /> Incluir taxas oficiais/cartório estimadas
              </label>
              <label class="flex items-center gap-2 text-xs text-slate-700">
                <input type="checkbox" id="calc-urgent" onchange="recalculateQuote()" /> Urgência (+25%)
              </label>

              <input type="text" id="calc-client-name" placeholder="Nome do Cliente / Empresa Contratante" class="w-full text-xs border border-slate-300 rounded-lg px-3 py-2" />

              <div class="bg-slate-50 rounded-xl p-4 space-y-2 border border-slate-200 text-xs">
                <div class="flex justify-between"><span>Honorários Técnicos</span><span id="quote-base" class="font-semibold">R$ 0,00</span></div>
                <div class="flex justify-between"><span>Custas Oficiais</span><span id="quote-official" class="font-semibold">R$ 0,00</span></div>
                <div class="flex justify-between"><span>Gestão Digital (8%)</span><span id="quote-platform" class="font-semibold">R$ 0,00</span></div>
                <div class="border-t pt-2 flex justify-between font-bold text-sm"><span>Total</span><span id="quote-total" class="text-emerald-700">R$ 0,00</span></div>
              </div>

              <p id="calc-service-scope" class="text-[11px] text-emerald-900 bg-emerald-50 border border-emerald-200 p-2.5 rounded-lg">—</p>

              <button onclick="contractSelectedService()" class="w-full py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm rounded-xl shadow">
                ✓ Gravar Contratação no Banco Online
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- ABA 2: ANDAMENTO EM TEMPO REAL -->
      <section id="tab-workflow" class="tab-panel space-y-6">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-2xl font-bold text-slate-900">Acompanhamento de Dossiês Online</h2>
            <p class="text-sm text-slate-600">Dados sincronizados em tempo real com o PostgreSQL do Supabase.</p>
          </div>
          <button onclick="loadAllCloudData()" class="px-3 py-1.5 bg-slate-900 text-white rounded-lg text-xs font-semibold">↻ Atualizar Dados</button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <div id="orders-sidebar" class="lg:col-span-4 space-y-3"></div>
          <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 p-6 space-y-5">
            <div class="border-b pb-4">
              <span id="detail-order-meta" class="text-xs font-bold uppercase text-emerald-600">—</span>
              <h3 id="detail-order-title" class="text-lg font-bold text-slate-900 mt-0.5">Selecione ou crie uma ordem</h3>
              <p id="detail-order-parties" class="text-xs text-slate-500 mt-0.5">—</p>
            </div>

            <!-- Caixa de andamento para Parceiro / Equipe -->
            <div id="partner-update-box" class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
              <label class="block text-xs font-bold text-slate-800">Registrar Andamento / Parecer Técnico no Banco Online</label>
              <textarea id="new-update-input" rows="2" placeholder="Descreva a diligência realizada..." class="w-full text-xs border border-slate-300 rounded-lg p-2.5 bg-white"></textarea>
              <div class="flex justify-end">
                <button onclick="publishOrderUpdate()" class="px-4 py-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-lg">
                  Salvar Andamento na Nuvem
                </button>
              </div>
            </div>

            <div id="detail-order-updates" class="space-y-3"></div>
          </div>
        </div>
      </section>

      <!-- ABA 3: DRIVE REAL (SUPABASE STORAGE) & PLANILHA -->
      <section id="tab-drive" class="tab-panel space-y-6">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-bold text-slate-900">Drive de Arquivos Reais & Planilha de Custas</h2>
            <p class="text-sm text-slate-600">Selecione um arquivo PDF, DOCX, XLSX ou imagem do seu computador para enviar à nuvem.</p>
          </div>
          <label class="px-4 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-xl shadow cursor-pointer self-start">
            ↑ Escolher Arquivo Real & Enviar
            <input type="file" id="real-file-input" onchange="uploadRealFileToSupabase(event)" class="hidden" />
          </label>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden">
          <div class="px-6 py-3.5 border-b bg-slate-50 text-xs font-bold text-slate-700">Arquivos Armazenados no Bucket (Supabase Storage)</div>
          <div id="drive-files-list" class="divide-y divide-slate-100"></div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-6 space-y-4">
          <h3 class="text-sm font-bold text-slate-900">📊 Planilha Colaborativa Online</h3>
          <table class="w-full text-left border-collapse text-xs">
            <thead>
              <tr class="bg-slate-50 border-y text-slate-600">
                <th class="py-2 px-3">Ordem</th>
                <th class="py-2 px-3">Descrição</th>
                <th class="py-2 px-3">Categoria</th>
                <th class="py-2 px-3">Valor (BRL)</th>
                <th class="py-2 px-3">Status</th>
              </tr>
            </thead>
            <tbody id="sheet-tbody" class="divide-y"></tbody>
          </table>

          <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 pt-2">
            <input type="text" id="sheet-item-input" placeholder="Descrição..." class="sm:col-span-5 text-xs border rounded-lg px-3 py-2" />
            <select id="sheet-cat-input" class="sm:col-span-3 text-xs border rounded-lg px-3 py-2 bg-white">
              <option>Emolumento Cartorial</option>
              <option>Taxa Consular / Apostila</option>
              <option>Honorário Pericial</option>
              <option>Diligência / Preposto</option>
            </select>
            <input type="number" id="sheet-val-input" placeholder="Valor (R$)" class="sm:col-span-2 text-xs border rounded-lg px-3 py-2" />
            <button onclick="addSheetRow()" class="sm:col-span-2 bg-slate-900 text-white text-xs font-bold rounded-lg py-2 px-3">+ Salvar Linha</button>
          </div>
        </div>
      </section>

      <!-- ABA 4: PAGAMENTOS -->
      <section id="tab-finance" class="tab-panel space-y-6">
        <h2 class="text-2xl font-bold text-slate-900">Controle Financeiro Online</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div class="bg-white p-5 rounded-2xl border"><span class="text-xs text-slate-500">Total Contratado</span><p id="fin-total" class="text-2xl font-extrabold mt-1">R$ 0,00</p></div>
          <div class="bg-white p-5 rounded-2xl border"><span class="text-xs text-slate-500">Liquidado</span><p id="fin-paid" class="text-2xl font-extrabold text-emerald-600 mt-1">R$ 0,00</p></div>
          <div class="bg-white p-5 rounded-2xl border"><span class="text-xs text-slate-500">Repasse Parceiros (80%)</span><p id="fin-split" class="text-2xl font-extrabold text-indigo-600 mt-1">R$ 0,00</p></div>
        </div>
        <div id="finance-orders-list" class="bg-white rounded-2xl border divide-y"></div>
      </section>

      <!-- ABA 5: CADASTRO & BACKUP -->
      <section id="tab-register" class="tab-panel space-y-6">
        <h2 class="text-2xl font-bold text-slate-900">Meu Cadastro Profissional, E-mail de Backup & LGPD</h2>
        <div class="bg-white rounded-2xl border p-6 max-w-2xl space-y-4 text-xs">
          <div>
            <label class="block font-semibold mb-1">Nome Completo / Razão Social</label>
            <input type="text" id="prof-name" class="w-full border rounded-lg px-3 py-2" />
          </div>
          <div>
            <label class="block font-semibold mb-1">Documento / Registro (CPF, CRECI, Perito, RUT, CUIT)</label>
            <input type="text" id="prof-doc" class="w-full border rounded-lg px-3 py-2" />
          </div>
          <div>
            <label class="block font-semibold mb-1">E-mail Secundário de Backup</label>
            <input type="email" id="prof-backup" class="w-full border border-emerald-400 bg-emerald-50/30 rounded-lg px-3 py-2" />
          </div>
          <button onclick="saveProfileToSupabase()" class="px-5 py-2.5 bg-slate-900 text-white font-bold rounded-xl">
            Salvar Perfil no Banco Online
          </button>
        </div>
      </section>

      <!-- ABA 6: GUIA MERCOSUL -->
      <section id="tab-compliance" class="tab-panel space-y-4">
        <h2 class="text-2xl font-bold text-slate-900">Guia de Limitação de Serviços e Legislações do Mercosul</h2>
        <div class="bg-white rounded-2xl border p-6 text-xs space-y-3 leading-relaxed">
          <p><strong>1. Brasil:</strong> Lei 9.279/96 (INPI admite postulação direta/procurador comum), Lei 9.307/96 (qualquer pessoa capaz pode ser árbitro), CPC art. 156 (perito técnico), CLT art. 843 (preposto). Vedado: atos privativos OAB (Lei 8.906/94), tabelionato (Lei 8.935/94) e intermediação imobiliária sem CRECI (Lei 6.530/78).</p>
          <p><strong>2. Uruguai:</strong> Ley 19.254 (Residência Mercosul), Ley 18.836 (Apostila de Haia), Ley 19.636 (Arbitragem). Vedado: atos de Escribano Público e patrocínio letrado judicial.</p>
          <p><strong>3. Argentina:</strong> Ley 25.871 (Migrações), Ley 27.449 (Arbitragem), gestoria administrativa perante IGJ/INPI/ANSES. Vedado: firma de escritos judiciais (Ley 23.187) e fé pública notarial.</p>
          <p><strong>4. Paraguai:</strong> Ley 6.984/22 (Migrações), Ley 1.879/02 (Arbitragem/Mediação), trâmites DINAPI/SUACE/IPS. Vedado: advocacia sem matrícula CSJ e escrituras públicas.</p>
        </div>
      </section>

    </main>
  </div>

  <!-- =====================================================================
       SCRIPT DE INTEGRAÇÃO REAL COM SUPABASE
  ====================================================================== -->
  <script>
    // >>> COLE AQUI AS SUAS DUAS CHAVES DO SUPABASE (Project Settings -> API) <<<
    const SUPABASE_URL = 'SUA_SUPABASE_URL_AQUI';
    const SUPABASE_ANON_KEY = 'SUA_SUPABASE_ANON_KEY_AQUI';

    let supabaseClient = null;
    if (SUPABASE_URL.startsWith('http')) {
      supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    }

    const CURRENCIES = {
      BRL: { symbol: 'R$', rate: 1 },
      USD: { symbol: 'US$', rate: 0.18 },
      UYU: { symbol: '$U', rate: 7.45 },
      ARS: { symbol: 'ARS$', rate: 195.0 }
    };

    const CATEGORIES = [
      { id: 'all', label: 'Todos os Serviços' },
      { id: 'eixo1', label: '1. Documental, Registral & Imóveis' },
      { id: 'eixo2', label: '2. Empresas, Marcas & Licitações' },
      { id: 'eixo3', label: '3. Perícia Grafotécnica & Cálculos' },
      { id: 'eixo4', label: '4. Mediação, Arbitragem & Preposto' },
      { id: 'eixo5', label: '5. Previdenciário & Imigração' },
      { id: 'eixo6', label: '6. Correspondente & Legal Ops' }
    ];

    const SERVICES = [
      { id: 'srv-101', cat: 'eixo1', badge: 'Due Diligence Documental', title: 'Due Diligence Documental Imobiliária e Empresarial', base: 950, official: 320, scope: 'Levantamento de certidões negativas, matrículas e ônus reais sem parecer jurídico vinculante.' },
      { id: 'srv-102', cat: 'eixo1', badge: 'Regularização de Imóveis', title: 'Regularização de Imóveis & Instrução Fundiária / Edilícia', base: 1650, official: 540, scope: 'Pastas documentais, plantas e memoriais para retificação, averbação ou usucapião extrajudicial.' },
      { id: 'srv-202', cat: 'eixo2', badge: 'Marcas e Patentes', title: 'Agente de Registro de Marcas e Patentes (INPI / DNPI / DINAPI)', base: 1290, official: 480, scope: 'Busca de anterioridade, depósito administrativo e acompanhamento de prazos no Mercosul.' },
      { id: 'srv-203', cat: 'eixo2', badge: 'Licitações & Contratos Adm.', title: 'Gestão de Licitações e Contratos Administrativos', base: 1850, official: 150, scope: 'Montagem de dossiês de habilitação, cadastro em portais e gestão documental de contratos.' },
      { id: 'srv-301', cat: 'eixo3', badge: 'Perícia Grafotécnica', title: 'Perícia Grafotécnica e Documentoscopia', base: 2200, official: 0, scope: 'Exame de autenticidade de assinaturas, falsificações e adulterações documentais.' },
      { id: 'srv-401', cat: 'eixo4', badge: 'Mediação & Arbitragem', title: 'Mediação Privada e Arbitragem Extrajudicial', base: 1450, official: 120, scope: 'Condução imparcial de mediação ou atuação como árbitro em conflitos patrimoniais disponíveis.' },
      { id: 'srv-402', cat: 'eixo4', badge: 'Preposto Empresarial', title: 'Preposto em Audiências e Atos Administrativos', base: 490, official: 0, scope: 'Representação fática mediante carta de preposição.' },
      { id: 'srv-501', cat: 'eixo5', badge: 'Agente Previdenciário', title: 'Agente Previdenciário — Dossiê & Acordo Mercosul', base: 1050, official: 140, scope: 'Coleta de vínculos (CNIS/BPS/ANSES/IPS), apostilamentos e protocolo administrativo.' },
      { id: 'srv-502', cat: 'eixo5', badge: 'Agente de Imigração', title: 'Agente de Imigração & Residência Mercosul', base: 1320, official: 390, scope: 'Tramitação de Residência Mercosul, CPF/RUT/CUIT/RUC e Apostila de Haia.' },
      { id: 'srv-601', cat: 'eixo6', badge: 'Correspondente Jurídico', title: 'Correspondente Jurídico & Legal Ops (B2B)', base: 380, official: 95, scope: 'Diligências forenses, cópias, controladoria e protocolo com token do advogado responsável.' }
    ];

    let state = {
      isSignupMode: false,
      loginRole: 'client',
      currentUser: null,
      selectedCat: 'all',
      selectedServiceId: 'srv-101',
      selectedOrderId: null,
      orders: [],
      updates: [],
      files: [],
      sheetRows: []
    };

    function showToast(msg) {
      const el = document.getElementById('toast');
      document.getElementById('toast-msg').textContent = msg;
      el.classList.remove('hidden');
      el.classList.add('flex');
      setTimeout(() => { el.classList.add('hidden'); el.classList.remove('flex'); }, 4500);
    }

    function formatMoney(valBRL, currCode = 'BRL') {
      const c = CURRENCIES[currCode];
      return `${c.symbol} ${(valBRL * c.rate).toLocaleString('pt-BR', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
    }

    // ==========================================
    // AUTENTICAÇÃO REAL NO SUPABASE
    // ==========================================
    function toggleAuthMode() {
      state.isSignupMode = !state.isSignupMode;
      document.getElementById('auth-heading').textContent = state.isSignupMode ? 'Criar Conta no Portal (LGPD)' : 'Entrar no Portal';
      document.getElementById('auth-mode-switch').textContent = state.isSignupMode ? '← Já tenho conta (Entrar)' : 'Criar Nova Conta →';
      document.getElementById('auth-submit-btn').textContent = state.isSignupMode ? 'Cadastrar & Acessar Sistema →' : 'Acessar Sistema Online →';
      document.getElementById('signup-extra-fields').classList.toggle('hidden', !state.isSignupMode);
    }

    function selectLoginRole(r) {
      state.loginRole = r;
      ['client', 'partner', 'team'].forEach(k => {
        document.getElementById('login-tab-' + k).className = k === r
          ? 'py-2 px-3 rounded-lg bg-white text-slate-900 shadow-sm'
          : 'py-2 px-3 rounded-lg text-slate-600';
      });
    }

    async function handleSupabaseAuth(e) {
      e.preventDefault();
      if (!supabaseClient) {
        alert('Configure suas chaves SUPABASE_URL e SUPABASE_ANON_KEY no código HTML antes de conectar!');
        return;
      }

      const email = document.getElementById('login-email').value.trim();
      const password = document.getElementById('login-password').value;

      if (state.isSignupMode) {
        const fullName = document.getElementById('auth-fullname').value.trim() || email;
        const backupEmail = document.getElementById('auth-backup-email').value.trim();

        const { data, error } = await supabaseClient.auth.signUp({ email, password });
        if (error) return showToast('Erro no cadastro: ' + error.message);

        if (data.user) {
          await supabaseClient.from('profiles').upsert({
            id: data.user.id,
            email,
            full_name: fullName,
            role: state.loginRole,
            backup_email: backupEmail
          });
          enterApp(data.user, state.loginRole);
          showToast('Conta criada e salva no banco de dados online!');
        }
      } else {
        const { data, error } = await supabaseClient.auth.signInWithPassword({ email, password });
        if (error) return showToast('Falha no login: ' + error.message);

        const { data: prof } = await supabaseClient.from('profiles').select('*').eq('id', data.user.id).single();
        enterApp(data.user, prof?.role || state.loginRole, prof);
        showToast('Login online realizado com sucesso!');
      }
    }

    async function sendPasswordReset() {
      if (!supabaseClient) return alert('Configure as chaves do Supabase primeiro.');
      const email = document.getElementById('login-email').value.trim();
      if (!email) return showToast('Digite seu e-mail acima para recuperar a senha.');
      const { error } = await supabaseClient.auth.resetPasswordForEmail(email);
      if (error) return showToast('Erro: ' + error.message);
      showToast('Link de redefinição enviado para ' + email);
    }

    async function enterApp(user, role, profileData = null) {
      state.currentUser = user;
      state.loginRole = role;
      document.getElementById('login-portal').classList.add('hidden');
      const app = document.getElementById('main-app');
      app.classList.remove('hidden');
      app.classList.add('flex');

      document.getElementById('logged-user-display').textContent = user.email;
      document.getElementById('logged-role-pill').textContent = role.toUpperCase();

      if (profileData) {
        document.getElementById('prof-name').value = profileData.full_name || '';
        document.getElementById('prof-doc').value = profileData.document_id || '';
        document.getElementById('prof-backup').value = profileData.backup_email || '';
      }

      await loadAllCloudData();
    }

    async function logoutSupabase() {
      if (supabaseClient) await supabaseClient.auth.signOut();
      location.reload();
    }

    // ==========================================
    // LEITURA E GRAVAÇÃO NO POSTGRESQL + STORAGE
    // ==========================================
    async function loadAllCloudData() {
      if (!supabaseClient) return;
      const [ordRes, updRes, fileRes, sheetRes] = await Promise.all([
        supabaseClient.from('orders').select('*').order('created_at', { ascending: false }),
        supabaseClient.from('order_updates').select('*').order('created_at', { ascending: false }),
        supabaseClient.from('drive_files').select('*').order('created_at', { ascending: false }),
        supabaseClient.from('cost_sheet').select('*').order('created_at', { ascending: true })
      ]);

      state.orders = ordRes.data || [];
      state.updates = updRes.data || [];
      state.files = fileRes.data || [];
      state.sheetRows = sheetRes.data || [];

      if (!state.selectedOrderId && state.orders.length > 0) {
        state.selectedOrderId = state.orders[0].id;
      }

      renderOrders();
      renderDrive();
      renderFinance();
    }

    async function contractSelectedService() {
      if (!supabaseClient) return;
      const srv = SERVICES.find(s => s.id === state.selectedServiceId) || SERVICES[0];
      const jurSelect = document.getElementById('calc-jurisdiction');
      const jurCode = jurSelect.options[jurSelect.selectedIndex].getAttribute('data-code');
      const mult = parseFloat(jurSelect.value);
      const includeOff = document.getElementById('calc-official').checked;
      const urgent = document.getElementById('calc-urgent').checked;
      const totalBRL = Math.round((srv.base * mult * (urgent ? 1.25 : 1.0) * 1.08) + (includeOff ? srv.official * mult : 0));
      const clientName = document.getElementById('calc-client-name').value.trim() || state.currentUser.email;
      const newId = 'OS-' + Date.now().toString().slice(-6);

      const { error } = await supabaseClient.from('orders').insert({
        id: newId,
        title: `${srv.title} (${jurCode})`,
        category: srv.badge,
        jurisdiction: jurCode,
        specialist: 'Especialista Credenciado MercosurLex',
        client_name: clientName,
        client_email: state.currentUser.email,
        progress: 15,
        total_brl: totalBRL,
        paid: false
      });

      if (error) return showToast('Erro ao salvar ordem: ' + error.message);

      await supabaseClient.from('order_updates').insert({
        order_id: newId,
        author: 'Sistema MercosurLex',
        content: `Dossiê criado online dentro da Regra de Ouro Mercosul (${srv.badge}).`
      });

      state.selectedOrderId = newId;
      await loadAllCloudData();
      switchTab('workflow');
      showToast(`Ordem ${newId} gravada no banco de dados online!`);
    }

    async function publishOrderUpdate() {
      if (!supabaseClient || !state.selectedOrderId) return;
      const content = document.getElementById('new-update-input').value.trim();
      if (!content) return;

      await supabaseClient.from('order_updates').insert({
        order_id: state.selectedOrderId,
        author: `${state.currentUser.email} (${state.loginRole})`,
        content
      });

      const currentOrd = state.orders.find(o => o.id === state.selectedOrderId);
      if (currentOrd) {
        await supabaseClient.from('orders').update({
          progress: Math.min(100, (currentOrd.progress || 15) + 15)
        }).eq('id', state.selectedOrderId);
      }

      document.getElementById('new-update-input').value = '';
      await loadAllCloudData();
      showToast('Andamento salvo na nuvem!');
    }

    async function uploadRealFileToSupabase(e) {
      if (!supabaseClient) return;
      const file = e.target.files[0];
      if (!file) return;
      const orderId = state.selectedOrderId || 'GERAL';
      const filePath = `${orderId}/${Date.now()}_${file.name}`;

      showToast('Enviando arquivo para a nuvem...');
      const { error: uploadErr } = await supabaseClient.storage
        .from('dossies-drive')
        .upload(filePath, file);

      if (uploadErr) return showToast('Erro no upload (verifique o bucket dossies-drive): ' + uploadErr.message);

      const { data: pubUrl } = supabaseClient.storage.from('dossies-drive').getPublicUrl(filePath);

      await supabaseClient.from('drive_files').insert({
        order_id: orderId,
        file_name: file.name,
        file_url: pubUrl.publicUrl,
        file_type: file.name.split('.').pop().toUpperCase(),
        uploader: state.currentUser.email
      });

      await loadAllCloudData();
      showToast(`Arquivo "${file.name}" salvo no Drive online!`);
    }

    async function addSheetRow() {
      if (!supabaseClient) return;
      const item = document.getElementById('sheet-item-input').value.trim();
      const category = document.getElementById('sheet-cat-input').value;
      const amount_brl = parseFloat(document.getElementById('sheet-val-input').value);
      if (!item || isNaN(amount_brl)) return;

      await supabaseClient.from('cost_sheet').insert({
        order_id: state.selectedOrderId || 'GERAL',
        item,
        category,
        amount_brl,
        status: 'Em Conferência'
      });

      document.getElementById('sheet-item-input').value = '';
      document.getElementById('sheet-val-input').value = '';
      await loadAllCloudData();
      showToast('Linha salva na planilha online!');
    }

    async function markOrderAsPaid(orderId) {
      if (!supabaseClient) return;
      await supabaseClient.from('orders').update({ paid: true }).eq('id', orderId);
      await loadAllCloudData();
      showToast(`Pagamento da ordem ${orderId} registrado no banco!`);
    }

    async function saveProfileToSupabase() {
      if (!supabaseClient || !state.currentUser) return;
      await supabaseClient.from('profiles').upsert({
        id: state.currentUser.id,
        email: state.currentUser.email,
        full_name: document.getElementById('prof-name').value,
        document_id: document.getElementById('prof-doc').value,
        backup_email: document.getElementById('prof-backup').value,
        role: state.loginRole
      });
      showToast('Perfil e e-mail de backup salvos na nuvem!');
    }

    // ==========================================
    // RENDERIZAÇÃO DE INTERFACE
    // ==========================================
    function switchTab(tabId) {
      document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
      document.getElementById('tab-' + tabId).classList.add('active');
      document.querySelectorAll('.nav-btn').forEach(b => {
        b.classList.remove('border-emerald-400', 'text-emerald-300', 'bg-slate-800/40');
        b.classList.add('border-transparent', 'text-slate-400');
      });
      const btn = document.getElementById('nav-' + tabId);
      btn.classList.add('border-emerald-400', 'text-emerald-300', 'bg-slate-800/40');
      btn.classList.remove('border-transparent', 'text-slate-400');
    }

    function renderCategories() {
      document.getElementById('category-filters').innerHTML = CATEGORIES.map(c => `
        <button onclick="selectCategory('${c.id}')" class="px-3 py-1.5 rounded-lg text-xs font-semibold border ${
          state.selectedCat === c.id ? 'bg-slate-900 text-white border-slate-900' : 'bg-white text-slate-700 border-slate-200'
        }">${c.label}</button>
      `).join('');
    }

    function selectCategory(id) {
      state.selectedCat = id;
      const list = id === 'all' ? SERVICES : SERVICES.filter(s => s.cat === id);
      if (list.length) state.selectedServiceId = list[0].id;
      renderCategories();
      renderServices();
      recalculateQuote();
    }

    function selectService(id) {
      state.selectedServiceId = id;
      renderServices();
      recalculateQuote();
    }

    function renderServices() {
      const list = state.selectedCat === 'all' ? SERVICES : SERVICES.filter(s => s.cat === state.selectedCat);
      const curr = document.getElementById('calc-currency').value;
      document.getElementById('services-list').innerHTML = list.map(s => `
        <div onclick="selectService('${s.id}')" class="p-4 rounded-xl border cursor-pointer ${
          s.id === state.selectedServiceId ? 'bg-white border-emerald-500 ring-2 ring-emerald-500/20 shadow' : 'bg-white border-slate-200'
        }">
          <div class="flex justify-between items-start gap-3">
            <div>
              <span class="text-[11px] font-bold uppercase px-2 py-0.5 rounded bg-slate-100 text-slate-700">${s.badge}</span>
              <h3 class="text-sm font-bold text-slate-900 mt-1.5">${s.title}</h3>
              <p class="text-xs text-slate-600 mt-1">${s.scope}</p>
            </div>
            <span class="text-sm font-bold text-emerald-700 shrink-0">${formatMoney(s.base, curr)}</span>
          </div>
        </div>
      `).join('');
    }

    function recalculateQuote() {
      const srv = SERVICES.find(s => s.id === state.selectedServiceId) || SERVICES[0];
      const mult = parseFloat(document.getElementById('calc-jurisdiction').value);
      const curr = document.getElementById('calc-currency').value;
      const includeOff = document.getElementById('calc-official').checked;
      const urgent = document.getElementById('calc-urgent').checked;

      const base = srv.base * mult * (urgent ? 1.25 : 1.0);
      const official = includeOff ? srv.official * mult : 0;
      const platform = base * 0.08;
      const total = base + official + platform;

      document.getElementById('calc-service-badge').textContent = srv.badge;
      document.getElementById('calc-service-scope').textContent = srv.scope;
      document.getElementById('quote-base').textContent = formatMoney(base, curr);
      document.getElementById('quote-official').textContent = formatMoney(official, curr);
      document.getElementById('quote-platform').textContent = formatMoney(platform, curr);
      document.getElementById('quote-total').textContent = formatMoney(total, curr);
      renderServices();
    }

    function renderOrders() {
      const sidebar = document.getElementById('orders-sidebar');
      if (state.orders.length === 0) {
        sidebar.innerHTML = `<div class="p-4 bg-white rounded-xl border text-xs text-slate-500">Nenhuma ordem cadastrada ainda. Contrate um serviço na aba 1!</div>`;
        return;
      }

      sidebar.innerHTML = state.orders.map(o => `
        <div onclick="state.selectedOrderId='${o.id}'; renderOrders();" class="p-4 rounded-xl border cursor-pointer ${
          o.id === state.selectedOrderId ? 'bg-white border-emerald-500 ring-2 ring-emerald-500/20' : 'bg-white border-slate-200'
        }">
          <div class="flex justify-between text-xs">
            <span class="font-mono font-bold">${o.id}</span>
            <span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800 font-semibold">${o.progress}%</span>
          </div>
          <h4 class="text-sm font-bold mt-1">${o.title}</h4>
          <p class="text-xs text-slate-500 mt-1">Cliente: ${o.client_name}</p>
        </div>
      `).join('');

      const active = state.orders.find(o => o.id === state.selectedOrderId) || state.orders[0];
      document.getElementById('detail-order-meta').textContent = `${active.category} • ${active.jurisdiction}`;
      document.getElementById('detail-order-title').textContent = active.title;
      document.getElementById('detail-order-parties').textContent = `Cliente: ${active.client_name} (${active.client_email || ''})`;

      const orderUpdates = state.updates.filter(u => u.order_id === active.id);
      document.getElementById('detail-order-updates').innerHTML = orderUpdates.map(u => `
        <div class="border-l-2 border-emerald-500 pl-4 py-1 text-xs">
          <p class="font-bold text-slate-900">${u.author} <span class="font-normal text-slate-400">• ${new Date(u.created_at).toLocaleString('pt-BR')}</span></p>
          <p class="text-slate-700 mt-0.5">${u.content}</p>
        </div>
      `).join('');
    }

    function renderDrive() {
      const listEl = document.getElementById('drive-files-list');
      listEl.innerHTML = state.files.length === 0
        ? `<div class="p-6 text-xs text-slate-500">Nenhum arquivo enviado ainda. Use o botão verde acima para subir PDFs, DOCX ou XLSX reais.</div>`
        : state.files.map(f => `
          <div class="px-6 py-3.5 flex items-center justify-between gap-3">
            <div>
              <span class="px-2 py-0.5 rounded text-[10px] font-bold bg-slate-900 text-white mr-2">${f.file_type}</span>
              <span class="text-xs font-bold text-slate-900">${f.file_name}</span>
              <p class="text-[11px] text-slate-500 mt-0.5">Ordem: ${f.order_id} • Por ${f.uploader}</p>
            </div>
            <a href="${f.file_url}" target="_blank" class="px-3 py-1.5 rounded-lg border text-xs font-semibold hover:bg-slate-100">↓ Baixar / Abrir</a>
          </div>
        `).join('');

      document.getElementById('sheet-tbody').innerHTML = state.sheetRows.map(r => `
        <tr>
          <td class="py-2 px-3 font-mono">${r.order_id}</td>
          <td class="py-2 px-3">${r.item}</td>
          <td class="py-2 px-3">${r.category}</td>
          <td class="py-2 px-3 font-bold">${formatMoney(Number(r.amount_brl))}</td>
          <td class="py-2 px-3">${r.status}</td>
        </tr>
      `).join('');
    }

    function renderFinance() {
      const total = state.orders.reduce((a, b) => a + Number(b.total_brl || 0), 0);
      const paid = state.orders.filter(o => o.paid).reduce((a, b) => a + Number(b.total_brl || 0), 0);
      document.getElementById('fin-total').textContent = formatMoney(total);
      document.getElementById('fin-paid').textContent = formatMoney(paid);
      document.getElementById('fin-split').textContent = formatMoney(paid * 0.8);

      document.getElementById('finance-orders-list').innerHTML = state.orders.map(o => `
        <div class="p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <span class="font-mono text-xs font-bold">${o.id}</span>
            <span class="ml-2 text-[11px] font-bold px-2 py-0.5 rounded-full ${o.paid ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'}">
              ${o.paid ? 'Liquidado' : 'Pendente'}
            </span>
            <h4 class="text-sm font-bold mt-1">${o.title}</h4>
          </div>
          <div class="flex items-center gap-4">
            <span class="text-base font-extrabold">${formatMoney(Number(o.total_brl))}</span>
            ${!o.paid ? `<button onclick="markOrderAsPaid('${o.id}')" class="px-4 py-2 bg-emerald-600 text-white text-xs font-bold rounded-lg">Confirmar Pagamento</button>` : ''}
          </div>
        </div>
      `).join('');
    }

    renderCategories();
    recalculateQuote();
  </script>
</body>
</html>
