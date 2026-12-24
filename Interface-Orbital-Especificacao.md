# Interface orbital de conhecimento · Especificação de implementação e aceite

## Instrução de trabalho

Implemente uma interface orbital de exploração de conhecimento no projeto em uso. Inspecione primeiro a rota, o HTML carregado e os módulos de fato executados. Registre a situação atual antes de editar. Implemente e teste em etapas, preservando o histórico e os dados. Use as ferramentas já autorizadas no projeto.

O resultado desejado é um mapa que já comunique a estrutura do acervo ao abrir. O usuário pode reconhecer os grupos, passear por seus elementos sem clicar, aproximar uma região, revelar níveis reais, procurar um item, fixar sua ficha e ler um documento enquanto continua explorando. Uma interação deve preservar todas as dimensões de estado que ela não pretende mudar.

**Prioridade de decisão.** Preserve permissões e integridade semântica. Use os contratos de estado, geometria e interação deste documento. Mantenha os recursos existentes fora da vista orbital. Não invente entidades, departamentos, relações ou campos para preencher espaço. Não inclua marcas, nomes de pessoas, caminhos de máquina ou conteúdo de demonstração nos dados reais.

### Convenções de implementação

- **Perfil padrão.** Inicie em órbitas concêntricas, com expansão manual, rótulos adaptativos, foco temporário ao passar o ponteiro e nenhuma seleção automática.
- **Opções.** Trate expansão automática por escala, posição manual persistente e modos adicionais como recursos independentes. Mantenha uma forma explícita de retornar à vista inicial.
- **Integração.** Use os identificadores técnicos como nomes funcionais. Localize os equivalentes no projeto e respeite as convenções existentes. Crie apenas as responsabilidades ausentes. Não exija arquivos, pastas, serviços ou nomes de implementação específicos.
- **Unidades.** Use coordenadas de mundo para o desenho, pixels CSS para gestos e texto, milissegundos para duração e radianos para ângulo. Defina `k` como a escala da câmera e `t` como o progresso normalizado de uma transição.
- **Terminologia.** Use “nó” para um item, “hub” para o ponto de navegação de um grupo, “prévia” para o foco temporário, “ficha” para o resumo persistente e “leitor” para o conteúdo aberto. Use ARMS para Applications, Routines, Memory e Skills. No mapa, disponha essas faixas de dentro para fora na ordem S, M, R, A.
- **Verificação.** Execute VIS-01 antes das alterações. Implemente VIS-02.1 a VIS-02.9 e valide o conjunto com VIS-02.10. Registre as condições de teste e os valores de configuração efetivamente aplicados.

## 1. Regras de implementação

Mantenha quatro mecanismos independentes. Teste cada um isoladamente antes de combiná-los.

| Mecanismo | Muda | Permanece |
|---|---|---|
| Câmera | Escala e deslocamento de toda a projeção | Hierarquia aberta, seleção e IDs |
| Detalhe visual | Rótulos, ícones, halos e tamanho percebido | Conjunto de itens da hierarquia |
| Expansão | Quais filhos são representados e quantas fileiras são necessárias | Catálogo e vínculos originais |
| Foco | Contraste, ficha flutuante e curvas incidentes | Posições de destino, escala e leitor |

**Expansão por níveis.** Associe o comando “Expandir um nível” (`btn-expand`) a `expandAll()`. Exiba o progresso “Expandindo N pastas” e informe o resultado ao terminar. Faça as novas fileiras aparecerem somente quando a hierarquia mudar. No perfil padrão, limite o evento `wheel` à câmera e ao detalhe visual associado. Preserve as fileiras abertas quando o usuário se afastar.

**Independência de foco.** Fixe uma seleção, abra a ficha à esquerda e o documento à direita. Permita explorar outros pontos sem alterar a leitura. Ao sair do ponto em prévia, restaure as curvas da seleção. Não concentre foco, seleção, leitura e impacto em um único campo `activeNode`.

### Auditoria do comportamento antes da implementação

Confirme os pontos de entrada pelo navegador ou pelo fluxo de importações. Diferencie módulos servidos, módulos executados e arquivos inativos. Verifique rotas, carregamento tardio e restauração de preferências. Documente qual componente controla cada ação antes de modificar o código.

| Comportamento | O que verificar | Ação requerida |
|---|---|---|
| Abertura | Verificar se `setDemo(false)` atribui `raw.default_product` e se `hover \|\| selected` encontra foco na inicialização. | Iniciar sem foco. Usar o produto padrão só na ação explícita “Localizar produto”. Retirar também rótulos especiais fixos por ID. |
| Distribuição | Verificar se `distributeSectors` recebe todos os nós sem distinguir os níveis abertos. | Manter o que funciona. Introduzir representantes e níveis antes do cálculo, com hubs de navegação identificáveis. |
| Movimento | Verificar se `frame` para após a entrada de aproximadamente 650 ms ou ao concluir o voo. | Animar rotação lenta em repouso quando habilitada, transições de posição e retorno de arraste. |
| Foco | Verificar se a condição `faded` depende exclusivamente de impacto. | Atenuar o resto do mapa também durante a prévia e a seleção. Restaurar ao sair. |
| Textos | Verificar se `near` e `veryNear` só tratam A e R ou se há exceções por ID. | Usar tamanho projetado, importância e espaço disponível também em M e S. |
| Gestos | Testar arraste de nó, arraste do fundo, clique vazio e saída do ponteiro. | Separar arraste do objeto e do fundo. Tratar clique no vazio e saída do cursor. |
| Busca | Conferir se a busca consulta apenas `state.nodes` ou alcança os itens recolhidos. | Incluir índice permitido dos itens recolhidos e abrir o caminho até o resultado. |
| Impacto | Conferir se `impact()` ativa `showRelations` ou se o filtro aceita uma ligação com uma única ponta exibida. | Separar o modo de impacto da exibição global. Exigir duas pontas visíveis ou representar explicitamente um destino recolhido. |

