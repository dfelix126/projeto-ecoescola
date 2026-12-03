==============================================================
                       ECOESCOLA
     Gestão de resíduos para escolas, indústrias e comunidades
==============================================================

Projeto idealizado por Daniel de Araujo Felix e Elias Gonçalves da Silva.
Desenvolvemos um site com 4 páginas usando HTML5 e CSS3, sem JavaScript.


--------------------------------------------------------------
1. ESTRUTURA DE ARQUIVOS
--------------------------------------------------------------

ecoescola/
|-- index.html        Página inicial
|-- sobre.html        Sobre o projeto
|-- acoes.html        Ações e metodologia
|-- contato.html      Informações da visita e formulário
|-- estilo.css        Único CSS, usado por todas as páginas
|-- ecoEscola.png     Imagem da página inicial
|-- eco.jpg           Imagem da página Sobre
|-- metodologia.png   Imagem da página Ações

IMPORTANTE: todos os arquivos ficam na MESMA pasta. Os nomes das
imagens devem ser escritos exatamente como no HTML (maiúsculas e
minúsculas importam em servidores).


--------------------------------------------------------------
2. PASSO A PASSO DE CRIAÇÃO
--------------------------------------------------------------

PASSO 1 - Planejamento
  Começamos definindo o tema do site: educação ambiental e
  gestão de resíduos. Em seguida, escolhemos o público (escolas,
  indústrias e comunidades) e decidimos que o site teria quatro páginas:
  Início, Sobre, Ações e Contato.

PASSO 2 - Criação do esqueleto HTML
  Percebemos que todas as páginas teriam a mesma estrutura:
  cabeçalho, menu, conteúdo principal e rodapé. Por isso,
  montamos primeiro um modelo e depois reaproveitamos esse
  esqueleto em cada arquivo, trocando apenas o conteúdo.

PASSO 3 - Escrita do conteúdo de cada página
  Na sequência, escrevemos o conteúdo de cada página:
    index.html    Boas-vindas, missão, visão e valores.
    sobre.html    Quem criou o projeto, quem pode participar,
                  como funciona e os integrantes.
    acoes.html    A metodologia e as seis frentes de atuação.
    contato.html  Motivos para agendar uma visita, informações
                  da visita e o formulário de interesse.

PASSO 4 - Criação do CSS único
  Em vez de estilizar cada página separadamente, criamos um
  único arquivo, o estilo.css, responsável pela aparência de
  todo o site. Dessa forma, qualquer mudança de cor ou tamanho
  feita nele se reflete em todas as páginas.

PASSO 5 - Ligação do CSS ao HTML
  Dentro do <head> de cada página, inserimos a linha
  <link rel="stylesheet" href="estilo.css">, que conecta o
  HTML ao arquivo de estilos.

PASSO 6 - Ligação das páginas entre si
  Construímos o menu <nav> com links <a href="...">
  apontando para os quatro arquivos HTML e repetimos esse menu
  em todas as páginas, permitindo a navegação por todo o site.

PASSO 7 - Marcação da página atual
  Em cada página, adicionamos o atributo aria-current="page"
  ao link correspondente do menu. Com isso, o CSS passou a
  destacar em azul a página em que o visitante está.

PASSO 8 - Organização do layout
  Para organizar o conteúdo, criamos a grade .blocos, com duas
  colunas, e os cartões .cartao, que guardam cada seção.
  Depois, na página de contato, optamos por dividir as
  informações em dois cartões (motivos da visita e informações
  da visita) e colocar o formulário ao lado, na coluna da
  direita. Para isso, criamos a classe .cartao-form.

PASSO 9 - Construção do formulário
  Dividimos o formulário em três grupos com fieldset e
  legend: informações da organização, responsável e como
  deseja ajudar. Associamos cada label ao seu campo por meio
  de for e id. Também aplicamos a classe .campo aos campos e
  a classe .botao ao botão de envio.

PASSO 10 - Revisão e correções
  Depois de pronto, revisamos o site e fizemos os seguintes
  ajustes:
    - Removemos os <span> e <h3> soltos dentro do <ul> em
      contato.html e passamos a usar <ul> e <li> dentro de um
      cartão.
    - Trocamos "font: arial" por "font: inherit" na classe
      .campo e ajustamos o padding para 11px 12px.
    - Corrigimos o título da página inicial, que dizia
      "PortalEcoEscola", para "EcoEscola".
    - Adicionamos :focus-visible ao menu e ao botão, para que
      quem navega pelo teclado veja onde está.
    - Incluímos uma regra @media para que o site apresente uma
      única coluna em celulares.

