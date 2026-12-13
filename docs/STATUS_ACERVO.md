# Estado do acervo — 2026-12-13

## Repositório
- Repositório: `juliomaster087-hub/layla-acervo`
- Catálogo: `catalog/provas.json`
- Manifesto: `catalog/ingestao.json`
- Fontes registradas: 14 — 6 ETEC, 5 IFSP e 3 ENEM.

## Atualização de permissões
Em 13/12/2026, o responsável pelo projeto confirmou expressamente que obteve permissões formais para ENEM/INEP, Centro Paula Souza/ETEC e IFSP, abrangendo armazenamento dos PDFs, processamento pelo Gemini, extração de questões e exibição na LAYLA.
- O documento de autorização não foi compartilhado nem inspecionado independentemente.
- Os registros usam `authorized_scope_user_confirmed`, para distinguir a confirmação recebida de uma verificação documental independente.
- A ingestão deve respeitar condições, atribuição, prazo, território, limites de redistribuição e eventuais direitos de terceiros previstos em cada autorização.
- Se uma autorização não cobrir determinado arquivo ou operação, esse item permanece bloqueado até esclarecimento.

## Inventário e pendências de conteúdo
### ETEC
- 2023.1, 2023.2, 2024.1, 2024.2, 2025.1 e 2025.2 registrados.
- Conferir individualmente cadernos e gabaritos, inclusive retificações.

### IFSP
- 2023.1: cadernos A/B e gabaritos finais identificados.
- 2024.1 e 2025.1: páginas oficiais e gabaritos finais identificados; links dos cadernos pendentes.
- 2025.2: documentos específicos ainda precisam ser identificados.
- 2026.1: cadernos Tipo 1/2 e gabaritos preliminares identificados; localizar gabarito final antes de validar respostas.

### ENEM
- 2023, 2024 e 2025: páginas oficiais registradas.
- Desmembrar provas por dia, cor, aplicação e gabarito, evitando duplicação de itens equivalentes.

## Estado do processamento
- Nenhum PDF foi processado pelo Gemini nesta etapa.
- Nenhuma questão foi extraída ou revisada.
- Nenhuma questão foi integrada aos simulados.
- O catálogo e manifesto agora registram a confirmação de autorização informada pelo responsável.
- Antes de processar em lote, validar que a configuração do Gemini e do ambiente permanece dentro dos termos aplicáveis e sem habilitar cobrança.

## Próximas tarefas
1. Completar URLs e identificar arquivos oficiais ainda ausentes.
2. Baixar apenas documentos cobertos pelas autorizações.
3. Processar por lotes pequenos, mantendo proveniência e página de origem.
4. Conferir gabaritos finais, anuladas e retificações.
5. Revisão humana das questões e explicações antes da publicação.
6. Integrar ao banco dos simulados em uma etapa separada.
