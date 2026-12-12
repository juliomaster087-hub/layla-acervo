# Catálogo de fontes

O arquivo `provas.json` é a fonte estruturada do inventário.

## Campos
- `id`: identificador estável do processo/edição.
- `track`: ETEC, IFSP ou ENEM.
- `institution`, `year`, `edition`: identificação da fonte.
- `sourceUrl`: página oficial do processo ou arquivo.
- `examUrl`, `examAUrl`, `examBUrl`: links diretos para cadernos, quando conferidos.
- `answerKeyUrl`, `answerKeyAUrl`, `answerKeyBUrl`: links diretos para gabaritos.
- `sourceStatus`: estado da localização da fonte.
- `assetsStatus`: estado dos arquivos individuais.
- `rightsStatus`: estado de autorização de uso.
- `lastReviewedAt`: data da última revisão do registro.

## Convenções
Não inferir links ausentes. Uma página que lista documentos não significa que cada arquivo individual já foi capturado. Registrar retificações e versões de caderno separadamente. Não misturar aplicação regular, reaplicação, PPL, acessibilidade ou edições semestrais.
