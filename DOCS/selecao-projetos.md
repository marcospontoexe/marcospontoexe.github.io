# Seleção de conteúdo do portfólio

Análise feita em 2026-10-10 a partir dos repositórios locais em `C:\Users\marcos\Documents\GitHub`, do perfil do LinkedIn ([perfil.pdf](../../perfil.pdf)) e das publicações ([publicações.pdf](../../publicações.pdf)).

## Posicionamento

Um único portfólio, organizado em torno de ML (não um catálogo por área). Robótica e firmware entram como prova de rigor de engenharia, numa seção menor.

Fio condutor, tirado das publicações do Marcos no LinkedIn: **rigor na avaliação** — medir se o modelo funciona de verdade e dizer quando não funciona. Sugestão de frase:

> Engenheiro de robótica migrando para machine learning. Trago o rigor de sistemas críticos: medir se o modelo funciona de verdade e dizer quando não funciona.

Usar as frases de abertura dos posts como chamada de cada projeto.

## Projetos de ML em destaque (nesta ordem)

| # | Projeto | Caminho local | Chamada (do post) |
|---|---|---|---|
| 1 | Mini-índice: resultado nulo com rigor (11 modelos incl. CNN 1D/LSTM/TCN, permutação, Friedman, Bonferroni, holdout aberto uma vez) | [IA/predição do mini índice/classificação/README.md](../../IA/predição%20do%20mini%20índice/classificação/README.md) | "Construí um modelo para prever o mini-índice. Ele não funciona." |
| 2 | Auditoria de ML em saúde (filtro de outliers removia pacientes doentes do teste; CV; recall; interpretabilidade) | [PUC/16-IA aplicada à Saúde/README.md](../../PUC/16-IA%20aplicada%20à%20Saúde/README.md) | "Auditei um trabalho meu de quase um ano atrás e encontrei dois erros que inflavam os resultados." |
| 3 | Preço de imóveis em SP (qualidade de dado > escolha do modelo; gradient boosting erra 20,4% mediano) | [data-science/README.md](../../data-science/README.md) | "A qualidade dos dados pesava mais do que a escolha do modelo." |
| 4 | Picking com Algoritmo Genético + Colônia de Formigas (experimento fatorial) | [IA/otimizacao-picking-aco/README.md](../../IA/otimizacao-picking-aco/README.md) | "Implementei duas meta-heurísticas… Uma delas foi praticamente inútil." |

## Robótica e embarcados (seção compacta)

- [comunication_serial](../../comunication_serial/README.md) — ponte serial ESP32 ↔ ROS 2 com ACK/NACK, exactly-once, watchdog de hardware, zero alocação dinâmica.
- [opennav_following](../../opennav_following/README.md) — backport do servidor de seguimento do Nav2 para ROS 2 Jazzy, instalado compilando o código-fonte. Não está na distro: o pedido de release ([ros/rosdistro#52776](https://github.com/ros/rosdistro/pull/52776)) foi fechado pela liderança do Nav2, que reserva o prefixo `opennav_*` para o próprio projeto.
- Melhorias no Route Editor do Nav2 (fork de navigation2). Se houver PR upstream, linkar o PR.

## Em segundo plano ou fora

- [Bicicletas de Seul](../../PUC/14-Técnicas%20de%20machine%20learning/README.md) — link em "Outros projetos" (exercício de disciplina, dataset muito usado).
- JARBAS (TCC 2018, MLP de comandos de voz numa Orange Pi) — na trajetória, não em destaque; README tem seções "em construção".
- Fora: Power BI, certificados Curso em Vídeo/Udemy, PHP, Java, HTML, CHOPP, Electrolux, Velsis (arquivos de empresa).

## Experiência e formação

- Experiência: só 2022 em diante — 33Robotics (desenvolvedor de robótica sênior desde ago/2025; na empresa desde mai/2024) e Velsis (desenvolvedor de hardware e técnico eletrônico, 2022–2024). O que veio antes cabe em uma linha.
- Formação: Engenharia Elétrica (Universidade Positivo, 2018); pós em IA e Robótica (Faculdade Líbano, 2024, nota 9,8, TCC: revisão sobre RL, imitation learning e sim-to-real em humanoides); Tecnologia em IA Aplicada (PUCPR, 2024–2026).

## Lacuna a cobrir depois

Projeto de ML aplicado a percepção rodando num robô. Sugestão: detector de pessoas (PyTorch/YOLO) alimentando o opennav_following, medindo precisão e latência no hardware. Bate com o interesse declarado no LinkedIn (visão computacional e percepção robótica).

## Ajustes fora do site (recomendados)

1. Copiar os 3–4 projetos de destaque para repositórios próprios com nomes descritivos e fixá-los no perfil do GitHub (hoje nenhum está fixado).
2. Título do LinkedIn: trocar "Engenheiro de Robótica | Machine Learning | Hardware | Firmware" por algo alinhado ao portfólio, ex.: "Machine Learning & Robótica | Avaliação de modelos · Percepção · Sistemas embarcados".
