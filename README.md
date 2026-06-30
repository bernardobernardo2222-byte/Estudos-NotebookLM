Miniguia de Estudos: Teoria dos Grafos e Matemática Discreta

Contexto e Objetivos
Este repositório foi desenvolvido como um projeto prático para o Desafio de Projeto da **DIO (Digital Innovation One)**. O objetivo principal é explorar o uso da Inteligência Artificial (especificamente o **NotebookLM**) como uma ferramenta de aprendizagem ativa e curadoria de conhecimento. 

O assunto escolhido para este caderno temático foi a **Teoria dos Grafos** e seus pilares na **Matemática Discreta**, analisando desde os conceitos básicos (vértices, arestas e graus) até estruturas mais complexas como conjuntos estáveis, cliques, coberturas e emparelhamentos, conectando a teoria matemática rigorosa com aplicações práticas na Engenharia de Software.

---

Curadoria de Fontes
Para alimentar o NotebookLM e garantir o rigor técnico do material, foram selecionadas e integradas as seguintes fontes abertas e livros de referência:
1. **Uma Introdução Sucinta à Teoria dos Grafos** – P. Feofiloff, Y. Kohayakawa, Y. Wakabayashi (IME-USP).
2. **Matemática Discreta: Uma Introdução (2ª Edição)** – Edward R. Scheinerman.
3. **Fundamentos Matemáticos para a Ciência da Computação: Matemática Discreta e Suas Aplicações (7ª Edição)** – Judith L. Gersting.

---

Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Abaixo está a documentação do processo de testes e refinamento de prompts utilizados para extrair o melhor conhecimento da IA.

Teste 1: Prompt de Atuação (Role-Playing)
* **Prompt Utilizado:** *"Atue como um professor universitário adjunto de Ciência da Computação. Com base nos livros, elabore uma explicação intuitiva e passo a passo sobre a base que é precisa e a introdução sobre o que é grafos para um aluno que está travado nessa matéria."*
* **Objetivo:** Obter uma introdução didática e suave, ideal para quem está iniciando ou com dificuldades.
* **Resultado Obtido:** > Olá! Compreendo perfeitamente a sua frustração. Na Ciência da Computação, a Teoria dos Grafos é um divisor de águas: ela move você do pensamento puramente aritmético para o pensamento em **redes e relacionamentos**. 

Vamos destravar essa matéria com um passo a passo intuitivo, focando na base necessária para você avançar.

### 0. Mudança de Mentalidade: O que NÃO é um Grafo
Primeiro, esqueça o "gráfico" de funções que você aprendeu no colégio (aqueles com eixos $x$ e $y$). Na nossa área, um **grafo** não é uma linha em um plano cartesiano, mas sim uma representação de **objetos e as conexões entre eles**. Pense em um mapa de rotas aéreas ou em uma rede social.

### 1. A Definição Formal (Sem Medo)
Matematicamente, definimos um grafo como um par $G = (V, E)$:
*   **$V$ (Vértices):** É um conjunto finito de "pontos" ou "nós". Eles representam as entidades (cidades, computadores, pessoas).
*   **$E$ (Arestas/Edges):** É um conjunto de pares de vértices. Elas representam a conexão entre dois nós (uma estrada, um cabo de rede, uma amizade).

**Dica de mestre:** Uma ilustração (o desenho de pontos e linhas) **não é o grafo em si**, é apenas uma forma de visualizá-lo. O grafo real é a relação matemática entre os conjuntos $V$ e $E$.

### 2. Anatomia de um Grafo: Conceitos Chave
Para você não se perder nos termos técnicos, foque nestes três:
1.  **Adjacência:** Se existe uma aresta ligando o vértice $u$ ao vértice $v$, dizemos que eles são **adjacentes** ou vizinhos.
2.  **Grau de um Vértice:** É o número de arestas que "saem" ou "chegam" naquele nó. Existe um teorema fundamental aqui: se você somar os graus de todos os vértices, o resultado será sempre o **dobro do número de arestas** (pois cada aresta tem duas pontas).
3.  **Simplicidade:** No nosso curso, focamos geralmente em **grafos simples**, que são aqueles que não possuem "laços" (uma aresta ligando um nó a ele mesmo) nem "arestas paralelas" (duas ou mais arestas ligando o mesmo par de nós).

