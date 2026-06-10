# 📄 Guia de Guerra: Caixeiro Viajante (TSP) com MTZ

**Equipe:** Ricardo André — 2417200 e João Pedro — 2417151
**Disciplina:** Modelagem em Programação Matemática
**Foco:** Apresentação e Prova Oral (AV3)

Mapeamento completo do código, respostas prontas para a dinâmica de 10 minutos do professor e análise do comportamento dos **dados reais do repositório**.

> ⚠️ **Correção importante (verificado rodando o modelo):** os dados deste repositório (`docs/dados-arcos-tsp.csv`) formam um **grafo completo** (90 arcos = 10×9). O modelo **NÃO dá inviável** — dá solução **ÓTIMA**. A seção 1 explica o resultado real e usa a inviabilidade apenas como cenário hipotético (que é ótimo tema de prova).

---

## ✅ 1. Resultado real do modelo com os dados do repositório

Rodando o notebook com `dados-gerais-tsp.csv` (10 vértices) e `dados-arcos-tsp.csv`, o solver SCIP retorna:

```
STATUS: OPTIMAL
Custo total da rota: 10.0
Rota ótima: 1 -> 10 -> 9 -> 8 -> 7 -> 6 -> 5 -> 4 -> 3 -> 2 -> 1
Ordem (u): u1=1, u10=2, u9=3, u8=4, u7=5, u6=6, u5=7, u4=8, u3=9, u2=10
```

**Por que custo 10?** O grafo é completo e direcionado, mas tem arcos "baratos" de custo 1 ligando vizinhos em sequência decrescente (`1→10`, `10→9`, `9→8`, ..., `2→1`, todos custo 1). O solver acha exatamente esse ciclo: 10 arcos de custo 1 = custo total 10. Qualquer outro ciclo usaria arcos de custo 22–28 e ficaria mais caro.

**Leitura do vetor `u`:** confirma a ordem de visita imposta pelo MTZ. A origem (cidade 1) tem `u=1` (ancorada); a cidade 10 é visitada em 2º (`u=2`), a 9 em 3º, e assim por diante. Os `u` crescem 1, 2, 3, ..., 10 ao longo da rota — exatamente o que o MTZ força.

### 1.1 Cenário hipotético: quando o modelo daria INVIÁVEL (tema de prova)

Se o professor perguntar *"em que situação seu modelo retornaria INFEASIBLE?"*, esta é a resposta de ouro:

O TSP exige um **Circuito Hamiltoniano** — um ciclo perfeitamente fechado. Nosso modelo impõe `solver.Constraint(1, 1)` para grau de saída e de entrada: **toda cidade precisa ter exatamente 1 arco saindo e 1 entrando**.

Bastaria o grafo ser **incompleto** para quebrar isso. Exemplo clássico: um nó **"buraco negro"** — uma cidade que recebe arcos mas **não tem nenhum arco de saída**. Se a cidade 10 só tivesse arcos entrando (`7→10`, `8→10`, `9→10`) e nenhum saindo, a restrição de grau de saída da cidade 10 seria impossível de satisfazer → o solver declara **INFEASIBLE** e zera tudo.

> Isso acontece quando os dados vêm de um problema de **Caminho Mínimo** (grafo direcionado acíclico que só caminha "para frente"). Lá não existe ciclo de volta; aqui no repo o grafo é completo, então o ciclo existe.

**Como provocar isso na hora, se pedirem:** apague do CSV as 9 linhas que começam com `10,` (os arcos que saem da cidade 10) e rode de novo → vira `INFEASIBLE`.

---

## 🛠️ 2. Mapa de Controle do Código

Localização e ação exata para alterar o modelo em tempo real. As variáveis são dicionários: `x[(i, j)]` (binárias) e `u[v]` (inteiras de ordem).

| O que mudar | Onde | Como |
|---|---|---|
| **Relaxar restrição de grau** (de `=1` para `≥1`) | Célula das restrições de grau (laços `saida_` / `entrada_`) | Trocar `solver.Constraint(1, 1, ...)` por `solver.Constraint(1, infinity, ...)` |
| **Forçar um arco na rota** (ex: ir de 2 direto para 5) | Logo após as restrições, antes de `solver.Solve()` | `solver.Add(x[(2, 5)] == 1)` |
| **Proibir um arco** (ex: nunca 2→5) | Mesmo local (antes do solve) | `solver.Add(x[(2, 5)] == 0)` |
| **Mudar a origem** | Célula 5 | `origem = 3` (só muda o ponto de impressão e a âncora do MTZ; a rota física é a mesma) |
| **Maximizar em vez de minimizar** | Célula do objetivo | Trocar `objetivo.SetMinimization()` por `objetivo.SetMaximization()` |
| **Trocar o solver** | Célula 7 | `pywraplp.Solver.CreateSolver('CBC')` |

