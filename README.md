# Miniguia de Estudos: Java com NotebookLM
 
Repositório criado para o desafio de projeto da DIO "Construindo um Caderno Temático com IA", utilizando o NotebookLM como ferramenta de aprendizagem ativa para estudar a linguagem de programação Java.
 
---
 
## Contexto e Objetivos
 
**Assunto escolhido:** Fundamentos da linguagem de programação Java, dos conceitos essenciais às funcionalidades modernas (Java 8 a 17).
 
**Por que esse tema?**
Sou estudante de Análise e Desenvolvimento de Sistemas e estou em transição de carreira para a área de tecnologia. Java é uma das linguagens mais exigidas em vagas de desenvolvimento, especialmente em back-end e Android, e consolidar os fundamentos, incluindo os recursos modernos da linguagem, é um passo importante para minhas candidaturas e para o meu portfólio técnico.
 
**Objetivos de estudo:**
- Organizar, com apoio de IA, um resumo estruturado dos conceitos fundamentais de Java (sintaxe, POO, coleções, exceções) e dos recursos modernos (lambdas, records, var, text blocks).
- Praticar curadoria de fontes confiáveis (livros técnicos, documentação oficial e cursos em vídeo) e engenharia de prompts como habilidade profissional.
- Construir um material de revisão rápida, com glossário e prompts reutilizáveis, para consultar antes de entrevistas técnicas e provas.
- Documentar o processo de forma transparente, incluindo dificuldades encontradas e ajustes de prompt, não apenas o resultado final.
---
 
## Curadoria de Fontes
 
O notebook "Miniguia de estudos: JAVA", criado em 12 de agosto de 2026, reúne 21 fontes. Organizei essas fontes por tipo de material.
 
### Livros e teoria
 
1. **Core Java Volume I: Fundamentals (12ª Edição)**, de Cay S. Horstmann. Guia detalhado sobre os fundamentos da linguagem, atualizado para o Java 17.
2. **Java Concurrency in Practice**, de Brian Goetz. Aborda programação paralela e threads.
3. **Effective Java**, de Joshua Bloch. Um clássico sobre boas práticas de programação em Java.
4. **Head First Java (3ª edição) e Head First Design Patterns**. Abordagem visual e didática para conceitos complexos.
5. **Think Java**, de Allen Downey e Chris Mayfield. Livro conciso e gratuito, sob licença Creative Commons, focado em ensinar a pensar como cientista da computação.
   Link: https://greenteapress.com/thinkjava7/thinkjava2.pdf
### Cursos em vídeo
 
6. **Curso de Java para Iniciantes**, de Gustavo Guanabara (Curso em Vídeo). Playlist completa, cobrindo desde a história do Java até vetores e métodos.
7. **Curso de POO Java** (Curso em Vídeo). Foco exclusivo em Programação Orientada a Objetos: classes, herança e polimorfismo.
8. **Learn Java 8: Full Tutorial for Beginners**, do freeCodeCamp.
   Link: https://www.youtube.com/watch?v=grEKMHGYyns
### Documentação e referência
 
9. **Oracle Java Documentation e The Java Tutorials**. Fonte oficial da linguagem e das bibliotecas padrão.
   Link: https://docs.oracle.com/javase/tutorial/java/index.html
10. **GeeksforGeeks Java Tutorial**. Exemplos de código para referência rápida.
    Link: https://www.geeksforgeeks.org/java/
11. **W3Schools Java Tutorial**. Exemplos testáveis diretamente no navegador.
    Link: https://www.w3schools.com/java/
### Contexto histórico
 
12. **James Gosling** (Wikipedia). Criador da linguagem Java.
13. **Joshua Bloch** (Wikipedia). Autor de Effective Java e um dos arquitetos das Java Collections.
**Nota sobre curadoria:** durante a montagem do notebook, quatro fontes descobertas automaticamente pelo NotebookLM ficaram pendentes de revisão (dzone.com, imasters.com.br, shop.digicelgroup.com e scribd.com). Mantive apenas as que tinham relação direta e confiável com o tema, priorizando qualidade em vez de quantidade de fontes.
 
---
 
## Engenharia de Prompts e Cicatrizes
 
Nesta seção documento o processo real de interação com o NotebookLM: as perguntas feitas, as respostas obtidas e as dificuldades encontradas ao longo do caminho.
 
### Prompt 1: visão geral e organização das fontes
 
**Prompt testado:**
"Quero saber mais sobre essas fontes usando o Guia de Aprendizado"
 
**Resposta obtida (resumida):** o NotebookLM organizou as 17 fontes ativas em três blocos: Livros e Teoria (foco em profundidade), Cursos em Vídeo (foco prático) e Documentação e Referência (foco em consulta). Ao final, perguntou de volta qual era meu objetivo principal com Java e meu nível de familiaridade, para sugerir um plano de estudos personalizado.
 