### 3. Como se locomover: Caminhos e Conexão
Um aluno de computação precisa entender como a informação flui:
*   **Passeio (Walk):** É qualquer sequência de vértices vizinhos.
*   **Caminho (Path):** É um passeio onde **nenhum vértice se repete**. É a forma mais eficiente de ir de A para B.
*   **Ciclo:** É um caminho que começa e termina no mesmo vértice.
*   **Grafo Conexo:** É quando, a partir de qualquer nó, você consegue chegar a qualquer outro nó através de um caminho. Se houver uma "ilha" isolada no desenho, o grafo é desconexo.

### 4. Representação Computacional (Onde a C.C. brilha)
Como o computador "vê" um grafo? Ele não enxerga o desenho. Usamos duas estruturas principais:
*   **Matriz de Adjacência:** Uma tabela de zeros e uns. Se o elemento na linha $i$ e coluna $j$ for 1, existe conexão entre esses nós. É excelente para grafos muito densos (muitas conexões).
*   **Lista de Adjacência:** Para cada nó, guardamos uma lista dos seus vizinhos. É muito mais eficiente em termos de memória para a maioria dos problemas reais, como a estrutura da Internet.

### 5. Aplicações Práticas para se Motivar
Se você está travado, lembre-se por que estudamos isso:
*   **Google Maps:** Usa algoritmos de grafos para achar o **caminho mínimo** entre sua casa e a faculdade.
*   **Redes Neurais (I.A.):** São essencialmente grafos direcionados com pesos nas arestas.
*   **Sistemas Operacionais:** Usam grafos para gerenciar processos e evitar *deadlocks*.

**Passo Sugerido:** Tente desenhar um grafo com 4 vértices onde cada um tenha grau 3. Depois, tente escrever a **Matriz de Adjacência** dele. Se conseguir fazer isso, você já entendeu a base e está pronto para os algoritmos de busca!.
* **Análise Crítica / Cicatrizes:** A abordagem de persona funcionou muito bem. A IA conseguiu resgatar os fundamentos de conjuntos e relações (dos livros de matemática discreta) antes de introduzir a definição formal de grafos, criando uma linha de raciocínio fluida.

Teste 2: Cadeia de Pensamento (Chain-of-Thought)
* **Prompt Utilizado:** *"Pense passo a passo. Analise o conceito de grafos e o jogo de xadrez. Conecte esses dois e me mostre, de forma estruturada, como o grafo pode ajudar a entender como as peças podem se mover em um jogo de xadrez."*
* **Objetivo:** Forçar a IA a fazer um desdobramento lógico associando a teoria matemática a um cenário prático e visual.
* **Resultado Obtido:** > Para entender como o xadrez e a teoria dos grafos se conectam, podemos visualizar o jogo não apenas como uma disputa de peças, mas como um sistema complexo de **nós e conexões**.

Aqui está uma análise estruturada, passo a passo, baseada nos conceitos fundamentais de grafos aplicados ao tabuleiro:

### 1. O Tabuleiro como um Conjunto de Vértices
Em teoria dos grafos, um grafo $G = (V, E)$ começa com um conjunto de **vértices** ($V$). No contexto do xadrez, cada uma das **64 casas do tabuleiro padrão** é tratada como um vértice ou "nó". 
*   **Identificação:** Cada nó pode ser rotulado (ex: a1, h8) para que o computador ou o matemático possa manipular esses dados sem precisar da representação visual do tabuleiro.

### 2. Os Movimentos como Arestas (Adjacência)
A conexão entre dois nós é chamada de **aresta** ou "arco". No xadrez, uma aresta existe entre duas casas (vértices) se, e somente se, uma peça específica pode se mover de uma casa para a outra em um único lance.
*   **Adjacência:** Se um Cavalo pode pular da casa a1 para a casa b3, dizemos que os vértices "a1" e "b3" são **adjacentes** no "Grafo do Cavalo".
*   **Grafos Específicos por Peça:** Como cada peça se move de forma diferente, elas geram grafos distintos sobre o mesmo conjunto de 64 casas. Existem o **Grafo da Dama**, o **Grafo da Torre**, o **Grafo do Bispo** e o **Grafo do Cavalo**.

