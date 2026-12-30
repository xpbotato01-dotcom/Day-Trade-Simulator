# Day Trade Simulator

Simulador de day trade e apostas de curto prazo em HTML, CSS e JavaScript puro (sem dependências), com estética dark fintech, auto-save em `localStorage`, feed de 500 notícias e ranking global de 100 posições.

## Como rodar
1. Baixe ou clone os arquivos na mesma pasta:
   - `index.html`
   - `style.css`
   - `script.js`
2. Abra o `index.html` diretamente no navegador (ou use um servidor local como Live Server).

## Mecânicas principais
- **Patrimônio inicial:** `R$ 100,00` (preço inicial da ação: `R$ 10,00`).
- **Taxa por tick:** `R$ 0,10` descontados do saldo a cada `Simular Tick` (se o saldo for `R$ 0,00`, o tick é bloqueado com aviso).
- **Modos de jogo:**
  - **Trade:** compre e venda ações acompanhando custo médio, linha azul no gráfico e lucro líquido estimado.
  - **Aposta (5 ticks):** chute `Acima` ou `Abaixo` para o resultado após 5 ticks.
- **Notícias (500 entradas):** indicam sentido (`↗ ALTA` / `↘ BAIXA`), intensidade (`Baixa` / `Grande`) e duração aproximada em dias (`~1d` a `~6d`), com seta projetada no gráfico.
- **Empréstimo:** opções de `R$ 1.000`, `R$ 10.000` e `R$ 100.000` com **10% de juros** e limite de 1 empréstimo ativo por vez até quitar.
- **Ranking (Top 100):** 100 perfis fixos do `#1` (`R$ 10.000,00`) ao `#100` (`R$ 100,00`). Objetivo: alcançar o `#1`.
- **Save & Reset:** auto-save no `localStorage`. O tutorial em balões aparece apenas em save novo. O botão **Reiniciar** exige confirmação dupla.