**Observação:** essa pergunta de retorno do próprio NotebookLM foi útil. Mostra que ele tenta adaptar o aprofundamento da resposta ao perfil de quem pergunta, em vez de devolver sempre o mesmo nível de conteúdo.
 
### Prompt 2: conectando conceitos modernos a um público iniciante
 
**Prompt testado:**
"Discuss what these sources say about Funcionalidades Modernas e Essenciais, in the larger context of Atributos do Java para Iniciantes."
 
**Resposta obtida (resumida):** o NotebookLM cruzou informações de diferentes fontes, principalmente Core Java e a documentação oficial, e organizou a resposta em dois grupos. O primeiro, Funcionalidades Modernas (Java 8 a 17), reuniu lambdas, records, var, text blocks, pattern matching para instanceof e expressões switch. O segundo, Funcionalidades Essenciais, tratou de orientação a objetos, garbage collector, tratamento de exceções e bibliotecas padrão como StringBuilder e BigInteger. Ao final, sugeriu explorar var e records na prática.
 
**Por que esse prompt funcionou bem:** misturar um termo em inglês, comum na literatura técnica, com a pergunta em português, e pedir explicitamente para conectar "funcionalidades modernas" a "atributos para iniciantes", fez o modelo não apenas listar recursos soltos, mas explicar por que cada um importa para quem está começando, em vez de entregar uma lista técnica seca.
 
### Prompt 3: do genérico ao específico, testando escopo e citação
 
**Prompt testado (versão ampla):**
"Explique tudo sobre coleções em Java"
 
**Resposta obtida:** uma visão geral sólida do Java Collections Framework, cobrindo as interfaces List, Set, Queue e Map, implementações como ArrayList, LinkedList, HashSet, TreeSet e HashMap, além de Generics, a classe utilitária Collections e o for-each. Tecnicamente correta e bem organizada.
 
**Dificuldade encontrada:** apesar de completa, a resposta não citou de qual fonte específica cada informação veio. Ficou como um resumo genérico do tema, sem rastreabilidade. Para um material de estudo que preza por citar a origem, e verificar se a IA não está misturando conhecimento próprio com o conteúdo das fontes carregadas, isso é uma limitação relevante.
 
**Prompt testado (versão refinada):**
"Explique apenas o ArrayList em Java, com um exemplo de código simples, citando de qual fonte veio a informação"
 
**Resposta obtida:** explicação focada apenas no ArrayList (acesso rápido, mantém ordem de inserção, permite duplicatas, custo mais alto de inserção no meio da lista), um exemplo de código completo e funcional, e, dessa vez, a citação explícita das fontes: "Learn Java 8: Full Tutorial for Beginners" e "Core Java Volume I: Fundamentals".
 
**O que mudou entre as duas versões:**
 
| Aspecto | Prompt amplo | Prompt refinado |
|---|---|---|
| Escopo | Framework inteiro | Uma única classe |
| Cita fonte | Não | Sim, nominalmente |
| Profundidade | Panorâmica | Específica, com exemplo de código |
 
### Principal aprendizado do processo
 
Dois padrões ficaram claros ao longo dos testes. Primeiro, prompts que combinam contexto (por exemplo, "no contexto de atributos para iniciantes") em vez de pedir apenas um conceito isolado geram respostas mais conectadas e didáticas, já que o NotebookLM relaciona os pontos entre si em vez de simplesmente resumir a fonte. Segundo, pedir a fonte explicitamente muda o comportamento do modelo. Em um escopo amplo, como "tudo sobre coleções", o NotebookLM entrega uma resposta correta, mas sem citação clara. Reduzir o escopo e exigir a citação no próprio prompt foi o que garantiu rastreabilidade. Sem isso, é fácil tratar como verdade absoluta uma resposta que pode estar combinando múltiplas fontes sem indicar qual disse o quê.
 
---
 
## Miniguia de Estudo (Entrega Final)
 
### 1. Resumo estruturado: fundamentos e recursos modernos de Java
 
**Fundamentos**
 
A base da linguagem, presente desde as primeiras versões, inclui a orientação a objetos (classes, herança e polimorfismo como pilares para sistemas modulares e reutilizáveis), o gerenciamento automático de memória via Garbage Collector (que elimina a necessidade de controle manual, diferença importante frente a linguagens como C++), o tratamento de exceções como mecanismo central de robustez (separando o fluxo normal do tratamento de erro) e bibliotecas padrão poderosas, como StringBuilder para manipulação eficiente de texto e BigInteger para cálculos matemáticos de precisão arbitrária.
 
**Funcionalidades modernas (Java 8 a 17)**
 
As expressões lambda permitem blocos de código concisos, eliminando a necessidade de classes internas anônimas verbosas. Os records funcionam como portadores de dados transparentes, reduzindo drasticamente o código repetitivo. A palavra-chave var permite inferência de tipo local, já que o compilador deduz o tipo sem abrir mão da tipagem forte. Os text blocks facilitam strings multilinha, como HTML ou SQL, sem sequências de escape complexas. O pattern matching para instanceof une verificação e conversão de tipo em uma única operação. E as expressões switch evoluíram para uma forma mais funcional, usando o operador `->`, menos propensa a erros que o switch tradicional.
 
