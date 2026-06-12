# Solo-forte

projeto desemvolvido para o concurso agrinho

O **Solo Forte** é um jogo interativo de perguntas e respostas (Quiz) focado na conscientização e educação sobre a Agricultura Familiar e a Sustentabilidade no manejo da terra. Desenvolvido com uma arquitetura web leve (HTML5, CSS3 e JavaScript Puro), o projeto desafia o usuário através de mecânicas de gamificação divididas em fases progressivas.

---

## 🎮 Funcionalidades e Mecânicas do Jogo

O sistema foi estruturado para ir além de um formulário comum, utilizando conceitos modernos de engajamento de jogos (*Gamification*):

1. **Estrutura Baseada em Fases (Stages):** O quiz é segmentado em 3 fases temáticas independentes. O jogador só consegue avançar para a próxima etapa se responder a todas as questões da tela atual.
   * **Fase 1:** O Cenário da Agricultura Familiar (Legislação e Conceitos).
   * **Fase 2:** Práticas Sustentáveis e o Solo (Manejo técnico e Agroecologia).
   * **Fase 3:** O Impacto Social e Estatísticas (Dados demográficos e econômicos do IBGE).
2. **Sistema de Combos e Multiplicadores (🔥 XP Multiplier):** Cada acerto consecutivo aumenta o multiplicador de bônus do jogador em `+0.5x` (ex: 1.0x ➔ 1.5x ➔ 2.0x). Caso o jogador erre uma questão, o combo é quebrado e o multiplicador retorna para `1.0x`.
3. **Botão Adaptativo "Pedir Dica" (💡 Hints):** Cada uma das 10 perguntas possui uma dica contextualizada escondida. Ao clicar, o usuário recebe um direcionamento sutil sem revelar a resposta diretamente.
4. **Painel de Status em Tempo Real (HUD):** Um painel dinâmico fixado no topo exibe a fase atual do usuário, a pontuação acumulada em XP e o multiplicador ativo.
5. **Tela de Feedback Dinâmico:** Ao finalizar o jogo, o script calcula o desempenho total e exibe uma medalha virtual (`🏆 Suprema`, `🌱 Muito Bom` ou `🚜 Fim de Jogo`) personalizada de acordo com a pontuação do usuário.

---

## 📂 Organização dos Arquivos

O projeto adota o padrão de separação de responsabilidades (Clean Code), dividido em 3 arquivos principais:

├── index.html       # Estrutura visual das fases, perguntas, painel HUD e containers de dicas.
├── style.css        # Identidade visual (Paleta baseada em tons verdes/terrosos) e responsividade.
└── script.js        # Motor do jogo (Máquina de estados das fases, validação e cálculo de bônus).


### Detalhes Técnicos dos Módulos:
* **`index.html`:** Utiliza divs estruturadas com a classe `.fase-quiz` controladas dinamicamente. Os blocos de dicas iniciam com a classe `.escondido` (`display: none`).
* **`style.css`:** Mantém estilizações fluidas para os cards de opções (`.opcao-quiz`) que possuem efeito de *hover* para melhorar a experiência do usuário, além de estilização dedicada para mensagens de alerta e botões.
* **`script.js`:** Gerencia um array de controle chamado `perguntasRespondidas` para evitar recomputação de pontos caso o usuário use o botão de voltar, um dicionário literal (`gabarito`) para checagem rápida e manipulação limpa do DOM (Document Object Model).

---

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica do formulário e seções.
* **CSS3:** Estilização personalizada, transições suaves (`transition`) e efeitos de profundidade (`box-shadow`).
* **JavaScript (ES6):** Manipulação de eventos, lógica matemática dos multiplicadores e algoritmos de validação.

---

## 🚀 Como Executar o Projeto

Como o jogo foi construído utilizando apenas tecnologias nativas do navegador (*Vanilla Client-Side*), ele não necessita de compiladores, servidores ou instalação de dependências.

1. Baixe ou clone este repositório em sua máquina.
2. Certifique-se de que os três arquivos (`index.html`, `style.css`, `script.js`) estão localizados **na mesma pasta**.
3. Dê um duplo clique no arquivo `index.html` para abri-lo diretamente em qualquer navegador moderno (Google Chrome, Edge, Firefox, Safari).

---

## 📝 Regras de Negócio do Jogo (Gabarito Técnico)

As respostas do Quiz foram estritamente pautadas em legislações vigentes e dados públicos reais:
* **Legislação:** Lei Federal nº 11.326/2006.
* **Módulo Fiscal:** Limite máximo de até 4 módulos fiscais por propriedade familiar.
* **Impacto:** Responsável por cerca de 70% dos alimentos que compõem a mesa dos brasileiros e 77% dos estabelecimentos agrícolas nacionais.
