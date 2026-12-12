# Guia de produção de arte com IA — Blender, Unity e MCP

**Escopo:** Produção genérica de arte estilizada para jogos  
**Status:** documento de trabalho; recomendações para validar em um projeto de teste  
**Objetivo:** ampliar as possibilidades do agente usando os MCPs de Blender e Unity já conectados, melhorar a qualidade e consistência dos materiais e evitar compras, instalações ou geração desnecessárias.

---

## 0. Contexto visual e objetivo

Uma direção visual estilizada, colorida e com aparência artesanal pode combinar vales verdes, rios, campos, árvores, rochas e construções. Câmeras isométricas e dispositivos mobile são contextos comuns para avaliar legibilidade e desempenho.

A direção desejada para terreno e montanhas é **estilizada e pintada, sem realismo fotográfico**. A proposta é combinar:

- Grama verde com variações suaves de cor e detalhes discretos.
- Rocha cinza/marrom, com planos de luz e sombra legíveis à distância.
- Terra marrom em caminhos, barrancos e transições.
- Musgo em manchas controladas, sobretudo em áreas úmidas e sombreadas.
- Vegetação distribuída de forma orgânica, sem cobrir toda a leitura das encostas.

A preferência inicial para as montanhas é uma base verde com rochas acinzentadas e marrons, usando pequenos detalhes quentes/ocres em algumas formações. Evitar que o vale pareça um deserto ou que as montanhas virem uma parede uniforme.

### Referências visuais incluídas

- `images/vale-rochas-avermelhadas.png`: alternativa com rochas quentes/avermelhadas.
- `images/vale-verde-rochas-cinzas.png`: alternativa mais verde, com floresta, rio e rochas cinza/marrons, para explorar abundância de vegetação e sensação de vida.

São imagens conceituais geradas para explorar a direção artística, não modelos finais nem especificações rígidas. As imagens ficam na subpasta `images/`, usando caminhos relativos para manter os links válidos ao baixar a pasta inteira.

---

## 1. Princípio geral: não comprar nem gerar tudo antes de auditar

Antes de instalar pacotes, gerar materiais ou alterar cenas:

1. Identificar exatamente quais MCPs estão conectados, suas versões e ferramentas expostas.
2. Inspecionar os grupos/ferramentas habilitados no MCP da Unity e os recursos efetivamente disponíveis no MCP do Blender.
3. Verificar a versão da Unity, render pipeline (URP/HDRP/Built-in), versão do Blender, plataforma-alvo e materiais já existentes.
4. Inspecionar a implementação no ambiente selecionado: Terrain ou meshes, shaders, Terrain Layers, materiais, texturas, água e assets.
5. Comparar o que já existe com as alternativas documentadas aqui.
6. Só então propor um teste pequeno, com backup e sem substituir assets existentes.

**Não assumir** que o MCP conectado é CoplayDev ou que a lista pública de ferramentas corresponde à instalação local. O agente deve confirmar isso no ambiente.

---

## 2. Estratégia recomendada para materiais

Não adotar nem “tudo chapado” nem “tudo com textura”. Usar um sistema híbrido e estilizado:

- Cor base e variações amplas para preservar a leitura do cenário à distância.
- Textura pintada ou procedural sutil para quebrar superfícies grandes e repetição.
- Máscaras por altura, inclinação, posição, umidade ou proximidade do rio para controlar onde aparecem grama, rocha, terra e musgo.
- Detalhes geométricos (pedras, tufos, arbustos) apenas onde acrescentarem silhueta e profundidade.

### Cuidado com a escala

Como a câmera é isométrica e o jogador vê o cenário de longe, microdetalhes de textura podem virar ruído visual ou cintilação. Priorizar formas grandes, variação de valor/cor e silhuetas claras. Testar na câmera de destino em uma cena isolada, não apenas em close-up no Blender.

### Biblioteca reutilizável de materiais

Criar uma biblioteca reutilizável e documentada, por exemplo:

- `MAT_Terrain_Grass_Base`
- `MAT_Terrain_Rock_GrayBrown`
- `MAT_Terrain_Dirt`
- `MAT_Terrain_Moss`
- `MAT_Rock_Cliff_Layered`
- `MAT_Water_River`
- `MAT_Waterfall`