**Cenários de carga.** Separe o teste funcional de pequeno porte (34 nós e 47 vínculos) do teste de densidade (5.040 pontos sintéticos, inclusive sem vínculos). No segundo cenário, avalie apenas a fluidez e a distribuição. Para o teste de integridade, use as contagens reais autorizadas em tempo de execução. Nunca imponha totais fixos ao catálogo. Compare proporções, resposta, número de níveis abertos e legibilidade.

## 2. Roteiro de validação interativa

Execute os passos em ordem, com o ponteiro inicialmente fora do mapa. Use dois grupos com vizinhanças distintas, dois níveis expansíveis e um documento autorizado. Se faltarem exemplos, utilize um conjunto de teste isolado. Aguarde a estabilização de cada ação, exceto ao testar interrupções.

| Passo | Ação | Resultado esperado |
|---|---|---|
| 01 | Abrir Rings em visão de contexto | Centro pequeno laranja, anel verde interno, faixa com grupos e pontos, anel âmbar e ícones externos. Poucos nomes. Sem teia dominante. |
| 02 | Afastar e deslocar a vista | Mapa menor à direita, com o mesmo desenho relativo. |
| 03 | Acionar Force | Guias orbitais dão lugar a uma distribuição por forças. Aviso breve confirma o layout. |
| 04 | Acionar Circle | O acervo se reúne em um disco. Nenhuma camada de dados muda de tipo. |
| 05 | Voltar a Rings | Pontos percorrem trajetórias curvas até suas faixas. As guias voltam. |
| 06 | Aproximar a vista geral | Ícones voltam a ocupar o perímetro. Preservar a visão da estrutura antes de explorar. |
| 07 | Percorrer ícones externos e os vãos entre eles | Dois alvos diferentes mostram curvas até grupos diferentes. A dica acompanha o cursor. Entre alvos o mapa recupera o contraste. |
| 08 | Apontar rotinas consecutivas | Alvo âmbar e informação de rotina. Permitir uma dica sem curva se não existir relação. |
| 09 | Aproximar o centro | O desenho cresce e a fileira verde ainda é estreita. |
| 10 | Acionar a expansão de um nível e repetir se houver outro | Novas marcas partem dos grupos, as faixas ganham fileiras e se reorganizam. Há aviso de expansão e retorno ao mapa. Conferir uma camada adicional por comando. |
| 11 | Afastar e passar do ponto lateral para o fundo | Permanecem as fileiras expandidas. Dica e contraste voltam ao repouso. |
| 12 | Apontar o grupo superior e depois o esquerdo | Um leque de vínculos curtos e alguns longos acompanha cada grupo. O mapa não gira para colocar o alvo no centro. |
| 13 | Percorrer pontos da região inferior e direita | Mudam os títulos e a quantidade de curvas. Um alvo com poucas ligações deve parecer diferente de um grupo. |
| 14 | Percorrer itens da faixa superior | A dica identifica cada registro. O restante continua como pano de fundo espacial. |
| 15 | Aproximar Skills e passar por pontos verdes | O mesmo gesto de prévia funciona em anéis internos. As curvas entre pontos próximos precisam ser legíveis. |
| 16 | Afastar, deslocar, apontar e sair | O mapa denso cabe na tela. A prévia reaparece ao apontar e o contraste volta ao sair. |
| 17 | Pesquisar no painel | Mostrar o campo e a lista à direita. Manter o mapa visível enquanto o usuário digita. |
| 18 | Escolher resultado | A câmera viaja até o item. Um aro persiste sobre ele e surge a ficha esquerda. |
| 19 | Passar sobre outros pontos antes de ler | A prévia assume as curvas temporariamente, preservando a seleção. |
| 20 | Acionar a leitura na ficha | O leitor à direita exibe o título e o texto do documento selecionado. O mapa continua presente. |
| 21 | Explorar outros pontos e sair deles com o leitor aberto | As curvas verdes mudam de quantidade e de direção. A ficha e o leitor permanecem. Ao sair, volta a curva do item selecionado. |
| 22 | Fechar o leitor, limpar a seleção, recolher e enquadrar | Recuperar o estado de entrada. Conferir que nenhum outro módulo foi aberto e que o catálogo permaneceu íntegro. |

## 3. Contrato de implementação

### VIS-01 · Medir antes de alterar

1. Descubra a rota efetivamente usada, os arquivos servidos, o formato da exportação e as preferências restauradas do navegador. Verifique se uma seleção reaparece por estado salvo, URL, inicialização ou montagem posterior do painel. Registre versão e data de referência.
2. Conte separadamente entidades únicas autorizadas, relações por classe de confiança, itens organizacionais, grupos recolhidos, representantes na hierarquia, marcas dentro da tela, rótulos e relações destacadas. Cada contagem responde a uma pergunta diferente. Não compare tamanho do catálogo com número de pontos na tela como se fossem iguais.
3. Execute verificações controladas com o mesmo conjunto de dados, resolução, escala do navegador e preferências. Congele o relógio e a semente da animação para comparar posições e estados. Repita com movimento ativo. Teste uma tela ampla e uma janela estreita com os dois painéis.
4. Em desenvolvimento, registre por ação apenas dados técnicos autorizados, como `evento, nível, escala, contagens, duração, versão da projeção`. Use IDs artificiais nos testes. Não grave texto dos documentos nem conteúdo de busca em telemetria.
5. Confira o contrato de confiança antes e depois. Compare contagens e conjuntos de IDs, extremos, tipos, direção e estado de confiança de todos os vínculos autorizados. Oculte itens por projeção, preservando a fonte de dados.

