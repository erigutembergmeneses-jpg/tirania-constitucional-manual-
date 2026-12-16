# Manual metodológico preliminar — IPI-SAPED

## Versão 1.0 — Documento de trabalho

**Obra-base:** *Tirania Constitucional* — Erigutemberg Meneses
**Objeto:** Índice de Preservação Institucional (IPI) e Sistema de Alerta Precoce para Erosão Democrática (SAPED)
**Status:** **PRELIMINAR — NÃO VALIDADO EMPIRICAMENTE**

> **Aviso de leitura obrigatório.** Conforme a Conclusão da obra-base (p. 281-282), o IPI e o SAPED **não são instrumentos empíricos validados, nem possuem capacidade preditiva comprovada até o fechamento do livro**. Não houve consulta Delphi concluída, nem base de dados de painel estatisticamente testada. Os pesos atribuídos às dimensões do IPI e os gatilhos do SAPED são **hipóteses de trabalho / desenhos conceituais** que exigem validação empírica, auditoria externa e ciência aberta. A arquitetura de alerta precoce não é um oráculo capaz de impedir a erosão; é um convite metodológico para que a ciência política e o direito constitucional desenvolvam a capacidade de identificar sinais vitais antes que o colapso se consuma.

---

## 1. Problema, conceito e tese

### 1.1 Problema de pesquisa

Como é possível que governos eleitos democraticamente utilizem o poder recebido das urnas para destruir as instituições que garantem a própria democracia?

### 1.2 Conceito central: tirania constitucional

A tirania constitucional é uma **categoria de síntese**. Ela articula:

- a **dimensão jurídico-formal**: uso de competências formais, da Constituição e de procedimentos formais como instrumentos de concentração de poder — a *weaponização da legalidade*;
- a **dimensão político-institucional**: deterioração cumulativa do pluralismo.

A erosão democrática contemporânea ocorre quando a Constituição e os procedimentos formais deixam de ser limites ao poder e passam a ser instrumentalizados como armas de concentração de poder. O governo conquista a **legitimidade de origem** nas urnas, mas rompe o **dever fiduciário** ao usar essa maioria para capturar freios e contrapesos, esvaziando a democracia por dentro, sem jamais deixar de cumprir o rito formal da lei.

### 1.3 Modelo da dupla dimensão da legitimidade democrática

| Dimensão | Conteúdo | Consequência da ruptura |
|---|---|---|
| Legitimidade de origem | Vitória eleitoral; mandato conferido pelas urnas | Por si só, não transfere a propriedade do Estado |
| Legitimidade de exercício | Exercício do poder dentro dos limites constitucionais, respeitando freios, direitos e o dever fiduciário | A ruptura caracteriza a tirania constitucional, mesmo com rito formal preservado |

**Metáfora do governo como fiduciário:** o mandato é temporário; o patrimônio institucional pertence ao povo e às gerações futuras. O governo administra, não possui, o Estado.

### 1.4 Tese operacional do manual

Se a tirania constitucional é gradual, cumulativa e formalmente legal, ela **deve deixar rastros observáveis antes do colapso**: mudanças em nomeações, mandatos, orçamentos, fiscalização, liberdade de imprensa, participação e cultura constitucional. O IPI mede o **estoque** de preservação institucional. O SAPED monitora a **variação** e os **sinais vitais** desse estoque.

---

## 2. Arquitetura geral: IPI + SAPED

| Instrumento | Pergunta que responde | Natureza | Unidade de análise |
|---|---|---|---|
| **IPI** — Índice de Preservação Institucional | Quão preservadas estão as instituições democráticas neste país, neste ano? | Índice composto, transversal + painel anual | País-ano |
| **SAPED** — Sistema de Alerta Precoce para Erosão Democrática | Há sinais de deterioração acelerada que justificam atenção, verificação e resposta? | Sistema de monitoramento, gatilhos e protocolos de verificação | País, em janelas trimestral / semestral / anual |

**Regra de ouro:** o SAPED **não declara** erosão nem colapso. Ele dispara **alertas para verificação** — checagem de fonte, triangulação, process-tracing e, quando cabível, avaliação por painel de especialistas.

