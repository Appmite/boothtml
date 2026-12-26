# Transferência de controle e compatibilidade

A [prova sobre batchLoad](ESTUDO.md) distingue conclusão parcial e integral. O [protótipo de conjunto](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/README.md) ilustra as etapas nas páginas 5 a 7 de cada sequência. Uma tela de progresso não decide prontidão.

## Caso com trabalho concorrente

A é o estilo essencial, B o módulo que depende de A, C uma imagem adiável sem dependência. A e C podem iniciar juntos. Simular C concluindo primeiro e por último. Nenhum sucesso de C libera B antes de A. O consumidor confirma o uso de B depois da avaliação. C só é adiável na política progressiva.

| Evento | Progressiva | Integral |
|---|---|---|
| C pronta antes de A | Manter interface inicial. | Manter interface inicial. |
| A e B prontas, consumidor apto, C pendente | Entregar a parte útil e identificar trabalho restante. | Aguardar C. |
| C falha após alternativas | Sinalizar limitação, manter parte útil. | Informar impossibilidade de entrega integral e oferecer recuperação. |
| A falha e alternativa válida está disponível | Verificar compatibilidade antes de prosseguir para B. | Mesma precedência e orçamento. |
| Cancelamento seguido de nova tentativa | Invalidar a geração anterior. | Recusar prontidão atrasada de qualquer ramo antigo. |

Depois da confirmação, liberar inscrições, observadores e temporizadores próprios sem desmontar a interface entregue. Repetir com duas ilhas independentes, um filho lento, um filho sem coordenação e um filho cujo pai desaparece. Identificar dono e prazo de cada sinal. Acordo de participação por vínculo, sem descoberta de autoridade pela posição visual.

## O que cada integração realmente informa

- [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event) não assegura a conclusão das imagens e de todo script assíncrono. No perfil nativo, combinar marcação disponível e condição do recurso escolhido.
- [React Suspense](https://react.dev/reference/react/Suspense) atua sobre fontes que participam da suspensão. Uma fronteira visível não informa conclusão global. O hospedeiro confirma sua hidratação. Preservar HTML útil em SSR ou SSG.
- [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults) pode atualizar dados em segundo plano. Não reabrir a inicialização inteira ao revalidar uma consulta já utilizável.
- [React Router](https://reactrouter.com/start/framework/pending-ui) distingue navegação e ações locais. Uma transição posterior pertence à rota. Em Vite, obter o recurso por manifesto do produtor. O bundler não informa prontidão de negócio.
- Para os [demais ambientes](https://github.com/Appmite/RCF-transversal/blob/dev/PESQUISA.md) vincular confirmação a cada raiz consumidora. Uma ilha Astro pronta não certifica a página inteira. Sem worker, repetir o mesmo grafo e verificar entrega única.

## Provas e nome

C1, C2 e C4 governam geração, cancelamento e isolamento. C3 e C8 exigem medir bytes até a primeira superfície útil e até a entrega integral, requisições e trabalho posterior. C5 incide sobre ações de nova tentativa dentro de formulário, sem submissão involuntária. C6 e C7 exigem texto perceptível, foco recuperável e alternativa sem animação. Cruzar CSS, controle programático e combinado com ambas as políticas, com e sem worker. CSS sozinho pode representar a espera, mas não certificar o resultado de uma promessa. Anunciar limitação por capacidade.

Na base inspecionada, package.json declara boothtml 1.0.0, index.js, descrição associada a Preact, repositório e bugs em JeanCarloEM/boothtml, homepage boothtml.jcem.pro e licença ISC. LICENSE contém MPL 2.0. A árvore local tem trabalho prévio. Resolver a divergência com o titular antes de distribuir. Conferir URLs antigas, consumidores externos, nomes de scripts, eventos, worker, self.batchLoad e artefatos contra a versão realmente usada. ORQEN permanece candidato. Em eventual transição, preservar resolução antiga, colisões diagnosticáveis e retorno à versão aceita. Nenhuma troca de pacote, URL ou licença foi efetuada.
