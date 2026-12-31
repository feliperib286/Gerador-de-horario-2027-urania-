# Gerador-de-horario-2027-urania-
# Gerador de Horário Escolar Automatizado (Urânia+ → Excel)

Ferramenta web hospedada no GitHub Pages que lê a planilha **Horário - Turmas Geral** exportada do **Urânia+** e gera automaticamente um arquivo Excel pronto para gestão escolar, com **Horário Individual por Docente**, **Controle de ATPC** e **Quadro Resumo de Aulas**.

Todo o processamento é feito localmente no navegador usando **ExcelJS** — nenhum dado da escola ou dos professores é enviado para servidores externos.

---

## O que a planilha gerada oferece

* **Atribuição:** lista consolidada de Turma, Disciplina e Professor (disciplinas sem docente ficam em branco para preenchimento rápido).
* **DOCENTES:** lista alfabética automática dos professores para alimentar os menus suspensos.
* **Grade_Base_Manhã / Horário_Manhã** e **Grade_Base_Tarde / Horário_Tarde:** grades completas separadas por turno e respeitando os dois blocos de intervalo.
* **ATPC_Docentes:** aba dedicada para lançar os horários de ATPC de cada professor com listas suspensas de docente, dia e horário.
* **Horário_Individual:** basta selecionar o professor na célula `B1` para visualizar todas as aulas da semana, os horários de ATPC e um **Quadro Resumo** automático (Aulas Manhã, Aulas Tarde, Total de Aulas, Total de ATPC e Total Geral).

---

## Como gerar seu horário

1. Exporte do **Urânia+** o arquivo **Horário - Turmas Geral** em formato `.xlsx`.
2. Acesse a página da ferramenta no GitHub Pages.
3. Aguarde a confirmação de que o arquivo `modelo_horario_2027.xlsx` foi carregado automaticamente.
4. Clique ou arraste o arquivo do Urânia+ para a área de upload.
5. Clique em **Gerar e Baixar Planilha 2027**. O download do arquivo atualizado começa na hora.

---

## Como usar a planilha gerada no Excel

### 1. Consultar o horário individual e o resumo de aulas
1. Abra a aba **`Horário_Individual`**.
2. Clique na célula **`B1`** e selecione o nome do professor na lista suspensa.
3. A grade da semana (manhã e tarde) e o **Quadro Resumo** (colunas `D` e `E`) são atualizados automaticamente.

### 2. Cadastrar horários de ATPC
1. Abra a aba **`ATPC_Docentes`**.
2. Selecione o **Professor**, o **Dia** (`2ª` a `6ª FEIRA`) e o **Horário** nas listas suspensas.
3. Na coluna **Tipo / Observação**, informe o tipo (ex.: `ATPC Escola`, `ATPC Área`).
4. O ATPC aparecerá automaticamente no **`Horário_Individual`** do docente e será somado no **Quadro Resumo**.

### 3. Completar aulas sem professor atribuído
1. Abra a aba **`Atribuição`**.
2. Localize as linhas com a coluna **`Professor`** em branco e digite o nome do docente.
3. Se for um professor novo, adicione o nome dele também na aba **`DOCENTES`** para que apareça nas listas suspensas.
4. As abas `Horário_Manhã`, `Horário_Tarde` e `Horário_Individual` se atualizam sozinhas.

---

## Observações técnicas

* Recomendado abrir o arquivo gerado no **Microsoft Excel (versões 2021 / Microsoft 365)** ou **Excel Web**, pois a planilha utiliza as funções `XLOOKUP` (`PROCX`) e `TEXTJOIN` (`UNIRTEXTO`).
* Para adaptar para outra escola com nomes de turmas diferentes, basta ajustar a função `mapUraniaHeader` no arquivo `index.html` e os cabeçalhos das abas de grade no `modelo_horario_2027.xlsx`.
