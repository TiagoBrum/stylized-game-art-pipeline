# Arte — Materiais e pipeline com IA

Esta pasta organiza a pesquisa em etapas. O objetivo é evoluir com agente + MCPs já conectados ao Blender e à Unity, validando primeiro o que existe antes de instalar ferramentas, comprar pacotes ou criar skills permanentes.

## Estrutura

- `Etapa-1-Auditoria-e-Prototipos/`: guia técnico, referências visuais e primeiro trabalho com agente.
- `Etapa-1-Auditoria-e-Prototipos/images/`: imagens conceituais usadas pelo guia. Os links do Markdown são relativos, para continuar funcionando quando a pasta inteira for baixada.
- `Ideias/`: propostas futuras para agentes, sub-skills e biblioteca de conhecimento.
- `Relatorios/`: relatórios de conclusão de cada etapa, seguindo o padrão `RELATORIO-ETAPA-1.md`, `RELATORIO-ETAPA-2.md` etc.

## Como executar o roteiro

1. Baixe a pasta `Arte` inteira, preservando a estrutura de subpastas.
2. Abra a pasta local no ambiente em que o agente consegue acessar os arquivos do projeto.
3. Peça ao agente para ler este `README-ROTEIRO.md` e o guia da etapa atual, e executar somente a etapa indicada como **ATUAL**.
4. No início de cada etapa, o agente deve confirmar o escopo, identificar os arquivos e ferramentas disponíveis e listar qualquer bloqueio. Não deve assumir que uma hipótese ou ferramenta descrita no guia está disponível no ambiente.
5. Ao terminar, o agente deve criar/atualizar o relatório correspondente dentro de `Relatorios/`, sem sobrescrever relatórios de etapas anteriores.
6. Entregue o relatório e, quando necessário, os protótipos/imagens gerados para revisão antes de iniciar a próxima etapa.

**Importante:** a pasta baixada é uma cópia de trabalho. Depois de atualizar localmente, mantenha essa cópia como fonte de continuidade e envie a versão atualizada ao agente nas próximas etapas. Não presuma sincronização automática com a Biblioteca do ChatGPT.

## Etapas sugeridas

### Etapa 1 — Auditoria e protótipos (**ATUAL**)
1. agente audita os MCPs e as ferramentas realmente disponíveis.
2. Inspeciona um projeto de teste: versões Unity/Blender, pipeline, terreno, materiais, texturas e água.
3. Compara o estado atual com as referências e técnicas do guia.
4. Propõe um experimento isolado e barato: material atual vs. material híbrido/procedural vs. eventual textura pronta.
5. Só executa alterações após autorização; valida na câmera isométrica e em desempenho mobile.

**Critério para concluir:** sabemos quais ferramentas existem, qual abordagem visual funciona e temos pelo menos um protótipo aprovado sem comprometer os assets de produção.

### Etapa 2 — Biblioteca visual de arte
1. Definir paleta e parâmetros aprovados para grama, rocha, terra, musgo e água.
2. Criar materiais mestres reutilizáveis, com prévias e parâmetros documentados.
3. Definir padrões de nomes, resoluções, formatos, import settings e organização dos assets.
4. Registrar origem e licença de qualquer pacote externo.

**Critério para concluir:** biblioteca pequena e consistente, pronta para reutilização no cenário de referência e em novas cenas.

### Etapa 3 — Ferramentas e geradores reutilizáveis
1. Transformar procedimentos validados em templates do Blender (node groups, Geometry Nodes, scripts) ou ferramentas Unity.
2. Criar geradores parametrizados para variações de rochas, vegetação, materiais e efeitos quando houver ganho real.
3. Documentar parâmetros, entradas, saídas, limitações e passos de validação.

**Critério para concluir:** os geradores produzem resultados previsíveis e reduzem trabalho repetitivo.

### Etapa 4 — Skills especializadas para agentes
1. Observar tarefas repetidas e identificar procedimentos estáveis.
2. Criar skills somente para técnicas testadas e aprovadas.
3. Separar por domínio: Blender/rochas, Blender/materiais, Blender/vegetação, Unity/terreno, Unity/água e otimização mobile.
4. Incluir exemplos, pré-requisitos, ferramentas MCP esperadas, checklist e critérios de qualidade.
5. Testar cada skill em uma tarefa nova e revisar quando falhar.

**Critério para concluir:** os agentes conseguem repetir procedimentos com qualidade e sem depender de instruções longas a cada conversa.

### Etapa 5 — Expansão para o restante do mundo
1. Aplicar a biblioteca e os geradores em novas cenas de teste.
2. Criar variações regionais sem quebrar a identidade visual.
3. Medir desempenho em builds representativas e ajustar densidade, LOD, materiais e efeitos.
4. Atualizar a documentação com decisões aprovadas e problemas encontrados.

**Critério para concluir:** pipeline estável, reutilizável e adequado ao escopo mobile.

## Requisito obrigatório: relatório ao final de cada etapa

Ao concluir uma etapa, agente deve criar um relatório Markdown em `Relatorios/`, usando exatamente o padrão `RELATORIO-ETAPA-N.md` (por exemplo, `RELATORIO-ETAPA-1.md`). Não avançar para a etapa seguinte sem entregar o relatório e aguardar revisão/autorização.

Cada relatório deve conter:

1. **Resumo executivo:** objetivo, resultado e status (concluída, parcialmente concluída ou bloqueada).
2. **Ambiente auditado:** versões, pipeline, MCPs, servidores, ferramentas e grupos realmente disponíveis; distinguir confirmado de não verificado.
3. **Caminhos investigados:** alternativas consideradas, documentação consultada e por que foram escolhidas ou descartadas.
4. **Experimentos realizados:** passos reproduzíveis, parâmetros, arquivos criados/alterados e localização dos artefatos.
5. **Resultados:** o que funcionou, o que não funcionou, qualidade visual, limitações e desempenho observado (sem inventar medições).
6. **Decisões:** aprovado, rejeitado ou pendente, com justificativa.
7. **Custos e dependências:** pacotes, licenças, créditos de IA, plugins, versões e requisitos adicionais.
8. **Problemas e riscos:** erros, incompatibilidades, riscos e pontos que exigem validação humana.
9. **Recomendações para a próxima etapa:** tarefas concretas, dependências e perguntas em aberto.
10. **Inventário de arquivos:** caminhos relativos dos relatórios, imagens, protótipos, cenas, materiais e scripts gerados.

Use evidências sempre que possível: capturas de tela, comparações antes/depois, logs relevantes e links de documentação. Não declare sucesso apenas porque uma operação MCP retornou sucesso; valide o resultado dentro do Blender/Unity e, quando aplicável, no projeto de teste.

## Como trabalhar entre conversas

- Use a Etapa 1 como fonte principal para a primeira auditoria.
- Traga de volta o relatório, decisões, prints e resultados do agente para revisar antes de avançar.
- Não transforme hipótese em regra: marque como `proposto`, `testando` ou `aprovado`.
- Não criar skills antes de validar o procedimento em projeto de teste.
- Não instalar/comprar/alterar assets de produção sem aprovação explícita.