### 3. Acessibilidade e Caminhos
A teoria dos grafos ajuda a entender a mobilidade a longo prazo através dos conceitos de **passeios** e **caminhos**.
*   **Passeio (Walk):** É a sequência de casas que uma peça percorre ao longo de várias jogadas.
*   **Acessibilidade:** Um nó $j$ é **acessível** a partir de um nó $i$ se existe um caminho que os ligue. 
    *   *Exemplo prático:* O **Grafo do Bispo** não é um **grafo conexo**. Ele possui duas **componentes conexas** separadas: uma para as casas brancas e outra para as pretas. Isso explica matematicamente por que um bispo nunca consegue acessar casas de cor diferente da sua casa de origem.

### 4. Problemas de Estratégia como Propriedades de Grafos
Muitos desafios clássicos do xadrez são, na verdade, problemas fundamentais de grafos:
*   **Conjunto Estável (Independente):** O famoso "Problema das 8 Damas" (posicionar 8 damas sem que nenhuma ataque a outra) consiste em encontrar um **conjunto estável máximo** no Grafo da Dama. Ou seja, um subconjunto de vértices onde nenhum par é adjacente.
*   **Caminho Hamiltoniano:** O "Passeio do Cavalo" (visitar todas as casas do tabuleiro exatamente uma vez com o cavalo) é um exemplo de busca por um **caminho ou circuito hamiltoniano**.
*   **Grau do Vértice:** O **grau** de um nó (número de arestas conectadas a ele) indica o quão poderosa uma peça é naquela casa. No centro do tabuleiro, o grau de um vértice no Grafo da Dama é muito maior do que nos cantos, o que explica intuitivamente por que as peças centralizadas controlam mais o jogo.

### 5. Algoritmos e IA
Para computadores que jogam xadrez, o jogo é visto como uma **árvore de decisão**, que é um tipo especial de grafo. O computador calcula o "caminho mínimo" para a vitória ou a melhor posição avaliando milhões de sequências possíveis de lances como ramificações de um grafo, utilizando algoritmos de busca para determinar a acessibilidade do "xeque-mate".
* **Análise Crítica / Cicatrizes:** O comando "pense passo a passo" evitou respostas vagas sobre jogos. A IA isolou com precisão as 64 casas do tabuleiro como vértices ($V$) e as regras de movimentação permitidas para cada peça como as arestas ($A$), gerando uma analogia excelente para portfólio.

Teste 3: Restrição Estruturada
* **Prompt Utilizado:** *"Escreva um resumo comparativo apenas entre o Capítulo 1 (Conceitos Básicos) e o Capítulo 2 (Conjuntos estáveis, cliques e coberturas). Formate a resposta estritamente em uma tabela Markdown contendo as colunas: Conceito Central, Notação Matemática, e aplicações no meio da Engenharia de Software."*
* **Objetivo:** Obter dados tabulados, limpos e prontos para documentação técnica, cruzando a teoria com o mercado de tecnologia.
* **Resultado Obtido:** > A seguir, apresento o resumo comparativo entre o **Capítulo 1 (Conceitos Básicos)** e o **Capítulo 2 (Conjuntos estáveis, cliques e aberturas)**, com base nas fontes fornecidas.

| Conceito Central | Notação Matemática | Aplicações na Engenharia de Software |
| :--- | :--- | :--- |
| **Definição de Grafo** (Cap. 1) | $G = (V, A)$ ou $(V, E)$ onde $V$ são vértices e $A/E$ são arestas. | Modelagem de **estruturas de dados**, diagramas de fluxo de informação e **redes de computadores**. |
| **Adjacência e Grau** (Cap. 1) | $v \sim w$ para adjacência; $g(v)$ ou $d(v)$ para o grau do vértice. | Análise de **topologias de rede** (como a topologia estrela) e dependência de servidores centrais. |
| **Conexão e Caminhos** (Cap. 1) | Caminho $v_1 v_2 \dots v_n$; Grafo conexo se $\forall x, y \in V(G)$ existe caminho $(x, y)$. | Verificação de **acessibilidade de dados** e roteamento de mensagens em sistemas distribuídos. |
| **Isomorfismo** (Cap. 1) | $f: V(G) \to V(H)$ tal que preserva adjacências. | Verificação de **equivalência estrutural** entre diagramas lógicos, circuitos integrados ou processos de software. |
| **Conjunto Estável** (Cap. 2) | Subconjunto de vértices $X$ tal que o grafo induzido $G[X]$ é vazio; índice de estabilidade $\alpha(G)$. | **Escalonamento de tarefas** concorrentes que não podem ser executadas simultaneamente devido a conflitos de recursos. |
| **Clique** (Cap. 2) | Subconjunto de vértices onde todos são adjacentes; tamanho da clique máxima $\omega(G)$. | Identificação de **grupos de dependência mútua** ou módulos de software altamente acoplados. |
| **Cobertura de Vértices** (Cap. 2) | Conjunto $X$ tal que toda aresta tem pelo menos uma ponta em $X$; cardinalidade mínima $\beta(G)$. | **Otimização de recursos**, como determinar o número mínimo de nós para monitorar ou controlar todas as conexões de um sistema. |
* **Análise Crítica / Cicatrizes:** Restringir o escopo aos dois primeiros capítulos impediu a IA de alucinar ou trazer temas avançados antes da hora. A associação com Engenharia de Software (como alocação de recursos e refatoração de código) trouxe alto valor prático para o guia.

