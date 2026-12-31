# 🗓️✨ Gerador de Horário Escolar Automatizado (Urânia+ → Excel)

Chega de copiar e colar horários na mão ou quebrar a cabeça montando a grade de cada professor! 🎉

Esta ferramenta mágica (hospedada no GitHub Pages) pega a planilha **Horário - Turmas Geral** exportada do **Urânia+** e transforma tudo, em poucos segundos, em um **Excel super organizado e vivo**, com **Horário Individual por Docente**, **Controle de ATPC** e um **Quadro Resumo** que faz as contas para você.

🔒 **100% seguro e privado:** toda a mágica acontece direto no seu navegador (com **ExcelJS**). Nenhum dado da sua escola ou dos professores sai do seu computador!

---

## 🎁 O que vem pronto na sua planilha

* 📋 **`Atribuição`:** toda a lista de Turma, Disciplina e Professor organizadinha (as aulas ainda sem docente ficam em branco esperando o nome certo).
* 👩‍🏫 **`DOCENTES`:** lista automática em ordem alfabética com todos os professores para deixar os menus suspensos redondinhos.
* ☀️ **`Grade_Base_Manhã` / `Horário_Manhã`** e 🌤️ **`Grade_Base_Tarde` / `Horário_Tarde`:** grades separadas por turno, já respeitando os dois blocos de intervalo sem bagunça.
* 📝 **`ATPC_Docentes`:** um cantinho especial para lançar os horários de ATPC escolhendo professor, dia e horário em listas prontas.
* 🎯 **`Horário_Individual`:** escolheu o nome do professor na célula `B1`? Pronto! A semana inteira dele aparece na hora, já misturando aulas + ATPC, junto com um **Quadro Resumo** automático (Manhã, Tarde, Total de Aulas, Total de ATPC e Total Geral).

---

## 🚀 Como gerar seu horário em 5 passinhos

1. 📤 Exporte do **Urânia+** o arquivo **Horário - Turmas Geral** em formato `.xlsx`.
2. 🌐 Abra a página da ferramenta no GitHub Pages.
3. ✅ Veja o aviso verde confirmando que o `modelo_horario_2027.xlsx` já está carregado.
4. 📂 Clique ou arraste o arquivo do Urânia+ para dentro da caixa de envio.
5. 🎉 Clique em **Gerar e Baixar Planilha 2027** — e pronto, seu Excel novinho já vai baixar automaticamente!

---

## 🧭 Guia rápido para usar a planilha no Excel

### 🔍 1. Ver o horário individual de um professor
1. Abra a aba **`Horário_Individual`**.
2. Clique na célula **`B1`** e escolha o docente na setinha da lista.
3. Aproveite a mágica: todas as aulas (manhã e tarde) e o **Quadro Resumo** (colunas `D` e `E`) se atualizam sozinhos! ✨

### 📌 2. Lançar horários de ATPC
1. Vá até a aba **`ATPC_Docentes`**.
2. Escolha o **Professor**, o **Dia** (`2ª` a `6ª FEIRA`) e o **Horário** nas listas suspensas.
3. Se quiser, escreva o tipo na coluna **Tipo / Observação** (ex.: `ATPC Escola`, `ATPC Área`).
4. Volte no **`Horário_Individual`** e veja o ATPC brilhando lá no horário certinho e somado no **Quadro Resumo**! 💛

### ✏️ 3. Preencher aulas que ainda estavam sem professor
1. Abra a aba **`Atribuição`**.
2. Ache as linhas com a coluna **`Professor`** vazia e digite o nome do docente.
3. Professor novo na escola? Coloque o nome dele na aba **`DOCENTES`** também para aparecer nas listas suspensas.
4. Todas as outras abas (`Horário_Manhã`, `Horário_Tarde` e `Horário_Individual`) se atualizam na mesma hora! ⚡

---

## 💡 Dicas de ouro

* 💻 Para tudo funcionar perfeitamente, abra o arquivo gerado no **Microsoft Excel (2021 ou Microsoft 365)** ou no **Excel Web**, pois a planilha usa fórmulas modernas (`PROCX` / `XLOOKUP` e `UNIRTEXTO` / `TEXTJOIN`).
* 🛠️ Quer adaptar para outra escola com nomes de turmas diferentes? É só ajustar a função `mapUraniaHeader` no `index.html` e os nomes das turmas no `modelo_horario_2027.xlsx`.
