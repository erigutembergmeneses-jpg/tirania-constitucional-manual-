# Relatório de auditoria técnica — A Tirania Constitucional

## Escopo
Conferência estática do conteúdo do ZIP recebido. Os caminhos foram comparados com os arquivos efetivamente presentes no pacote. Não equivale a teste HTTP em produção do GitHub Pages.

## Corrigido nesta versão
- Links do Apêndice B para as âncoras corretas da página principal: `a-obra`, `modelo-teorico` e `sobre-autor`.
- Links para os scripts existentes ajustados para `assets/ipi.py` e `assets/ipi.R`.
- Links para PDFs e materiais ausentes deixaram de apontar para arquivos inexistentes e passaram a informar que ainda não foram publicados.
- Endereço `contato@exemplo.org` removido por ser um endereço demonstrativo.
- Criada página `404.html` com retorno ao portal.

## Arquivos presentes e reconhecidos
- `index.html`
- `apendice-b.html`
- `Manual-Executivo-Tirania-Constitucional.pdf`
- `mensagem-autor.mp3`
- `capa.jpg`
- `assets/ipi.py`
- `assets/ipi.R`
- sete páginas de índice em `materiais/`

## Arquivos anunciados, mas ausentes no ZIP
- `assets/ficha-avaliacao-ipi.pdf`
- `assets/formulario-saped.pdf`
- `materiais/01-manual-metodologico/manual-ipi-saped-v1.md`
- `materiais/01-manual-metodologico/dicionario-variaveis.csv`
- cinco matrizes CSV em `materiais/02-matriz-codificacao/`
- `python/calcular_ipi.py`, `python/requirements.txt`, `r/calcular_ipi.R` em `materiais/03-scripts-calculo/`
- dois documentos Markdown em `materiais/04-protocolo-delphi/`
- dois documentos Markdown e um JSON em `materiais/05-fichas-e-formularios/`
- dois arquivos em `materiais/06-arquitetura-api/`
- dois documentos Markdown em `materiais/07-documentacao-complementar/`

## Áudio e imagem
- `mensagem-autor.mp3`: cabeçalho e fluxo reconhecidos como MP3; duração aproximada de 10 min e 1 s, mono, 44,1 kHz.
- `capa.jpg`: JPEG válido, 615 × 801 pixels. O arquivo está no pacote, mas não é referenciado pelo `index.html` atual.
- Não foi encontrada referência local à folha de estilos `css` nem ao script `js/app.js` na página principal. Esses arquivos existem, mas aparentam ser remanescentes não integrados.

## Pendências antes da publicação
1. Recuperar os arquivos ausentes do repositório de origem `tirania-constitucional-ipi-saped` ou fornecer as versões corretas.
2. Decidir se a capa deve ser exibida na página principal; se sim, integrar `capa.jpg` com texto alternativo.
3. Testar o áudio e os links em produção após publicar.
4. Confirmar que GitHub Pages está configurado para publicar a branch `main`, pasta `/ (root)`.
