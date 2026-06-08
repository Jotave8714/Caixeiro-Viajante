# Problema do Caixeiro Viajante (PCV / TSP) — Formulação MTZ

Projeto AV3 — Modelagem em Programação Matemática.

Resolução do **Problema do Caixeiro Viajante** usando **Programação Linear Inteira** com a formulação de **Miller–Tucker–Zemlin (MTZ)**, implementada em **OR-Tools** (`pywraplp`) e **Pandas**.

---

## 1. O Problema

O Problema do Caixeiro Viajante (PCV), em inglês *Traveling Salesman Problem* (TSP), consiste em:

> Dado um conjunto de cidades e os custos (ou distâncias) entre cada par de cidades, encontrar a rota de **menor custo** que visita **cada cidade exatamente uma vez** e retorna à cidade de origem.

Formalmente: seja `D = (V, A)` um grafo direcionado completo, onde `V` são as cidades e cada arco `(i, j) ∈ A` tem um custo `c_ij`. O objetivo é encontrar um **ciclo Hamiltoniano de custo mínimo** — uma permutação das cidades que minimiza o custo total do percurso.

O PCV é um problema clássico da otimização combinatória e pertence à classe **NP-difícil**. Aplicações: logística, planejamento de rotas, manufatura, redes de comunicação.

---

## 2. Como foi resolvido — Modelo Matemático (MTZ)

A formulação MTZ modela o TSP como um problema de Programação Linear Inteira.

### Variáveis de decisão

- `x_ij ∈ {0, 1}` — vale 1 se o arco `(i, j)` faz parte da rota, 0 caso contrário.
- `u_i` — variável inteira auxiliar que representa a **ordem/posição** em que a cidade `i` é visitada. Serve para eliminar subrotas.

### Função objetivo

Minimizar o custo total da rota:

```
min  Σ c_ij · x_ij
```

### Restrições

**(R1) Grau de saída** — cada cidade tem exatamente um arco saindo:

```
Σ_j x_ij = 1     para todo i
```

**(R2) Grau de entrada** — cada cidade tem exatamente um arco chegando:

```
Σ_i x_ij = 1     para todo j
```

**(R3) Eliminação de subrotas (MTZ)** — para todo `i, j ≠ origem`, `i ≠ j`:

```
u_i − u_j + n · x_ij ≤ n − 1
```

### Por que o MTZ funciona?

As restrições de grau (R1 e R2) sozinhas garantem que cada cidade é visitada uma vez, mas **permitiriam subrotas desconexas** — por exemplo, dois ciclos separados que juntos cobrem todas as cidades, sem formar uma única rota.

A restrição MTZ (R3) impede isso forçando uma **ordem crescente**: se o arco `(i, j)` é usado (`x_ij = 1`), a restrição vira `u_i − u_j + n ≤ n − 1`, ou seja `u_j ≥ u_i + 1`. Como os valores `u` crescem ao longo da rota, é impossível fechar um ciclo que não passe pela origem. Resultado: **um único ciclo Hamiltoniano**.

---

## 3. Arquivos do projeto

| Arquivo | Descrição |
|---|---|
| `caixeiro_viajante_mtz.ipynb` | Notebook principal — modelo MTZ puro (OR-Tools + Pandas). |
| `caixeiro_viajante_mtz_matplotlib.ipynb` | Mesmo modelo + visualização gráfica da rota (matplotlib). |
| `av3_leo.ipynb` | Implementação alternativa do mesmo modelo MTZ (mesma saída). |
| `docs/dados-gerais-tsp.csv` | Número de vértices (`num_vertices`). |
| `docs/dados-arcos-tsp.csv` | Arcos do grafo: `origem`, `destino`, `custo`. |

### Formato da entrada

`dados-gerais-tsp.csv`:
```
num_vertices,origem_caminho,destino_caminho
10,1,10
```

`dados-arcos-tsp.csv` (grafo completo — cada vértice `i` tem arco para todo `j ≠ i`):
```
origem,destino,custo
1,2,1
1,3,22
...
```

---

## 4. Como o código funciona

Fluxo do notebook `caixeiro_viajante_mtz.ipynb`, célula a célula:

1. **Instalação e imports** — `ortools.linear_solver.pywraplp` e `pandas`.

2. **Leitura dos dados** — Pandas lê os dois CSVs. Extrai `num_vertices`, monta a lista `vertices = [1..n]`, a lista `arcos = [(origem, destino, custo), ...]` e o dicionário `custo[(i, j)] = c_ij` para consulta rápida.

3. **Criação do solver** — `pywraplp.Solver.CreateSolver('SCIP')`. SCIP é o solver de programação inteira.