Cada material deve ter: imagem de prévia, paleta, parâmetros expostos, resolução/formatos, shader usado, custo aproximado e exemplos de uso. Guardar uma versão-mestre e gerar variações por parâmetros, em vez de criar materiais quase iguais do zero.

---

## 3. Tarefas: o que pedir à IA para criar

### 3.1 Rocha, penhasco e montanha

**Objetivo:** rochas estilizadas com planos largos, leitura clara e pouca informação fina.

Opções de produção:

1. **Blender + Geometry Nodes:** gerar variações de blocos rochosos, afloramentos, pedregulhos e paredões em camadas. Expor parâmetros como largura, altura, irregularidade, número de camadas, inclinação e seed.
2. **Blender Shader Editor:** criar material com paleta limitada (cinza, marrom, ocre), ruído em escala grande, variação por posição/normal e manchas discretas de musgo.
3. **Vertex colors:** pintar ou calcular cores por vértice para evitar dependência de mapas de alta resolução em objetos simples.
4. **Unity:** usar materiais compartilhados e instancing quando possível; variar cor/escala por instância com limites artísticos.

**Não fazer:** rocha fotográfica com poros e ruído fino; padrões repetidos óbvios; excesso de musgo; geometria muito densa para objetos distantes.

**Tutorial/referência:**
- Blender Geometry Nodes Manual: https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/
- Blender Nodes overview: https://docs.blender.org/manual/en/4.4/interface/controls/nodes/introduction.html
- Para vídeos, pesquisar por “Blender stylized low poly rocks Geometry Nodes” e selecionar tutoriais que mostrem o grafo e a exportação para game engine. Usar o prompt NotebookLM da seção 9 para extrair o procedimento.

### 3.2 Grama, tufos e vegetação baixa

**Objetivo:** terreno verde com pequenas variações, sem precisar modelar milhões de lâminas.

Opções:
- Usar uma textura pintada tileável ou uma base de cor com ruído de baixa frequência.
- Criar tufos individuais de grama como meshes simples para pontos focais e bordas de caminhos.
- Distribuir instâncias com regras de densidade, inclinação, altura, distância de caminhos e proximidade de água.
- Para mobile, limitar densidade, distância de desenho e variedade de materiais; preferir instancing e LOD quando aplicável.

**Teste recomendado:** comparar três versões na câmera de destino: cor + ruído sutil; textura tileável; textura + tufos mesh. Escolher pela leitura à distância e desempenho.

### 3.3 Terra, trilhas e barrancos

**Objetivo:** diferenciar caminhos e solo exposto sem criar manchas muito contrastantes.

- Material tileável pintado, com variação de escala e rotação quando viável.
- Mistura suave com grama nas bordas, usando máscara ou shader.
- Marcas maiores e pouco frequentes; evitar ruído fino.
- Criar variantes seca/úmida apenas se forem visualmente úteis no mapa.

### 3.4 Musgo e superfícies úmidas

**Objetivo:** integrar rochas e vegetação, principalmente perto do rio e em áreas sombreadas.

- Criar musgo como máscara/overlay controlado, não como textura dominante.
- Aplicar por orientação, posição, proximidade de água ou pintura manual.
- Usar verdes ligeiramente diferentes da grama para separar os materiais sem exagerar na saturação.
- Em rochas, misturar manchas irregulares grandes; não cobrir todos os planos.

### 3.5 Materiais e texturas estilizadas no Blender

**Terminologia importante:** no Blender, o fluxo moderno para materiais de superfície é principalmente o **Shader Editor / Shader Nodes**. O antigo Texture Node Editor é uma funcionalidade legada para usos específicos; não confundir com criar materiais procedurais no Shader Editor.

Técnicas úteis:
- Noise Texture e Voronoi em escalas grandes para variação de cor.
- Color Ramp para limitar a paleta e criar bandas de cor controladas.
- Geometry/Position/Normal para variar por altura, orientação e forma.
- UVs ou projeção triplanar para reduzir problemas de costura em rochas.
- Bake para gerar mapas finais quando o material procedural precisar ser levado à Unity.
- Vertex colors quando a resolução do mesh e o estilo permitirem.

Manual: https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/  
Manual sobre Image Texture em Geometry Nodes: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/texture/image.html

**Nota:** o manual explica recursos e nós; não é um tutorial pronto de “material de rocha estilizada”. A IA deve montar um protótipo simples e validar o resultado em render e em uma game engine.