---

## 3. O IPI — Índice de Preservação Institucional

### 3.1 Definição

O IPI é uma ferramenta para medir a saúde das instituições democráticas de um país, a partir de dimensões de independência judicial, independência do Legislativo, controle do Executivo, participação / sociedade civil e cultura constitucional.

### 3.2 Dimensões e pesos — HIPÓTESES DE TRABALHO (v1.0)

> Os pesos abaixo reproduzem a proposta do Capítulo 9 / Capítulo 14 (IPI-Global) do manuscrito. **São hipóteses de trabalho, não estimativas validadas.** A validação futura deve testar pesos alternativos por análise de sensibilidade e por consulta Delphi concluída.

| Código | Dimensão | Peso v1.0 (hipótese) | Interpretação |
|---|---|---|---|
| D1 | Independência Judicial | 25% | 0,25 |
| D2 | Independência do Legislativo | 20% | 0,20 |
| D3 | Controle do Executivo | 15% | 0,15 |
| D4 | Participação e Sociedade Civil | 20% | 0,20 |
| D5 | Cultura Constitucional | 20% | 0,20 |
| **Total** | — | **100%** | Soma dos pesos = 1,00 |

### 3.3 Fórmula do IPI

Normalizar cada indicador para a escala **0–100**, em que 100 = preservação máxima observada / teoricamente esperada e 0 = ausência de preservação.

Para cada dimensão `d`:

```
D_d = média simples dos indicadores normalizados da dimensão d
```

Índice final:

```
IPI = 0,25*D1 + 0,20*D2 + 0,15*D3 + 0,20*D4 + 0,20*D5
```

**Regras de agregação (v1.0):**

1. Nenhuma dimensão pode ser compensada integralmente por outra sem registro: toda queda ≥ 15 pontos em uma dimensão em 12 meses deve ser sinalizada no relatório, mesmo que o IPI total se mantenha estável.
2. Se mais de 1/3 dos indicadores de uma dimensão estiverem ausentes, a dimensão deve ser marcada como **imputada / incompleta** e não deve ser apresentada como medida precisa.
3. Países sem dados completos recebem **imputação por regressão**, validada por análise de sensibilidade — conforme proposta do IPI-Global no manuscrito. A imputação deve ser documentada indicador por indicador.

### 3.4 Faixas de leitura — PROPOSTA CONCEITUAL (não calibrada)

| Faixa do IPI | Leitura preliminar | Ação sugerida |
|---|---|---|
| 80–100 | Preservação robusta | Monitoramento de rotina |
| 60–79 | Preservação moderada / atenção | Aprofundar dimensões mais fracas |
| 40–59 | Preservação fragilizada | Verificação reforçada; acionar SAPED |
| 20–39 | Erosão avançada | Alerta; process-tracing; painel de especialistas |
| 0–19 | Colapso institucional provável / consumado | Documentação, denúncia qualificada, arquivo para responsabilização |

> As faixas são **propostas conceituais**. Não devem ser usadas como pontos de corte preditivos até calibração empírica com casos históricos (ex.: Venezuela, Hungria, Turquia, Rússia, Alemanha, Uruguai, Costa Rica, África do Sul, Polônia).

### 3.5 Indicadores do IPI (resumo)

O detalhamento variável por variável está em `dicionario-variaveis.csv`, que acompanha este manual.

**D1 — Independência Judicial (25%):** nomeação de juízes (V-Dem), estabilidade no cargo (V-Dem), capacidade de decidir contra o governo (V-Dem), orçamento autônomo (WJP), transparência e código de conduta (produção própria).

**D2 — Independência do Legislativo (20%):** freios e contrapesos (V-Dem), eficácia da fiscalização (V-Dem), transparência orçamentária (Open Budget Survey / Open Budget Index), ausência de corrupção (TI CPI).

**D3 — Controle do Executivo (15%):** limites ao poder do Executivo (V-Dem), autonomia de órgãos de controle (V-Dem), liberdade de imprensa (Freedom House), Estado de Direito (WJP).

