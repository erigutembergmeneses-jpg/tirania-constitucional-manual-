# A Tirania Constitucional — Portal Unificado

Site oficial: https://erigutembergmeneses-jpg.github.io/tirania-constitucional-manual-/

## Arquivos principais

- `index.html` — portal principal da obra.
- `mensagem-autor.mp3` — áudio da Mensagem do Autor (já existente na raiz).
- `Manual-Executivo-Tirania-Constitucional.pdf` — PDF do manual executivo (já existente na raiz).
- `materiais/index.html` — índice dos materiais metodológicos.
- `materiais/01-manual-metodologico/` ... `07-documentacao-complementar/` — pastas com os materiais.
- `.nojekyll` — evita processamento Jekyll.

## Migração dos arquivos do site `tirania-constitucional-ipi-saped`

Copie o conteúdo das pastas abaixo do repositório `tirania-constitucional-ipi-saped` para as pastas correspondentes em `materiais/` deste repositório:

- `01-manual-metodologico` → `materiais/01-manual-metodologico/`
- `02-matriz-codificacao` → `materiais/02-matriz-codificacao/`
- `03-scripts-calculo` → `materiais/03-scripts-calculo/`
- `04-protocolo-delphi` → `materiais/04-protocolo-delphi/`
- `05-fichas-e-formularios` → `materiais/05-fichas-e-formularios/`
- `06-arquitetura-api` → `materiais/06-arquitetura-api/`
- `07-documentacao-complementar` → `materiais/07-documentacao-complementar/`

Preserve os `index.html` gerados neste repositório (eles são a porta de entrada estilizada de cada pasta). Se houver conflito de nome, mantenha os `index.html` deste portal e copie os demais arquivos (PDFs, planilhas, scripts, Markdowns, imagens).

## Publicação

1. Enviar os arquivos para a branch `main`.
2. Em Settings > Pages, confirmar:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**
3. Aguardar a publicação.
4. Testar:
   - https://erigutembergmeneses-jpg.github.io/tirania-constitucional-manual-/
   - https://erigutembergmeneses-jpg.github.io/tirania-constitucional-manual-/materiais/
   - Cada um dos 7 cartões.

## Ajuste no PDF do livro (redução de QR Codes)

Para que o texto não fique pausado por muitos QR Codes:

1. Mantenha apenas **um QR Code principal**, apontando para:
   `https://erigutembergmeneses-jpg.github.io/tirania-constitucional-manual-/`
2. Substitua os QR Codes 02 e 03 por **links textuais** na nota de preservação digital.
3. Nos Capítulos 9 e 10, inserir nota única:

   > “Todos os materiais metodológicos, scripts, formulários e documentos complementares mencionados neste capítulo estão reunidos no menu **Materiais** do portal oficial da obra: https://erigutembergmeneses-jpg.github.io/tirania-constitucional-manual-/materiais/”
