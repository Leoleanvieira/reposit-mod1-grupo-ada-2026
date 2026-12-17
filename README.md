# Repositório para trabalho em Grupo

Repositório criado para o projeto final do módulo 1, professor Leonardo Simões, turma ADA dez/2026.

Grupo formado por Larissa, Lenir e Leonardo.

Abaixo colocamos as definições de campos do próprio TSE na consolidação e diagnótico da tabela utilizada no projeto final.


## Dicionário de Dados (Leiame TSE)
# Dados originais antes de serem depurados e alterados conforme o caso.

Fonte oficial: [Portal de Dados Abertos do TSE](https://dadosabertos.tse.jus.br/) — arquivo `leiame_despesas-contratadas-orgaos-partidarios.pdf` (Repositório de Dados Eleitorais).

### Considerações Gerais sobre os Arquivos
* **Codificação de caracteres:** `Latin 1` (`ISO-8859-1`).
* **Formatação:** Campos entre aspas e separados por ponto e vírgula (`;`), inclusive campos numéricos.
* **Valores nulos (`#NULO` / `-1`):** Indicam que a informação está em branco no banco de dados (`-1` para campos numéricos).
* **Valores não existentes (`#NE` / `-3`):** Indicam que, naquele ano, a informação não era registrada pelos sistemas eleitorais (`-3` para campos numéricos).
* **Códigos especiais no campo UF:**
  * `BR`: informação a nível nacional;
  * `VT`: voto em trânsito;
  * `ZZ`: Exterior.
* **Notação dos arquivos:**
  * `DESPESAS_CONTRATADAS_ORGAOS_PARTIDARIOS_<ANO>_<UF>`
  * `DESPESAS_CONTRATADAS_ORGAOS_PARTIDARIOS_<ANO>_BRASIL`

> Os arquivos passam por constante atualização e aperfeiçoamento; alguns podem estar em branco ou com mensagem de erro devido a indisponibilidade temporária na base estadual ou inexistência para o período. Dúvidas e sugestões: `estatistica@tse.jus.br`.

<details>
<summary><b>Ver dicionário completo de variáveis (Despesa Partidária)</b></summary>

| Variável | Descrição |
| :--- | :--- |
| `DT_GERACAO` | Data da extração dos dados para geração do arquivo. |
| `HH_GERACAO` | Hora da extração dos dados para geração do arquivo com base no horário de Brasília. |
| `ANO_ELEICAO` | Ano de referência da eleição. Para eleições suplementares, utiliza-se o ano da eleição ordinária correspondente (ex.: suplementares de 2017–2019 constam no arquivo de 2016). |
| `CD_TIPO_ELEICAO` | Código do tipo de eleição: `1` (Eleição Suplementar), `2` (Eleição Ordinária), `3` (Consulta Popular). |
| `NM_TIPO_ELEICAO` | Tipo de eleição: `Eleição Ordinária`, `Eleição Suplementar` (até 2022), `Eleição Extraordinária` (a partir de 2022) ou `Consulta Popular` (via plebiscito ou referendo). |
| `CD_ELEICAO` | Código único da eleição no âmbito da Justiça Eleitoral. Cada turno possui seu próprio código. |
| `DS_ELEICAO` | Descrição da eleição. |
| `DT_ELEICAO` | Data em que ocorreu a eleição. |
| `ST_TURNO` | Último turno em que o prestador de contas concorreu: `1` (1º Turno) ou `2` (2º Turno). Impacta o prazo de prestação de contas. |
| `TP_PRESTACAO_CONTAS` | Tipo de entrega: `0` (Final — relatórios de análise, exame, diligência e conclusivo), `1` (Relatório Financeiro — prazo de 72h após arrecadação) ou `2` (Parcial — avaliação prévia antes da final). |
| `DT_PRESTACAO_CONTAS` | Data de entrega da prestação de contas junto ao TSE, conforme datas predefinidas para cada tipo de entrega. |
| `SQ_PRESTADOR_CONTAS` | Número sequencial do prestador de contas gerado internamente pelos sistemas eleitorais para cada eleição. |
| `CD_ESFERA_PARTIDARIA` | Código da esfera territorial do prestador: `N` (Nacional), `E` (Estadual), `Z` (Zonal), `M` (Municipal), `D` (Distrital), `F` (Federal - Estadual/Distrital). |
| `DS_ESFERA_PARTIDARIA` | Esfera partidária do prestador de contas. |
| `SG_UF` | Sigla da Unidade da Federação em que o prestador de contas concorreu. |
| `CD_MUNICIPIO` | Código do município do prestador de contas (quando esfera municipal). |
| `NM_MUNICIPIO` | Nome do município do prestador de contas (quando esfera municipal). |
| `NR_CNPJ_PRESTADOR_CONTA` | CNPJ do prestador de contas cadastrado na Receita Federal. |
| `NR_PARTIDO` | Número do partido do prestador de contas. |
| `SG_PARTIDO` | Sigla do partido do prestador de contas. |
| `NM_PARTIDO` | Nome do partido do prestador de contas. |
| `CD_TIPO_FORNECEDOR` | Natureza jurídica do fornecedor: `0` (Pessoa Jurídica) ou `1` (Pessoa Física). |
| `DS_TIPO_FORNECEDOR` | Descrição da natureza jurídica do fornecedor. |
| `CD_CNAE_FORNECEDOR` | Código CNAE do fornecedor (preenchido apenas para `0` - Pessoa Jurídica). |
| `DS_CNAE_FORNECEDOR` | Nome da atividade empresarial conforme CNAE (apenas para `0` - Pessoa Jurídica). |
| `NR_CPF_CNPJ_FORNECEDOR` | CPF ou CNPJ do fornecedor de bens e/ou serviços. |
| `NM_FORNECEDOR` | Nome declarado à Justiça Eleitoral do fornecedor. |
| `NM_FORNECEDOR_RFB` | Nome declarado à Justiça Eleitoral e cadastrado na Receita Federal do fornecedor. |
| `CD_ESFERA_PART_FORNECEDOR` | Código da esfera do fornecedor quando órgão partidário (`N`, `E`, `Z`, `M`, `D`, `F`). |
| `DS_ESFERA_PART_FORNECEDOR` | Esfera partidária do fornecedor quando órgão partidário. |
| `SG_UF_FORNECEDOR` | Sigla da UF do fornecedor quando candidata(o) ou órgão partidário. |
| `CD_MUNICIPIO_FORNECEDOR` | Código do município do fornecedor (quando esfera municipal). |
| `NM_MUNICIPIO_FORNECEDOR` | Nome do município do fornecedor (quando esfera municipal). |
| `SQ_CANDIDATO_FORNECEDOR` | Sequencial interno do fornecedor quando for candidata(o). |
| `NR_CANDIDATO_FORNECEDOR` | Número de urna do fornecedor quando for candidata(o). |
| `CD_CARGO_FORNECEDOR` | Código do cargo do fornecedor quando for candidata(o). |
| `DS_CARGO_FORNECEDOR` | Descrição do cargo do fornecedor quando for candidata(o). |
| `NR_PARTIDO_FORNECEDOR` | Número do partido do fornecedor quando candidata(o) ou órgão partidário. |
| `SG_PARTIDO_FORNECEDOR` | Sigla do partido do fornecedor quando candidata(o) ou órgão partidário. |
| `NM_PARTIDO_FORNECEDOR` | Nome do partido do fornecedor quando candidata(o) ou órgão partidário. |
| `DS_TIPO_DOCUMENTO` | Tipo de comprovante da despesa: `Cupom Fiscal`, `Duplicata`, `Fatura`, `Nota Fiscal`, `RPA: Recibo de Pagamento Autônomo`, `Recibo` ou `Outro`. |
| `NR_DOCUMENTO` | Número do documento de comprovação da despesa contratada. |
| `CD_ORIGEM_DESPESA` | Código da conta DRD (Descrição de Receitas e Despesas) da origem da despesa. |
| `DS_ORIGEM_DESPESA` | Origem da despesa contratada conforme código DRD. |
| `SQ_DESPESA` | Sequencial interno de identificação do registro da despesa contratada. |
| `DT_DESPESA` | Data da despesa contratada. |
| `DS_DESPESA` | Descrição da aplicabilidade da despesa contratada. |
| `VR_DESPESA_CONTRATADA` | Valor da despesa contratada, em reais (R$). |

</details>

### Observação: Cálculo da Dívida de Campanha (DivulgaCandContas)
A fórmula utilizada no portal [DivulgaCandContas](https://divulgacandcontas.tse.jus.br) é $F = (1) - (2)$, considerando a última entrega recepcionada com sucesso no SPCE-WEB do tipo `Final`:
1. **(1) Somatório dos valores contratados**, desconsiderando as contas DRD: `20320000`, `30020000`, `20330000`, `20340000`, `20370000`, `20380000` e `20390000`.
2. **(2) Somatório dos valores pagos**, desconsiderando as contas DRD: `20330000`, `20340000`, `20370000`, `20380000` e `20390000`.
[cite: 4, 5, 6, 7, 8, 9, 10]



## Perguntas que foram selecionadas:

-->> O maior gasto ficou com qual região, partido e cargo?

-->> Entre os cinco maiores partidos qual foi o maior gasto?  Qual porcentagem correspondente de cada cargo?

-->> Comparativo de gastos x partido região sudeste e nordeste

-->> Partipação de cada partido, Região, nas despesas em 2024.

-->> Participação de Prestação de contas por omissão de cada partido, Região, nas despesas em 2024.



## Demais atualizações

# Cada componente do Grupo fará anotações diretamente no Notebook para melhor entendimento.