**D4 — Participação e Sociedade Civil (20%):** participação eleitoral (*voter turnout*), mecanismos de participação direta (V-Dem), liberdade de associação (V-Dem), confiança nas instituições (Latinobarômetro, Afrobarômetro, Eurobarômetro).

**D5 — Cultura Constitucional (20%):** apoio à democracia (World Values Survey), rejeição de governos autoritários (WVS), confiança na imprensa (WVS), educação cívica (existência de disciplina obrigatória nas escolas).

**Fontes-base:** V-Dem, Freedom House, Transparency International (CPI), World Justice Project (WJP), World Values Survey (WVS), Latinobarômetro / Afrobarômetro / Eurobarômetro, Open Budget Survey e produção própria para indicadores sem fonte internacional consolidada.

---

## 4. O SAPED — Sistema de Alerta Precoce para Erosão Democrática

### 4.1 Função

O SAPED detecta **sinais vitais de deterioração** antes que o colapso se consuma, combinando:

1. variação do IPI e de suas dimensões;
2. eventos institucionais observáveis (reformas, nomeações, mudanças orçamentárias, ataques à imprensa, restrições à sociedade civil);
3. sinais de discurso e de mobilização (com análise de redes e sentimentos como **proposta de arquitetura**, não como validação já realizada);
4. verificação humana qualificada.

### 4.2 Gatilhos — HIPÓTESES DE TRABALHO (v1.0)

> Os gatilhos abaixo são **hipóteses de trabalho**. Nenhum gatilho, isolado, prova erosão. Todo gatilho dispara **verificação**, não condenação.

| Código do gatilho | Sinal | Janela | Nível inicial sugerido |
|---|---|---|---|
| SAPED-G1 | Queda do IPI ≥ 10 pontos em 12 meses | 12 meses | Amarelo |
| SAPED-G2 | Queda ≥ 15 pontos em uma única dimensão em 12 meses | 12 meses | Amarelo |
| SAPED-G3 | Dois ou mais gatilhos de eventos em 6 meses (ver § 4.3) | 6 meses | Laranja |
| SAPED-G4 | Queda do IPI ≥ 20 pontos em 24 meses | 24 meses | Laranja |
| SAPED-G5 | Queda simultânea em D1 + D2 + D3 no mesmo ano | 12 meses | Vermelho — verificação prioritária |
| SAPED-G6 | Evento crítico único com evidência forte (ex.: captura de corte constitucional por mudança de composição + mandato) | Evento | Vermelho — verificação imediata |

### 4.3 Eventos observáveis que alimentam o SAPED

- Mudança nas regras de nomeação / composição de cortes superiores ou órgãos de controle.
- Encurtamento, alongamento ou renovação extraordinária de mandatos.
- Corte ou contingenciamento do orçamento autônomo do Judiciário, do Legislativo, do Ministério Público ou de órgãos de controle.
- Restrições legais ou administrativas à imprensa, a ONGs, a universidades ou a protestos.
- Mudanças eleitorais que reduzem competitividade ou fiscalização.
- Concentração de poderes emergenciais sem controle judicial/legislativo efetivo.
- Ataques sistemáticos de autoridades à legitimidade de cortes, imprensa ou oposição.

Cada evento deve ser registrado com: data, fonte primária, texto da norma / decisão, ator responsável, dimensão do IPI afetada e grau de confiança da fonte.

### 4.4 Níveis de alerta

| Nível | Significado | Resposta mínima |
|---|---|---|
| **Verde** | Sem variação relevante | Monitoramento de rotina |
| **Amarelo** | Sinal de deterioração a verificar | Checagem de fonte + triangulação; nota técnica curta |
| **Laranja** | Sinais convergentes | Process-tracing; relatório ampliado; consulta a especialistas |
| **Vermelho** | Sinais fortes / convergentes / evento crítico | Verificação imediata; painel de especialistas; documentação preservada |

### 4.5 Protocolo de verificação (obrigatório antes de qualquer divulgação)