---

Miniguia de Estudo (Entrega Final)

Resumo Estruturado das Principais Fontes
*(Obtido através do prompt de consolidação executiva)*

Este resumo consolida os fundamentos da Matemática Discreta e da Teoria dos Grafos, integrando as abordagens computacionais de Gersting, o rigor lógico de Scheinerman e a especialização combinatória de Feofiloff et al.

### A Conexão: Conjuntos, Relações e a Gênese dos Grafos

A introdução aos grafos não é um tópico isolado, mas o ápice do estudo de **conjuntos e relações**. 
*   **Fundamentação em Conjuntos:** Um grafo é formalmente definido como um par ordenado $G = (V, E)$, onde **$V$ é um conjunto finito de vértices** e **$E$ é um conjunto de arestas**, que são subconjuntos de dois elementos de $V$.
*   **Adjacência como Relação:** A conexão fundamental em um grafo, a **adjacência**, é uma relação definida no conjunto de vértices. Se $u$ e $v$ são adjacentes ($u \sim v$), isso significa que o par $\{u, v\}$ pertence ao conjunto de relações que define as arestas.
*   **Modelagem de Relações Binárias:** Grafos direcionados são a representação direta de **relações binárias**. Propriedades de relações como reflexividade, simetria e transitividade manifestam-se visualmente na estrutura do grafo.

---

### Os 5 Temas Matemáticos Recorrentes

1.  **Teoria dos Conjuntos (Linguagem Base):** É descrita como a "pedra fundamental" da matemática e da computação. Operações de união, interseção e produto cartesiano são essenciais para definir estruturas de dados e a própria composição dos grafos.
2.  **Lógica Formal e Demonstrações:** O domínio de **provas matemáticas** (indução, contradição, exaustão) é um objetivo central. A lógica fornece a base para o pensamento organizado necessário para validar algoritmos de grafos e verificar a correção de softwares.
3.  **Relações e Funções:** Além de definirem a estrutura do grafo, as funções são usadas para conceitos de **isomorfismo** (verificar se dois grafos são "o mesmo") e para a **coloração de vértices**, que é uma função mapeando vértices a um conjunto de "cores" (números).
4.  **Combinatória e Contagem:** Essencial para determinar a existência de caminhos, o tamanho de cliques e o número de subgrafos possíveis. O problema de contar o número de arestas em um grafo completo ($K_n$) ou as partições de um conjunto é um tema recorrente de otimização.
5.  **Algoritmos e Complexidade:** A análise da eficiência (ordem de grandeza $\Theta$ ou $O$ grande) aparece na busca por caminhos mínimos, árvores geradoras e no reconhecimento de conjuntos estáveis.

---

### Conclusões Relevantes de Cada Obra

#### **Fundamentos Matemáticos (Gersting)**
*   A matemática discreta é a base para a **verificação formal de programas** e o design de circuitos lógicos.
*   Grafos são ferramentas computacionais essenciais para gerenciar **redes de computadores**, bancos de dados relacionais e inteligência artificial ($A^*$).
*   A **abstração matemática** permite que problemas do mundo real (como rotas aéreas) sejam resolvidos através de estruturas de dados puras como matrizes de adjacência.

