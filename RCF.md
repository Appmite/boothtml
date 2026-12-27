# RCF · Boothtml · orquestração de inicialização

Este RCF especializado está subordinado ao [RCF global da organização Appmite](https://github.com/Appmite/RCF-transversal/blob/dev/RCF.md). Sua leitura, consulta e observância são obrigatórias em toda revisão. Em conflito prevalece o global. A revisão de impacto e as adaptações nos demais repositórios atingidos são condição de conclusão. Esta especificação define o destino e os critérios de aceite. O suporte comprovado depende das evidências indicadas.

## B1. Limite do App Shell

[boothtml #1](https://github.com/Appmite/boothtml/issues/1) define um coordenador independente, executável com tecnologias web nativas. O consumidor declara recursos, política, prontidão e ponto de transferência. Conserva renderização, hidratação, estado, rotas, identidade visual e ciclo de vida. O coordenador não decide negócio, impõe framework, injeta uma segunda aplicação ou reinicializa recursos do hospedeiro. Preparação local de um filho pode coexistir com a global mediante vínculo explícito, identidade por instância, prazo e resultado. Um filho não governa irmãos. Dispensar o coordenador não pode invalidar a biblioteca de layout.

## B2. Recursos e transferência

Inventariar por chave estável o proprietário, tipo, versão, origens autorizadas, grupo, precedências, condição de disponibilidade, prioridade, essencialidade, alternativas, política de repetição, prazo e descarte. Rejeitar ciclos, referência inválida, versão incompatível e dependência ausente antes de efeitos no ramo. Processar em paralelo só ramos independentes. Para cada dependência transitiva exigir prontidão comprovada antes de carregar, inserir, avaliar ou ativar o dependente. Respeitar ordem de folhas, módulos, interpretadores e runtimes. Não executar duas vezes recurso não idempotente.

| Fase | Condição observável de saída |
|---|---|
| Resolução | Grafo válido para o ramo e dono confirmado. |
| Transferência | Resposta utilizável e íntegra ou alternativa compatível. |
| Inserção e registro | Contexto correto confirmou a instalação com identidade única. |
| Inicialização | O recurso terminou sua própria preparação. |
| Prontidão | O sinal ou teste contratado demonstrou uso efetivo. Cache, download e registro isolados são insuficientes. |
| Entrega | Consumidor confirma a posse uma vez, sem desmontar conteúdo de outro proprietário. Descartar ouvintes e timers temporários. |

Pular fase inaplicável exige justificativa por tipo. Na estratégia progressiva, liberar o conjunto essencial e suas dependências, com estado observável dos adiáveis. Na integral, aguardar todos os selecionados, inclusive adiáveis. Cancelamento invalida respostas tardias e encerra somente os recursos sob posse da execução. Não declarar sucesso após timeout.

## B3. Modos de apresentação

Permitir interface HTML/CSS leve anterior à aplicação. Splash e skeleton são personalizáveis e opcionais para o orquestrador. A superfície do produto que exigir skeleton por G5 continua responsável por fornecê-lo. A política deve contemplar controle declarativo CSS sem script, controle programático isolado por JS/TS e combinação coordenada. No modo programático, distinguir sinalização e propriedade da aparência. A apresentação própria continua sob G3. Registrar exceção por capacidade técnica, com alternativa acessível, sem inventar prontidão a partir de uma animação.

## B4. Resiliência

Em cada etapa, preservar ramos válidos, diagnosticar falhas e tentar alternativas seguras e compatíveis dentro do orçamento. Registrar tentativa, causa, duração e efeitos, sem dados sensíveis. Distinguir recuperação comprovada, funcionamento parcial visível e falha terminal após esgotar alternativas. Não repetir indefinidamente nem mascarar falha essencial. Dar saída acessível se o splash falhar. Integridade, política de origem e precedências também se aplicam ao fallback. Testar bloqueio de script, worker indisponível, rede lenta, recurso corrompido, retorno fora de ordem, cancelamento e segunda montagem.

## B5. Perfis e aceitação

- HTML nativo e CSR — provar controle com e sem worker e ausência de framework. Testar CSS, JS e combinado nas duas estratégias.
- SSR, SSG e híbrido — preservar HTML útil, propriedade da hidratação e marcação inicial. Em Next/React, Nuxt/Vue, SvelteKit/Svelte, Astro e Angular, exigir sinal do ambiente e prova por modelo. Avaliar separadamente React, Vue, Svelte, Preact, microfrontends e integrações próprias.
- Avaliar Vite, divisão de código, Suspense, TanStack Query e React Router v7 somente como integrações opcionais. Para cada alvo registrar ponto de entrada, ciclo, evento, dono e liberação. Ausência de evidência deixa o alvo sem homologação.
- Fonte TypeScript, saída mínima minificada. Em cada release fixar alvo ECMAScript correspondente a cerca de dois anos antes da release, versão real do compilador e compatibilidade, evitando alias móvel sem prova. Aplicar G6 ao custo até a entrega.
- ORQEN é denominação em avaliação. Antes de mudar, inventariar nome de pacote, scripts, URLs, eventos, configuração, globais e consumidores. Exigir coexistência versionada, comparação e retorno. Nenhuma renomeação aprovada por este texto.

## B6. Sinais de prontidão

Distinguir o término de uma transferência, a disponibilidade de uma capacidade e a entrega aceita pelo consumidor. As políticas de liberação devem ser testadas separadamente. Aplicar os [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md) conforme a [matriz local](TRANSFERENCIA.md).

### B6.1 Integridade da indicação de progresso

No [protocolo de G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md), a superfície consumidora decide a representação da espera. O coordenador responde pela contagem de unidades lógicas confirmadas. Nenhum recurso pode ser contado novamente apenas por avançar na fila ou tentar outra origem. Distinguir ausência de trabalho, descoberta de denominador, transferência, validação de status e conteúdo, transformação e confirmação pelo consumidor. Uma resposta de etapa é estável depois de entregue. Trabalho tardio só pode produzir nova indicação identificada e autorizada. O [diagnóstico](DIAGNOSTICO.md) traz exemplos de recusa.

### B6.2 Separação da demonstração

A configuração consumida pelo coordenador tem de identificar as dependências da etapa. Somente o consumidor decide se uma falha de recurso opcional ainda permite entregar a experiência. A existência de arquivos em demo não os torna parte do carregamento inicial, da coleção de controles ou da distribuição. Conferir o [inventário histórico](DIAGNOSTICO.md) antes de migrar URLs. Ao diagnosticar origem ou etapa inválida, aplicar C1 global sem registrar conteúdo do manifesto ou parâmetros privados.

### B6.3 Prontidão e folha escolhida pelo consumidor

Aplicar o [contrato de temas](https://github.com/Appmite/RCF-transversal/blob/dev/TEMAS.md). A entrada mínima não descobre, baixa ou espera tema de terceiro. Somente os dois padrões integram o produto. Cada tema adicional permanece em arquivo externo próprio com os dois modos. O consumidor pode vinculá-lo diretamente, inclusive sem este coordenador. Não inferir caminho pela identidade, registrar catálogo ou persistir escolha em nome do usuário.

Caso o consumidor declare a folha como recurso da sua etapa, distinguir base legível, solicitação, disponibilidade e aplicação efetiva. Uma resposta de rede não comprova que o escopo foi aplicado. Respeitar sua política de falha, manter base utilizável e não anunciar êxito da extensão se o arquivo falhar. Testar chegada tardia, troca de escolha em voo, retirada, repetição e cache. A conclusão antiga não restaura escolha abandonada. A troca local de modo não cria novo pedido, monta controles ou reinicia progresso.

### B6.4 Falha, ordem de escolha e aceite do destinatário

Aplicar a [sequência de engenharia](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md) ao contrato de inicialização. Para cada recurso escolhido pelo consumidor registrar a geração da escolha, o proprietário, a condição de prontidão, o prazo e o resultado terminal. No vínculo direto sem coordenador não há sinal de sucesso inferido. A inspeção de conformidade visual permanece no consumidor.

| Estímulo | Progressiva | Integral |
|---|---|---|
| Base pronta e complemento adiado | Entregar os essenciais após confirmação. Informar que a extensão segue pendente. | Aguardar os selecionados sem declarar a aplicação pronta. |
| Falha do complemento selecionado | Conservar a base utilizável, informar falha e permitir retirada ou nova tentativa. Não desfazer entrega válida dos essenciais. | Não contar falha como êxito. Aguardar decisão do consumidor para repetir, abortar ou iniciar nova seleção explícita sem o complemento. Manter conteúdo de recuperação legível. |
| Escolha B substitui A e A chega por último | Invalidar a tentativa de A e manter B. | A entrega depende apenas do conjunto vigente e requer confirmação atual. |

Uma política que declara o complemento essencial à etapa do consumidor deve bloquear essa etapa em ambas as estratégias. Essa escolha não torna o arquivo externo obrigatório para o produto. Não somar tentativas ao total lógico nem reiniciar o progresso pela troca entre modos da mesma folha. Registrar na prova a diferença entre resposta recebida, folha aplicável, contexto efetivo e aceite único do destinatário.
