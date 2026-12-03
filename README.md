# Cálculo Numérico — UNIFESP (2026/2)

## Literatura Matemática

> *"Um matemático, tal como um pintor ou um poeta, é um criador de padrões. Se os padrões do matemático são mais permanentes do que os daqueles, é porque são formados por ideias. Um pintor cria padrões com formas e cores, um poeta com palavras. Uma pintura pode dar corpo a uma 'ideia', mas essa ideia é frequentemente um lugar comum e sem importância. Em poesia, as ideias são bem mais importantes. [...] Por seu lado, o matemático não tem outro material com que trabalhar a não ser ideias e, portanto, é provável que os seus padrões sejam mais permanentes, uma vez que as ideias se desgastam menos do que as palavras com o tempo. Os padrões dos matemáticos, tal como os dos pintores ou dos poetas, devem ser belos; as ideias, como as cores ou as palavras, devem encaixar de um modo harmonioso. A beleza é o primeiro teste: não existe lugar permanente no mundo para matemática feia."*
>
> — **G. H. Hardy**, *Em Defesa de um Matemático* (*A Mathematician's Apology*, 1940, Seção 10)

Repositório com os notebooks, listas de exercícios, aulas práticas e tarefas investigativas desenvolvidas na disciplina de **Cálculo Numérico** (UNIFESP, 2026/2) em Python.

---

## Visão Geral das Atividades

| Notebook | Tema Principal | Principais Conteúdos | Abrir |
| :--- | :--- | :--- | :---: |
| [CN_Atividade1.ipynb](./CN_Atividade1.ipynb) | Erros Numéricos e Propagação de Erros | Truncamento vs. arredondamento, estatística descritiva, equação de Hagen–Poiseuille, `float32` vs. `float64`, animação em GIF | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luis-Menezes/2026_2_CalculoNumerico/blob/main/CN_Atividade1.ipynb) |
| [CN_Atividade2.ipynb](./CN_Atividade2.ipynb) | Estabilidade Numérica e Overflow | Diferenças finitas explícitas (difusão 1D de velocidade), critério $r \le 0{,}5$, refinamento de malha e regime estacionário | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luis-Menezes/2026_2_CalculoNumerico/blob/main/CN_Atividade2.ipynb) |
| [Sistemas_Lineares_Gauss_LU.ipynb](./Sistemas_Lineares_Gauss_LU.ipynb) | Sistemas Lineares: Gauss e Decomposição LU | Eliminação de Gauss, substituição regressiva/progressiva, pivoteamento parcial, fatoração LU (Doolittle) e animação 3D dos planos | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luis-Menezes/2026_2_CalculoNumerico/blob/main/Sistemas_Lineares_Gauss_LU.ipynb) |
| [CN_Atividade05.ipynb](./CN_Atividade05.ipynb) | Lista de Exercícios: Sistemas Lineares | Forma matricial $Ax=b$, escalonamento manual, classificação de sistemas, eliminação de Gauss em Python e balanço térmico | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luis-Menezes/2026_2_CalculoNumerico/blob/main/CN_Atividade05.ipynb) |
| [Tarefa_Interpolacao_Erros.ipynb](./Tarefa_Interpolacao_Erros.ipynb) | Erros em Métodos de Interpolação | Lagrange global, splines (linear, quadrática e cúbica natural), nós equiespaçados vs. Chebyshev-Lobatto e efeito de ruído | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luis-Menezes/2026_2_CalculoNumerico/blob/main/Tarefa_Interpolacao_Erros.ipynb) |
| [Integracao_Numerica_Aula_Calculo_Numerico.ipynb](./Integracao_Numerica_Aula_Calculo_Numerico.ipynb) | Integração Numérica | Regras compostas do ponto médio, trapézios e Simpson 1/3, estimativa de Richardson, dados tabelados e análise de convergência | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luis-Menezes/2026_2_CalculoNumerico/blob/main/Integracao_Numerica_Aula_Calculo_Numerico.ipynb) |

---

## Detalhamento das Atividades

### 1. Erros Numéricos, Aritmética de Ponto Flutuante e Escoamento em Nanocanais
**Arquivo:** [CN_Atividade1.ipynb](./CN_Atividade1.ipynb)

Estudo completo sobre representação numérica, erros de truncamento e arredondamento e como pequenos erros de entrada se propagam em modelos físicos não lineares.

- **Parte A — Truncamento e Arredondamento:**
  - Implementação das funções de truncamento, erro absoluto, erro relativo e erro percentual.
  - Comparação dos valores $x_1 = 3{,}14159265$, $x_2 = 98{,}76543$ e $x_3 = 0{,}00498765$ com $0$ a $4$ casas decimais em tabelas (`pandas`) e gráficos em escala logarítmica.
  - Discussão mostrando por que o arredondamento produz erro menor ou igual ao truncamento (ao escolher o valor representável mais próximo em vez de apenas descartar dígitos).
