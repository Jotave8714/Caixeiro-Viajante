# Aula: TSP resolvido com PLI e formulação MTZ

Material de estudo para apresentar o projeto. Quatro blocos:

1. O problema (TSP) e por que é difícil
2. Programação Linear Inteira (PLI) — a ferramenta
3. A formulação MTZ — variáveis, objetivo, restrições, e **por que** funciona
4. Como o código implementa tudo isso, célula a célula

---

## 1. O problema do Caixeiro Viajante (TSP)

**Enunciado:** dado um conjunto de cidades e o custo de ir de cada cidade para cada outra, achar a rota de **menor custo** que:
- visita **cada cidade exatamente uma vez**, e
- **volta** ao ponto de partida.

Isso é um **ciclo Hamiltoniano de custo mínimo**. "Hamiltoniano" = passa por todo vértice uma única vez.

**Modelagem em grafo:** `D = (V, A)`. `V` = cidades (vértices), `A` = arcos (ligações direcionadas). Cada arco `(i,j)` tem custo `c_ij`. *Direcionado* importa: o custo de ir de 1→2 pode ser diferente de 2→1.

**Por que é difícil (NP-difícil):** o número de rotas possíveis cresce como `(n-1)!`. Com 10 cidades já são ~181 mil rotas; com 20 cidades passa de 10¹⁷. Força bruta é inviável. Por isso usamos um **modelo matemático** que um solver resolve de forma inteligente (sem testar todas).

**Ponto-chave:** o TSP não é "achar caminho mais curto entre A e B" (isso é Dijkstra, fácil). É achar a melhor **ordem de visita de todas** — combinatório, explosivo.

---

## 2. Programação Linear Inteira (PLI)

### 2.1 Programação Linear (PL) primeiro

Um problema de PL tem três peças:
- **Variáveis de decisão** — o que você controla.
- **Função objetivo** — uma expressão **linear** que você quer minimizar ou maximizar.
- **Restrições** — desigualdades/igualdades **lineares** que limitam as variáveis.

"Linear" = variáveis aparecem só somadas e multiplicadas por constantes. Nada de `x²`, `x·y`, etc.

### 2.2 O "Inteira" (PLI)

Em PL pura as variáveis são contínuas (podem valer 3,7). Em **PLI** algumas/todas são forçadas a ser **inteiras**.

No TSP precisamos decidir "uso este arco ou não" — isso é **0 ou 1** (binário). Não existe "usar meio arco". Por isso é PLI, e mais especificamente usamos **variáveis binárias**.

**Por que a integralidade torna difícil:** PL pura se resolve rápido (algoritmo Simplex). Ao exigir inteiros, o solver usa **branch-and-bound**: resolve relaxações contínuas, fixa variáveis fracionárias em 0 ou 1, ramifica, e poda ramos. É aí que mora a dificuldade computacional.

**Frase-resumo:** "PLI = PL + exigência de que certas variáveis sejam inteiras. Essa restrição inocente é o que dá o poder de modelar decisões sim/não, e também o que torna o problema NP-difícil."

---

## 3. A formulação MTZ (Miller–Tucker–Zemlin)

Existem várias formas de modelar o TSP como PLI. A MTZ é a mais didática. Tem **três tipos de restrição**. Os dois primeiros são óbvios; o terceiro (MTZ propriamente) é o truque inteligente.

### 3.1 Variáveis de decisão

**Binárias `x_ij ∈ {0,1}`** — uma por arco:
- `x_ij = 1` → o arco `(i,j)` está na rota.
- `x_ij = 0` → não está.

**Auxiliares `u_i`** — uma inteira por cidade. Representa a **posição/ordem** em que a cidade `i` é visitada (1ª, 2ª, 3ª...). Não tem custo, não aparece no objetivo. Existe só para matar subrotas (ver 3.4).

### 3.2 Função objetivo

```
min  Σ c_ij · x_ij     para (i,j) ∈ A
```

Somatório do custo de cada arco **multiplicado** pela sua variável. Como `x_ij` é 0 ou 1, só os arcos escolhidos entram na conta. Minimizamos → rota mais barata.

### 3.3 Restrições de grau (R1 e R2) — as óbvias

**(R1) Grau de saída = 1.** De cada cidade sai exatamente um arco:
```
Σ_j x_ij = 1     para todo i
```

**(R2) Grau de entrada = 1.** Em cada cidade entra exatamente um arco:
```
Σ_i x_ij = 1     para todo j
```

Juntas garantem: toda cidade tem **um arco entrando e um saindo**. Visitada exatamente uma vez.

### 3.4 O problema das subrotas — por que R1 e R2 não bastam

