# Estudo de caso · prontidão com duas transferências

**Questão.** A resolução da promessa do lote permite liberar a interface integral? O [arquivo analisado](https://github.com/Appmite/boothtml/blob/fd33ecad956f742508a8de0d97d52793bb1cb523/src/batchLoad.js) foi executado em memória com Node 22.21.0, sem rede e sem modificar a aplicação.

## Procedimento reproduzível

Carregar o arquivo em contexto vm, com self isolado, TAG de teste, SUBGROUP igual a group, URLKEY igual a url e registradores de log inertes. Injetar fetch local que devolve a própria chave. Para slow, aguardar 40 ms. Para bad, rejeitar. Chamar self.batchLoad com identificador case, cópia nova da lista, transformação identidade e quarto argumento conforme a tabela. Capturar rejeições não tratadas, serializar o valor assim que resolver e observar até 100 ms, seguidos de mais 60 ms para registrar conclusões tardias. Repetir com lista nova, pois o carregador consome a original.

| Caso | Retorno observado na resolução | Implicação |
|---|---|---|
| slow, fast em série | slow e fast nessa ordem | Controle positivo limitado à transferência. |
| slow, fast em paralelo | Apenas fast. A conclusão de slow veio depois. | Entrega integral prematura. |
| Uma lista de alternativas bad, backup | Pendente em 100 ms. Apenas bad foi chamado. Erro “urls is not defined”. | O caminho de recuperação não consultou a alternativa. |
| Apenas bad | Pendente em 100 ms. Erro “e is not defined”. | A rejeição interna não resolveu o contrato do lote no prazo observado. |

O ensaio local demonstra que a promessa atual é insuficiente como condição de entrega integral. Não testa DOM, cache real, rede, registro ou ativação. Para homologar, repetir com pré-requisito que termina download antes de inicializar, ramo opcional independente, cache antigo e duas instâncias. Exigir B2 e B4 antes da transferência.

A [especificação HTML sobre scripts](https://html.spec.whatwg.org/multipage/scripting.html#the-script-element) distingue preparação e execução. O [ciclo de vida de service workers](https://web.dev/articles/service-worker-lifecycle) distingue registro, ativação e controle da página. A conclusão do registro em boot.ts não comprova, sozinha, controle no primeiro acesso.