### VIS-02.1 · Separar catálogo, projeção e estado

Implemente o equivalente às estruturas abaixo. Adapte os nomes ao projeto. Mantenha apenas uma fonte de estado de interação.

```ts
type ViewState = {
  layout: 'rings' | 'force' | 'circle' | 'hex'
  grouping: 'context' | 'folders'
  camera: { x: number, y: number, k: number }
  flight: null | { id: string, startedAt: number }
  hoverId: string | null
  selectedId: string | null
  readerId: string | null
  drag: null | { kind: 'pan' | 'node', id: string | null }
  expandedIds: Set<string>
  filters: Set<string>
  showAllLinks: boolean
  impactRoot: string | null
  autoExpand: boolean
}
```

- Dados imutáveis com ID estável, origem, tipo, título, classificação ARMS, grupo, referência documental autorizada e campos de evidência disponíveis. Use o contrato real do exportador. Crie um adaptador superficial para nomes de campos se preciso.
- Projeção hierárquica independente com grupos, ancestrais, representantes, contagens e IDs efetivamente visíveis. Um agrupador sintético pode usar o prefixo reservado `ui:`. Não o exporte como entidade de negócio.
- Motor de geometria com uma posição atual e um destino por ID. A câmera transforma coordenadas do mundo em pixels. Um painel lateral usa coordenadas da interface.
- Índices de vizinhança por ID e classe de relação. Reconstrua-os quando o conjunto projetado mudar. O movimento do ponteiro deve consultar o índice já pronto.
- Inicie cada nova sessão em `rings` e `context`, com `showAllLinks=false` e `autoExpand=false`. Mantenha nulos os estados de hover, seleção, leitor, arraste, impacto e voo. Posição do ponteiro desconhecida até o primeiro movimento intencional. Permita endereço explícito de um item em fluxo separado.

**Fluxo de desenho**

```text
foco = idDoNoArrastado ?? hoverId ?? selectedId
projecao = aplicarHierarquiaEFiltros(snapshotAutorizado, expandedIds, filters)
vizinhos = foco ? indiceDireto[foco] : vazio
desenhar fundo, guias e nomes das faixas
desenhar linhas organizacionais discretas, se habilitadas
desenhar curvas do foco e do modo explícito de análise
desenhar pontos, ícones, hubs e marcador da seleção
desenhar textos priorizados, dica e painéis independentes
```

O fluxo expressa dependências. Use cache para evitar recalcular a projeção em cada quadro. Na ausência de prévia, a seleção volta a determinar as curvas. O leitor só muda quando o usuário pede outra leitura ou o fecha. Ao entrar nos painéis, limpe o hover residual do canvas.

### VIS-02.2 · Composição orbital e identidade dos nós

| Região do centro para fora | Tratamento | Regra do domínio |
|---|---|---|
| Centro | Pequeno núcleo laranja com nome curto. Referência espacial permanente em Rings. | Identidade do acervo ou roteador. Não simular que um produto alimenta todas as órbitas. |
| S · Skills | Pontos verdes compactos em fileiras circulares completas. | Capacidades e verificações conforme o catálogo. |
| M · Memory | Faixa translúcida, setores coloridos com hub maior, nome curto e fileiras em arco. | Agrupar por domínio aprovado. Usar tipos ou subcategorias documentados como níveis quando disponíveis. |
| R · Routines | Pontos âmbar com contorno e espaçamento regular. | Processos ou execuções recorrentes cadastradas. Mostrar frequência quando conhecida. |
| A · Applications | Ícones reconhecíveis em contornos hexagonais, maiores e mais espaçados. | Sistemas e plataformas cadastrados. Se faltar ícone, usar monograma local. |

Use fundo escuro verde profundo, contornos finos, brilho moderado e textos horizontais. Preserve a paleta aprovada quando houver. A cor do setor, o ícone de tipo e o contorno da seleção têm funções diferentes. Não diferencie estados de confiança apenas por cor. Em repouso, o desenho precisa mostrar o contorno geral e a distribuição desigual de grupos sem que seja necessário decifrar todos os nomes.

**Parâmetros iniciais.** Calcule a geometria em unidades de mundo antes da transformação da câmera. Use `ringsGeom` para medir as faixas e `computeRingTargets` para calcular os destinos. Aplique preferências válidas quando existirem. Para iniciar em configuração limpa, use os valores a seguir.

```text
S.inicio = 40 + 160 * 0.51 = 121.6
S.capacidade(r) = max(6, floor(2π*r / 15))
S.passoRadial = 17
S.fim = raio da última fileira ocupada, ou S.inicio se vazia
M.raioDosHubs = S.fim + 30
M.inicio = S.fim + 20 + 160 * 0.40
M.passoRadial = 20 + 30 * 0.43 = 32.9
pesoGrupo = sqrt(max(4, quantidadeDoGrupo))
largura = 2π * pesoGrupo / somaDosPesos
meioArco = min(0.42 * largura, largura/2 - 0.03) * (0.6 + 0.30 + 0.36 * 0.59)
M.capacidade(r) = max(3, floor(2 * meioArco * r / 15))
M.fim = maior próximo raio livre depois de distribuir cada grupo
R.raio = M.fim + 10 + 140 * 0.57
A.raio = R.raio + 16 + 160 * 0.55
```

