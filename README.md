# TechHorizon 2026 - Sistema de Cadastro e Validação Dinâmica

Este projeto consiste em um formulário de inscrição robusto e altamente responsivo para o **TechHorizon 2026 (Congresso Nacional de Tecnologia)**. O foco principal do desenvolvimento foi a construção de máscaras dinâmicas de digitação e regras de validação customizadas em JavaScript nativo (Vanilla JS), proporcionando uma experiência de usuário (UX) fluida e segura.

## 🚀 Jornada de Aprendizado e Desafios Superados

Durante o desenvolvimento do sistema, passamos por conceitos essenciais de integração do ecossistema Web (HTML5, CSS3 e DOM API), solucionando problemas reais de concorrência entre validações nativas e regras customizadas.

### 1. A Armadilha do `type="number"` (HTML vs JavaScript)
* **O Problema:** Inicialmente, o campo de salário utilizava o atributo `type="number"`. Ao tentar formatar dinamicamente o valor para o padrão de moeda brasileiro (`R$ 0,00`), o teclado travava ou o campo limpava sozinho.
* **O Aprendizado:** O tipo `number` do HTML5 possui validações rígidas por baixo dos panos que barram caracteres alfabéticos ou pontuações fora da notação científica.
* **A Solução:** Alteramos o campo para `type="text"`, permitindo que o JavaScript manipule livremente strings de formatação, e adicionamos o atributo `inputmode="decimal"`, garantindo que dispositivos móveis continuem abrindo o teclado numérico ideal para o usuário.

### 2. Eventos do Formulário: `onclick` vs `submit`
* **O Problema:** Entender qual o momento exato e o elemento correto para disparar a função de validação final dos dados.
* **O Aprendizado:** Atribuir funções ao clique de botões comuns ignora submissões via teclado (tecla Enter). Além disso, botões com tipos errados (ex: configurar um botão de reset como `submit`) causam comportamentos colaterais indesejados, enviando formulários incompletos.
* **A Solução:** Centralizamos o escopo de escuta no evento `'submit'` do próprio formulário (`<form>`), usando o `e.preventDefault()` como a primeira linha defensiva para congelar o fluxo de envio antes de validar campo por campo através do conceito de *Early Return* (retornos precoces).

### 3. Comunicação Assíncrona e Injeção de Classes no DOM
* **O Problema:** Criar um sistema reutilizável para alertas visuais que apareciam na tela mas não sumiam no tempo programado, ou eram sabotados pelas especificidades do CSS.
* **O Aprendizado:** O JavaScript conta o tempo do `setTimeout` em milissegundos (logo, 5 segundos equivalem a `5000`ms, e não `500`ms). Compreendemos também como o método `mensagemDiv.className = ...` injeta strings contendo múltiplos seletores separados por espaços no HTML (`"mensagem error"`), permitindo que o CSS aplique layouts e cores baseados em estados contextuais.

---

## 🛠️ Customizações Técnicas do Modelo (Regras da Atividade)

Para cumprir as diretrizes da atividade e contornar limitações de validações puras do HTML, implementamos soluções customizadas baseadas em lógica algorítmica:

### 📱 Validação Segura de Telefone (Fixo e Celular)
A validação por tamanho bruto da máscara (`length < 14`) corria o risco de passar dados inválidos ou incompletos caso o usuário burlasse o input.
* **Solução:** O JavaScript foi instruído a limpar temporariamente qualquer caractere especial gerado pela máscara dinâmica (`replace(/\D/g, "")`). A validação passou a testar apenas o comprimento dos **números puros**, assegurando que telefones válidos com DDD possuam ao menos 11 dígitos para celulares.

### 📧 Validação Customizada de Prefixo de E-mail
O HTML5 por padrão aceita e-mails simples demais como `a@b`. A regra da atividade exigia uma validação de pelo menos **4 caracteres antes do símbolo `@`**.
* **Solução:** Traduzimos uma estrutura lógica comumente usada em Python para o JavaScript usando o método nativo `.indexOf("@")`. Sabendo que o índice da primeira ocorrência do caractere `@` equivale exatamente à quantidade de letras anteriores a ele, barramos de forma elegante strings que retornassem posições menores do que `4`.

---

## 📂 Estrutura Arquitetural do Código

* **`index.html`**: Estrutura semântica do formulário dividida por seções (`fieldset`) utilizando componentes modernos de formulários, caixas de seleção múltipla (checkboxes) e wrappers estruturados.
* **`styles.css`**: Design limpo e moderno baseado em variáveis de layout vertical (`flex-direction: column`). Inclui tratamento de prioridade para ocultamento com seletores utilitários (`.hidden { display: none !important; }`) e media queries para responsividade móvel absoluta.
* **`script.js`**: Mecanismo inteligente do cliente contendo escutas de digitação (`'input'`), tratamento regex para máscaras simultâneas e gerenciador central de envio.

## 🧑‍💻 Como testar localmente

1. Salve os três arquivos (`index.html`, `styles.css`, `script.js`) no mesmo diretório.
2. Abra o arquivo `index.html` em qualquer navegador web moderno.
3. Abra as Ferramentas do Desenvolvedor (**F12**) na aba *Console* para visualizar o objeto contendo o mapeamento dos dados sendo gerado em tempo real após passar com sucesso por todas as camadas de validação.