PASSO 11 - Conferência final
  Por fim, verificamos os requisitos obrigatórios: tags
  semânticas, imagens com texto alternativo, formulário
  acessível com label e for/id, seletores CSS variados e foco
  visível. Também conferimos se as imagens estavam na mesma
  pasta dos arquivos HTML, com os nomes escritos corretamente.


--------------------------------------------------------------
3. COMO OS ARQUIVOS SE INTERLIGAM
--------------------------------------------------------------

Ligação HTML -> CSS (tag <link>):

  index.html   --\
  sobre.html   ---+--> estilo.css
  acoes.html   ---+
  contato.html --/

Ligação HTML -> HTML (menu <nav>, presente em todas as páginas):

  Início  -> index.html
  Sobre   -> sobre.html
  Ações   -> acoes.html
  Contato -> contato.html

Ligação HTML -> imagens (<img src>):

  index.html  -> ecoEscola.png
  sobre.html  -> eco.jpg
  acoes.html  -> metodologia.png

A "ponte" entre HTML e CSS são os nomes de classes: o
class="cartao" do HTML precisa ser idêntico ao .cartao do CSS.


--------------------------------------------------------------
4. TAGS HTML UTILIZADAS
--------------------------------------------------------------

ESTRUTURA DO DOCUMENTO
  <!DOCTYPE html>        Indica que o documento é HTML5.
  <html lang="pt-BR">    Raiz do documento; define o idioma.
  <head>                 Configurações invisíveis da página.
  <meta charset>         Permite acentos e caracteres especiais.
  <meta viewport>        Adapta a página a telas de celular.
  <title>                Título exibido na aba do navegador.
  <link>                 Conecta o arquivo CSS.
  <body>                 Todo o conteúdo visível.

ESTRUTURA SEMÂNTICA
  <header>   Cabeçalho com nome e slogan.
  <nav>      Menu de navegação.
  <main>     Conteúdo principal, exclusivo de cada página.
  <section>  Bloco de conteúdo com um tema (cada cartão).
  <footer>   Rodapé.
  <div>      Caixa genérica; aqui agrupa as seções (.blocos).

CONTEÚDO
  <h1>             Título principal (nome do site).
  <h2>, <h3>       Subtítulos.
  <p>              Parágrafo.
  <ul> e <li>      Lista sem ordem e seus itens.
  <strong>         Texto em destaque (negrito com significado).
  <a href>         Link.
  <img src alt>    Imagem; alt descreve para leitores de tela.
  <br>             Quebra de linha.

FORMULÁRIO (contato.html)
  <form>             Contém o formulário (method="post").
  <fieldset>         Agrupa campos relacionados.
  <legend>           Título do grupo de campos.
  <label for="">     Rótulo; o "for" liga ao "id" do campo.
  <input>            Campo (type: text, email, tel).
  <select>/<option>  Lista suspensa e suas opções.
  <textarea>         Caixa de texto grande.
  <button>           Botão (type="submit" envia o formulário).
  required           Torna o preenchimento obrigatório.
  autocomplete       Ajuda o navegador a preencher (nome, e-mail,
                     telefone).

ATRIBUTOS DE ACESSIBILIDADE
  aria-label="Navegação principal"  Identifica o menu.
  aria-current="page"               Indica a página atual.


--------------------------------------------------------------
5. CLASSES CSS
--------------------------------------------------------------

  .blocos       <div> dentro do <main>. Grade de 2 colunas que
                organiza os cartões.
  .cartao       Cada <section>. Fundo em degradê, cantos
                arredondados, sombra e espaçamento.
  .cartao-form  Usada junto com .cartao no formulário de
                contato. Coloca o formulário na coluna da
                direita, ocupando a altura de duas linhas.
  .formulario   <form>. Dá espaço acima do formulário.
  .campo        <input>, <select> e <textarea>. Uma classe
                padroniza todos os campos.
  .botao        <button>. Estilo do botão de envio.
  .eco          Presente em <img> de sobre.html, mas SEM regra
                no CSS (não faz nada; pode ser removida).


--------------------------------------------------------------
6. EXPLICAÇÃO DO CSS
--------------------------------------------------------------

REGRAS GERAIS
  * { box-sizing: border-box; }
    Seleciona todos os elementos. Padding e borda passam a
    ser contados dentro da largura, evitando caixas que
    "estouram".

  body
    Remove margens, define fonte Arial, fundo verde-claro,
    cor do texto e line-height 1.6 (leitura confortável).