- Comece no topo, em −π/2. Centralize o hub na metade angular do setor. Para um único membro, use o ponto médio. Para vários, distribua as posições entre as duas extremidades do arco. Abra nova fileira quando a capacidade acabar. Ordene Skills e itens dos setores por tamanho decrescente. Use ID estável como desempate, inclusive quando tamanho não existir.
- O centro permanece em (0,0). Preserve ordem de grupos, posições relativas e identidade visual durante mudanças. Quando não houver grupos, evite divisão por zero. Com setores muito estreitos, limite o arco a valores positivos e agrupe apenas por categorias válidas. Verifique colisões de ícones externos. Se necessário, aumente o raio antes de diminuir legibilidade.
- Recalcule destinos quando a hierarquia, agrupamento, conjunto projetado ou parâmetros geométricos mudarem. Nenhum recálculo de setor por hover, abertura de leitor ou rolagem comum. Ajustar o enquadramento ao espaço disponível na abertura e quando solicitado. Evitar centralização compulsória a cada mudança.

### VIS-02.3 · Hierarquia, expansão e recolhimento

Construa o primeiro nível de arquivos e pastas autorizados. Mantenha os demais níveis disponíveis para expansão sob demanda. Use a pasta fechada como representante de seu conteúdo oculto. Para cada extremo de vínculo documental, implemente `repOf` para devolver o próprio item se visível ou seu ancestral visível mais próximo. Omita o vínculo se não houver representante autorizado.

**Agrupamento.** Use, em ordem de preferência, hierarquia autorizada existente, categorias explícitas ou uma regra de agrupamento visual determinística baseada nos metadados. Teste a hierarquia domínio → tipo → entidade. Um mesmo ID pode participar de várias relações, mas deve ter uma posição principal. Não converta uma cadeia fonte → processamento → produto em árvore de pastas. Quando não existir hierarquia válida, mantenha os pontos reais e ajuste rótulos. Desabilite expansão sem filhos, com motivo visível.

1. **Inicializar.** Mostrar hubs, folhas do nível inicial e representantes dos grupos mais profundos. Exibir na ficha quantos itens autorizados o grupo representa. Se já houver poucos itens, mostrar as folhas sem enchimento artificial.
2. **Clicar numa pasta.** Alternar seus filhos imediatos, manter o grupo e selecionar a pasta. Em recolhimento local, esconder a subárvore. Se a seleção ficar oculta, transferi-la ao ancestral que permanece visível ou limpar de modo explícito. Não deixar foco em coordenadas antigas.
3. **Expandir um nível.** Vincule a ação “Expand all” à expansão de um nível por vez. Congele a lista de pastas visíveis e fechadas antes de começar. Abra uma vez cada pasta dessa lista. Filhos recém-descobertos aguardam a próxima ação. Os novos pontos nascem perto do pai e viajam ao seu destino. Reagrupe vínculos e recalcule a geometria uma vez ao fim do lote.
4. **Repetir.** Quando a lista estiver vazia, informar que não há outros níveis. Mostrar progresso durante carga demorada. Solicitar confirmação quando a projeção ultrapassar 6.500 marcas. Preferir o total de filhos conhecidos. Se houver apenas estimativa, sinalizá-la. Ao cancelar, preservar a vista sem iniciar a expansão.
5. **Recolher tudo.** Restaurar a projeção inicial, limpar flags de expansão, alvos ocultos e animações pendentes. Manter preferências de layout. O comando “Enquadrar” muda só a câmera. A ação “Voltar à visão inicial”, se oferecida, pode combinar as duas operações e limpar seleção e painéis.
6. **Concorrência.** Cancelar ou ignorar respostas antigas após recolher, trocar versão ou filtro. Não duplicar IDs em clique repetido. Se uma pasta falhar, mantê-la fechada e informar os totais reais de êxito e falha. Distinguir o número de alvos, o de grupos efetivamente abertos e o de itens visíveis ao concluir.

Para vínculos documentais, agrupar por par de representantes visíveis, somar contribuições e remover autoarcos criados pelo agrupamento. Guardar os IDs originais para detalhar a composição. Para as relações de negócio, manter direção, tipo, confiança e evidência separados. Uma curva entre agrupadores deve ser rotulada como resumo, nunca usada para calcular impacto.

### VIS-02.4 · Movimento e troca de layout

- **Rings.** Guardar coordenadas no instante da mudança. Converter origem e destino para raio e ângulo. Interpolar pelos ângulos equivalentes mais próximos com `e=t²(3−2t)`, para `t` entre 0 e 1. Acrescentar varredura de `5.5*(1-e)²` radianos a aplicações e rotinas na entrada orbital. Evite aplicar esse giro adicional em toda atualização de ponteiro ou filtro.
- **Rotação ambiente.** Usar `spin=0.17` e incremento base `0.0014*spin` por quadro. Multiplicadores de S, M, R e A são 1,6 / 1 / 0,7 / 0. Hubs acompanham M. Para reproduzir a velocidade em monitores diferentes use `incremento * 60 * deltaSegundos`. Limite o tempo acumulado ao retornar de aba oculta. Permita zerar rotação. Respeite movimento reduzido.
- **Force.** Iniciar a simulação nas coordenadas existentes, usando as conexões autorizadas e colisões. Desligar guias de Rings. **Circle.** Confinar a distribuição ao disco. **Hex.** Se disponível, preservar a distribuição com limite hexagonal. Evitar dependências externas novas.
- **Troca rápida.** Interromper a simulação anterior. Iniciar transição a partir das posições desenhadas naquele momento. Preservar IDs, câmera, agrupamento, expansão e seleção. Não mostrar todos os nós partindo de (0,0). Confirmar brevemente o nome da vista.
- Respeitar o controle de velocidade. Para transições entre layouts, iniciar com 700–1.250 ms. Se a duração for configurada em quadros, usar `26 + (1 - transSpd)*110`, com `transSpd=0.55` e conversão para tempo a 60 Hz. No retorno de arraste, usar cerca de 600 ms (36 quadros a 60 Hz) com desaceleração cúbica `1-(1-t)³`. Ajustar pelo desempenho medido sem bloquear os controles.