- **Parte B — Efeito em Estatísticas Descritivas:**
  - Análise de uma amostra de 10 medições comparando dados originais, arredondados e truncados para inteiros (média, desvio padrão, mínimo, máximo, amplitude e erros da média).
  - Gráficos comparativos de série, erros em barras e histogramas, mostrando que a representação inteira preserva bem a média (erros de $0{,}0165\%$ no arredondamento e $0{,}3480\%$ no truncamento), mas reduz a variabilidade aparente da distribuição.
- **Parte C (C1 e C2) — Propagação de Erros na Equação de Hagen–Poiseuille:**
  - Aplicação à vazão laminar em um tubo cilíndrico:
    $$Q = \frac{\pi r^4 \Delta p}{8 \mu L}$$
  - Avaliação do erro em $Q$ ao arredondar/truncar $r$, $\mu$ e $\Delta p$ separadamente e em conjunto.
  - Varredura de raios entre $0{,}70\text{ mm}$ e $0{,}90\text{ mm}$ (passo de $0{,}01\text{ mm}$), evidenciando a forte amplificação do erro causada pela dependência com $r^4$.
- **Parte D (D1, D2 e D3) — Nanocateter, Aproximação Linear e `float32` vs. `float64`:**
  - Simulação em escala nanométrica ($r = 50\text{ nm}$, $L = 10\,\mu\text{m}$, $\Delta p = 5000\text{ Pa}$) para perturbações $\Delta r \in [0{,}1;\, 5{,}0]\text{ nm}$, comparando $Q(r)$, $Q(r-\Delta r)$ e $Q(r+\Delta r)$ com a aproximação linear $\Delta Q \approx \frac{4Q}{r}\Delta r$.
  - Comparação direta entre precisão simples (`np.float32`) e dupla (`np.float64`), analisando o épsilon de máquina ($\varepsilon$) e a perda de precisão em pequenas variações relativas $\Delta r / r$ (de $10^{-1}$ até $10^{-8}$).
  - Discussão física sobre o aumento da razão superfície/volume em nanoescala e a predominância dos efeitos viscosos.
- **Exportação Visual e Parte 8 (GIF Demonstrativo):**
  - Script que reúne os 13 gráficos gerados em uma única imagem consolidada (`todos_os_graficos.png`).
  - Animação (`atividade_8_nanocanal.gif`) que exibe simultaneamente a construção progressiva da curva $Q \times r$ ($45$ a $55\text{ nm}$), a seção transversal do nanocanal e o erro percentual em relação a $r = 50\text{ nm}$.

---

### 2. Estabilidade Numérica, Overflow e Refinamento de Malha
**Arquivo:** [CN_Atividade2.ipynb](./CN_Atividade2.ipynb)

Simulação numérica da difusão unidimensional de velocidade em um fluido entre duas placas paralelas ($H = 0{,}01\text{ m}$, $\nu = 10^{-4}\text{ m}^2/\text{s}$, placa inferior movendo-se a $U = 1\text{ m/s}$) via esquema explícito de diferenças finitas, investigando a condição de estabilidade:

$$r = \frac{\nu \Delta t}{\Delta y^2} \le 0{,}5$$

- **Questões 1 e 2 — Estabilidade e Detecção de Overflow:**
  - Comparação entre o **Caso A** ($\Delta t = 0{,}001\text{ s}$, $r = 0{,}4$, estável) e o **Caso B** ($\Delta t = 0{,}002\text{ s}$, $r = 0{,}8$, instável) em `float32` e `float64`, capturando exceções numéricas com `np.errstate(over="raise", invalid="raise")`.
  - No caso instável, `float32` sofre *overflow* no passo **121** ($t = 0{,}2420\text{ s}$), enquanto `float64` falha no passo **917** ($t = 1{,}8340\text{ s}$), ilustrados em gráfico semilogarítmico e tabela resumo.
- **Questões 3 e 4 — Interpretação Física e Capacidade de Representação:**
  - Mostra que o crescimento exponencial da velocidade para $r = 0{,}8$ é um artefato de instabilidade numérica sem significado físico.
  - Evidencia que migrar de `float32` para `float64` **não elimina a instabilidade**, apenas adia o *overflow* (podendo até mascarar soluções não físicas em simulações curtas).
- **Questão 5 — Refinamento da Malha:**
  - Ao refinar a malha de $21$ para $41$ pontos ($\Delta y = 0{,}00025\text{ m}$), o limite de estabilidade cai para $\Delta t_{\max} = \frac{\Delta y^2}{2\nu} = 3{,}125 \times 10^{-4}\text{ s}$.
  - Manter $\Delta t = 0{,}001\text{ s}$ resulta em $r = 1{,}6$ e falha no passo **56**; reduzir para $\Delta t = 0{,}0002\text{ s}$ ($r = 0{,}32$) restabelece a estabilidade por todos os 2.000 passos.