1. **Fonte primária:** localizar o texto da norma, decisão, orçamento ou dado oficial.
2. **Triangulação:** confirmar com pelo menos duas fontes independentes.
3. **Contexto:** verificar se a mudança é isolada ou parte de sequência (process-tracing).
4. **Contrafactual:** registrar explicações alternativas (ex.: reforma técnica legítima, ajuste fiscal geral).
5. **Graduação:** atribuir nível de confiança (alta / média / baixa) a cada sinal.
6. **Registro:** manter trilha de auditoria — quem coletou, quando, fonte, decisão de alerta.

**Vedado:** divulgar alerta vermelho com base em única fonte secundária, rede social sem confirmação ou indicador imputado sem aviso de imputação.

---

## 5. Desenho de pesquisa: QCA + process-tracing (estudo de caso comparado)

O manuscrito propõe, como agenda de validação, a combinação de **QCA (Qualitative Comparative Analysis)** com **process-tracing**, em desenho de análise mista.

### 5.1 QCA — para que serve

A QCA demonstra **regularidade das combinações causais**: quais combinações de condições são necessárias / suficientes para a contenção ou para a erosão.

Condições a calibrar na QCA futura (exemplos do manuscrito, cap. 14):

- Independência judicial forte.
- Legislativo com fiscalização efetiva.
- Sociedade civil mobilizada.
- Imprensa livre.
- Cultura constitucional de apoio à democracia.
- Restrições orçamentárias / transparência.

**Limite reconhecido no manuscrito:** a QCA futura deve incluir um N maior (30–50 países), para não ignorar dinâmicas do Sul Global ou da Ásia, viés presente na seleção Brasil + casos europeus.

### 5.2 Process-tracing — para que serve

O process-tracing demonstra a **plausibilidade do mecanismo**: como, passo a passo, a captura de freios e contrapesos ocorreu (ou foi contida) em um caso concreto.

Passos mínimos:

1. Formular a hipótese de mecanismo (ex.: captura judicial → enfraquecimento da fiscalização → concentração de poder).
2. Identificar observáveis implicados em cada elo da cadeia.
3. Coletar evidências por elo (normas, decisões, votações, orçamentos, declarações).
4. Testar explicações rivais para cada elo.
5. Concluir com grau de confiança por elo e para a cadeia como um todo.

### 5.3 Casos de referência do manuscrito (para calibração futura)

- **Resiliência / reversão:** Alemanha, Uruguai, Costa Rica, África do Sul, Polônia (reversão parcial).
- **Erosão / colapso:** Venezuela, Hungria, Turquia, Rússia.
- **Caso central:** Brasil.

Nenhum caso deve ser usado como “prova” isolada do IPI ou do SAPED antes da calibração comparada.

---

## 6. Protocolo Delphi (proposta — NÃO CONCLUÍDO)

> No fechamento do livro, **não houve consulta Delphi concluída**. Esta seção é o protocolo a ser executado na fase de validação, não um resultado.

### 6.1 Objetivo

Validar pesos do IPI, gatilhos do SAPED, faixas de leitura e indicadores, por consenso qualificado de especialistas.

### 6.2 Painel proposto (IPI-Global, cap. 14)

- 10 juízes aposentados.
- 10 cientistas políticos.
- 10 jornalistas.
- De 20 países.

### 6.3 Rodadas

| Rodada | Conteúdo | Produto |
|---|---|---|
| 1 | Avaliação dos pesos, indicadores e gatilhos v1.0; sugestões de inclusão / exclusão | Lista revisada + justificativas |
| 2 | Reavaliação à luz das medianas e dos argumentos anonimizados da Rodada 1 | Convergência / dissenso mapeado |
| 3 (se necessária) | Fechamento de dissensos persistentes | Pesos v2.0 + registro de dissenso |

### 6.4 Regras

- Anonimato entre painelistas nas rodadas.
- Registro integral de dissensos — consenso forçado é vedado.
- Critério de consenso a definir *ex ante* (ex.: ≥ 70% de concordância em escala de acordo) e registrado antes da Rodada 1.
- Nenhum resultado Delphi deve ser apresentado como validação empírica do IPI sem a análise de sensibilidade e o teste com dados de painel.