### 3.6 Terreno e mistura de materiais na Unity

Primeiro identificar se o terreno é um objeto `Terrain` nativo ou uma malha personalizada. As técnicas não são idênticas.

Para Unity 6.3 / Unity 6000.3, a documentação descreve Terrain Lit Shader Graph para URP/HDRP e o nó Terrain Texture, que permite acessar texturas, máscaras e propriedades das Terrain Layers.

Documentação oficial: https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-shader-graph

Possibilidades citadas pela documentação:
- Quebrar repetição de texturas.
- Detail mapping.
- Transição entre terreno próximo e material distante.
- Parallax.
- Auto materials.
- Projeção triplanar.

Não assumir que a versão instalada do projeto é 6.3. Confirmar a versão real antes de usar esse recurso. Se o terreno for mesh, avaliar vertex colors e shader próprio em vez de forçar o Terrain Lit Shader Graph.

### 3.7 Água, rio, espuma e cachoeira

A água deve ser testada separadamente do terreno. Para o rio, priorizar cor rasa/funda, movimento de UVs, distorção sutil, reflexos controlados e espuma localizada em margens/obstáculos.

Para cachoeira, separar visualmente:
- malha/superfície vertical;
- shader com movimento vertical;
- máscara de erosão/variação;
- espuma e respingos como VFX ou meshes simples;
- poça e ondulações na base.

Vídeo útil, recente e com etapas descritas: **Unity VFX Graph — Waterfall Effect Tutorial**, Gabriel Aguiar, 27/05/2026. A descrição lista o fluxo: mesh da cachoeira no Blender, VFX Graph, shader da cachoeira, ondulações, mesh e textura de ripple, scroll shader, distorção, dissolve e espuma.
- https://www.youtube.com/watch?v=uFcTWm40fCA

Vídeo mais antigo e mais simples: **Unity Shader Graph — Waterfall Effect Tutorial**, Gabriel Aguiar, 07/11/2019. Usa um shader para a queda e outro para ondulações; é útil como introdução conceitual, mas confirmar compatibilidade com a versão atual da Unity.
- https://www.youtube.com/watch?v=yJ0NRr-DdYU

### 3.8 Distribuição procedural de árvores, pedras e arbustos

- Usar regras para evitar árvores em caminhos, água, áreas de construção e encostas muito íngremes.
- Variar rotação, escala e espécie dentro de faixas pequenas e art-directed.
- Criar grupos naturais (clusters), bordas de floresta e clareiras; evitar distribuição uniforme aleatória.
- Priorizar instâncias e ferramentas de pintura/distribuição nativas ou customizadas em uma game engine.
- Usar assets prontos como base e criar variações próprias apenas quando a diferença visual justificar.

### 3.9 Geração de imagens e modelos por IA

O MCP da Unity pode, dependendo da versão e dos provedores configurados, expor ferramentas para gerar imagens/texturas e modelos 3D. Verificar:
- quais provedores e modelos estão disponíveis;
- se exigem API key/créditos;
- custo por geração;
- se aceita imagem de referência;
- se importa automaticamente em um projeto de teste;
- licença e uso comercial dos resultados conforme provedor.

Não usar geração de imagem como substituto automático de um material tileável. Uma imagem bonita pode ter iluminação embutida, perspectiva, sombras ou bordas que não repetem corretamente. Pedir explicitamente textura ortográfica, sem iluminação direcional, tileável/seamless, escala consistente e mapa separado quando necessário.

---

## 4. Auditoria dos MCPs já conectados

### 4.1 MCP for Unity — se for CoplayDev

A documentação pública do CoplayDev organiza ferramentas em grupos. A documentação consultada informa que somente `core` fica habilitado por padrão; outros grupos podem ser ativados sob demanda. A lista e os nomes mudam entre versões, então confirmar em um projeto de teste.

Referências:
- Catálogo de ferramentas: https://coplaydev.github.io/unity-mcp/reference/tools
- Grupos de ferramentas: https://github.com/CoplayDev/unity-mcp/blob/beta/website/docs/guides/tool-groups.md
- Releases: https://coplaydev.github.io/unity-mcp/releases

Grupos que merecem auditoria para este trabalho:

