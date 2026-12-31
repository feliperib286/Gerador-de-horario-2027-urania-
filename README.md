# 🗓️✨ Gerador Universal de Horário Escolar (Urânia+ → Excel)

Chega de copiar e colar horários na mão ou quebrar a cabeça montando a grade de cada professor! 🎉

Esta ferramenta mágica (hospedada no GitHub Pages) lê **qualquer** planilha **Horário - Turmas Geral** exportada do **Urânia+** e cria, em poucos segundos, um **Excel super organizado e vivo**, com **Horário Individual por Docente**, **Controle de ATPC** e um **Quadro Resumo** que faz as contas para você.

🏫 **Funciona para qualquer escola:** o sistema detecta automaticamente seus turnos (**☀️ Manhã**, **🌤️ Tarde**, **🌙 Noite** ou **🏫 Integral / PEI**), todas as turmas e todos os horários — sem precisar de planilha modelo nem mexer em código!

🔒 **100% seguro e privado:** toda a mágica acontece direto no seu navegador (com **ExcelJS**). Nenhum dado da sua escola ou dos professores sai do seu computador!

---

## 🎁 O que vem pronto na sua planilha

* 📋 **`Atribuição`:** lista completa de Turma, Disciplina e Professor organizadinha (as aulas ainda sem docente ficam em branco esperando o nome certo).
* 👩‍🏫 **`DOCENTES`:** lista automática em ordem alfabética com todos os professores para alimentar os menus suspensos.
* 🕒 **`Grade_Base_[Turno]` / `Horário_[Turno]`:** abas criadas automaticamente para cada turno encontrado no seu arquivo do Urânia+ (Manhã, Tarde, Noite ou Integral), já destacando os intervalos.
* 📝 **`ATPC_Docentes`:** um cantinho especial para lançar os horários de ATPC escolhendo professor, dia e horário em listas suspensas prontas.
* 🎯 **`Horário_Individual`:** escolheu o nome do professor na célula `B1`? Pronto! A semana inteira dele aparece na hora, já misturando aulas + ATPC, junto com um **Quadro Resumo** automático (aulas por turno, Total de Aulas, Total de ATPC e Total Geral).

---

## 🚀 Como gerar seu horário em 4 passinhos

1. 📤 Exporte do **Urânia+** o arquivo **Horário - Turmas Geral** em formato `.xlsx`.
2. 🌐 Abra a página da ferramenta no GitHub Pages.
3. 📂 Clique ou arraste o arquivo do Urânia+ para dentro da caixa de envio.
4. 🎉 Clique em **Gerar e Baixar Planilha Automatizada** — e pronto, seu Excel novinho já vai baixar automaticamente!

---

## 🧭 Guia rápido para usar a planilha no Excel

### 🔍 1. Ver o horário individual de um professor
1. Abra a aba **`Horário_Individual`**.
2. Clique na célula **`B1`** e escolha o docente na setinha da lista.
3. Aproveite a mágica: todas as aulas de todos os turnos e o **Quadro Resumo** (colunas `D` e `E`) se atualizam sozinhos! ✨

### 📌 2. Lançar horários de ATPC
1. Vá até a aba **`ATPC_Docentes`**.
2. Escolha o **Professor**, o **Dia** e o **Horário** nas listas suspensas.
3. Se quiser, escreva o tipo na coluna **Tipo / Observação** (ex.: `ATPC Escola`, `ATPC Área`).
4. Volte no **`Horário_Individual`** e veja o ATPC brilhando lá no horário certinho e somado no **Quadro Resumo**! 💛

### ✏️ 3. Preencher aulas que ainda estavam sem professor
1. Abra a aba **`Atribuição`**.
2. Ache as linhas com a coluna **`Professor`** vazia e digite o nome do docente.
3. Professor novo na escola? Coloque o nome dele na aba **`DOCENTES`** também para aparecer nas listas suspensas.
4. Todas as grades e o **`Horário_Individual`** se atualizam na mesma hora! ⚡

---

## 💡 Dica de ouro

* 💻 Para todas as fórmulas funcionarem perfeitamente, abra o arquivo gerado no **Microsoft Excel (2021 ou Microsoft 365)** ou no **Excel Web**, pois a planilha utiliza funções modernas (`PROCX` / `XLOOKUP` e `UNIRTEXTO` / `TEXTJOIN`).