CABEÇALHO (header)
  Degradê verde, texto centralizado e padding. O h1 usa cor
  amarelo-limão e tamanho 2.3rem.

MENU (nav)
  display: flex           Itens lado a lado.
  justify-content: center Menu centralizado.
  flex-wrap: wrap         Quebra em linhas em telas pequenas.
  gap                     Espaço entre os itens.
  list-style: none        Remove as bolinhas.
  nav a                   display: block + padding = link com
                          área de clique de botão.
  :hover e [aria-current] Degradê azul ao passar o mouse e na
                          página atual.
  transition              Suaviza a troca de cor.
  :focus-visible          Contorno amarelo para quem navega
                          pelo teclado.

CONTEÚDO (main, .blocos, .cartao)
  main      width 95%, max-width 1500px, margin auto: ocupa
            quase toda a tela e fica centralizado.
  .blocos   display: grid com repeat(2, 1fr): duas colunas
            iguais; gap define o espaço entre elas.
  .cartao   Degradê azul, padding, border-radius 12px e
            box-shadow suave.
  .cartao h2, p, ul, li   Ajustam cor, tamanho e espaçamento
                          do texto dentro do cartão.
  .cartao img   Centralizada, largura min(100%, 620px) e
                height auto (mantém a proporção).

FORMULÁRIO
  fieldset       Borda, cantos arredondados e sombra azul.
  legend         Título do grupo, verde e em negrito.
  label          display: block: fica acima do campo.
  .campo         width 100%, borda, fundo branco, padding
                 11px 12px e font: inherit (usa a fonte da
                 página).
  .campo:focus   Contorno azul ao clicar/tabular no campo.
  textarea.campo resize: vertical (só altura).

BOTÃO
  .botao         Verde, texto branco, negrito, cursor pointer.
  .botao:hover   Muda para azul e sobe 1px.
  .botao:focus-visible  Contorno amarelo para o teclado.

RODAPÉ
  footer         Degradê azul, texto verde escuro centralizado.

RESPONSIVIDADE
  @media (max-width: 700px)
    .blocos vira 1 coluna e .cartao-form volta ao fluxo
    normal, para o site ficar legível no celular.


--------------------------------------------------------------
7. MAPA DO SITE
--------------------------------------------------------------

EcoEscola
|
|-- Início (index.html)
|     |-- Bem-vindo à EcoEscola (imagem ecoEscola.png)
|     |-- Nossa missão
|     |-- Nossa visão
|     +-- Nossos valores
|
|-- Sobre (sobre.html)
|     |-- Sobre a EcoEscola (imagem eco.jpg)
|     |-- Quem pode participar?
|     |-- Como o projeto pode funcionar?
|     +-- Integrantes do projeto
|
|-- Ações (acoes.html)
|     |-- Nossa Metodologia (imagem metodologia.png)
|     |-- Atividades educativas
|     |-- Separação e coleta
|     |-- Ações em escolas, indústrias e comunidades
|     |-- Equipe e apoio profissional
|     +-- Acompanhamento dos resultados
|
|-- Contato (contato.html)
|     |-- Por que agendar uma visita?
|     |-- Informações da Visita (dias, horários, endereço)
|     +-- Entre em contato (formulário)
|           |-- Informações da organização
|           |-- Responsável
|           +-- Como deseja ajudar?
|
+-- estilo.css (usado por todas as páginas)


--------------------------------------------------------------
8. CHECKLIST DE REQUISITOS
--------------------------------------------------------------

[x] Tags semânticas (header, nav, main, section, footer)
[x] Imagens com atributo alt
[x] Formulário com label + for/id em todos os campos
[x] Campos agrupados com fieldset e legend
[x] Seletores CSS variados (elemento, classe, descendente,
    atributo, agrupamento, universal, pseudo-classes)
[x] :focus visível nos campos, links do menu e botão
[x] Idioma definido (lang="pt-BR") e viewport para celular
[x] Layout responsivo com @media


--------------------------------------------------------------
9. COMO VISUALIZAR
--------------------------------------------------------------

1. Coloque todos os arquivos na mesma pasta.
2. Dê dois cliques em index.html para abrir no navegador.
3. Use o menu para navegar pelas outras páginas.
4. Para editar, abra os arquivos em um editor de código
   (por exemplo, VS Code) e atualize o navegador (F5) após
   salvar.

==============================================================
EcoEscola - Educação ambiental e sustentabilidade.
==============================================================