### VIS-02.5 · Eventos e comandos

Implemente cada gesto com a resposta indicada e aplique as regras da última coluna para resolver conflitos.

| Entrada | Resposta imediata | Regras de interação |
|---|---|---|
| Movimento sem botão | Escolhe o centro mais próximo dentro do raio acrescido de 6 pixels de tela. O roteador central é excluído do hover comum. | Ignorar itens filtrados, fora de cena e camadas de interface. Usar a posição animada desenhada. |
| Pressionar e soltar com deslocamento menor que 5 px | Clique no alvo inicial | Separar clique de arraste por distância em pixels CSS. Um arraste que volta à origem continua sendo arraste. |
| Clique em item comum | Seleciona e preenche ficha | Marcar o ID com aro persistente. Manter a câmera. O clique não dispara impacto global. |
| Clique no arquivo já selecionado | Abre leitor para texto suportado | Manter ação explícita de leitura. Distinguir um segundo clique deliberado de duplo clique rápido. |
| Duplo clique no nó | Libera posição manual e aproxima o alvo | Fazer uma única aproximação. Suprimir o segundo clique de leitura nessa sequência. Não alternar duas vezes uma pasta. |
| Clique em hub de domínio | Alterna o filtro do departamento | Implementar filtro reversível também na legenda. Não confundir o hub com a pasta que expande. Indicar a ação na dica. |
| Clique no centro | Alterna Rings e Force | Alternar se houver ambos os modos. Manter botão visível para voltar a Rings. |
| Clique no fundo | Limpa seleção | Limpar prévia, seleção, ficha e impacto contextual. Manter expansão e câmera. Um leitor já aberto permanece até o fechamento deliberado. |
| Arrastar fundo | Pan livre | Transladar só a câmera. Não interpretar como seleção ou recolhimento. |
| Arrastar nó | Nó segue o ponteiro | Em Rings retornar suavemente à órbita. Em Force liberar para a simulação. Em Circle ou Hex, se habilitado, guardar posição local e restaurá-la no duplo clique. |
| Soltar fora do canvas, cancelar ou perder captura | Encerrar o gesto ativo | Usar captura de ponteiro e limpar arraste, dica e cursor inclusive em cancelamento. |
| Roda ou trackpad | Ampliação em torno do ponteiro | Cancelar voo e aplicar câmera. Não propagar a rolagem do leitor ao mapa. |
| Barra `/` | Foca a pesquisa fora de campos de texto | Abrir o painel se recolhido, focar campo. Não capturar durante edição em campos ou composição de texto. |
| Esc | Fecha leitor e desmarca seleção | Se a busca está ativa, fechar sugestões primeiro. Fora dela, fechar o leitor, desmarcar a seleção e limpar o impacto. |
| Fechar ficha / fechar leitor | Controles independentes | Fechar somente o painel acionado. Botão de fechar o leitor preserva a seleção. |
| Enquadrar / expandir / recolher | Controles separados | Dar rótulos claros e tornar alcançáveis por teclado. |

Evite a sobreposição de clique e duplo clique. Permita a seleção imediata no primeiro clique. Adie apenas a ação concorrente de abrir conteúdo ou alternar até poder descartar o duplo clique. Para toque, oferecer toque de seleção e botões explícitos para leitura, foco e expansão. Pinça, se implementada, usa o ponto médio como âncora. Trate os controles adicionais de toque e teclado como extensões de acessibilidade.

### VIS-02.6 · Exploração sem clique

1. Converter a posição do ponteiro para o sistema do canvas, descontando o retângulo real do elemento. Aplicar a transformação inversa da câmera. Usar `raioMundo + 6/k` para tolerância. O fator de escala de tela não deve ser aplicado duas vezes.
2. Escolher o candidato visível mais próximo dentro da área de acerto. Trocar `hoverId` apenas quando mudar o alvo. Para movimentos rápidos, atualizar no próximo quadro de animação, sem acumular uma fila de dicas. Em órbitas móveis, evitar alternância entre pontos adjacentes sob o ponteiro parado.
3. Mostrar a dica cerca de 14 px ao lado do ponteiro, reposicionando nas bordas. A dica não captura cliques. Nome, tipo e grupo devem permitir reconhecer o item mesmo quando o rótulo no mapa está oculto.
4. Para aplicação, exibir finalidade e conexões registradas. Para rotina, frequência e descrição. Para grupo, quantidade de membros. Para item, tipo e identificação permitida. Para habilidade, descrição e vínculos disponíveis. Omitir campos desconhecidos ou escrever “sem informação”. Não inferir o estado da última execução pela cor.
5. Realçar o alvo e vizinhos imediatos. Marcas fora do foco usam fator 0,12 e itens filtrados 0,05 antes da opacidade global. Preservar a posição das demais marcas. Deixar o aro da seleção anterior reconhecível mesmo com outro alvo em foco.
6. Ao passar de A para B, substituir o conjunto de curvas e a dica na mesma atualização. Ao sair ou entrar em painel, limpar a prévia e restaurar a seleção se existir. Nunca selecionar, abrir ficha, carregar documento, expandir ou reposicionar a câmera por hover.

