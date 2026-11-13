# Prompt de implementação — Relatórios unificados VoyaMetrics

> Documento único de requisitos para o Claude Code. Ler este documento e as instruções do repositório antes de alterar código. Fonte de verdade para uniformizar os relatórios nas apps Analytics, CRM e App SLA.

## Missão

Uniformizar a experiência e a comunicação dos relatórios das três apps VoyaMetrics, preservando dados, análises e funcionalidades existentes. Aplicar um só sistema visual, uma só imagem de marca, um só modelo de filtros e uma única fonte de dados por empresa. O Analytics agrega, em separadores por app, os relatórios realmente disponíveis e autorizados para cada empresa.

O resultado deve ser um produto visualmente coerente sobre um modelo de informação comum, sem forçar métricas ou funcionalidades idênticas quando os produtos têm finalidades diferentes.

## Decisões de produto inegociáveis

### Uma empresa, uma ficha, uma base de dados lógica

Modelo: 1 empresa → 1 ficha de empresa → 1 base de dados partilhada → acesso às apps conforme contratação e permissões. A empresa é criada e gerida uma vez. Não criar ficha por app, cópias de clientes/equipas, bases independentes ou sincronizações paralelas que produzam duplicados.

Os dados chegam pela API do cliente. A VoyaMetrics recolhe os campos necessários, normaliza-os uma vez no modelo partilhado e disponibiliza-os às apps autorizadas. Cada app pode consumir o subconjunto necessário, com acesso controlado, mas aponta para as mesmas entidades canónicas. Contratação altera acesso e navegação, não a identidade da empresa nem a fonte de verdade.

Se a arquitectura actual usar separação física ou lógica diferente, não alterar esquema, migrações ou isolamento sem compreender impactos e propor caminho seguro. Manter a invariável de produto: uma fonte de verdade por empresa.

### Identidades comuns

Empresa, clientes, equipas, utilizadores/operadores, análises e relações entre estas entidades devem ter os mesmos identificadores e nomes em Analytics, CRM e App SLA. Usar IDs canónicos estáveis, não correspondência apenas por texto. Preservar IDs ao navegar, filtrar, abrir detalhe e exportar.

Não fundir, apagar ou renomear duplicados silenciosamente. Se existirem divergências, documentar origem e propor mapeamento seguro; não inventar regras de correspondência.

### Filtros comuns obrigatórios

As três apps usam um só modelo de filtros, com controlos comuns iguais em apresentação, ordem, rótulos, valores, validação, estados vazios, aplicação e limpeza. Confirmar no esquema e código as dimensões existentes. O conjunto-base inclui, quando suportado:

1. período (data inicial e final);
2. granularidade temporal;
3. cliente;
4. equipa;
5. operador/responsável;
6. âmbito global, apenas se permitido pelo papel e contexto.

Cada filtro tem o mesmo significado em todas as apps. Selectores usam listas canónicas. O estado aplicado afecta cartões, gráficos, tabelas, detalhe e exportações.

Mapear cada filtro para cada fonte e relatório. Não apresentar dados como filtrados se a API ou métrica não suportar essa dimensão. Se um filtro não se aplicar, explicar cobertura/limitação ou desactivar a opção de forma consistente. Métricas parcialmente filtradas nunca devem parecer exactas ou comparáveis. Filtros específicos só podem surgir como extensões claramente identificadas no mesmo sistema visual, com fonte, semântica, permissão e impacto na exportação documentados.

### Relatórios no Analytics

O Analytics agrega relatórios existentes e autorizados das apps contratadas, em separadores: Analytics, CRM e App SLA. Mostrar apenas apps activas/contratadas e conteúdo realmente disponível para aquela empresa e papel. Com uma app, manter a experiência completa sem sugerir conteúdo indisponível.

Os separadores indicam origem, não bases de dados ou listas de clientes separadas. Consolidar métricas apenas se definição, unidade, período e denominador forem compatíveis. Não somar métricas diferentes, eventos duplicados ou totais com períodos distintos sem explicar o método.

