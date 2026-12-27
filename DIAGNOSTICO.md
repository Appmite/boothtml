# Quando a inicialização pode declarar sucesso

Investigação de [boothtml #1](https://github.com/Appmite/boothtml/issues/1) em [e5f8403](https://github.com/Appmite/boothtml/tree/e5f8403). Ler os arquivos da árvore Git desta revisão. Os arquivos locais já modificados em src, dist, configurações e vendor ficaram fora da coleta. Os blobs de src/batchLoad.js e dist/batchLoad.js coincidem em ef336126.

## Nove provas adicionais

Executar o mesmo carregador do [primeiro estudo](ESTUDO.md) em Node 22.21.0 com vm e sem rede. Criar contexto independente por linha com self vazio, TAG de teste, SUBGROUP igual a group, URLKEY igual a url e logs inertes. Em cada fetch devolver uma Response com o nome solicitado serializado em JSON e status 200. Exceções individuais abaixo. Usar a transformação r.json() de src/worker/bootworker.js. Anotar argumentos de progresso antes da transformação. Capturar rejeições não tratadas. Copiar o vetor quando a promessa resolver e comparar ao mesmo vetor após 110 ms contados desde o início. Aguardar o fim da observação antes da próxima linha.

| Entrada e condição | Observação | Critério para a próxima revisão |
|---|---|---|
| Lista vazia | Sem requisição nem resultado no prazo do ensaio. | Distinguir ausência legítima de trabalho de configuração inválida e emitir um desfecho. |
| String a | Sucesso com progresso 1 de 0. | Proibir razão indefinida na interface. |
| Lista com espaço em branco e b | Apenas b solicitado. Progresso 1 de 3. | Normalizar itens ignorados antes da contagem. |
| Lista a, a | Duas consultas, progresso 1 de 2 e 2 de 3. | Distinguir recurso compartilhável de duas execuções intencionais. |
| Objeto com url contendo a e require igual a 1, seguido de b | Retorno apenas a. O item b permaneceu na lista de origem. | Retomar o grupo pai e preservar sua entrada. |
| missing com HTTP 404 e JSON válido | Resultado aceito com progresso 1 de 1. | Conferir status e contrato do corpo antes de aceitar o recurso. |
| invalid com HTTP 200 e corpo de uma chave de abertura | Rejeição de análise fora do resultado e lote pendente aos 110 ms. | Incluir decodificação e transformação no orçamento de recuperação. |
| slow e b em paralelo, atraso de 35 ms só em slow | Cópia ao resolver contém b. A mesma referência depois contém b e slow. | Entrega parcial identificada por etapa, resultado terminal estável e sem mutação tardia. |
| Objeto group com a e b em série | Ordem correta. Progresso 1 de 2 e 2 de 3. A lista interna termina vazia. | Um ramo filho não soma novamente o trabalho já registrado no pai. |

A janela de 110 ms caracteriza ausência de resultado no ensaio. Não define prazo de produção. O comportamento HTTP é compatível com a [semântica do fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch). A promessa de transporte pode resolver mesmo em erro HTTP. A disponibilidade do dado depende também da verificação pelo consumidor.

## Percurso de primeira carga

| Ponto | Evidência de origem | Impedimento ou prova que falta |
|---|---|---|
| Documento → worker | src/boot.ts procura bootworker.js e parseURL.worker.js na raiz derivada do script. A árvore contém dist/worker/bootworker.js e dist/worker/parseURL.worker.js. | Confirmar mapeamento do servidor. Em hospedagem estática direta, corrigir apenas uma das rotas não basta. |
| Worker → auxiliares | src/worker/bootworker.js solicita common.js, batchLoad.js e stringTransform.js relativamente ao worker. Em dist eles estão um nível acima de worker. | Verificar também o endereço resolvido de cada importação e a política de cache. |
| Mensagem → configuração | boot.ts envia bootdata.paths com root, customcfg e morecfg. O worker lê bootdata.root, bootdata.cfg.custom e bootdata.cfg.more. | O formato enviado não satisfaz essas leituras. Conferir protocolo com e sem cada configuração opcional antes de alterar caminhos. |
| Recurso → alternativa | src/cfg.json aponta a cópia local de Preact sem a pasta preact. A alternativa local de Babel aponta para i18next. | Arquivo existente ou HTTP 200 não comprova capacidade, versão ou equivalência da alternativa. |
| Registro → controle | parseURL.worker.js usa L e W enquanto a função recebe LG e WN. Registro e posse da página são condições diferentes. | Testar primeira visita, retorno, atualização e escopo. Verificar a resolução dos nomes e a escuta real antes de anunciar interceptação. |

A [ativação](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerContainer/ready) pode permanecer em espera sem rejeitar. Conferir separadamente [controle da página](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerContainer/controller) e [transição entre versões](https://web.dev/articles/service-worker-lifecycle). Um carregamento sem interceptação precisa continuar possível quando o perfil assim permitir.

## Retorno e contingência

Aplicar [B2 a B6](RCF.md) em cada microetapa. Antes de repetir uma operação verificar se ela já produziu efeito. Em falha de transporte, avaliar próxima origem permitida da mesma versão. Em falha de interpretação, preservar dados válidos e avaliar uma representação autorizada. Em incompatibilidade de esquema, recusar a combinação antes de publicá-la. Um recurso opcional indisponível pode autorizar limitação visível no modo progressivo. Esgotado o prazo de um essencial, mostrar a causa recuperável e oferecer nova tentativa sem descartar trabalho independente. Nenhuma tentativa dispensa integridade, origem ou autorização.

Para o progresso contar unidades lógicas aceitas na etapa, não o número de tentativas. Uma alternativa não aumenta o total nem conta duas vezes. Fixar o conjunto conhecido por etapa. Se surgirem dependências desconhecidas, iniciar etapa de descoberta e usar [progresso indeterminado](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/progress) até que o total seja defensável. Os quadros 14 a 16 do [estúdio](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/estudio/README.md) ilustram um caso com denominador conhecido.

## Procedência e migração

O histórico registra ISC em package.json na revisão bdaddc1 e o acréscimo de LICENSE com MPL 2.0 em e166bff. A cronologia não resolve por si só o alcance dos direitos. Preservar ambos e resolver a identificação com o titular antes da distribuição. O [estudo do canal](https://github.com/Appmite/cdn/blob/dev/CUSTO.md) separa os caminhos locais dos bytes de entrega. A revisão não instalou automações de governança, não mudou o conteúdo dos recursos e não aprovou renomeação, fallback ou release.

### Triagem dos arquivos de demonstração

O [inventário por caminho, objeto Git, tamanho e grupo](ACERVO-131e97d.tsv) cobre a árvore demo da revisão 131e97d, sem incluir o diretório de trabalho alterado. Para conferir, comparar as quatro colunas com a saída de git ls-tree -rzl 131e97d -- demo. A última coluna usa o diretório de assets ou frags. Os tamanhos são de blobs descomprimidos, não de transferência.

| Grupo | Caminhos | Bytes | Decisão de fronteira |
|---|---:|---:|---|
| img | 623 | 117.011.966 | Inclui arquivos de autoria e vídeo. Manter identidade e material de terceiros com a demonstração até identificar proveniência e uso. |
| scss | 29 | 112.621 | Campos, votação e editor misturam seletores e convenções da aplicação. Não promovê-los a controles públicos. |
| css | 10 | 190.000 | Saídas e mapas vinculados às fontes dessa demonstração. |
| js | 9 | 405.657 | Scripts de aplicação e dependências externas, sem autonomia demonstrada. |
| boot | 1 | 351 | Entrada histórica do exemplo de orquestração. |
| frags | 2 | 6.712 | O exemplo usa processamento no servidor. Não serve como exemplo estático independente. |

Há 672 objetos distintos para 674 caminhos e 117.727.307 bytes. Os pares flags/ikn.svg e flags/iml.svg, logo1024.png e logo2.png repetem 18.046 bytes. Já cover.psd e tutorial.psd concentram 58.433.629 bytes. Remover aliases não resolve o custo de empacotar originais. O uso em rede exige medição à parte.

Os caminhos de index.html com demos/assets/boot, dist/latest/boot.js e dist/stringTransform/stringTransform.js não coincidem com demo/assets/boot, dist/boot.js e dist/stringTransform.js observados. Mover o conjunto agora perpetuaria referências sem destino. Antes de transferir qualquer item, apontar consumidor e origem, verificar permissão de distribuição e resolver o grafo por URL no canal de destino. Reservar docs_site para exemplos reproduzíveis, site para identidade institucional e cdn para saídas aprovadas. Conservar as fontes de teste no produtor enquanto forem necessárias.