4. **Variáveis de decisão:**
   - `x[(i, j)] = solver.BoolVar(...)` — uma binária por arco.
   - `u[v]` — inteira `IntVar`. A origem é ancorada com `u_origem = 1` (intervalo `[1,1]`); as demais ficam em `[2, n]`.

5. **Função objetivo** — `objetivo.SetCoefficient(x[(i,j)], custo)` para cada arco, depois `SetMinimization()`.

6. **Restrições de grau** — para cada cidade, uma `Constraint(1, 1, ...)` somando os arcos de saída (= 1) e outra para os arcos de entrada (= 1).

7. **Restrições MTZ** — para cada arco entre cidades diferentes da origem, cria `Constraint(-inf, n-1, ...)` com coeficientes `u_i (+1)`, `u_j (-1)`, `x_ij (+n)`.

8. **Resolução** — `solver.Solve()` retorna o status.

9. **Resultados** — se `OPTIMAL`: imprime o custo total, lista os arcos usados (`solution_value() > 0.5`), e **reconstrói a rota** seguindo o dicionário `proximo[i] = j` a partir da origem até voltar nela.

### Saída para os dados fornecidos (n = 10)

```
Custo total da rota: 10.0
Rota ótima: 1 -> 10 -> 9 -> 8 -> 7 -> 6 -> 5 -> 4 -> 3 -> 2 -> 1
```

---

## 5. Possíveis alterações que o professor pode pedir na apresentação

Lista de modificações prováveis e como fazê-las rapidamente no código.

### 5.1. Mudar a cidade de origem
A origem só ancora o MTZ (o ciclo passa por todas mesmo). Trocar a linha:
```python
origem = 1   # mudar para a cidade desejada, ex: origem = 3
```
A rota será a mesma cidade percorrida, apenas impressa a partir de outro ponto.

### 5.2. Tornar a rota aberta (caminho, sem voltar à origem)
TSP padrão é ciclo fechado. Para um **caminho** que não retorna:
- Remover a obrigação de entrada na origem e saída do destino, ou
- Adicionar um arco fictício de custo 0 entre destino e origem.
Explicar: "o problema vira o *Path-TSP*; basta relaxar uma das restrições de grau".

### 5.3. Mudar a função objetivo (ex: maximizar)
Trocar `objetivo.SetMinimization()` por `objetivo.SetMaximization()`. (No TSP não faz sentido prático, mas mostra domínio do modelo.)

### 5.4. Adicionar/remover um arco (grafo não completo)
O modelo já itera sobre a lista `arcos`, então funciona com grafos incompletos: basta remover/adicionar linhas no CSV. As restrições de grau e MTZ só consideram arcos existentes. **Cuidado:** se faltar arco, pode não haver solução viável (status `INFEASIBLE`).

### 5.5. Proibir um arco específico
Fixar a variável em 0:
```python
solver.Add(x[(2, 5)] == 0)   # proíbe ir direto de 2 para 5
```

### 5.6. Forçar um arco específico na rota
Fixar a variável em 1:
```python
solver.Add(x[(1, 4)] == 1)   # obriga usar o arco 1->4
```

### 5.7. Mudar o solver
Trocar `'SCIP'` por outro, ex: `'CBC'`. Mesma sintaxe `pywraplp`.

### 5.8. Explicar a constante `n` na restrição MTZ
`n = num_vertices`. É o "big-M" da formulação: grande o suficiente para desativar a restrição quando `x_ij = 0` (`u_i − u_j ≤ n − 1` sempre vale) e ativá-la quando `x_ij = 1` (`u_j ≥ u_i + 1`).

### 5.9. Mostrar os valores das variáveis `u`
```python
for v in vertices:
    print(f'u_{v} = {u[v].solution_value()}')
```
Demonstra a ordem de visitação imposta pelo MTZ.

### 5.10. Aumentar o número de cidades
Trocar os CSVs em `docs/`. O código é genérico — lê `num_vertices` e os arcos automaticamente. Citar que o MTZ tem `O(n²)` restrições de subrota e fica lento para `n` grande (limitação conhecida da formulação MTZ vs. cortes de subrota DFJ).

### 5.11. Por que `BoolVar` e não `IntVar(0,1)`?
São equivalentes. `BoolVar(name)` é açúcar sintático para `IntVar(0, 1, name)`. O notebook `av3_leo.ipynb` usa `IntVar(0,1)` e dá o mesmo resultado.

### 5.12. Diferença entre `Constraint` e `RowConstraint`
São o mesmo objeto de restrição linear (`RowConstraint` é apelido de `Constraint` no `pywraplp`). Ambos aceitam `(limite_inferior, limite_superior, nome)`.