## Uniformizar versus preservar

Uniformizar: estrutura/hierarquia, navegação e contexto, filtros, cartões/KPIs, tabelas, paginação, estados, acções, tipografia, cores, espaçamento, grelha, iconografia, formatos de datas/números/moeda, imagem comum, responsividade e acessibilidade.

Preservar por app: indicadores, relatórios, análises, dimensões, fórmulas, regras de negócio, detalhe, permissões e exportações existentes. Igualdade visual não significa eliminar conteúdos para que páginas fiquem idênticas.

## Direcção visual aprovada

A instrução mais recente é ambiente claro, com conteúdo adaptado por app e família visual comum. Referências no projecto: Relatorios_Analytics_Claro.png, Relatorios_CRM_Claro.png e Relatorios_App_SLA_Claro.png.

São referências de composição; valores são ilustrativos, não dados reais nem especificação de indicadores. A imagem anterior Relatorios_Voyametrics_Apps.png, em modo escuro, foi ultrapassada pela preferência posterior por ambiente claro.

Reutilizar exactamente o mesmo recurso aprovado de imagem/ilustração de marca nas três apps; não criar uma imagem por app. Inspeccionar logótipo e activos existentes. Se o recurso final não estiver disponível, assinalar a lacuna e usar temporariamente apenas um activo existente apropriado, sem gerar variantes.

Direcção: fundo branco/branco frio; títulos em azul-marinho; turquesa como acção/estado activo; acentos secundários discretos para gráficos; filtros, cartões e tabelas com os mesmos componentes e densidade; contraste confortável; cor nunca como único indicador. Dados e gráficos continuam específicos e reais.

## Estrutura, paginação e exportação

Hierarquia previsível: cabeçalho com empresa/área/título; separadores quando aplicável; barra única de filtros; KPIs; gráficos; tabelas/detalhe; notas de metodologia, período e origem; exportações.

Usar o mesmo padrão de paginação: dimensão da página, página actual/total quando disponível, anterior/seguinte, total de registos e estado sem resultados. Preservar ordenação e filtros ao mudar de página quando suportado. Respeitar limites actuais e não carregar volumes ilimitados no browser. Se o ecrã limitar linhas mas Excel incluir mais, declarar isso com exactidão.

PDF e Excel devem corresponder ao contexto visível: empresa autorizada, período, filtros, app de origem, data de geração e unidades. Aplicar os mesmos critérios de autorização e filtro no servidor. Não afirmar que uma exportação inclui tudo se houver limites.

Usar português de Portugal antes do Acordo Ortográfico de 1990, conforme as instruções do repositório. Harmonizar rótulos sem alterar o significado das métricas.

## Evidência e limites do repositório

O repositório identificado é pfarrimvoyametrics-rgb/voyametricsanelitics. A inspecção confirmou código da Central de Tickets/App SLA, incluindo frontend/src/pages/Relatorios.jsx, APIs/modelos de relatórios, PDF/Excel e mockups. A página actual tem período, granularidade e âmbito (cliente, operador, equipa), KPIs, gráficos, tabelas e exportações; está em tema escuro. Existe mockup claro de App SLA.

Não foi identificado neste repositório o código das apps Analytics e CRM. Esta conclusão limita-se ao repositório consultado; não prova ausência noutros locais. Antes de concluir que estão indisponíveis, procurar projectos locais e repositórios ligados, contratos de API, esquemas e outras fontes. Anotar exactamente o que foi consultado.

Se só estiver acessível App SLA, implementar apenas o que essa fonte suporta e listar lacunas. Não fabricar CRM/Analytics, endpoints, métricas, dados, separadores funcionais ou integrações. Não declarar experiência das três apps concluída se apenas App SLA foi alterada.

## Sequência de trabalho

### Reconhecimento

