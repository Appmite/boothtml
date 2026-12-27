# Boothtml · orquestração de inicialização

O escopo de destino é preparar recursos e transferir controle ao consumidor. Na [base fd33eca](https://github.com/Appmite/boothtml/tree/fd33eca), a entrada em src/boot.ts inicia um worker, src/worker/bootworker.js reúne configuração e solicita o registro do service worker. O carregador está em src/batchLoad.js. Demo, dist e vendor não constituem prova de suporte a um framework.

O [estudo de filas e falhas](ESTUDO.md) registra impedimentos reproduzidos no carregador. Não há perfil homologado neste ciclo. O tsconfig declara target es6 e module esnext. O script de teste declara ausência de teste. A divergência entre o campo ISC do manifesto e o arquivo de licença deve ser resolvida pelo titular antes de distribuir. A nomenclatura ORQEN continua em avaliação.

Consultar o [RCF especializado](RCF.md) e a [matriz das issues e frentes de trabalho](https://github.com/Appmite/RCF-transversal/blob/dev/IMPACTO.md).

## Autoria

Jean Carlo EM

## Repositório

[Appmite/boothtml](https://github.com/Appmite/boothtml)

## Licença

[Mozilla Public License 2.0](LICENSE)

A [revisão de prontidão e configuração](DIAGNOSTICO.md) registra nove ensaios, caminhos de worker, procedência das licenças e condições de recuperação.