Essas funcionalidades modernas aproximam o código Java da forma como pensamos o problema, o que também facilita a comunicação entre programadores e stakeholders de negócio.
 
### 2. Recursos gerados pelo Estúdio do NotebookLM
 
Além do chat, usei as ferramentas automáticas do Estúdio para complementar o material de estudo.
 
**Mapa mental "Mapa Java"**
 
Organiza visualmente o tema "Atributos do Java para Iniciantes" em seis ramos principais: Características de Design (o white paper original da linguagem, com atributos como orientado a objetos, robusto, seguro, arquitetura neutra, portátil, multithreaded e de alto desempenho); Processo de Execução (compilação com javac gerando bytecode, interpretação via JVM, arquivos .class garantindo portabilidade, e Garbage Collection cuidando da memória); Sintaxe e Estruturas Básicas; Pilares da Programação Orientada a Objetos; Bibliotecas e Ferramentas; e Funcionalidades Modernas e Essenciais.
 
Esse mapa ajudou a enxergar que "portátil", "robusto" e "seguro" não são apenas slogans de marketing do Java. Cada um está diretamente ligado a um mecanismo técnico real: JVM e bytecode, tratamento de exceções, e sandboxing ou classloading, respectivamente.
 
**Apresentação "Modern Java Precision Blueprint"**
 
Material gerado automaticamente com foco em público intermediário e avançado ("Advanced Contracts, Behavior, and Encapsulation in Modern Java"), cobrindo em detalhe a evolução de interfaces, conflitos de métodos default, a transição do Java para um estilo mais funcional, a anatomia de uma expressão lambda, inner classes e proxies. Fica como material de aprofundamento para depois de consolidar o básico.
 
**Flashcards "Java Flashcards"**
 
Baralho com 68 cartões gerados automaticamente a partir das fontes, cobrindo desde vocabulário básico (como o tipo primitivo short) até conceitos mais elaborados. Uso recomendado: revisão espaçada, com algumas rodadas por semana.
 
### 3. Glossário de conceitos
 
| Termo | Definição |
|---|---|
| JVM (Java Virtual Machine) | Máquina virtual que executa o bytecode Java, garantindo portabilidade. |
| JDK e JRE | Kit de desenvolvimento (compilador e ferramentas) e ambiente de execução, respectivamente. |
| Garbage Collector | Mecanismo automático da JVM que libera memória de objetos não mais utilizados. |
| Encapsulamento, herança e polimorfismo | Os pilares clássicos da Programação Orientada a Objetos em Java. |
| Expressão lambda | Sintaxe concisa para representar uma função ou comportamento como valor, sem criar uma classe anônima. |
| Record | Tipo de classe imutável e concisa, pensada para carregar dados. |
| var | Palavra-chave para inferência de tipo local, em que o tipo é decidido pelo compilador sem se perder em tempo de execução. |
| Text block | Literal de string que ocupa múltiplas linhas, sem necessidade de escapes. |
| Pattern matching (instanceof) | Combina verificação de tipo e conversão em uma única expressão. |
| Exceção (checked ou unchecked) | Evento que interrompe o fluxo normal de execução. Checked deve ser tratada ou declarada; unchecked, não. |
| StringBuilder | Classe otimizada para concatenar e manipular strings de forma eficiente. |
| BigInteger | Classe para cálculos com números inteiros de precisão arbitrária, além do limite do long. |
 
### 4. Prompts reutilizáveis para revisão futura
 
- "Organize as fontes carregadas por tipo de material e nível de profundidade, e sugira uma ordem de leitura para o meu objetivo: [objetivo]."
- "Discuta o que as fontes dizem sobre [tópico], no contexto mais amplo de [tópico maior relacionado]."
- "Compare como [autor ou fonte A] e [autor ou fonte B] explicam [conceito], apontando diferenças de abordagem."
- "Crie um teste rápido de 5 perguntas sobre [tópico], baseado apenas nas fontes carregadas."
- "Explique [recurso moderno de Java] mostrando o código da forma antiga e o código equivalente usando esse recurso."
---
 
## Como este material foi produzido
 
Selecionei livros técnicos, documentação oficial e cursos em vídeo, e carreguei essas fontes no NotebookLM. Testei e refinei prompts iterativamente, documentando respostas reais na seção de Engenharia de Prompts. Consolidei e organizei os resultados neste README.md. Por fim, revisei manualmente o conteúdo gerado para garantir precisão técnica antes da publicação.
 
---
 
## Autor
 
Daniel, estudante de Análise e Desenvolvimento de Sistemas, em transição de carreira para tecnologia.
