# Direitos, ingestão e curadoria

## Confirmação recebida
Em 13/12/2026, o responsável pelo projeto confirmou que obteve permissões formais para ENEM/INEP, Centro Paula Souza/ETEC e IFSP, incluindo armazenamento de PDFs, processamento pelo Gemini, extração de questões e exibição na LAYLA. A documentação não foi compartilhada nem inspecionada independentemente. Por isso, os metadados usam o estado `authorized_scope_user_confirmed`, não uma declaração de auditoria jurídica independente.

## Limites operacionais
- Aplicar somente às instituições, edições, documentos, operações e períodos efetivamente cobertos por cada autorização.
- Preservar atribuição e avisos exigidos pelos titulares.
- Verificar separadamente conteúdos de terceiros incorporados às provas (textos, fotografias, charges, mapas e gráficos).
- Não publicar PDFs ou questões quando a autorização específica não cobrir a operação.
- Registrar data, versão, fonte, página e status de revisão de cada item.
- Não incluir dados pessoais de candidatos.

## Fluxo de ingestão
1. Identificar a página oficial e a edição exata.
2. Confirmar que a autorização cobre o documento e a operação pretendida.
3. Identificar caderno, dia, cor, turno, aplicação e gabarito.
4. Baixar e armazenar os documentos autorizados em local apropriado; não usar o repositório público como depósito de PDFs sem necessidade.
5. Processar em lotes pequenos, com proveniência e referência de página.
6. Extrair enunciados, alternativas, imagens e metadados somente dentro do escopo autorizado.
7. Conferir gabaritos finais, retificações e questões anuladas.
8. Submeter extração, classificação e explicação à revisão humana.
9. Integrar ao banco de simulados somente itens aprovados.

## Estados padronizados
- `not_checked`: ainda não conferido.
- `official_page_found`: página institucional localizada.
- `official_file_link_verified`: arquivo aberto e correspondência conferida.
- `authorized_scope_user_confirmed`: responsável confirmou que há autorização formal para o escopo registrado; evidência não inspecionada independentemente.
- `rights_cleared`: autorização documental conferida por responsável designado para o uso específico.
- `pending_review`: análise pedagógica ou humana pendente.
- `reviewed`: revisão concluída e registrada.

## IA, segurança e custos
- Manter chaves e credenciais somente em secrets do servidor.
- Não incluir dados pessoais de candidatos nos prompts.
- Verificar os termos aplicáveis ao uso do provedor e ao público-alvo.
- Não habilitar billing, cartão ou fallback pago. Ao atingir limites gratuitos, pausar o processamento.