- Ler CLAUDE.md, README.md, MELHORIAS.md e histórico pertinente.
- Inspeccionar página/componentes, rotas, modelos, serviços PDF/Excel, esquema/migrações e permissões.
- Inventariar métricas, filtros, campos, limites, estados, exportações e cálculos actuais.
- Procurar código e fontes das outras apps; confirmar entidades partilhadas e APIs.
- Criar matriz: fonte → entidade → métrica/definição → filtros suportados → visualização → exportação → papel.
- Comparar o inventário com as referências visuais claras.

Antes de qualquer alteração estrutural, apresentar divergências, modelo de dados real, cobertura dos filtros, componentes a reutilizar, ficheiros prováveis, lacunas e riscos. A implementação de apresentação no repositório existente está autorizada. Alterações a dados, APIs, segurança, multi-tenancy ou migrações devem ser justificadas e seguir as instruções do repositório; nunca simular arquitectura não suportada.

### Implementação incremental

1. Consolidar componentes reutilizáveis para identidade visual, filtros, cartões, tabelas, paginação, estados vazios/erro e exportações segundo os padrões existentes.
2. Aplicar modo claro a App SLA, mantendo indicadores, fórmulas, relatórios, filtros, permissões e exportações actuais.
3. Usar os mesmos componentes e a mesma imagem nas outras apps apenas se código e dados reais estiverem acessíveis.
4. Ligar filtros a IDs canónicos, mantendo empresa e papel autenticados.
5. Mostrar separadores Analytics apenas para conteúdo real e apps contratadas/autorizadas.
6. Não criar duplicados, chamadas sem âmbito de empresa, dados sintéticos em produção, nomes fictícios ou páginas decorativas.
7. Manter stack, idioma e convenções de CLAUDE.md; evitar dependências e refactors fora de âmbito.

## Segurança e integridade

Isolamento de empresa é inegociável. Todas as consultas e exportações respeitam empresa e papel autenticados; não confiar num ID enviado pelo browser para ampliar acesso. Separadores e navegação não substituem autorização no servidor.

Manter consultas escopadas por tenant, sem exposição cruzada, perda de registos ou mudanças silenciosas de IDs. Distinguir zero, ausência de dados, indisponibilidade e erro. Rever contraste, teclado, foco, rótulos, gráficos com legenda/alternativa textual, ecrãs pequenos e fuso horário actual. Nunca usar números das imagens como resultados reais.

## Critérios de aceitação

- [ ] Uma ficha e fonte de empresa, sem cópias por app.
- [ ] IDs e nomes canónicos consistentes para clientes, equipas e utilizadores comuns.
- [ ] Mesma identidade visual clara, componentes e imagem de marca nas apps acessíveis.
- [ ] Filtros comuns com mesmos rótulos, ordem e comportamento.
- [ ] Matriz de cobertura prova como cada filtro afecta cada relatório, sem falsos resultados.
- [ ] Indicadores, cálculos e capacidades existentes preservados ou alterações explicadas.
- [ ] Paginação, limites, estados de tabela e exportações consistentes.
- [ ] Analytics mostra somente relatórios reais, contratados e autorizados.
- [ ] Isolamento multi-tenant e permissões intactos.
- [ ] Layout revisto em larguras relevantes; verificações existentes pertinentes executadas e reportadas.
- [ ] Lacunas de código/API/dados declaradas, sem alegar integração sem prova.

## Entrega final do Claude

Reportar resumo; ficheiros alterados; inventário de métricas/filtros preservados; o que ficou comum e específico; verificações e resultados; evidência visual; limitações e dependências dos outros repositórios; confirmação de que não foram inventados dados nem comprometido o isolamento por empresa. Se só App SLA foi modificada, classificar como etapa App SLA e enumerar o trabalho transversal pendente.

## Instrução ao Claude

Actua como engenheiro sénior de produto, interface e dados. Usa este documento como requisito e código/API/dados como evidência. Resolve ambiguidades cosméticas com julgamento e regista decisões. Pára se uma decisão puder alterar fonte de verdade, identidade/IDs, segurança, semântica de métricas ou isolamento de empresas. Implementa o máximo seguro e comprovável, verifica-o e comunica precisamente o que depende de acesso às outras apps.
