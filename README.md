# 📦 Sistema de Cadastro de Produtos

* Aplicação web em **HTML5, CSS3 (Tailwind CSS via CDN) e JavaScript (ES6+)** voltada ao controle de inventário, estoque, vendas e códigos de barras **EAN-13**.
* Projetada com persistência local via `localStorage`, suporte a PWA (`manifest.json` + `sw.js`) e empacotamento para **Windows 10/11 (`.msix`)**.
* Desenvolvido sob a identidade **Teobaldo Tech** (`teobaldotech`).

---

## Módulos do Sistema

* **Cadastrar Produto (`cadastro.php` — Tecla `1`)**
  * Cadastro de novos itens com nome, categoria, preço unitário, quantidade inicial e estoque mínimo.
  * Geração automática de código de barras **EAN-13** com dígito verificador e prévia em **SVG**.
* **Listar Produtos (`index.php#produtos` — Tecla `2`)**
  * Exibição completa dos produtos com indicadores visuais de estoque baixo.
  * Cópia rápida do código de barras para a área de transferência.
  * Exclusão individual ou em lote com modal de confirmação.
* **Buscar Produto (`index.php#consulta` — Tecla `3`)**
  * Filtro em tempo real por nome, código de barras, ID ou categoria.
  * Acesso direto à exclusão de itens nos resultados encontrados.
* **Relatórios (`relatorios.php` — Tecla `4`)**
  * Indicadores de quantidade de produtos, unidades físicas, valor total do estoque, faturamento de vendas e itens em alerta de reposição.
* **Controle de Estoque (`estoque.php` — Tecla `5`)**
  * Ajuste rápido de entradas (`+1`) e saídas (`-1`) com validação para impedir saldo negativo.
* **Registrar Venda (`vendas.php` — Tecla `6`)**
  * Seleção manual ou leitura rápida por código de barras.
  * Cálculo automático do subtotal, baixa imediata no estoque e registro no histórico de vendas (forma de pagamento, cliente e data/hora).
* **Configurações (`configuracoes.php` — Tecla `7`)**
  * Personalização do nome da empresa/estabelecimento exibido no cabeçalho.
  * Ativação ou desativação dos alertas de estoque mínimo.

---

## Atalhos e Recursos Técnicos

* **Atalho `1` a `7`:** Abre o módulo correspondente (quando o foco não estiver em um campo de texto).
* **Atalho `ESC`:** Fecha o modal de confirmação de exclusão ou o modal do módulo ativo.
* **Chaves do `localStorage`:**
  * `scp_produtos_v1`: lista de produtos cadastrados.
  * `scp_vendas_v1`: histórico de vendas realizadas.
  * `scp_config_v1`: preferências do sistema.
* **Segurança e interface:** Escape de caracteres HTML (`escaparHtml()`), cópia via `navigator.clipboard` com fallback e feedback visual por toast.

---

## Estrutura de Arquivos (Web, PWA e Windows MSIX)

* `index.html`: interface principal e lógica dos 7 módulos.
* `manifest.json`: metadados da aplicação web progressiva (PWA).
* `sw.js`: cache offline básico para recursos essenciais.
* `AppxManifest.xml`: manifesto do pacote Windows MSIX (`CN=TeobaldoTech`).
* `empacotar.ps1`: script PowerShell para gerar certificado `.pfx`/`.cer`, empacotar com `MakeAppx.exe`, assinar com `SignTool.exe` via **SHA-256** e instalar localmente.
* `Assets/`: ícones da aplicação (`icon-192.png`, `icon-512.png`, `Square44x44Logo.png`, `Square150x150Logo.png`, `StoreLogo.png`).

---

## Como Executar e Empacotar no Windows

* **Execução local rápida:** Abra o arquivo `index.html` diretamente no navegador ou sirva a pasta com um servidor local.
* **Empacotamento MSIX via PowerShell:**
  1. Instale o **Windows SDK** para disponibilizar `MakeAppx.exe` e `SignTool.exe`.
  2. Ajuste os caminhos e a senha no script `empacotar.ps1`.
  3. Execute o PowerShell como **Administrador** e rode `.\empacotar.ps1`.
* **Publicação na Microsoft Store:** Remova a assinatura autoassinada local antes do envio e utilize os dados de identidade configurados no Partner Center.