Coração do assunto. R1+R2 garantem grau 1 em todo vértice, **mas não garantem uma rota única**. Exemplo com 6 cidades:

```
Ciclo A:  1 → 2 → 3 → 1
Ciclo B:  4 → 5 → 6 → 4
```

Cada cidade tem exatamente 1 entrada e 1 saída → satisfaz R1 e R2 perfeitamente. Mas são **dois ciclos separados** (subrotas), não uma única volta. Isso **não é** uma solução válida do TSP. Precisamos proibir.

### 3.5 A restrição MTZ (R3) — o truque

Para todo par `i, j` **diferentes da origem**, com `i ≠ j`:

```
u_i − u_j + n · x_ij ≤ n − 1
```

onde `n` = número de cidades. Análise dos dois casos do `x_ij`:

**Caso `x_ij = 0`** (arco não usado): vira `u_i − u_j ≤ n−1`. Como os `u` ficam entre 1 e `n`, essa diferença nunca passa de `n−1`. **Restrição sempre satisfeita** → não atrapalha. Diz-se "desativada".

**Caso `x_ij = 1`** (arco usado): vira `u_i − u_j + n ≤ n−1`, ou seja:
```
u_j ≥ u_i + 1
```

Traduzindo: **se vou de `i` para `j`, a posição de `j` é maior que a de `i`**. A ordem cresce ao longo da rota.

**Por que isso elimina subrotas:** um ciclo que não passa pela origem exigiria `u` crescendo a cada passo e ainda assim **voltar** ao início — impossível, porque `u` só aumenta. No exemplo `4→5→6→4` precisaríamos `u_4 < u_5 < u_6 < u_4`, contradição. Já a origem **não tem** restrição MTZ (fica de fora do "∀ i,j ≠ origem"), então é o único ponto por onde o ciclo pode "fechar". Resultado: **um único ciclo Hamiltoniano** passando pela origem.

**Analogia:** os `u` são como horários crescentes. Você só pode ir para uma cidade de horário mais tarde. Como não dá para voltar no tempo, é impossível formar um ciclo escondido — exceto fechando pela origem, que é o "reset" permitido.

### 3.6 O papel do `n` (o "big-M")

O `n` na frente do `x_ij` é a constante **big-M** da formulação: grande o bastante para "desligar" a restrição quando o arco não é usado. Se fosse pequeno demais, proibiria combinações válidas; `n` é o valor justo (a diferença máxima possível entre dois `u`).

---

## 4. Como o código implementa — célula a célula

Biblioteca: **OR-Tools** da Google, módulo `pywraplp` (wrapper de Programação Linear). Solver: **SCIP** (resolve PLI por branch-and-bound).

### Célula 1–2 — setup
```python
!pip install ortools pandas
from ortools.linear_solver import pywraplp
import pandas as pd
```

### Célula 4–5 — leitura da entrada
```python
df_dados_gerais = pd.read_csv('docs/dados-gerais-tsp.csv')   # num_vertices
df_dados_arcos  = pd.read_csv('docs/dados-arcos-tsp.csv')     # origem,destino,custo
```
Depois transforma os dados em estruturas Python:
```python
num_vertices = int(df_dados_gerais['num_vertices'][0])   # = 10
origem = 1
vertices = list(range(1, num_vertices + 1))              # [1..10]
arcos = []
for row in df_dados_arcos.itertuples():
    arcos.append((int(row.origem), int(row.destino), float(row.custo)))
custo = {(i, j): c for (i, j, c) in arcos}               # consulta rápida c_ij
```
**Entrada:** dois CSVs. Um diz quantas cidades; o outro lista todo arco `(i, j, custo)`. O grafo é completo: cada `i` tem arco para todo `j ≠ i`.

### Célula 7 — o solver
```python
solver = pywraplp.Solver.CreateSolver('SCIP')
infinity = solver.infinity()
```
Cria o "motor" de PLI vazio. Adicionamos variáveis e restrições nele.

### Célula 9 — variáveis (mapeia 3.1)
```python
x = {}
for a in arcos:
    i, j = a[0], a[1]
    x[(i, j)] = solver.BoolVar(f'x_{i}_{j}')     # binária por arco

u = {}
for v in vertices:
    if v == origem:
        u[v] = solver.IntVar(1, 1, f'u_{v}')      # origem ancorada: u=1 fixo
    else:
        u[v] = solver.IntVar(2, num_vertices, f'u_{v}')   # demais em [2, n]
```
`BoolVar` = atalho para `IntVar(0,1)`. A origem é **ancorada** em `u=1` (intervalo `[1,1]` força valor único); as outras ficam em `[2,n]`. Garante que a origem é sempre a posição inicial.