- **Questões 6 e 7 — Perfil Estacionário e Conclusão:**
  - Simulação estável de 20.000 passos ($20\text{ s}$ em `float64`) comparada à solução analítica estacionária $u_{\text{est}}(y) = U(1 - y/H)$, alcançando erro máximo $E_\infty \approx 3{,}44 \times 10^{-15}\text{ m/s}$.

---

### 3. Sistemas Lineares: Eliminação de Gauss, Pivoteamento Parcial e Decomposição LU
**Arquivo:** [Sistemas_Lineares_Gauss_LU.ipynb](./Sistemas_Lineares_Gauss_LU.ipynb)

Estudo teórico e implementação didática passo a passo de métodos diretos para resolução de sistemas lineares $A\mathbf{x} = \mathbf{b}$.

- **Motivação e Operações Elementares:**
  - Formulação matricial $[A \mid \mathbf{b}]$ a partir de um exemplo de balanço térmico em rede nodal.
- **Eliminação de Gauss e Substituição Regressiva:**
  - Desenvolvimento manual completo de um sistema $3 \times 3$ seguido da implementação em Python (`eliminacao_gauss_sem_pivoteamento` e `substituicao_regressiva`), conferindo a solução contra `np.linalg.solve` e calculando o vetor resíduo $\mathbf{r} = \mathbf{b} - A\widehat{\mathbf{x}}$.
- **Pivoteamento Parcial:**
  - Tratamento de pivôs nulos ou muito pequenos com `gauss_pivoteamento_parcial`, selecionando o maior elemento em módulo na coluna e registrando as permutações de linhas.
- **Decomposição LU (Doolittle):**
  - Fatoração manual e algoritmo `doolittle_sem_pivoteamento` ($A = LU$ com diagonal unitária em $L$), resolvendo $L\mathbf{y} = \mathbf{b}$ via `substituicao_progressiva` e $U\mathbf{x} = \mathbf{y}$ via `substituicao_regressiva`.
  - Discussão de critérios práticos para escolher entre Gauss e LU (especialmente quando há múltiplos vetores $\mathbf{b}$ para a mesma matriz $A$).
- **Visualização 3D Animada (GIF):**
  - Geração do GIF `eliminacao_gauss_3d_equacoes_melhorado.gif`, que mostra a transformação das equações e dos três planos no espaço 3D durante cada etapa do escalonamento, destacando que o ponto solução $(2, 3, -1)$ permanece invariante.

---

### 4. Lista de Exercícios — Sistemas Lineares e Implementação Numérica
**Arquivo:** [CN_Atividade05.ipynb](./CN_Atividade05.ipynb)

Resolução analítica e computacional da lista de exercícios sobre sistemas lineares.

- **Parte 1 — Conceitos e Resolução Manual:**
  - Representação de sistemas $2 \times 2$ e $3 \times 3$ na forma matricial $Ax = b$.
  - Resolução manual passo a passo por eliminação de Gauss e substituição regressiva do sistema $3 \times 3$ com solução $(x, y, z) = (2, 3, -1)$.
- **Parte 2 — Classificação do Número de Soluções:**
  - Análise via redução da matriz aumentada de três sistemas $2 \times 2$, identificando e justificando os casos de **infinitas soluções** (sistema possível e indeterminado), **nenhuma solução** (sistema impossível) e **solução única** (sistema possível e determinado).
- **Parte 3 — Implementação em Python:**
  - Função própria `eliminacao_gauss(A, b)` (sem pivoteamento, com verificação de pivô nulo) que monta a matriz aumentada, executa a triangularização e a substituição regressiva e valida a saída contra `numpy.linalg.solve`.
- **Parte 4 — Aplicação em Balanço Térmico:**
  - Resolução manual e via código de uma rede térmica $3 \times 3$ com $\mathbf{b} = [15, 10, 10]^T$, determinando o equilíbrio térmico em $T_1 = T_2 = T_3 = 5$.

---

### 5. Tarefa Investigativa: Erros em Métodos de Interpolação
**Arquivo:** [Tarefa_Interpolacao_Erros.ipynb](./Tarefa_Interpolacao_Erros.ipynb)

Investigação comparativa de interpoladores na reconstrução do perfil de temperatura de uma barra aquecida de comprimento $L = 6\text{ m}$:

$$T(x) = 18 + 2{,}4\frac{x}{L} + 2{,}5\sin\!\left(\frac{\pi x}{L}\right)$$