| Grupo | Relevância | O que procurar |
|---|---|---|
| `core` | Alta | `manage_material`, `manage_asset`, `manage_graphics`, `manage_editor`, `batch_execute` |
| `vfx` | Muito alta | `manage_shader`, `manage_texture`, `manage_vfx` |
| `asset_gen` | Alta | `generate_image`, `generate_model`, `import_model_file`, `blender_bridge` |
| `probuilder` | Média | modelagem de meshes no Editor; requer pacote ProBuilder |
| `profiling` | Alta para validação | profiler, contadores, memória e Frame Debugger |
| `docs` | Média | consulta/reflexão da API da Unity, se disponível na versão instalada |

A documentação do MCP descreve:
- `manage_texture`: geração procedural de texturas para Unity.
- `manage_shader`: gerenciamento de shaders.
- `generate_image`: geração de imagens com provedores como fal.ai/OpenRouter, com importação como textura/sprite; requer configuração de provedor/chave quando aplicável.
- `generate_model`: geração/importação de modelos 3D via provedores suportados.
- `blender_bridge`: ponte para uma instância Blender conectada ao addon compatível.
- `batch_execute`: executar várias operações MCP em lote, útil para reduzir idas e voltas.

Importante: isso é o que a documentação pública descreve, não uma confirmação de que tudo está habilitado ou configurado no ambiente atual.

### 4.2 Blender MCP

A página oficial do Blender apresenta um MCP leve que fornece interface em linguagem natural para a API Python do Blender e consulta de documentação. A integração requer Blender 5.1+ segundo a página consultada, além de addon, servidor MCP e cliente LLM. O servidor conversa com o addon no Blender.

Referências:
- Página oficial: https://www.blender.org/lab/mcp-server/
- Repositório oficial: https://projects.blender.org/lab/blender_mcp
- README: https://projects.blender.org/lab/blender_mcp/src/branch/main/readme.md

**Aviso de segurança do projeto:** o servidor executa código gerado pelo LLM dentro do Blender sem proteções contra remoção ou envio de dados. Trabalhar com backups, cópias do projeto e sem arquivos sensíveis acessíveis. Não executar ações destrutivas sem confirmação.

### 4.3 Auditoria prática que o agente deve executar

Sem alterar arquivos ou cenas, produzir um relatório com:

1. Nome e versão exatos do MCP de Unity e do Blender.
2. Versão da Unity, Blender e render pipeline do projeto.
3. Lista de ferramentas MCP disponíveis na sessão.
4. Grupos de ferramentas desabilitados que seriam úteis para arte/terreno.
5. Provedores de geração de imagem/modelo configurados e se geram custos.
6. Se `manage_texture`, `manage_shader`, `generate_image`, `generate_model` e `blender_bridge` estão realmente disponíveis.
7. Quais recursos do Blender MCP podem criar objetos, materiais, Geometry Nodes, renderizações e exportações.
8. Quais tarefas podem ser resolvidas nativamente, sem instalar mais nada.
9. Quais limitações e riscos existem.
10. Recomendações ordenadas por impacto, custo e esforço.

Não habilitar grupos, instalar pacotes ou modificar projeto sem apresentar primeiro o plano. Se o usuário autorizar, habilitar somente os grupos necessários para a tarefa em andamento, evitando expor todas as ferramentas ao modelo de uma vez.

---

## 5. Pacotes de assets da pesquisa anterior

A pesquisa anterior sugeriu os pacotes abaixo. Eles devem ser tratados como opções para teste, não como decisões definitivas.

### Quaternius — Stylized Nature MegaKit

- Página: https://quaternius.com/packs/stylizednaturemegakit
- Página oficial descreve 116 modelos: 40 árvores, 35 plantas/flores, 27 rochas e outros elementos.
- Modelos texturizados; folhas de árvores com sete variedades.
- A versão Source inclui shaders e projetos implementados em Unity URP, Unreal e Godot, além de arquivos-fonte Blender.
- A página declara CC0 e uso pessoal, educacional e comercial.
- Parte do kit é gratuita; verificar exatamente o conteúdo da versão escolhida.

**Opinião:** primeira opção para experimentar como biblioteca de props. Comparar a aparência dos modelos com o direção visual escolhida antes de integrar em massa.

### Kenney — Nature Kit

