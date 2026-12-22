<div align="center">
  <img src="./banner.svg" width="100%" alt="Lucas Tadeu — Desenvolvimento de Software" />
  <br /><br />
  <p>
    <a href="https://www.linkedin.com/in/lucas-tadeu-a27425229"><img src="https://img.shields.io/badge/LinkedIn-1F2937?style=flat-square" alt="LinkedIn" /></a>&nbsp;<a href="mailto:lucastade3369@gmail.com"><img src="https://img.shields.io/badge/E--mail-1F2937?style=flat-square" alt="E-mail" /></a>&nbsp;<a href="https://github.com/LucasTa9?tab=repositories"><img src="https://img.shields.io/badge/Reposit%C3%B3rios-374151?style=flat-square" alt="Repositórios" /></a>
  </p>
</div>

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## Sobre

Estudante de **Tecnologia em Análise e Desenvolvimento de Sistemas** no Instituto Federal de Educação, Ciência e Tecnologia de São Paulo (**IFSP — Campus Campos do Jordão**), com conclusão prevista para o **final de 2027**. Resido em **Pindamonhangaba, SP**, e estou em busca da minha primeira oportunidade de **estágio em desenvolvimento de software**.

Tenho base prática em **Programação Orientada a Objetos**, **estruturas de dados**, **arquitetura modular** e **bancos de dados relacionais**, aplicada em disciplinas acadêmicas e no desenvolvimento de sistemas interativos, aplicações desktop e jogos. Complemento minha formação com vivência em **pesquisa científica (PIBIFSP)** e **mentoria acadêmica inclusiva**.

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## Experiência Acadêmica e Pesquisa

#### Bolsista de Iniciação Científica — PIBIFSP
*Instituto Federal de São Paulo (IFSP) · Ago/2025 – Mai/2026 · 20h semanais*

- Desenvolvimento da pesquisa *"O Ensino e Aprendizagem de Língua Espanhola por meio de Games"*, sob orientação da Prof.ª Karin Claudia Nin Brauer.
- Análise aplicada sobre como mecânicas de jogos contribuem para o engajamento e para o processo de ensino-aprendizagem, integrando tecnologia, design de experiência e metodologia científica.
- Produção e entrega de **artigo científico** ao final do ciclo, com certificação institucional emitida pelo IFSP.

#### Bolsista de Mentoria Inclusiva
*Instituto Federal de São Paulo (IFSP) · 2º semestre/2026 · 4 meses*

- Acompanhamento acadêmico individualizado de estudante com necessidades educacionais específicas, apoiando a organização dos estudos, a compreensão de conteúdos e o desenvolvimento de autonomia.
- Atuação voltada à comunicação clara e adaptada, escuta ativa e resolução colaborativa de problemas.

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## Competências Técnicas

| Área | Tecnologias e Conceitos |
| :--- | :--- |
| **Linguagens** | Java · C++ · JavaScript |
| **Web, Desktop e Multimídia** | HTML5 · CSS3 · Node.js · Vite · Phaser 3 · Raylib · Qt Creator (Qt Widgets) |
| **Dados e Modelagem** | SQL · T-SQL · JSON · Diagramas de Classes UML |
| **Engenharia de Software** | Programação Orientada a Objetos · Estruturas de Dados · Arquitetura Modular · Máquinas de Estados Finitos (FSM) · Física e Colisões 2D · Eventos (Signals e Slots) |
| **Ferramentas** | Git · GitHub · Visual Studio Code · MinGW/GCC |

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## Projetos em Destaque

### Adalgusta *(2026)*
*Jogo 2D de exploração, furtividade e quebra-cabeças · JavaScript, Phaser 3.80.1, Vite 6, JSON*

Projeto desenvolvido no curso de Análise e Desenvolvimento de Sistemas (disciplina de Tópicos Avançados 1), no qual o jogador controla simultaneamente dois personagens (**Mauro** e o mascote cibernético **Tobi**) para explorar um laboratório controlado por uma IA hostil e resolver desafios lógicos.

**Repositório e documentação completa:** [github.com/LucasTa9/CJOTAV1](https://github.com/LucasTa9/CJOTAV1)

<details>
<summary>Resumo técnico e arquitetura</summary>

- **Arquitetura:** código modular orientado a objetos organizado em `Scenes`, `Entities` (`Player`, `PetRobot`, `EnemyRobot`, `ChefaoFinal`) e `Rooms` (10 salas encapsuladas), documentado com Diagrama de Classes UML.
- **Lógica e IA:** sentinelas controlados por Máquinas de Estados Finitos (FSM), progressão *lock-and-key*, controles assimétricos e batalha final com projéteis direcionados.
- **Sistemas dinâmicos:** inventário e narrativa desacoplados em JSON, iluminação radial dinâmica, controle de trilhas sonoras (BGM) e minijogos (hacking sequencial, reparo elétrico e terminais com senha).

</details>

---

### Aventura Slime *(2026)*
*Jogo de plataforma 2D de precisão · C++, Raylib*

Projeto autoral desenvolvido na disciplina de Programação Orientada a Objetos (IFSP), inspirado na mecânica de precisão de *Jump King*. O jogador controla uma *slime* ao longo de **8 fases contínuas** até alcançar a Estrela Solar, com motor físico próprio rodando a **60 quadros por segundo** e sem controle aéreo após o salto.

<details>
<summary>Resumo técnico e arquitetura</summary>

- **Arquitetura Orientada a Objetos:** modularização em três classes principais (`Game`, `Slime` e `Platform`), documentada com Diagrama de Classes UML, com sobrecarga de construtores para plataformas retangulares estáticas, esféricas e móveis (`speedX`) e controle de telas via Máquina de Estados.
- **Física híbrida e colisões:** implementação própria de gravidade, arco parabólico com pulo carregado (*jump charge*) e detecção de colisões *Círculo vs. Retângulo* (ponto mais próximo do retângulo, permitindo aderência e *wall-jump*) e *Círculo vs. Círculo* (cálculo de distância via Teorema de Pitágoras para obstáculos esféricos e objetivo final).
- **Interface e recursos:** menu principal com seletor de fases e feedback visual nos botões, barra de carregamento de força do salto e trilha de áudio integrada.

</details>

---

### Calculadora Desktop em Qt *(2026)*
*Aplicação desktop com interface gráfica · C++, Qt Creator (Qt Widgets), MinGW/GCC*

Estudo prático de Programação Orientada a Objetos desenvolvido na disciplina de POO (IFSP), baseado no tutorial *Qt Crash Course for Beginners* (canal Sciber). Integra interface gráfica construída no *Qt Designer* com lógica de operações básicas em C++ e geração de executável via *deploy*.



<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## Formação Acadêmica

**Tecnologia em Análise e Desenvolvimento de Sistemas**  
Instituto Federal de Educação, Ciência e Tecnologia de São Paulo (IFSP) — Campus Campos do Jordão  
*Previsão de conclusão: final de 2027*

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## Contato

- **LinkedIn:** [linkedin.com/in/lucas-tadeu-a27425229](https://www.linkedin.com/in/lucas-tadeu-a27425229)
- **E-mail:** [lucastade3369@gmail.com](mailto:lucastade3369@gmail.com)
- **Localização:** Pindamonhangaba, SP — Brasil