### VIS-02.7 · Conexões sob demanda

Diferencie linhas de organização, pertencimento, vínculos configurados e links entre arquivos. Em repouso, desenhe as guias orbitais de modo independente e inicie com zero relações técnicas individuais em destaque ou visíveis. Permita linhas organizacionais muito tênues quando necessárias. Mantenha o desenho dos grupos legível mesmo em zonas de alta densidade.

- **Prévia e seleção.** Consultar vizinhança de um salto, entradas e saídas. Não transformar a movimentação do mouse em percurso recursivo. Preserve a direção canônica mesmo na consulta de entrada. Desenhar as curvas atrás dos pontos e à frente das guias. Um item sem vínculos mostra sua identidade e nenhum arco fictício.
- **Forma.** Usar curvas quadráticas com gradiente entre as cores das pontas em foco e largura de mundo `1.4/k + 0.35`. As linhas fora de foco recebem fator adicional de 0,07 quando atenuadas. Para evitar linhas saltando, usar curvatura com sinal e magnitude estáveis por par de IDs. Separar arcos opostos. Para vínculo técnico direcionado mostrar ponta discreta na chegada durante foco ou análise e descrever origem, verbo e destino na ficha. Reservar setas para relações com direção definida.
- **Domínio.** Um hub pode abrir leque de pertencimento aos membros visíveis. Mostrar como organização, distinguindo de relações entre sistemas. Não conectar toda aplicação a todo arquivo do grupo. Desenhar uma curva longa entre uma aplicação e um grupo somente quando houver vínculo configurado entre ambos.
- **Confiança.** O exportador autorizado decide verificação, validade temporal e tipos admitidos. Se a validação falhar, sinalizar indisponibilidade e bloquear conclusões. Não aceitar um arquivo anterior como atual. Não recalcular confiança de YAML no navegador. Manter os vínculos documentais fora da linhagem. Caso seja permitido inspecionar vínculos pendentes, fazê-lo em opção separada com motivo, traço distinto e exclusão do impacto.
- **Impacto.** Só por comando explícito. Usar o resultado validado do motor ou o contrato existente de travessia sobre arestas confiáveis e tipos permitidos. Evitar ciclos, preservar caminhos e diferenciar incidente observado de impacto potencial. Não ativar “Mostrar todas as relações” como efeito colateral. Ao sair, recuperar a opção anterior. O hover pode sobrepor prévia temporária sem trocar a raiz do impacto.
- **Filtros.** Uma ligação individual só é desenhada quando ambos os extremos passam pelo filtro. Indicar contagem de vizinhos ocultos autorizados na ficha. Se o usuário ocultar o alvo, limpar a seleção oculta e avisar. Filtro visual e permissão de acesso são mecanismos distintos.

### VIS-02.8 · Rótulos e nível de detalhe

Escolha candidatos por tamanho aparente, tipo, grupo e foco. Os parâmetros abaixo ajudam a calibrar o projeto. Não limitar a exibição a nomes de aplicações e rotinas.

| Condição de elegibilidade | Resultado |
|---|---|
| Centro e hubs | Candidatos prioritários |
| Hover ou seleção | Elegíveis mesmo com nomes comuns desligados |
| A e R sem foco com `k < 1.15` | Nome suprimido |
| Vizinho com `k > 0.85` e menos de 160 itens no conjunto de foco | Elegível, respeitadas as restrições de tipo |
| `raioMundo*k > 9.6 - 3*labels` | Outro candidato por tamanho projetado |
| Orçamento global | `30 + 40*labels`, até 70 com `labels=1` |

Ordenar por importância estrutural e tamanho. Reservar espaço primeiro para o alvo atual e seleção, depois para centro, hubs, vizinhos e demais marcas. Medir retângulos de texto, evitar colisões, bordas e painéis, testar duas posições alternativas e omitir texto secundário se faltar espaço. Reduzir rótulos em telas estreitas. Não retirar o ponto quando seu texto não couber. Em aglomeração, disponibilizar a identificação pela dica e pela busca. Usar um pequeno intervalo entre os limiares de entrada e saída para evitar oscilação dos textos.

**Opção adicional, desligada por padrão.** Se o usuário desejar expansão automática durante o zoom, ofereça um controle próprio. Como ponto inicial, use a razão entre escala atual e escala de enquadramento normal da base, fixa durante o gesto. Ao cruzar 1,8× e permanecer 250 ms, abrir no máximo um nível no grupo sob o ponteiro. Abaixo de 1,4× recolher apenas o que foi aberto automaticamente. Distinga expansão manual, por busca e automática. Não reabrir em cada quadro, não alterar a área sob o cursor e não executar durante voo. Testar separadamente. Manter os limiares configuráveis e validar a estabilidade junto às duas fronteiras.

### VIS-02.9 · Câmera, busca, ficha e leitura

**Câmera ancorada.** Usar `screen = world*k + offset`. Aplicar em ambos os eixos. O exemplo assume pixels CSS relativos ao canvas. Normalize a unidade de delta do dispositivo quando necessário.

```js
const wx = (px - cam.x) / cam.k
const wy = (py - cam.y) / cam.k
const k = Math.min(8, Math.max(0.1, cam.k * Math.exp(-deltaY * 0.0014)))
cam.x = px - wx * k
cam.y = py - wy * k
cam.k = k
```