- Página: https://kenney.nl/assets/nature-kit
- CC0 conforme a página do autor.
- Biblioteca low-poly de natureza, útil para preencher e prototipar.

**Opinião:** complemento possível ao Quaternius. Não misturar sem avaliar proporções, paleta, nível de detalhe e estilo de iluminação.

### Watercolor Terrain Textures — Voxel Core Lab

- Página: https://voxelcorelab.itch.io/watercolor-terrain-textures
- Pesquisa anterior identificou 16 PNGs 1024×1024, tileáveis, com grama, pedra, terra e água; CC0 indicado na página consultada.

**Opinião:** candidato a teste para texturas pintadas, não necessariamente base final. Avaliar repetição, escala e leitura na câmera de destino.

### Regra de compra

Não comprar pacotes agora. Fazer primeiro uma cena de teste com os assets gratuitos e materiais próprios. Comprar apenas se um pacote resolver uma lacuna concreta e economizar tempo real. Conferir licença, versão, render pipeline, formatos e conteúdo antes de baixar.

---

## 6. Otimização para mobile

- Avaliar o resultado na resolução e câmera de gameplay.
- Evitar texturas enormes sem necessidade; testar 512/1024 conforme tamanho aparente e distância.
- Evitar muitos materiais únicos e excesso de variantes.
- Reutilizar materiais e meshes; usar instancing quando adequado.
- Usar LOD ou versões simplificadas para objetos distantes quando necessário.
- Controlar densidade de vegetação, transparências, partículas e overdraw.
- Medir com Unity Profiler e Frame Debugger; não presumir que um shader é leve só porque tem poucos nós.
- Testar em dispositivo real ou build representativa, não apenas no Editor.

---

## 7. Fluxo de trabalho recomendado para agente

Para cada asset ou material novo:

1. **Inspecionar:** localizar os assets e materiais atuais e identificar o que já pode ser reutilizado.
2. **Definir brief visual:** finalidade, escala na câmera, paleta, estilo, formato, resolução e restrições mobile.
3. **Escolher a ferramenta:** Unity nativa, Blender procedural, pacote pronto ou geração por IA. Justificar a escolha.
4. **Criar protótipo isolado:** cena/coleção/material de teste, sem substituir produção.
5. **Renderizar e comparar:** usar a câmera de destino e as referências visuais.
6. **Ajustar parâmetros:** alterar poucas variáveis por iteração; evitar refazer tudo.
7. **Validar:** UVs, tiling, normal/tangentes, escala, shader, import settings e desempenho.
8. **Integrar:** somente após aprovação; manter nomes consistentes e documentar dependências.
9. **Registrar:** salvar material mestre, parâmetros, preview, fonte/licença e instruções de uso.

### Economia de tokens e chamadas

- Pedir primeiro inventário e diagnóstico, não uma execução grande.
- Consultar ferramentas MCP por grupo e habilitar somente o grupo necessário.
- Usar `batch_execute` quando várias ações independentes forem seguras e a ferramenta estiver disponível.
- Criar um material mestre com parâmetros expostos e gerar variações por parâmetros.
- Reutilizar Geometry Nodes e node groups como templates.
- Pedir ao agente que retorne um resumo curto de decisões e caminhos de assets, em vez de repetir código e logs completos.
- Não solicitar screenshots/renderizações a cada microalteração; agrupar mudanças e renderizar em checkpoints.
- Manter um arquivo de referência com paleta, nomes, parâmetros e decisões aprovadas.
- Não mandar o modelo reler o manual inteiro em cada tarefa: consultar apenas a seção pertinente.

---

## 8. Tutoriais e documentação: resumo prévio

Esta seção resume o que as fontes efetivamente indicam. Não substitui assistir aos vídeos nem garante que todos os passos sejam idênticos na versão do projeto.

### A. Geometry Nodes — Blender

**Fonte:** Manual oficial Blender 5.3  
https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/

O manual apresenta Geometry Nodes como um sistema procedural por nós, com categorias para geometria, curvas, instâncias, malhas, volumes, atributos, texturas e utilitários. Isso é útil para criar geradores parametrizados de rochas, conjuntos de pedras, variações de terreno e distribuição de elementos.

**Aplicação prática sugerida:** pedir ao agente um node group de rocha com parâmetros explícitos (dimensões, irregularidade, número de planos/camadas, seed e intensidade de bevel), criar 5–10 variações e avaliar a silhueta na câmera isométrica.