#### **Matemática Discreta: Uma Introdução (Scheinerman)**
*   O estudo da matemática discreta é comparável a um **relógio digital**: foca em estados finitos, transições bem definidas e ausência de frações.
*   O maior valor da disciplina não é decorar fórmulas, mas aprender a **redigir provas**, o que ensina a pensar com clareza e lógica.
*   As árvores são os grafos conexos mais fundamentais e servem como ponto de partida para resolver problemas complexos de redes.

#### **Introdução Sucinta à Teoria dos Grafos (Feofiloff et al.)**
*   Grafos são modelos ideais para **problemas de otimização combinatória** na indústria e engenharia.
*   Muitos problemas clássicos (como encontrar a coloração mínima) são computacionalmente difíceis, exigindo tempo que cresce exponencialmente com o número de vértices.
*   A **dualidade** é um conceito poderoso: por exemplo, um conjunto de vértices é uma clique em um grafo se, e somente se, é um conjunto estável no seu complemento.

Glossário de Conceitos Técnicos
*(Obtido através do prompt de glossário padronizado)*

Com base nos capítulos das obras fornecidas, apresento o Glossário Técnico de Teoria dos Grafos solicitado:

### **Glossário Técnico de Teoria dos Grafos**

*   **Grafo Simples**
    *   **Definição Formal:** Um par $G = (V, A)$ em que $V$ é um conjunto finito (vértices) e $A$ é um subconjunto de pares não ordenados de elementos distintos de $V$ (arestas), sem laços ou arestas paralelas.
    *   **Notação:** $G = (V, A)$ ou $G = (V, E)$.
    *   **Exemplo:** Um grafo que representa um quadrado com 4 vértices e 4 arestas conectando-os em ciclo.

*   **Vértice**
    *   **Definição Formal:** Os elementos individuais do conjunto $V$ que compõe um grafo; representam os "nós" ou pontos da estrutura.
    *   **Notação:** $v$ ou $w \in V$; o número de vértices é $n(G)$ ou $|V|$.
    *   **Exemplo:** Em um grafo de rotas aéreas, cada cidade é um vértice.

*   **Aresta**
    *   **Definição Formal:** Os elementos do conjunto $A$ (ou $E$) que ligam dois vértices, representando uma relação ou conexão entre eles.
    *   **Notação:** $e = \{v, w\}$ ou simplesmente $vw$.
    *   **Exemplo:** Em uma rede social, a amizade entre duas pessoas é representada por uma aresta.

*   **Grau de um Vértice**
    *   **Definição Formal:** O número de arestas que incidem em um vértice $v$, ou seja, o número de vizinhos que ele possui.
    *   **Notação:** $g(v)$ ou $d(v)$.
    *   **Exemplo:** Em um grafo onde um roteador está conectado a 3 computadores, o grau desse roteador é 3.

*   **Isomorfismo**
    *   **Definição Formal:** Uma bijeção entre os conjuntos de vértices de dois grafos que preserva a adjacência; ou seja, dois vértices são adjacentes no primeiro grafo se, e somente se, suas imagens forem adjacentes no segundo.
    *   **Notação:** $G \cong H$ ou $G \simeq H$.
    *   **Exemplo:** Dois desenhos diferentes de um mesmo grafo (como um quadrado e um diamante) são isomorfos.

*   **Caminho**
    *   **Definição Formal:** Um passeio (sequência de vértices adjacentes) no qual **nenhum vértice é repetido**.
    *   **Notação:** $v_1v_2 \dots v_n$ ou $P_n$ para um grafo de caminho com $n$ vértices.
    *   **Exemplo:** O trajeto de um pacote de dados do ponto A ao ponto B passando por roteadores distintos sem retornar a nenhum deles.

*   **Circuito**
    *   **Definição Formal:** Um grafo conexo onde cada vértice tem grau 2; tecnicamente, um passeio fechado onde apenas o primeiro e o último vértices coincidem e não há repetição de arestas.
    *   **Notação:** $C_n$ para um circuito com $n$ vértices.
    *   **Exemplo:** Um anel de fibra óptica que conecta vários servidores em uma volta completa.

*   **Componente Conexo**
    *   **Definição Formal:** Um subgrafo conexo maximal de um grafo; é a maior porção de um grafo onde todos os vértices estão ligados por caminhos.
    *   **Notação:** Frequentemente representado como uma partição do conjunto $V$.
    *   **Exemplo:** Em uma rede de computadores com uma falha física que divide a empresa em dois grupos isolados, cada grupo é um componente conexo.