Adotar como escala inicial de enquadramento `min(largura, altura)/1500`. A busca aproxima até pelo menos `max(1.6, kAtual)` com voo de 50 quadros e desaceleração cúbica. Para ajustar a projeção à janela, usar os limites do desenho real e o centro da área útil descontando painéis. Interpolar em tempo real, por exemplo em 600–850 ms, a partir da câmera corrente. Se o alvo se move, usar sua posição atual durante o voo. Roda, arraste ou uma nova busca interrompem o voo antigo. Redimensionamento preserva o ponto de interesse.

**Busca.** Abrir pelo campo lateral ou pela tecla `/`. Aguardar cerca de 180 ms após digitação. Buscar no índice permitido, incluindo descendentes recolhidos. Mostrar até 14 resultados por vez com nome e contexto para distinguir homônimos. Não ocultar o universo enquanto se digita. Descartar respostas de buscas ultrapassadas. Permitir escolher com clique ou Enter. Se um filtro visual impedir o destino, oferecer a remoção desse filtro sem alterar permissões.

**Escolha.** Localizar por ID, revelar só os ancestrais necessários, esperar o cálculo do destino, fechar a lista de resultados, limpar o hover anterior, selecionar e voar. Usar a sequência `ensureVisible → refreshLayout → select → flyToNode` com espera breve até o cálculo do destino. Prefira um sinal de layout pronto a uma espera fixa. Caso o item deixe de existir, informar a falha e manter a vista anterior.

**Ficha à esquerda.** Exibir nome, camada, grupo, tipo, descrição, dados disponíveis de governança e ações permitidas. Mostrar entradas e saídas com total e indicação de itens ocultos. Exibir até 16 vizinhos por página, ordenados por peso. Indicar o restante e permitir paginação. Clique no vizinho seleciona e enquadra o novo alvo. “Localizar” centraliza o próprio item. “Ler aqui” abre o documento autorizado. Se não houver documento, desabilitar a ação com o motivo.

**Leitor à direita.** Carregar somente por ID autorizado. Respeitar a classificação e a lista de documentos permitidos. Renderizar texto ou Markdown sanitizado. Bloquear scripts, HTML inseguro, URLs arbitrárias, recursos remotos e caminhos externos. Isolar a rolagem. Manter título e botão de fechar. Um hover nunca muda o texto, o título ou a rolagem. Uma nova leitura deliberada substitui a anterior. Em tela pequena, recolher a ficha em aba e oferecer retorno ao mesmo mapa. Se a fonte mudar ou o acesso for revogado, invalidar o leitor correspondente.

**Painel de ajustes.** Oferecer busca, distribuição, agrupamento, filtros de legenda, nomes, velocidade de rotação, enquadramento e expansão. Manter ajustes avançados de tamanho, opacidade, espaçamento, larguras angulares e velocidade de transição fora da vista principal. Separar os modos de organização Departments e Folders das distribuições Force, Circle, Hex e Rings. A troca de agrupamento não altera o tipo real de uma entidade. Desabilitar Folders se não houver estrutura documental autorizada.

**Escopo de leitura.** Bloquear edição, remoção, abertura no dispositivo e acesso a caminhos arbitrários. Não expor rotas de escrita, caminhos de máquina ou dependências remotas. Manter o aplicativo separado do acervo, sem escrita no repositório de conhecimento, sem executar CLI pelo navegador e sem habilitar gestão de tarefas. Validar as permissões no servidor. Se preferências visuais locais forem permitidas, excluir dados corporativos.

## 4. VIS-02.10 · Testes de regressão e aceite

Monte um conjunto de teste separado e explicitamente sintético. Inclua dois grupos de tamanhos distintos, um grupo aninhado, um item isolado, um item com muitas conexões, dois itens homônimos, um documento permitido e outro bloqueado. Use a sequência técnica `X → Y → Z` e um vínculo documental `X ↔ W`. As letras são IDs de teste. Marque X → Y e Y → Z como autorizadas para fluxo pela camada de testes. Acrescente uma aresta expirada em outro cenário. Não misture essas massas com a base efetiva.