### B. Materiais procedurais — Blender

**Fonte:** Manual oficial sobre nós e materiais  
https://docs.blender.org/manual/en/4.4/interface/controls/nodes/introduction.html

A documentação distingue Geometry Nodes (modelagem procedural), Shader Nodes (materiais), Compositor Nodes (composição) e Texture Nodes. O manual atual observa que o antigo Texture Node Editor é legado para muitos usos de texturização; materiais de superfície devem ser construídos no Shader Editor.

**Aplicação prática sugerida:** criar material estilizado com paleta limitada, Noise/Voronoi em escala grande, Color Ramp, variação por posição/normal e opção de musgo. Depois fazer bake para mapas convencionais ou exportar o material de forma compatível com a Unity.

### C. Cachoeira — Unity, Blender e Krita

**Vídeo:** Gabriel Aguiar, 27/05/2026  
https://www.youtube.com/watch?v=uFcTWm40fCA

A descrição e capítulos mostram um fluxo de produção completo: mesh da queda no Blender; VFX Graph; shader da cachoeira; mesh de ondulações; textura de ripple e gradiente no Krita; shaders com scroll, distorção e dissolve; espuma e composição final.

**O que extrair no NotebookLM:** quais elementos são meshes, quais são VFX, quais são texturas; como a queda recebe movimento; como as ondulações são construídas; como espuma e erosão entram no shader; quais partes podem ser simplificadas para mobile.

### D. Cachoeira — introdução Shader Graph

**Vídeo:** Gabriel Aguiar, 07/11/2019  
https://www.youtube.com/watch?v=yJ0NRr-DdYU

A descrição indica dois shaders: um para a cachoeira e outro para as ondulações, com meshes simples e textura para ripple. É um tutorial antigo; usar para entender o princípio, não copiar configurações sem validar na Unity atual.

### E. Terrain Shader Graph — Unity

**Documentação oficial Unity 6.3 / 6000.3:**  
https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-shader-graph

A Unity documenta a criação de um Terrain Lit Shader Graph para URP/HDRP, atribuição do material ao Terrain e possibilidades como quebrar repetição, detail mapping, blending com material distante, parallax, auto materials e triplanar. Confirmar que o projeto está em uma versão compatível e usa o Terrain nativo.

---

## 9. Prompt reutilizável para NotebookLM — extrair tutorial técnico de vídeos

Usar depois de adicionar um ou mais vídeos públicos do YouTube como fontes no NotebookLM. O NotebookLM pode usar vídeos públicos do YouTube como fontes e relacionar respostas a trechos/transcrições, mas a disponibilidade depende de o vídeo ter conteúdo/transcrição acessível.

### Prompt

> Analise exclusivamente as fontes de vídeo adicionadas a este notebook e produza um tutorial técnico prático para execução por uma IA que controla Blender e/ou Unity via MCP.
>
> **Objetivo:** extrair o conhecimento técnico útil e convertê-lo em instruções de implementação. Não faça uma resenha do vídeo.
>
> **Regras:**
> 1. Ignore saudações, apresentação do canal, autopromoção, pedidos de like/inscrição, patrocínios, conversas paralelas, piadas, repetições e comentários que não ajudem a executar a técnica.
> 2. Não invente etapas que não aparecem nas fontes. Se algo estiver implícito ou não explicado, marque como “não detalhado no vídeo”.
> 3. Preserve nomes de ferramentas, nodes, parâmetros, menus e termos técnicos usados pelo autor. Quando houver diferença entre versões, registre a versão mencionada ou diga que não foi informada.
> 4. Organize o conteúdo por etapas na ordem de execução. Inclua timestamps sempre que puder identificar o trecho correspondente.
> 5. Separe o que é feito no Blender, na Unity, em outro programa e fora do software (por exemplo, edição de textura).
> 6. Explique o propósito de cada etapa e o resultado esperado, não apenas liste cliques.
> 7. Se várias fontes cobrirem o mesmo assunto, compare-as e identifique convergências e diferenças. Não misture procedimentos incompatíveis sem avisar.
> 8. Não assuma que o projeto usa a mesma versão do vídeo. Liste o que precisa ser verificado antes de reproduzir o tutorial.
> 9. Identifique pontos de atenção para jogo mobile: geometria, resolução, overdraw, número de materiais, transparência, custo de shader e alternativas simplificadas — somente quando as fontes sustentarem isso; caso contrário, apresente como recomendação adicional claramente identificada.
>
> **Formato de saída obrigatório:**
> - Título e resultado que será produzido.
> - Ferramentas e versões identificadas.
> - Pré-requisitos e assets necessários.
> - Conceito técnico resumido.
> - Procedimento numerado, com timestamps e parâmetros visíveis.
> - Nodes, shaders, materiais, meshes ou componentes criados.
> - Como exportar/importar e integrar em um projeto de teste.
> - Erros comuns e limitações mencionadas.
> - O que não foi explicado e precisa de pesquisa adicional.
> - Checklist final para validar o resultado.
> - Fontes e timestamps que sustentam cada etapa.
>
> No final, gere uma seção curta chamada **“Instruções para agente via MCP”**, convertendo o tutorial em uma sequência de tarefas que agente pode executar no Blender/Unity. Antes de executar, agente deve inspecionar o projeto e confirmar versões, ferramentas MCP e estrutura existente. Não autorize alterações destrutivas nem substituição de assets sem aprovação.