*   **Conjunto Estável**
    *   **Definição Formal:** Um subconjunto de vértices onde **nenhum par de vértices é adjacente** entre si.
    *   **Notação:** $\alpha(G)$ representa o tamanho do conjunto estável máximo.
    *   **Exemplo:** No problema das 8 damas, as posições das damas que não se atacam formam um conjunto estável no grafo de movimentos da dama.

*   **Clique**
    *   **Definição Formal:** Um subconjunto de vértices onde **todos os pares de vértices são adjacentes**; o subgrafo induzido por esse conjunto é completo.
    *   **Notação:** $\omega(G)$ representa o tamanho da clique máxima.
    *   **Exemplo:** Em uma rede social, um grupo de amigos onde todos conhecem todos os outros.

*   **Cobertura (de Vértices)**
    *   **Definição Formal:** Um conjunto de vértices $X$ tal que **toda aresta do grafo tem pelo menos uma ponta em X**.
    *   **Notação:** $\beta(G)$ indica a cardinalidade da cobertura mínima.
    *   **Exemplo:** O número mínimo de guardas em esquinas necessário para vigiar todas as ruas de um bairro.

*   **Número Cromático**
    *   **Definição Formal:** O **número mínimo de cores** necessário para colorir os vértices de um grafo de modo que vértices adjacentes tenham cores diferentes.
    *   **Notação:** $\chi(G)$.
    *   **Exemplo:** O número de cores necessárias para colorir um mapa para que países vizinhos não tenham a mesma cor.

*   **Emparelhamento Perfeito**
    *   **Definição Formal:** Um conjunto de arestas sem pontas comuns (disjuntas) que **satura todos os vértices** do grafo, ou seja, cada vértice é extremidade de exatamente uma aresta do conjunto.
    *   **Notação:** Frequentemente denotado por $M$ no contexto de emparelhamentos.
    *   **Exemplo:** Em uma festa com $n$ pessoas, formar pares de dança de modo que ninguém fique sem par.

*   **Índice Cromático**
    *   **Definição Formal:** O **número mínimo de cores** necessário para colorir as **arestas** de um grafo de modo que arestas adjacentes (com ponta comum) tenham cores diferentes.
    *   **Notação:** $\chi'(G)$.
    *   **Exemplo:** Escalonar horários de aulas de forma que um professor não precise estar em duas salas ao mesmo tempo.

Prompts Reutilizáveis para Revisões Futuras
Estes prompts de nível avançado foram desenvolvidos e testados para reutilização em qualquer estudo de documentação ou livro técnico no NotebookLM:

1.  **Mapeador de Algoritmos e Complexidade:**
    ```text
    Analise o capítulo/seção [Inserir Nome/Número] das fontes fornecidas focado em [Inserir Assunto/Algoritmo]. Explique a lógica de funcionamento desse conceito, sua classificação de complexidade computacional (se é Polinomial ou NP-difícil) e forneça um exemplo de pseudocódigo ou lógica estruturada demonstrando sua execução passo a passo.
    ```
2.  **Simulador de Exame Acadêmico (Autoavaliação):**
    ```text
    Atue como um banca examinadora de nível universitário para a matéria de [Inserir Matéria]. Com base exclusiva no material fornecido, gere um simulado contendo 3 questões de múltipla escolha e 2 questões dissertativas de nível intermediário a avançado. Não mostre as respostas imediatamente. Aguarde minha resposta ou peça para revelar o gabarito comentado passo a passo no final.
    ```
3.  **Tradutor de Teoria para Prática de Mercado:**
    ```text
    Extraia os conceitos puramente teóricos apresentados na seção [Inserir Seção/Tópico] e faça uma engenharia reversa deles para o mercado moderno de desenvolvimento de software. Crie 3 cenários de problemas reais em engenharia de sistemas (ex: otimização de banco de dados, arquitetura de redes ou refatoração) que são resolvidos utilizando exatamente a lógica matemática descrita nessa fonte.
    ```

---
*Este caderno de estudos provou que a IA, quando guiada por uma boa engenharia de prompts, deixa de ser apenas um buscador e passa a atuar como um tutor acadêmico de alta performance.*