> Detalhe: `BoolVar(nome)` é só atalho para `IntVar(0, 1, nome)` — equivalentes.

---

## 🧠 3. Banco de Perguntas Esperadas & Respostas Prontas

**❓ P1: "O que acontece com a Função Objetivo e com a rota se removermos a Restrição MTZ?"**

O valor da função objetivo **melhora (diminui) ou fica igual**, porque o modelo perde restrições e o solver ganha liberdade. Mas a **rota perde o sentido prático**: o solver passa a gerar **sub-rotas** (mini-ciclos isolados). Ele prefere fechar pequenos circuitos baratos (ex: um ciclo `1-2-3` e outro separado `4-5-6`) em vez de uma rota única passando pelas 10 cidades. As restrições de grau (`1 entra, 1 sai`) continuam satisfeitas — por isso elas sozinhas **não bastam**, e é exatamente isso que o MTZ conserta.

**❓ P2: "Qual a função das variáveis `u[i]` se a rota já é definida pelas binárias `x[i,j]`?"**

As `u[i]` são variáveis inteiras auxiliares que funcionam como **"sequenciadores" / cronômetros de visitação**. Não têm custo, não aparecem no objetivo. Servem só para dar suporte matemático à **eliminação de sub-rotas**: ao percorrer um arco de `i` para `j` (`x_ij=1`), a restrição MTZ força `u[j] ≥ u[i] + 1`, ou seja, a sequência **cresce**. Como um sub-ciclo isolado exigiria a numeração crescer e ainda "voltar" ao início dele mesmo (contradição), o MTZ impede matematicamente que mini-ciclos se fechem longe da origem (cidade 1).

**❓ P3: "Por que a constante `n` aparece na restrição MTZ?"**

`n = num_vertices` é o **"big-M"** da formulação. Quando `x_ij = 0` (arco não usado), a restrição vira `u_i − u_j ≤ n−1`, sempre verdadeira (os `u` vão de 1 a `n`) → restrição "desligada". Quando `x_ij = 1`, vira `u_j ≥ u_i + 1` → restrição "ligada". O `n` é o valor justo: grande o bastante para desligar, sem proibir combinações válidas.

**❓ P4: "Por que o custo deu exatamente 10?"**

Existe um ciclo formado só por arcos de custo 1 (`1→10→9→...→2→1`). São 10 arcos × custo 1 = 10. É o ótimo global; qualquer desvio força usar arcos de custo 22–28.

---

## 🖨️ 4. Como Auditar o Modelo na Questão 3

O notebook hoje imprime, na célula de resultados, o bloco **`Arcos utilizados`** (cada arco com `solution_value() > 0.5`) e a **`Rota ótima`** reconstruída. Para a auditoria pedida:

1. Role o terminal do VS Code até **`Arcos utilizados`** — cada linha `i -> j (custo c)` é um trecho que o caixeiro percorreu.
2. A **`Rota ótima`** mostra a sequência fechada começando e terminando na origem.

### 4.1 Dump completo (cole isto se quiser o relatório detalhado)

Para mostrar **todas** as binárias e a ordem `u` (como um auditor), adicione esta célula após `solver.Solve()`:

```python
print('VALORES DE TODAS AS VARIÁVEIS BINÁRIAS x[i,j]')
for (i, j), var in x.items():
    val = var.solution_value()
    tag = '  => [ROTA ESCOLHIDA]' if val > 0.5 else ''
    print(f'  x[{i},{j}] = {val:.1f}{tag}')

print('\nORDEM DE VISITAÇÃO (u[i]):')
for v in vertices:
    print(f'  u[{v}] = {int(u[v].solution_value())}')
```

- Tudo marcado com `1.0` e a tag `=> [ROTA ESCOLHIDA]` é o trajeto real do caixeiro.
- Os `u[i]` indicam a ordem de parada de cada cidade na linha do tempo (1 = origem, 2 = segunda parada, ...).

> Para os dados do repo, isso confirma: arcos escolhidos `1→10, 10→9, 9→8, ..., 2→1`, e `u = 1,2,3,...,10` na ordem da rota.

---

## 5. Resumo de bolso (1 linha cada)

- **Problema:** ciclo Hamiltoniano de custo mínimo (visita todas, volta à origem). NP-difícil, `(n-1)!` rotas.
- **PLI:** variáveis binárias `x_ij` (uso o arco?) + objetivo linear + restrições lineares.
- **MTZ:** grau de saída=1, grau de entrada=1, e `u_i − u_j + n·x_ij ≤ n−1` para matar sub-rotas.
- **Dados do repo:** grafo completo, 10 cidades → **OPTIMAL, custo 10**, rota `1→10→9→...→2→1`.
- **Inviável quando:** grafo incompleto (ex: cidade sem arco de saída) → grau não fecha → INFEASIBLE.
