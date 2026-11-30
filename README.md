# Foco.ai — Assistente de Estudos com Inteligência Artificial

> Protótipo navegável de produto digital desenvolvido com foco em UX/UI Design, usabilidade, acessibilidade e redução de sobrecarga cognitiva.

---

## 🎯 Objetivo do Produto

O **Foco.ai** é um aplicativo mobile projetado para resolver a baixa adesão e o abandono precoce em plataformas educacionais baseadas em Inteligência Artificial. 

Enquanto muitas ferramentas exigem configurações complexas e escrita de *prompts* elaborados, o Foco.ai permite que estudantes transformem textos longos, PDFs ou áudios de aula em **resumos estruturados, flashcards e mapas mentais em menos de 30 segundos**, oferecendo uma experiência guiada desde o primeiro acesso.

---

## 🔄 Fluxo Principal (User Flow)

A jornada foi estruturada em **7 telas** lineares e intuitivas, eliminando becos sem saída e guiando o usuário até a conclusão de sua meta diária:

1. **Onboarding:** Apresentação direta da proposta de valor com opção de iniciar cadastro ou acessar conta existente.
2. **Cadastro (Sign Up):** Formulário enxuto com apenas 2 campos (*Nome* e *E-mail*) e login social para evitar atrito inicial.
3. **Login (Entrar):** Acesso rápido com e-mail, senha (com opção de exibir caracteres) e recuperação de acesso.
4. **Home (Dashboard):** Tela principal com foco na ação única **"+ Novo Resumo"** e acompanhamento de estudos recentes.
5. **Criação (Input):** Seleção guiada do tipo de entrada (*Texto*, *PDF* ou *Áudio*) e formato de saída por *chips* (*Resumo Rápido*, *Flashcards*, *Mapa Mental*), sem necessidade de comandos técnicos.
6. **Resultado Interativo:** Leitura escaneável em tópicos, alternância para flashcards, player de áudio (*"Ouvir resumo"*) e botão de conclusão.
7. **Feedback / Progresso:** Confirmação visual de meta concluída e contador de sequência (*streak*) para estimular o hábito diário.

---

## 🎨 Decisões de Design (UX/UI)

* **Redução de Carga Cognitiva (Lei de Hick):** Limitação das escolhas simultâneas em cada tela, destacando apenas uma ação primária evidente por etapa.
* **Hierarquia Visual e Paleta de Cores:** 
  * **Azul Índigo (`#4F46E5`)** para ações principais, transmitindo foco e confiança.
  * **Superfícies Off-white (`#F8FAFC`) e Branco (`#FFFFFF`)** para leitura confortável sem fadiga visual.
  * **Tipografia Cinza Chumbo (`#0F172A`)** com família **Inter**, garantindo alta legibilidade em telas mobile (`390x844 px`).
* **Consistência e Escala:** Grid de 4 colunas com espaçamentos múltiplos de `8px` e componentes padronizados com *Auto Layout* no Figma.
* **Acessibilidade e Inclusão (WCAG):**
  * Contraste de texto superior a **12:1** (nível AAA).
  * Áreas de toque mínimas de **48x48 px** em todos os botões e ícones interativos.
  * Recurso de áudio integrado (*"Ouvir resumo"*) para inclusão de pessoas com deficiência visual, usuários neurodivergentes (ex.: TDAH) e consumo de conteúdo em deslocamento.

---

## 🔗 Como Testar o Protótipo

1. Acesse o link do protótipo navegável no Figma (modo **Present**).
2. Inicie pelo fluxo **Flow 1 (Onboarding)** e siga os botões principais até a tela de conclusão.
3. *Nota de prototipação:* Nos campos de formulário, clique sobre as caixas de texto para simular o preenchimento automático dos dados.
