# Ideias — agentes e skills especializadas para produção de arte

**Status:** ideia para depois dos protótipos; não implementar ainda.

## Princípio

Primeiro validar técnicas e fluxos com o agente. Só depois transformar procedimentos repetíveis em skills. Uma skill deve codificar um processo comprovado, não uma hipótese ou tutorial ainda não testado.

## Possível organização

### Agente Blender

- **Skill: Rochas e penhascos estilizados** — Geometry Nodes, variações por seed, planos de luz/sombra, materiais, exportação e LOD.
- **Skill: Materiais e texturas estilizadas** — Shader Editor, Noise/Voronoi em escala ampla, Color Ramp, UVs, projeção triplanar, bake e exportação para Unity.
- **Skill: Vegetação e props naturais** — modelos simples, variações, instâncias, pivôs, escala e exportação.
- **Skill: Preparação de assets para game engine** — aplicar transforms, UVs, nomes, escala, origem/pivô, formatos e validação.

### Agente Unity

- **Skill: Terreno e mistura de materiais** — identificar Terrain ou mesh, Terrain Layers, Shader Graph, vertex colors e máscaras.
- **Skill: Água e cachoeiras** — shader de rio, scroll, espuma, ripple, meshes e VFX.
- **Skill: Distribuição de vegetação e rochas** — regras de posicionamento, clusters, exclusões, instancing e densidade.
- **Skill: Otimização visual mobile** — texturas, materiais, transparências, overdraw, LOD, profiling e testes em build.

## O que cada skill deve conter

1. Quando usar e quando não usar.
2. Pré-requisitos e versões compatíveis.
3. Ferramentas MCP esperadas e como verificar disponibilidade.
4. Procedimento passo a passo.
5. Parâmetros ajustáveis e valores iniciais testados.
6. Exemplo de entrada e resultado aprovado.
7. Checklist visual e técnico.
8. Erros conhecidos e recuperação segura.
9. Custos/limites de provedores externos, se houver.
10. Referências e data da última validação.

## Critério para promover uma técnica a skill

- Foi executada com sucesso em um projeto de teste.
- O resultado foi aprovado visualmente na câmera de destino.
- Foi verificada a compatibilidade com o pipeline e o alvo mobile.
- O procedimento pode ser repetido sem intervenção excessiva.
- Há instruções para evitar alterações destrutivas.

## Regra de economia de contexto/tokens

Manter skills pequenas e específicas. O agente deve carregar somente a skill relacionada à tarefa atual, em vez de reler um manual inteiro. Guardar detalhes técnicos e exemplos na skill; manter no prompt principal apenas objetivo, restrições e critérios de aprovação.
