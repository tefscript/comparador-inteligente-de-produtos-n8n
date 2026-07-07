# Comparador Inteligente de Pedidos — Comparação Automática de Pedidos via RAG

*[Read in English](README.en.md)*

Assistente que recebe pedidos de cotação por e-mail, em qualquer formato (PDF, Excel, imagem), extrai os itens solicitados e usa busca vetorial (RAG) para encontrar a correspondência exata de cada item no catálogo oficial de produtos, respondendo automaticamente com uma tabela comparativa.

*Nomes de empresa e dados sensíveis foram substituídos por dados fictícios por confidencialidade.*

## O problema

Cotações de clientes chegam por e-mail em formatos completamente diferentes: um PDF gerado direto de um ERP, um PDF que na verdade é uma imagem escaneada, uma planilha Excel, ou até uma foto de pedido tirada por celular. Em todos os casos, alguém precisa abrir o arquivo, entender o que está sendo pedido, e comparar cada item contra milhares de produtos do catálogo oficial para encontrar a correspondência certa, um trabalho manual, repetitivo e sujeito a erro.

## O que o assistente faz

- Recebe o e-mail e valida se o remetente pertence à empresa
- Identifica o tipo de anexo (imagem, PDF editável, PDF não editável/escaneado, Excel) e aciona o pipeline de extração correto para cada um
- Para arquivos não legíveis diretamente, aciona um worker de OCR dedicado (sub-workflow) que divide páginas, envia para o Azure Computer Vision, e faz o polling do resultado assíncrono
- Usa um agente de IA que atua como analista técnico de catálogo: identifica a classe funcional de cada item pedido (tubo, conexão, válvula etc) e busca, via RAG contra uma base vetorial (Qdrant), a correspondência exata no catálogo oficial — sem permitir que o modelo "invente" um código de produto que não existe
- Gera uma tabela comparativa (pedido do cliente x produto oficial encontrado) e responde automaticamente o e-mail com um rascunho contendo o anexo

## Arquitetura

```mermaid
flowchart TD
    EMAIL[E-mail com pedido de cotação] --> VALID{Remetente é da empresa?}
    VALID -->|não| REJECT[E-mail de acesso não autorizado]
    VALID -->|sim| TYPE{Tipo de anexo}

    TYPE -->|imagem| OCR[OCR Worker: sub-workflow]
    TYPE -->|PDF não editável/escaneado| OCR
    TYPE -->|PDF editável| EXTRACT_PDF[Extração direta de texto]
    TYPE -->|Excel| EXTRACT_XLS[Extração direta da planilha]

    OCR --> ITEMS[Lista de itens do pedido]
    EXTRACT_PDF --> ITEMS
    EXTRACT_XLS --> ITEMS

    ITEMS --> AGENT[Agente: Comparativo de Produtos]
    AGENT <-->|RAG - busca vetorial| QDRANT[(Qdrant: catálogo oficial)]
    AGENT --> TABLE[Tabela comparativa: pedido x catálogo]
    TABLE --> DRAFT[Rascunho de resposta com anexo]

    S3[(Catálogo de produtos - S3 xlsx)] -.sincronização periódica.-> EMBED[Embedding DB]
    EMBED -->|gera embeddings| QDRANT
```

## Stack técnica

| Camada | Ferramentas |
|---|---|
| Orquestração | n8n |
| IA / Agentes | Azure OpenAI, LangChain (n8n-nodes-langchain), agente com tool de busca vetorial |
| Busca vetorial / RAG | Qdrant, embeddings `text-embedding-3-large` |
| OCR | Azure Computer Vision (leitura assíncrona) |
| Extração de arquivo | PDF (texto e imagem), Excel |
| Armazenamento de origem | AWS S3 (catálogo de produtos) |
| Integração | Microsoft Graph API (leitura e resposta de e-mail) |

## Estrutura do repositório

```
workflows/   → os 3 fluxos exportados do n8n (JSON), descritos em workflows/README.md
```

## Decisões técnicas que valem destaque

- **RAG com restrição rígida de correspondência**: o agente é instruído a nunca inventar ou aproximar um código de produto — só aceita uma correspondência que venha explicitamente da consulta vetorial na base oficial, o que evita o problema clássico de alucinação em cenários de catálogo técnico.
- **Pipeline de extração ramificado por tipo de arquivo**: em vez de um único caminho genérico, cada formato de anexo (imagem, PDF legível, PDF escaneado, Excel) tem seu próprio tratamento, convergindo depois pra um formato único de item antes de chegar no agente.
- **OCR como sub-workflow reutilizável**: o worker de OCR é isolado em seu próprio fluxo, chamado via `executeWorkflow`, o que permite reuso e testes independentes do pipeline de extração de imagem/PDF escaneado.
- **Base vetorial atualizada de forma independente**: o fluxo `Embedding DB` roda separado, sob demanda, sincronizando o catálogo direto do S3 para o Qdrant sempre que o produto oficial muda, sem acoplar essa atualização ao fluxo principal de atendimento.

## O que eu aprendi / desafios

- Modelar um pipeline de extração que lida com formatos de entrada muito diferentes sem duplicar lógica
- Ajustar um agente de RAG para ser rígido o suficiente pra nunca alucinar em um domínio técnico onde um código errado tem custo real
- Lidar com APIs assíncronas de OCR (envio da imagem, espera, consulta do resultado por polling)