### Sugestão de organização dos notebooks

Criar notebooks separados por assunto, em vez de um notebook gigantesco:
- Blender — rochas, cliffs e Geometry Nodes.
- Blender — materiais e texturas estilizadas.
- Unity — Terrain e Shader Graph.
- Unity — água, cachoeira e VFX.
- Unity/Blender — vegetação e distribuição procedural.

---

## 10. Prompt de auditoria e adoção para um agente

Este prompt deve ser enviado junto com este Markdown. O objetivo é fazer um agente estudar o guia e auditar o ambiente selecionado antes de implementar qualquer coisa.

> Leia o documento `GUIA-IA-BLENDER-UNITY-MATERIAIS.md` inteiro como referência de direção artística, técnicas e pesquisa. Considere também as imagens conceituais anexas.
>
> **Contexto importante:** há MCPs para Blender e Unity disponíveis no ambiente. Não comece instalando ferramentas ou comprando pacotes. Primeiro identifique o que está disponível e o que ainda não está sendo usado.
>
> **Fase 1 — Auditoria sem alterações**
> 1. Identifique o MCP e a versão exata de cada integração conectada.
> 2. Liste as ferramentas realmente disponíveis na sua sessão para Blender e Unity. Não presuma que a documentação pública corresponde à instalação local.
> 3. Na Unity, verifique os grupos de ferramentas habilitados e quais grupos úteis estão desativados. Dê atenção a ferramentas de texturas procedurais, shaders, geração de imagens/modelos, importação de assets, Blender Bridge e profiling, caso existam.
> 4. No Blender, identifique as operações que consegue realizar por MCP: criar/editar meshes, Geometry Nodes, materiais no Shader Editor, UVs, bake, renderização, exportação e inspeção de cena. Diferencie o que está confirmado do que não está disponível.
> 5. Inspecione a versão da Unity, render pipeline, versão do Blender e estrutura do projeto de teste selecionado.
> 6. Localize e analise os materiais, texturas, shaders e assets de terreno/água disponíveis em um projeto selecionado. Identifique nomes, resoluções, formatos, shaders e dependências relevantes.
> 7. Identifique se o terreno é Unity Terrain ou mesh, e como são feitas as transições entre grama, terra e rocha.
> 8. Verifique se há provedores de geração por IA configurados e se há custos/créditos associados. Não faça chamadas de geração durante a auditoria.
>
> **Fase 2 — Diagnóstico e oportunidades**
> 1. Compare o fluxo atual com as técnicas do guia.
> 2. Liste recursos MCP que já temos, mas não estamos usando.
> 3. Liste melhorias possíveis sem instalar nada.
> 4. Liste pacotes gratuitos ou pagos de baixo custo somente se resolverem uma lacuna específica. Não recomende compras genéricas.
> 5. Compare, para cada tipo de material, quando vale usar: pacote pronto, material procedural no Blender, textura gerada por IA, textura procedural na Unity ou shader/material nativo.
> 6. Considere a direção visual estilizada e a câmera isométrica. Evite materiais fotográficos ou detalhados demais.
> 7. Considere desempenho mobile desde o início.
>
> **Fase 3 — Plano de experimento**
> Proponha um teste pequeno e isolado para comparar:
> - A: material atual.
> - B: material estilizado procedural/híbrido.
> - C: textura de pacote gratuito, se houver uma candidata adequada.
>
> O teste deve usar uma pequena área de terreno ou um conjunto de rochas, com a câmera de destino em uma cena isolada. Compare aparência, tiling, legibilidade à distância, custo e facilidade de manutenção.
>
> **Restrições:**
> - Não altere cenas, materiais ou assets de produção nesta primeira resposta.
> - Não instale pacotes, habilite grupos, gere imagens/modelos ou consuma créditos sem me apresentar antes o plano e pedir autorização.
> - Não substitua assets existentes.
> - Faça backup antes de qualquer experimento autorizado.
> - Não invente ferramentas ou capacidades MCP. Se não conseguir verificar, marque como “não confirmado”.
> - Não concorde automaticamente com o guia: critique e proponha alternativas quando houver motivo técnico.
>
> **Entrega da auditoria:** um relatório objetivo com (1) ambiente e versões, (2) ferramentas MCP disponíveis, (3) recursos ainda não explorados, (4) diagnóstico dos materiais do projeto de teste, (5) oportunidades por categoria, (6) riscos/custos, (7) experimento recomendado e (8) decisões que precisam da minha aprovação.
>
> Depois da auditoria, aguarde aprovação antes de executar mudanças.

