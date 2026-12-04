<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>README — Sistema de Cadastro de Produtos</title>
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fonte Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
        },
      },
    };
  </script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-blue-600 selection:text-white">

  <!-- Cabeçalho / Hero da Documentação -->
  <header class="bg-gradient-to-br from-[#0f172a] via-[#172554] to-[#1d4ed8] text-white py-12 sm:py-16 px-4 sm:px-6 border-b border-slate-800 shadow-lg">
    <div class="max-w-4xl mx-auto text-center">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 border border-white/15 text-blue-200 text-xs font-semibold uppercase tracking-wider mb-4">
        <span>Documentação Oficial • README.html</span>
      </div>

      <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight mb-4">
        📦 Sistema de Cadastro de Produtos
      </h1>

      <p class="text-base sm:text-lg text-slate-200 max-w-2xl mx-auto mb-7 leading-relaxed">
        Interface moderna, responsiva e interativa para gestão de inventário e controle de estoque.
      </p>

      <!-- Badges de Status e Tecnologias -->
      <div class="flex flex-wrap items-center justify-center gap-2 text-xs font-bold uppercase tracking-wider">
        <span class="px-3 py-1.5 rounded-lg bg-emerald-500 text-white shadow-sm">● Status: Online</span>
        <span class="px-3 py-1.5 rounded-lg bg-blue-600 border border-blue-400/40 text-white shadow-sm">Versão 2.4</span>
        <span class="px-3 py-1.5 rounded-lg bg-orange-600 text-white shadow-sm">HTML5</span>
        <span class="px-3 py-1.5 rounded-lg bg-teal-600 text-white shadow-sm">Tailwind CSS</span>
        <span class="px-3 py-1.5 rounded-lg bg-amber-400 text-slate-900 shadow-sm">JavaScript ES6+</span>
      </div>
    </div>
  </header>

  <!-- Conteúdo Principal -->
  <main class="max-w-4xl mx-auto px-4 sm:px-6 py-10 space-y-10">

    <!-- Índice Navegável -->
    <nav aria-label="Índice da documentação" class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm">
      <h2 class="text-lg font-bold text-slate-900 mb-3 flex items-center gap-2">
        <span>📑</span>
        <span>Índice</span>
      </h2>
      <ul class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-2 text-sm font-medium text-blue-700">
        <li><a href="#sobre" class="hover:underline flex items-center gap-1.5"><span>💡</span> Sobre o Projeto</a></li>
        <li><a href="#funcionalidades" class="hover:underline flex items-center gap-1.5"><span>✨</span> Funcionalidades Principais</a></li>
        <li><a href="#atalhos" class="hover:underline flex items-center gap-1.5"><span>⌨️</span> Atalhos de Teclado</a></li>
        <li><a href="#estrutura" class="hover:underline flex items-center gap-1.5"><span>📂</span> Estrutura do Projeto</a></li>
        <li><a href="#tecnologias" class="hover:underline flex items-center gap-1.5"><span>🛠️</span> Tecnologias Utilizadas</a></li>
        <li><a href="#executar" class="hover:underline flex items-center gap-1.5"><span>🚀</span> Como Executar &amp; Licença</a></li>
      </ul>
    </nav>

    <!-- Seção: Sobre o Projeto -->
    <section id="sobre" class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm scroll-mt-6">
      <h2 class="text-2xl font-bold text-slate-900 pb-3 mb-4 border-b border-slate-100 flex items-center gap-2">
        <span>💡</span>
        <span>Sobre o Projeto</span>
      </h2>
      <p class="text-slate-600 leading-relaxed">
        O <strong class="text-slate-900">Sistema de Cadastro de Produtos</strong> oferece um painel de acesso rápido projetado para simplificar o controle diário de mercadorias. Com feedback visual imediato, persistência automática no navegador e navegação por teclado, o sistema funciona tanto como protótipo interativo quanto como base front-end para integração com back-end em <strong class="text-slate-900">PHP / MySQL</strong>.
      </p>
    </section>

    <!-- Seção: Funcionalidades Principais -->
    <section id="funcionalidades" class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm scroll-mt-6">
      <h2 class="text-2xl font-bold text-slate-900 pb-3 mb-5 border-b border-slate-100 flex items-center gap-2">
        <span>✨</span>
        <span>Funcionalidades Principais</span>
      </h2>

      <div class="overflow-x-auto rounded-xl border border-slate-200 mb-6">
        <table class="w-full text-left text-sm border-collapse">
          <thead class="bg-slate-100 text-slate-700 text-xs uppercase">
            <tr>
              <th class="py-3 px-4">Módulo</th>
              <th class="py-3 px-4">Rota Mapeada</th>
              <th class="py-3 px-4">Descrição</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-slate-900 whitespace-nowrap">➕ Cadastrar Produto</td>
              <td class="py-3 px-4 font-mono text-xs text-blue-700">cadastro.php</td>
              <td class="py-3 px-4 text-slate-600">Inclusão rápida de novos itens com nome, categoria, preço unitário, quantidade inicial e estoque mínimo.</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-slate-900 whitespace-nowrap">📋 Listar Produtos</td>
              <td class="py-3 px-4 font-mono text-xs text-blue-700">index.php#produtos</td>
              <td class="py-3 px-4 text-slate-600">Visualização tabular completa com indicadores de estoque baixo, seleção múltipla e exclusão individual ou em lote.</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-slate-900 whitespace-nowrap">🔍 Buscar Produto</td>
              <td class="py-3 px-4 font-mono text-xs text-blue-700">index.php#consulta</td>
              <td class="py-3 px-4 text-slate-600">Pesquisa instantânea em tempo real por nome, categoria ou código (<code class="font-mono text-xs bg-slate-100 px-1 rounded">#ID</code>), com exclusão rápida.</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-slate-900 whitespace-nowrap">📊 Relatórios</td>
              <td class="py-3 px-4 font-mono text-xs text-blue-700">relatorios.php</td>
              <td class="py-3 px-4 text-slate-600">Painel resumido com total de itens cadastrados, unidades físicas, valor patrimonial e alertas de reposição.</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-slate-900 whitespace-nowrap">📦 Controle de Estoque</td>
              <td class="py-3 px-4 font-mono text-xs text-blue-700">estoque.php</td>
              <td class="py-3 px-4 text-slate-600">Registro ágil de entradas (<code class="font-mono text-xs bg-slate-100 px-1 rounded">+1</code>) e saídas (<code class="font-mono text-xs bg-slate-100 px-1 rounded">-1</code>) com validação contra saldo negativo.</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-slate-900 whitespace-nowrap">⚙️ Configurações</td>
              <td class="py-3 px-4 font-mono text-xs text-blue-700">configuracoes.php</td>
              <td class="py-3 px-4 text-slate-600">Personalização do nome da empresa/estabelecimento e ativação de alertas de estoque mínimo.</td>
            </tr>
          </tbody>
        </table>
      </div>

      <h3 class="text-base font-bold text-slate-800 mb-3 flex items-center gap-2">
        <span>🔒</span>
        <span>Recursos Adicionais</span>
      </h3>
      <ul class="space-y-2 text-sm text-slate-600">
        <li class="flex items-start gap-2">
          <span>🗑️</span>
          <span><strong class="text-slate-900">Exclusão Segura:</strong> Modal de confirmação dedicado antes de remover produtos individualmente ou em lote, prevenindo exclusões acidentais.</span>
        </li>
        <li class="flex items-start gap-2">
          <span>💾</span>
          <span><strong class="text-slate-900">Persistência Local (<code class="font-mono text-xs bg-slate-100 px-1.5 py-0.5 rounded">localStorage</code>):</strong> Todas as inclusões, movimentações, exclusões e preferências são salvas automaticamente no navegador.</span>
        </li>
      </ul>
    </section>

    <!-- Seção: Atalhos de Teclado -->
    <section id="atalhos" class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm scroll-mt-6">
      <h2 class="text-2xl font-bold text-slate-900 pb-3 mb-4 border-b border-slate-100 flex items-center gap-2">
        <span>⌨️</span>
        <span>Atalhos de Teclado</span>
      </h2>
      <p class="text-sm text-slate-600 mb-4">
        Para agilizar a operação diária no painel principal, utilize as teclas de atalho:
      </p>

      <div class="overflow-x-auto rounded-xl border border-slate-200">
        <table class="w-full text-left text-sm border-collapse">
          <thead class="bg-slate-100 text-slate-700 text-xs uppercase">
            <tr>
              <th class="py-2.5 px-4 text-center w-24">Tecla</th>
              <th class="py-2.5 px-4">Ação Executada</th>
              <th class="py-2.5 px-4">Módulo / Rota</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr>
              <td class="py-2.5 px-4 text-center"><kbd class="px-2 py-1 text-xs font-mono font-semibold bg-slate-100 border border-slate-300 rounded">1</kbd></td>
              <td class="py-2.5 px-4 text-slate-700">Abrir formulário de cadastro</td>
              <td class="py-2.5 px-4 font-mono text-xs text-slate-500">cadastro.php</td>
            </tr>
            <tr>
              <td class="py-2.5 px-4 text-center"><kbd class="px-2 py-1 text-xs font-mono font-semibold bg-slate-100 border border-slate-300 rounded">2</kbd></td>
              <td class="py-2.5 px-4 text-slate-700">Abrir listagem de produtos</td>
              <td class="py-2.5 px-4 font-mono text-xs text-slate-500">index.php#produtos</td>
            </tr>
            <tr>
              <td class="py-2.5 px-4 text-center"><kbd class="px-2 py-1 text-xs font-mono font-semibold bg-slate-100 border border-slate-300 rounded">3</kbd></td>
              <td class="py-2.5 px-4 text-slate-700">Abrir busca rápida</td>
              <td class="py-2.5 px-4 font-mono text-xs text-slate-500">index.php#consulta</td>
            </tr>
            <tr>
              <td class="py-2.5 px-4 text-center"><kbd class="px-2 py-1 text-xs font-mono font-semibold bg-slate-100 border border-slate-300 rounded">4</kbd></td>
              <td class="py-2.5 px-4 text-slate-700">Abrir painel de relatórios</td>
              <td class="py-2.5 px-4 font-mono text-xs text-slate-500">relatorios.php</td>
            </tr>
            <tr>
              <td class="py-2.5 px-4 text-center"><kbd class="px-2 py-1 text-xs font-mono font-semibold bg-slate-100 border border-slate-300 rounded">5</kbd></td>
              <td class="py-2.5 px-4 text-slate-700">Abrir movimentação de estoque</td>
              <td class="py-2.5 px-4 font-mono text-xs text-slate-500">estoque.php</td>
            </tr>
            <tr>
              <td class="py-2.5 px-4 text-center"><kbd class="px-2 py-1 text-xs font-mono font-semibold bg-slate-100 border border-slate-300 rounded">6</kbd></td>
              <td class="py-2.5 px-4 text-slate-700">Abrir configurações do sistema</td>
              <td class="py-2.5 px-4 font-mono text-xs text-slate-500">configuracoes.php</td>
            </tr>
            <tr>
              <td class="py-2.5 px-4 text-center"><kbd class="px-2 py-1 text-xs font-mono font-semibold bg-slate-100 border border-slate-300 rounded">ESC</kbd></td>
              <td class="py-2.5 px-4 text-slate-700">Fechar modal ativo</td>
              <td class="py-2.5 px-4 text-slate-400">—</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- Seção: Estrutura e Tecnologias -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <section id="estrutura" class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm scroll-mt-6">
        <h2 class="text-xl font-bold text-slate-900 pb-3 mb-4 border-b border-slate-100 flex items-center gap-2">
          <span>📂</span>
          <span>Estrutura do Projeto</span>
        </h2>
        <pre class="bg-slate-900 text-slate-100 p-4 rounded-xl text-xs font-mono leading-relaxed overflow-x-auto">sistema-cadastro-produtos/
├── index.html   # Capa e modais funcionais
├── readme.html  # Documentação em HTML
└── README.md    # Documentação Markdown</pre>
      </section>

      <section id="tecnologias" class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm scroll-mt-6">
        <h2 class="text-xl font-bold text-slate-900 pb-3 mb-4 border-b border-slate-100 flex items-center gap-2">
          <span>🛠️</span>
          <span>Tecnologias Utilizadas</span>
        </h2>
        <ul class="space-y-2.5 text-sm text-slate-600">
          <li><strong class="text-slate-900">HTML5 Semântico:</strong> Estrutura acessível com atributos <code class="font-mono text-xs bg-slate-100 px-1 rounded">ARIA</code>.</li>
          <li><strong class="text-slate-900">Tailwind CSS (CDN):</strong> Estilização responsiva e animações suaves.</li>
          <li><strong class="text-slate-900">JavaScript (ES6+):</strong> Manipulação do DOM e persistência em <code class="font-mono text-xs bg-slate-100 px-1 rounded">localStorage</code>.</li>
          <li><strong class="text-slate-900">Google Fonts (Inter):</strong> Tipografia moderna para interfaces administrativas.</li>
        </ul>
      </section>
    </div>

    <!-- Seção: Como Executar & Licença -->
    <section id="executar" class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm scroll-mt-6 space-y-5">
      <h2 class="text-2xl font-bold text-slate-900 pb-3 border-b border-slate-100 flex items-center gap-2">
        <span>🚀</span>
        <span>Como Executar</span>
      </h2>

      <ol class="list-decimal list-inside space-y-3 text-sm text-slate-700">
        <li>
          <strong>Baixe ou clone</strong> os arquivos deste repositório:
          <pre class="mt-2 bg-slate-900 text-emerald-400 p-3.5 rounded-xl text-xs font-mono overflow-x-auto">git clone https://github.com/seu-usuario/sistema-cadastro-produtos.git</pre>
        </li>
        <li><strong>Abra o arquivo <code class="font-mono text-xs bg-slate-100 px-1.5 py-0.5 rounded">index.html</code></strong> diretamente em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).</li>
        <li><strong>Pronto!</strong> Não é necessário instalar dependências ou configurar servidor para utilizar o modo interativo.</li>
      </ol>

      <div class="p-4 rounded-xl bg-blue-50 border-l-4 border-blue-600 text-sm text-blue-950">
        <strong>💡 Integração Back-end (PHP):</strong> Os cards da capa já possuem os atributos <code class="font-mono text-xs bg-blue-100 px-1.5 py-0.5 rounded">data-route</code> mapeados (<code class="font-mono text-xs">cadastro.php</code>, <code class="font-mono text-xs">index.php</code>, <code class="font-mono text-xs">relatorios.php</code>, <code class="font-mono text-xs">estoque.php</code>, <code class="font-mono text-xs">configuracoes.php</code>), facilitando a conexão futura com MySQL/PDO.
      </div>

      <div class="pt-4 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500">
        <span>📄 Licença <strong>MIT</strong> — Livre para uso, estudo e adaptação.</span>
        <span>Sistema de Cadastro de Produtos • v2.4</span>
      </div>
    </section>

  </main>

</body>
</html>
