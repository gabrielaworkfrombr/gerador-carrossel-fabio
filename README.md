 # Gerador de Carrossel — Consultoria IA v3
       2
       3 Ferramenta visual para criar carrosséis de Instagram com estética dark premium, direto no navegador — se
         m servidor, sem instalação.
       4
       5 ## Como usar
       6
       7 1. Abra o arquivo `gerador_carrossel.html` no navegador (Chrome recomendado)
       8 2. No painel esquerdo, configure:
       9    - **Logo** — aparece em todos os slides (canto superior esquerdo)
      10    - **Foto do consultor** — usada nos layouts Dark e Split
      11    - **Nome** — exibido no layout Split junto ao logo
      12    - **Marca / rodapé** — texto discreto no canto inferior direito
      13 3. Edite os slides usando o editor rich-text (negrito, itálico, cores, tamanho)
      14 4. Clique em **Baixar todos (ZIP)** para exportar tudo como PNG 1080×1350px
      15
      16 ## Layouts disponíveis
      17
      18 | Layout | Descrição |
      19 |--------|-----------|
      20 | **Dark (OTI PRO)** | Foto cobre o slide inteiro com overlay escuro e texto à esquerda. Linha azul deco
         rativa lateral. Controle de direção do gradiente (esquerda, base, centro). |
      21 | **Split** | Foto na metade esquerda, texto na metade direita. Fundo claro (creme) ou escuro. Avatar co
         m nome no topo. |
      22 | **Texto puro** | Sem foto. Fundo escuro com círculos decorativos sutis. Ideal para slides de conteúdo
         ou passos. |
      23
      24 ## Funcionalidades
      25
      26 - **Editor rich-text** por slide — negrito, itálico, 4 cores de texto, tamanho customizável
      27 - **Tag/rótulo** acima do título (ex: "PASSO 1", "O PROBLEMA")
      28 - **CTA** opcional por slide (botão "Falar com consultor")
      29 - **Foto individual** por slide ou foto global do consultor
      30 - **Overlay ajustável** (slider de opacidade) nos layouts com foto
      31 - **Barra de progresso** automática nos slides (dots indicando posição)
      32 - **Adicionar/remover slides** dinamicamente
      33 - **Download individual** (PNG) ou **todos de uma vez** (ZIP)
      34
      35 ## Dimensões de exportação
      36
      37 - Preview: 405 × 506 px
      38 - Exportação final: **1080 × 1350 px** (proporção 4:5 do Instagram)
      39
      40 ## Dependências externas (CDN)
      41
      42 - [Google Fonts](https://fonts.google.com/) — Cormorant Garamond + DM Sans
      43 - [html2canvas 1.4.1](https://html2canvas.hertzen.com/) — renderização dos slides para PNG
      44 - [JSZip 3.10.1](https://stuk.github.io/jszip/) — compressão dos PNGs em ZIP
      45
      46 > Requer conexão com internet para carregar as fontes e bibliotecas.
      47
      48 ## Paleta de cores
      49
      50 | Token | Cor | Uso |
      51 |-------|-----|-----|
      52 | `--az` | `#2255a4` | Azul principal (separadores, bordas, CTA) |
      53 | `--az2` | `#4a8be8` | Azul claro (destaques, tags, itálico) |
      54 | `--preto` | `#070707` | Fundo dos slides |
      55 | Split claro | `#f5f0e8` | Fundo creme do lado texto |
      56
      57 ## Tipografia
      58
      59 - **Títulos** — Cormorant Garamond (serif, elegante)
      60 - **Corpo/UI** — DM Sans (sans-serif, moderna)
      61
      62 ## Estrutura do arquivo
      63
      64 Arquivo único `gerador_carrossel.html` contendo:
      65 - HTML — estrutura do painel + área de preview
      66 - CSS — estilos da UI + 3 layouts de slide
      67 - JavaScript — editor, renderização, upload de imagens, exportação PNG/ZIP