### Célula 11 — objetivo (mapeia 3.2)
```python
objetivo = solver.Objective()
for a in arcos:
    i, j, c = a[0], a[1], a[2]
    objetivo.SetCoefficient(x[(i, j)], c)    # coeficiente c_ij na var x_ij
objetivo.SetMinimization()
```
Monta `Σ c_ij·x_ij` e manda minimizar.

### Célula 13 — restrições de grau (mapeia 3.3)
```python
# Saída = 1
for i in vertices:
    restricao = solver.Constraint(1, 1, f'saida_{i}')   # limite inf=1, sup=1 → "=1"
    for a in arcos:
        if a[0] == i:
            restricao.SetCoefficient(x[(a[0], a[1])], 1)
# Entrada = 1 (análogo, filtrando a[1] == j)
```
`Constraint(1, 1, ...)` cria uma restrição cujo valor fica preso entre 1 e 1 → igualdade `= 1`. Soma todas as `x` que **saem** de `i` (ou que **entram** em `j`).

### Célula 15 — restrições MTZ (mapeia 3.5)
```python
n = num_vertices
for a in arcos:
    i, j = a[0], a[1]
    if i != origem and j != origem and i != j:        # só fora da origem
        restricao = solver.Constraint(-infinity, n - 1, f'mtz_{i}_{j}')  # ≤ n-1
        restricao.SetCoefficient(u[i], 1)     # +u_i
        restricao.SetCoefficient(u[j], -1)    # -u_j
        restricao.SetCoefficient(x[(i, j)], n) # +n·x_ij
```
Isto é exatamente `u_i − u_j + n·x_ij ≤ n−1`. `Constraint(-infinity, n-1)` = "sem limite inferior, limite superior `n−1`" → o `≤`. O `if` exclui a origem, como na teoria.

### Célula 17 — resolve
```python
status = solver.Solve()
```
SCIP roda branch-and-bound e devolve um status (`OPTIMAL`, `INFEASIBLE`, etc.).

### Célula 19 — leitura e reconstrução da rota
```python
if status == pywraplp.Solver.OPTIMAL:
    print(f'Custo total da rota: {objetivo.Value()}')
    # arcos escolhidos: solution_value() > 0.5 (trata ruído numérico)
    proximo = {}
    for a in arcos:
        i, j = a[0], a[1]
        if x[(i, j)].solution_value() > 0.5:
            proximo[i] = j          # de quem sai i? vai para j
    # caminha a partir da origem até voltar
    rota = [origem]; atual = origem
    while proximo[atual] != origem:
        atual = proximo[atual]; rota.append(atual)
    rota.append(origem)
```
**Detalhe importante:** testa `> 0.5` em vez de `== 1` porque o solver pode devolver `0.9999999` por ruído de ponto flutuante. O dicionário `proximo[i] = j` permite **caminhar** a rota: começa na origem, segue o sucessor, até fechar.

**Saída para n=10:**
```
Custo total da rota: 10.0
Rota ótima: 1 -> 10 -> 9 -> 8 -> 7 -> 6 -> 5 -> 4 -> 3 -> 2 -> 1
```

### Célula 21 — exporta o modelo
```python
print(solver.ExportModelAsLpFormat(False))
```
Mostra o modelo em formato LP textual — bom para ver as restrições geradas, ótimo recurso para a apresentação.

---

## 5. Roteiro sugerido para a aula (ordem de exposição)

1. **Problema** → mostre o mapa de cidades, conte as `(n-1)!` rotas, "por isso é difícil".
2. **PLI** → "como transformar 'escolher rota' em equações? Variáveis 0/1."
3. **Variáveis** `x_ij` e `u_i`.
4. **Objetivo** → minimizar soma dos custos.
5. **Restrições de grau** → "cada cidade: 1 entra, 1 sai." Parece resolver...
6. **Mostre o contra-exemplo das subrotas** (2 ciclos separados) → "não basta!".
7. **MTZ** → resolva os dois casos `x=0` / `x=1`, mostre `u_j ≥ u_i + 1`, "ordem crescente impede ciclo fechado fora da origem".
8. **Código** → rode o notebook ao vivo, mostre a saída e o LP exportado.

### Perguntas que o professor pode fazer (ver README §5)
- Mudar origem, tornar rota aberta (Path-TSP), maximizar, proibir/forçar arco (`solver.Add(x[(i,j)]==0/1)`), trocar solver (`'CBC'`), por que `BoolVar` vs `IntVar(0,1)`, e por que MTZ fica lento para `n` grande (tem `O(n²)` restrições de subrota — limitação conhecida vs. cortes DFJ).