Os métodos avaliados em uma malha fina de 2.001 pontos — por meio de **Erro Máximo Absoluto**, **MAE** e **RMSE** — são **Lagrange global** (`BarycentricInterpolator`), **Spline linear**, **Spline quadrática** (implementada do zero via sistema linear $3n \times 3n$) e **Spline cúbica natural** (`CubicSpline`).

- **Etapa 1 — Sete Sensores Exatos:** comparação das curvas reconstruídas e dos erros assinados; para poucos pontos exatos e função suave, Lagrange global obteve o menor RMSE ($3{,}3 \times 10^{-5}\text{ °C}$), seguido pela spline cúbica natural ($2{,}39 \times 10^{-4}\text{ °C}$).
- **Etapa 2 — Distribuição dos Sensores:** comparação entre nós **equiespaçados** e nós de **Chebyshev-Lobatto** para $N \in \{5, 9, 13, 17\}$, avaliando o controle de oscilações nas bordas.
- **Etapa 3 — Estudo de Convergência e Custo ($N = 4$ a $40$):** análise em escala logarítmica do erro máximo, RMSE e tempos de construção/avaliação para Lagrange equiespaçado, Lagrange em Chebyshev e spline cúbica natural.
- **Etapa 4 — Sensores Ruidosos e Recomendações:** injeção de ruído gaussiano ($\sigma = 0{,}15\text{ °C}$, $N = 9$), mostrando que a interpolação polinomial global amplifica o ruído, enquanto splines locais (linear/cúbica) apresentam menor erro — reforçando a preferência por suavização/regressão em dados ruidosos e o cuidado contra extrapolação.

---

### 6. Integração Numérica — Regras Compostas e Análise de Convergência
**Arquivo:** [Integracao_Numerica_Aula_Calculo_Numerico.ipynb](./Integracao_Numerica_Aula_Calculo_Numerico.ipynb)

Desenvolvimento teórico, implementação em Python e validação experimental de regras clássicas de quadratura para aproximar $\int_a^b f(x)\,dx$.

- **Regras Implementadas do Zero:**
  - **Ponto Médio Composto** ($O(h^2)$) com visualização dos retângulos.
  - **Trapézios Composto** ($O(h^2)$) com visualização dos segmentos lineares e análise do efeito da concavidade ($f''(x)$).
  - **Simpson 1/3 Composto** ($O(h^4)$, exigindo $n$ par), exato para polinômios até grau 3.
- **Validação e Estimativa de Erro:**
  - Comparação das três regras em $\int_0^1 e^{-x^2}\,dx$ usando `scipy.integrate.quad` como referência, com tabela de erros e gráfico log-log de convergência.
  - **Estimativa de erro por refinamento de Richardson**: $|I - I_{2n}| \approx \frac{|I_{2n} - I_n|}{2^p - 1}$, comparada com o erro real.
  - Verificação de exatidão de Simpson em $\int_0^2 x^3\,dx = 4$ e exemplo prático de integração de **dados tabelados** (cálculo de deslocamento a partir de medições de velocidade com `np.trapz`).
- **Atividade Guiada (Funções Senoidais):**
  - Estudo das integrais exatas $\int_0^\pi \operatorname{sen}(x)\,dx = 2$ e $\int_0^{\pi/2} \operatorname{sen}(2x)\,dx = 1$ para $n \in \{2, 4, 8, 16\}$.
  - Construção das tabelas de erro absoluto, gráficos log-log e cálculo empírico da ordem de convergência $p = \log_2(E_n / E_{2n})$, confirmando $p \approx 2$ para ponto médio e trapézios e $p \approx 4$ para Simpson (método mais eficiente para essas funções suaves).

---

## Como Executar os Notebooks

Você pode abrir qualquer notebook diretamente no **Google Colab** pelos botões na tabela acima ou executá-los localmente com Jupyter:

```bash
# 1. Clone o repositório
git clone https://github.com/Luis-Menezes/2026_2_CalculoNumerico.git
cd 2026_2_CalculoNumerico

# 2. Instale as dependências utilizadas nos notebooks
pip install numpy scipy pandas matplotlib seaborn pillow jupyter

# 3. Inicie o Jupyter Notebook ou JupyterLab
jupyter notebook
```

## Tecnologias Utilizadas

- **Python 3**
- **NumPy** & **SciPy** — computação numérica, álgebra linear, interpolação e quadratura de referência
- **Pandas** — organização e formatação de tabelas comparativas de erros e métricas
- **Matplotlib** & **Seaborn** — gráficos científicos, escalas log-log, superfícies 3D e animações
- **Pillow (PIL)** — exportação de mosaicos de figuras em PNG e animações em GIF
- **Jupyter Notebook / Google Colab** — ambiente interativo de desenvolvimento e documentação
