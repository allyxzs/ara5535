# 🪣 ARA 5535 · Planejador · Poços e Cisternas

[![CI](https://github.com/allyxzs/ara5535/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5535/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5535/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5535/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5535/)

## Sobre
Agent local-first e trilíngue para **Poços e Cisternas** no papel de **Planejador**. Planeje tarefas, prazos, orçamento e contagem regressiva.

- 🪣 Mapa de poços e cisternas
- 🪣 Diário de poços e cisternas
- 🪣 Perguntas sobre poços e cisternas
- 🪣 Próximos passos em poços e cisternas

## Print
![ARA 5535 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5535 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Ferramenta educativa: orientações gerais, sem substituir órgãos oficiais e profissionais.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5535.cr` with specs in `spec/ara5535_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
