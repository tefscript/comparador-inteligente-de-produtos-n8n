# Fluxos

Cada arquivo abaixo é um workflow exportado do n8n. Para visualizar o canvas, importe o JSON em uma instância do n8n (`Import from File`) ou abra o arquivo em um visualizador de JSON para ler a lógica nó a nó.

**`Comparador_Inteligente_de_Pedidos_v2_0.json`**
Fluxo principal. Recebe o e-mail com o pedido de cotação, valida se o remetente pertence à empresa, identifica o tipo de anexo (imagem, PDF editável, PDF não editável, Excel) e direciona para a extração correta. Depois de extrair os itens, aciona o agente de IA que faz a correspondência técnica de cada item contra o catálogo oficial via busca vetorial, monta a tabela comparativa e responde o e-mail com um rascunho.

**`_Comparador_Inteligente_de_Pedidos__OCR_Worker.json`**
Sub-workflow dedicado ao OCR de imagens e PDFs não legíveis diretamente. Divide o arquivo em páginas, envia cada uma para o Azure Computer Vision (que processa de forma assíncrona), faz o polling do resultado, e trata casos como imagens que chegam em tamanho não aceito pelo OCR (redimensionamento automático). É chamado pelo fluxo principal via `executeWorkflow`, o que permite reuso e testes isolados.

**`_Comparador_Inteligente_de_Pedidos__Embedding_DB.json`**
Fluxo de manutenção da base vetorial. Busca o catálogo de produtos mais recente (planilha Excel) direto de um bucket S3, formata cada produto como um chunk de texto, gera os embeddings (`text-embedding-3-large` via Azure OpenAI) e grava tudo na coleção do Qdrant usada pelo agente do fluxo principal como fonte de verdade. Roda de forma independente, sob demanda, para manter a base sincronizada sempre que o catálogo oficial é atualizado.
