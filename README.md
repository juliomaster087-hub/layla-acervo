# LAYLA — Acervo de provas

Repositório público de **referências oficiais, metadados e curadoria** de provas anteriores para as trilhas ENEM, ETEC e Instituto Federal (IFSP como primeira referência).

> **Este repositório não redistribui PDFs de provas.** Os documentos continuam hospedados nas páginas oficiais de suas instituições. Acesso público a um PDF não significa autorização para republicá-lo.

## Objetivos
- Organizar provas e gabaritos por instituição, ano, edição e caderno.
- Manter links oficiais rastreáveis e registrar quando foram conferidos.
- Preparar metadados para análise pedagógica (disciplina, assunto, habilidade e dificuldade).
- Registrar separadamente o estado de processamento, revisão humana e direitos de uso.

## Estrutura
- `catalog/provas.json`: catálogo estruturado de fontes e documentos.
- `catalog/ingestao.json`: manifesto legível por máquina com links oficiais, disponibilidade dos PDFs e contrato de extração para a futura IA.
- `docs/DIREITOS_E_CURADORIA.md`: regras de uso, ingestão e revisão.
- `docs/STATUS_ACERVO.md`: estado atual e próximas etapas.
- `metadata/`: metadados pedagógicos revisados, quando houver base para publicá-los.
- `analysis/`: relatórios agregados e estatísticas próprias, sem reproduzir conteúdo protegido.

## Status inicial
14 registros de fontes (6 ETEC, 5 IFSP e 3 ENEM) foram migrados do catálogo de desenvolvimento da LAYLA. O manifesto `catalog/ingestao.json` organiza os documentos identificados e sinaliza os links individuais ainda pendentes. Os PDFs não foram copiados nem processados; os direitos de uso e redistribuição permanecem **não verificados**. O IFSP 2026.1 agora tem links para os cadernos integrados Tipo 1/2 e gabaritos preliminares, identificados separadamente.

## Regras de segurança
- Não enviar chaves de API, tokens, dados pessoais ou credenciais para este repositório.
- Não adicionar PDFs, imagens de questões, enunciados, alternativas ou textos-base sem autorização documentada.
- Não ativar serviços pagos, cartões ou faturamento para manter este acervo.
- A análise automatizada não substitui conferência humana.