---

## 7. Coleta, codificação e qualidade dos dados

### 7.1 Unidade e período

- **Unidade:** país-ano (IPI) + evento datado (SAPED).
- **Período recomendado:** a definir por disponibilidade de fontes (V-Dem, WJP, etc.), com cobertura mínima documentada por país.

### 7.2 Codificação

- Cada variável do `dicionario-variaveis.csv` tem: código, nome, dimensão, indicador, fonte, escala original, escala normalizada, regra de normalização, tratamento de ausentes e observações.
- Toda codificação deve ter: codificador, data, fonte primária e nota de dúvida.
- Amostra de 10% deve ser **duplamente codificada** por segundo codificador, com taxa de concordância reportada.

### 7.3 Tratamento de ausentes

1. Registrar o motivo da ausência (não coletado / não publicado / não aplicável).
2. Imputação por regressão somente quando documentada e sinalizada.
3. Análise de sensibilidade: recalcular o IPI com e sem imputação e reportar a diferença.

### 7.4 Reprodutibilidade

- Scripts de cálculo versionados (ver pasta `03-scripts-calculo`).
- Dicionário de variáveis versionado (este manual + CSV).
- Dados brutos, dados tratados e *log* de decisões preservados.
- Nenhum número do IPI deve ser publicado sem o dicionário e o script correspondentes à mesma versão.

---

## 8. Limitações declaradas (não remover das versões futuras)

1. IPI e SAPED são **propostas conceituais**, não instrumentos validados.
2. Pesos e gatilhos são **hipóteses de trabalho**.
3. Não há Delphi concluído nem painel testado estatisticamente.
4. A análise de redes e sentimentos mencionada no livro é **proposta de arquitetura**; sua validação exige parcerias com cientistas de dados, processamento de *machine learning* e acesso a APIs pagas de redes sociais.
5. A QCA demonstra regularidade de combinações; o process-tracing demonstra plausibilidade de mecanismo. Nenhum dos dois, isolado, prova causalidade definitiva.
6. Viés de seleção: a aplicação ilustrativa Brasil + casos europeus pode ignorar dinâmicas do Sul Global e da Ásia.
7. O SAPED não prevê colapso; ele organiza sinais para verificação humana.

---

## 9. O que a v2.0 deve conter (agenda)

- [ ] Consulta Delphi concluída + pesos v2.0.
- [ ] Calibração das faixas com casos históricos.
- [ ] Teste QCA com N = 30–50 países.
- [ ] Process-tracing completo em pelo menos 3 casos contrastantes.
- [ ] Análise de sensibilidade publicada (pesos, imputação, agregação).
- [ ] Auditoria externa do código e dos dados.
- [ ] Relatório de reprodutibilidade.

---

## 10. Como citar

> MENESES, Erigutemberg. *Tirania Constitucional*. Manual metodológico preliminar IPI-SAPED, v1.0. Documento de trabalho — não validado empiricamente. Acompanha `dicionario-variaveis.csv`.

---

## Anexo A — Checklist de publicação de uma edição do IPI

- [ ] Dicionário de variáveis na mesma versão do manual.
- [ ] Script de cálculo versionado e executável.
- [ ] Tabela país-ano com fontes por célula ou por indicador.
- [ ] Coluna de imputação / incompletude.
- [ ] Análise de sensibilidade.
- [ ] Notas de verificação do SAPED (se houver alertas).
- [ ] Limitações declaradas no relatório.
- [ ] Arquivo de decisões e trilha de auditoria.

## Anexo B — Modelo de ficha de evento SAPED

```
ID do evento:
País:
Data do evento:
Fonte primária (link / referência):
Texto da norma / decisão (trecho):
Ator responsável:
Dimensão do IPI afetada (D1–D5):
Gatilho SAPED acionado:
Nível de alerta proposto:
Confiança da fonte (alta / média / baixa):
Explicações alternativas:
Verificador:
Data da verificação:
Decisão final:
```