---

## 11. Fontes e links principais

### Documentação oficial
- Blender MCP: https://www.blender.org/lab/mcp-server/
- Repositório Blender MCP: https://projects.blender.org/lab/blender_mcp
- Blender Geometry Nodes Manual: https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/
- Blender Nodes overview: https://docs.blender.org/manual/en/4.4/interface/controls/nodes/introduction.html
- Unity MCP tool reference: https://coplaydev.github.io/unity-mcp/reference/tools
- Unity MCP tool groups: https://github.com/CoplayDev/unity-mcp/blob/beta/website/docs/guides/tool-groups.md
- Unity MCP releases: https://coplaydev.github.io/unity-mcp/releases
- Unity Terrain Shader Graph: https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-shader-graph
- NotebookLM — suporte a YouTube como fonte: https://blog.google/innovation-and-ai/products/notebooklm-audio-video-sources/

### Vídeos
- Gabriel Aguiar — Unity VFX Graph Waterfall (2026): https://www.youtube.com/watch?v=uFcTWm40fCA
- Gabriel Aguiar — Unity Shader Graph Waterfall (2019): https://www.youtube.com/watch?v=yJ0NRr-DdYU

### Assets
- Quaternius Stylized Nature MegaKit: https://quaternius.com/packs/stylizednaturemegakit
- Kenney Nature Kit: https://kenney.nl/assets/nature-kit
- Watercolor Terrain Textures: https://voxelcorelab.itch.io/watercolor-terrain-textures

---

## 12. Decisões atuais e pendências

### Direção recomendada
- Priorizar uma linguagem estilizada/pintada, não fotográfica.
- Usar sistema híbrido de cor, material e textura sutil.
- Criar biblioteca de materiais reutilizáveis.
- Aproveitar primeiro os MCPs já conectados.
- Usar pacotes gratuitos como base para props, não como identidade visual obrigatória.
- Testar em uma cena pequena antes de expandir para o mapa.

### Ainda precisa ser confirmado em um projeto de teste
- Qual MCP exato está conectado à Unity e qual versão.
- Quais grupos de ferramentas estão habilitados.
- Qual MCP/addon está conectado ao Blender e sua versão.
- Versão exata da Unity e render pipeline.
- Se o terreno é Terrain nativo ou mesh.
- Quais materiais/texturas estão atualmente aplicados.
- Quais provedores de geração por IA estão configurados e seus custos.
- Qual dos pacotes gratuitos combina melhor com os assets atuais.

**Este documento é uma base de pesquisa e instruções. Não representa autorização para alterar o projeto, instalar ferramentas ou consumir créditos.**


### Imagens de referência (Markdown)

![Vale com rochas avermelhadas](images/vale-rochas-avermelhadas.png)

![Vale verde com rochas cinza e marrons](images/vale-verde-rochas-cinzas.png)
