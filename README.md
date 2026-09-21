# Concession Searcher

## Objetivo

Desenvolver um sistema baseado em **Business Intelligence (BI)**, capaz de coletar, tratar e validar dados voltados a status e atualizações de concessões.

## Problema

Atualmente, as informações estão espalhadas e, muitas vezes, de maneira descentralizada, gerando:

- Atrasos no contato com clientes;
- Perda de oportunidades;
- Maior tempo de busca por informações;
- Grande volume de informações para validação manual.

## Solução

O sistema centralizará as informações, trazendo benefícios opostos aos pontos citados acima, possibilitando:

- Melhor acesso aos dados;
- Consultas mais rápidas;
- Centralização das informações;
- Redução do tempo de busca;
- Dupla checagem das informações, realizada tanto por humanos quanto por IA.

Em um estudo prévio, as informações coletadas passarão por processos de validação antes de serem disponibilizadas aos analistas.

## Pontapé Inicial

A princípio, o sistema realizará buscas na internet em sites de notícias e outras fontes relevantes, dando prioridade a informações provenientes de fontes confiáveis.

As informações encontradas serão avaliadas e classificadas para posterior envio e confirmação por analistas.

# Fluxo Simplificado

```text
┌──────────────────────┐
│       Coleta         │
└──────────────────────┘
           │
           ▼
Será realizada em sites de notícias e outras fontes relevantes.
           │
           ▼
┌──────────────────────┐
│      Tratamento      │
└──────────────────────┘
           │
           ▼
Tratamento dos dados recebidos em formatos como HTML, Markdown e XML.
           │
           ▼
┌──────────────────────┐
│      Extração        │
└──────────────────────┘
           │
           ▼
Extração do conteúdo textual quando forem recebidos formatos
como HTML, Markdown, XML ou PDF.
           │
           ▼
┌──────────────────────┐
│      Validação       │
└──────────────────────┘
           │
           ▼
Além das validações convencionais, como IF e Switch,
haverá utilização de Inteligência Artificial (IA).
           │
           ▼
┌──────────────────────┐
│     Confirmação      │
└──────────────────────┘
           │
           ▼
Ao final da validação, os dados considerados corretos e
certificados serão encaminhados aos analistas.
           │
           ▼
┌──────────────────────┐
│   Salvar informação  │
└──────────────────────┘
           │
           ▼
Armazenamento das informações em banco de dados,
como PostgreSQL, MariaDB, MongoDB, entre outros.
           │
           ▼
┌──────────────────────┐
│   Expor informação   │
└──────────────────────┘
           │
           ▼
As informações poderão ser disponibilizadas por meio
de exportação de arquivos e integração com o Power BI.
```

## Resumo do Fluxo

```text
Coleta
  ↓
Tratamento
  ↓
Extração
  ↓
Validação
  ↓
Confirmação
  ↓
Banco de Dados
  ↓
Exposição dos Dados
  ↓
Power BI / Exportação
```

## Tecnologias e Componentes Previstos

- **Coleta:** Web Scraping / APIs / mecanismos de busca;
- **Tratamento:** Processamento e normalização de dados;
- **Extração:** HTML, Markdown, XML e PDF;
- **Validação:** Regras convencionais + Inteligência Artificial;
- **Banco de Dados:** PostgreSQL, MariaDB ou MongoDB;
- **Visualização:** Power BI;
- **Exportação:** Arquivos estruturados para utilização externa.