| Teste | Ação | Resultado obrigatório |
|---|---|---|
| T01 | Abrir em sessão limpa e aguardar repouso | Sem seleção ou ficha. Quatro faixas se houver dados para elas. Zero relações técnicas individuais destacadas. |
| T02 | Aproximar e afastar dez vezes em modo padrão | Conjunto hierárquico idêntico. Erro de âncora inferior a 1 pixel CSS com animação congelada. Nenhuma expansão por roda. |
| T03 | Passar por aplicação, rotina, grupo, arquivo e habilidade | Alvo e dica corretos, foco em um salto, sem deslocar câmera ou abrir painéis. |
| T04 | Apontar X e depois retirar o cursor | Y é vizinho técnico imediato. Z não aparece como vizinho direto. W só aparece como documental se habilitado. Ao sair restaura a vista. |
| T05 | Selecionar X, ler X, apontar Y, sair | Durante a prévia o foco é Y. Ficha e leitor continuam em X. Depois o foco volta a X, inclusive após rolar o leitor. |
| T06 | Expandir um nível duas vezes, afastar e recolher | Primeiro surgem filhos, depois netos. Afastar mantém ambos. Recolher retorna ao conjunto inicial sem IDs duplicados. |
| T07 | Iniciar expansão e recolher antes de terminar | Uma resposta tardia não reabre a pasta. Falha parcial não recebe mensagem de êxito total. |
| T08 | Pesquisar homônimo em ramo fechado | Resultado correto pelo ID, ramo necessário aberto, demais ramos preservados, voo único. |
| T09 | Interromper voo com roda e depois arrastar o fundo | A câmera obedece ao usuário. Seleção e expansão permanecem. |
| T10 | Arrastar ponto e soltar em Rings | O ponto retorna suavemente. O arraste não abre ficha, leitor ou expansão. |
| T11 | Alternar Force, Circle e Rings rapidamente | Uma simulação ativa. Mesmos IDs e vínculos. Retorno reconhecível às faixas. |
| T12 | Filtrar uma ponta, depois retirar o filtro | Nenhuma linha termina no vazio. A relação reaparece quando os dois extremos estão disponíveis e em foco. |
| T13 | Solicitar impacto a partir de X | Y e Z podem ser alcançados. W e relações não confiáveis não entram no resultado. Não ligar exibição geral. |
| T14 | Carregar catálogo inválido e solicitar documento bloqueado | Sem conclusão técnica e sem conteúdo protegido. Verificar a negação também no servidor. |
| T15 | Testar tela pequena, escala de tela 2× e preferência de movimento reduzido | Alvo e cursor coincidem. Textos prioritários legíveis. Sem giro obrigatório ou painéis inacessíveis. |
| T16 | Repetir entrada e saída da aba, redimensionar e trocar modos | Não acumular timers, listeners, animações ou simulações. |
| T17 | Fazer duplo clique, clique deliberado posterior e Esc | Duplo clique aproxima uma vez. Leitura só na ação prevista. Esc sai do contexto sem perder o nível expandido. |
| T18 | Confrontar dados antes e depois da sessão | Mesmos IDs, sentidos, tipos, evidências e permissões da fonte. Nenhuma escrita no acervo. |

**Metas sugeridas de desempenho.** Medir em equipamento, resolução e navegador declarados. Mirar prévia visível em até 100 ms no percentil 95 e quadros abaixo de 33 ms no percentil 95 durante navegação no conjunto real. Medir separadamente o custo de busca e de expansão. Evitar varrer e ordenar todas as relações a cada movimento. Recortar o que está fora do quadro, agrupar desenho de pontos e manter apenas um ciclo de animação. Acima de 3.500 elementos visíveis, ativar o desenho em lote para linhas sem foco e outras otimizações de densidade. Usar o limiar apenas para escolher a estratégia de desenho.

### Entrega e verificação final

1. Relatar os módulos executados e a situação de cada requisito em uma matriz de aderência. Classificar cada linha como implementada, parcial, ausente ou ainda não verificada. Mostrar contagens validadas e divergências.
2. Corrigir primeiro abertura, prévia, contraste e saída. Depois implementar hierarquia, câmera, animação, pesquisa e leitura. Manter o modo de expansão manual como padrão. Deixar expansão automática para avaliação separada.
3. Entregar arquivos alterados, testes executados, resultados e limitações. Distinguir teste automatizado, inspeção visual e item ainda não validado. Não marcar aprovado apenas porque o código compila.
4. Verificar seis estados em condições repetíveis. Incluir abertura, prévia de aplicação, expansão, foco no grupo, localização por busca e leitura simultânea com outra prévia. Executar também uma sequência contínua com prévia, saída, expansão, afastamento, busca e leitura simultânea. Mostrar os contadores antes e depois. Congelar o relógio apenas nas verificações estáticas.
5. Em caso de diferença de densidade, mostrar quantos itens reais existem em cada camada, quantos estão agrupados, quantos passam pelos filtros e quantos estão no enquadramento. Não multiplicar pontos. Se a hierarquia real estiver ausente, registrar essa lacuna de dados e demonstrar expansão somente em teste separado.

## 5. Mapa de responsabilidades técnicas

Localize ou implemente as operações abaixo. Mantenha os nomes equivalentes já existentes no projeto e evite duplicar motores.

| Responsabilidade | Operações e controles |
|---|---|
| Indexação | Restringir raízes autorizadas, enumerar o primeiro nível, identificar pastas e vínculos estruturais. |
| Projeção | Aplicar preferências, calcular os representantes com `repOf` e agregar vínculos documentais. |
| Hierarquia | Usar `expandDir`, `collapseDir`, `expandAll`, `collapseAll` e `ensureVisible` para modificar a projeção. |
| Distribuição | Coordenar `compute`, `distributeInRing` e `distributeSectors` para posicionar pontos em anéis e setores. |
| Transição | Usar `setLayout`, `ringBlend`, `ringsGeom`, `placeRings` e `computeRingTargets` para calcular e animar posições. |
| Entrada e foco | Calcular raios, resolver o alvo sob o ponteiro, atualizar `rebuildFocus` e separar câmera, mouse e teclado. |
| Desenho | Recortar o canvas, ordenar planos, desenhar guias, curvas e opacidades, priorizar `drawLabels` e posicionar a dica. |
| Navegação | Sincronizar seleção, ficha, leitor, vizinhos e `jumpTo` sem confundir a prévia com seleção persistente. |
| Controles | Integrar ajustes, comando `btn-expand`, busca, contadores, legenda e filtros ao mesmo estado. |
| Ciclo de vida | Inicializar sem seleção, coordenar `frame`, invalidar caches necessários e remover observadores, timers e simulações ao desmontar a vista. |
| Integridade | Separar vínculos técnicos, documentais e organizacionais. Verificar os dois extremos e a autorização antes de exibir ou analisar qualquer relação. |

**Aceite final.** Confirme que o usuário consegue identificar, ao mesmo tempo, onde está, qual item está apontando, qual item selecionou e qual documento está lendo. Verifique que nenhuma dessas ações apaga as demais sem comando explícito.
