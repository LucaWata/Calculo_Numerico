# Calculo_Numerico

Repositório dedicada às atividades, exercícios práticos e materiais de estudo da disciplina de **Cálculo Numérico**.

### Atividades e Notebooks
- `Atividade_01.ipynb` — Truncamento, arredondamento, propagação/sensibilidade de erros e precisão computacional (float32 vs. float64), com aplicações em medidas de pressão arterial, escoamento em tubo (Hagen-Poiseuille) e nanocatetere.
- `Atividade_02.ipynb` — Simulação de difusão de velocidade em fluido entre placas paralelas ($\partial u/\partial t = \nu\,\partial^2 u/\partial y^2$) via Euler explícito e diferenças centrais, analisando estabilidade ($r \le 0{,}5$), detecção de overflow (float32 vs. float64), refinamento de malha (41 pontos) e comparação com o perfil estacionário.
- `Atividade_3.ipynb` — Métodos de localização de raízes (Bisseção, Newton e Secante) aplicados às funções $f_1$ a $f_4$ com tolerância $10^{-6}$ e até 100 iterações, tabela comparativa de iterações e resíduos ($\vert{}f(x)\vert{}$) e animações em GIF (bissecao_f1.gif, newton_f1.gif, secante_f1.gif).
- `Atividade_4.ipynb` — Eliminação de Gauss com pivoteamento parcial para sistemas 3×3, classificação por posto matricial (solução única, infinitas soluções ou sem solução) e geração de animação em GIF (eliminacao_gauss_fluido.gif) com matriz aumentada, smoothstep e planos 3D interativos via ipywidgets.
- `Atividade_5.ipynb` — Sistemas lineares na forma matricial ($Ax = b$), análise do número de soluções (única, infinitas ou inexistente), eliminação de Gauss com substituição regressiva em Python comparada a np.linalg.solve e aplicação a um modelo de balanço térmico ($T_1, T_2, T_3$).
- `Atividade_7.ipynb` — Método iterativo de Gauss-Seidel (tol = 1e-5, critério $\|x^{(k)} - x^{(k-1)}\|_\infty < 10^{-5}$, convergência em 6 iterações para $x \approx 1$, $y \approx 2$, $z \approx -1$), tabela por iteração e gráficos de evolução das incógnitas e do erro em escala logarítmica (com parte manuscrita em Atividade_7_CN_parte_manuscrita.pdf).
- `Atividade_7_CN_parte_manuscrita.pdf` — Resolução/parte manuscrita referente à Atividade 7.
- `Minha_Literatura_Matematica` - Poema sobre a matematica de Millôr Fernandes.
- `Stencil comandos básicos em python` - Resumo dos principais comandos básicos do Python.

### Interpolação Polinomial
- `atividade_explanatoria_interpolacao_polinomial.ipynb` — 
Notebook explicativo (298 KB, criado no Colab) sobre interpolação polinomial, com conceitos, exemplos e desenvolvimento didático do tema.
- `tarefa_interpolacao_erros.ipynb` — Lista/tarefa em notebook (703 KB, 1573 linhas, criado no Colab) focada em interpolação polinomial e análise de erros.

## Tecnologias e Ferramentas
- **Python** (Jupyter Notebook)
- Principais bibliotecas utilizadas nos notebooks `NumPy`, `SciPy`, `Matplotlib`, `SymPy`

## Como Executar os Notebooks

Você pode rodar os arquivos `.ipynb` diretamente no navegador pelo **Google Colab** (sem instalar nada na máquina) ou baixar o repositório para executar localmente no **Jupyter Notebook** ou **VS Code**.

### Opção 1: Google Colab (direto no navegador)
1. Acesse o [Google Colab](https://colab.research.google.com).
2. Vá em **Arquivo > Abrir notebook**, clique na aba **GitHub** e cole a URL do repositório:
   ```
   [https://github.com/LucaWata/Calculo_Numerico](https://github.com/LucaWata/Calculo_Numerico)

### Opção 2: Execução local (Git + Jupyter / VS Code)
1. Clone este repositório:
   ````
   git clone [https://github.com/LucaWata/Calculo_Numerico.git] https://github.com/LucaWata/Calculo_Numerico.git)
2. Acesse a pasta do projeto:
   cd Calculo_Numerico
3. Crie e ative um ambiente virtual Python:
   python -m venv .venv
   source .venv/bin/activate (Linux/macOS)
   .venv\Scripts\Activate.ps1 (Windows (PowerShell))
4. Instale as bibliotecas nos notebooks:
   pip install numpy matplotlib scipy sympy pandas ipywidgets pillow jupyter
5. Abra a pasta no VS Code ou inicie no Jupyter Notebook no terminal:
   jupyter notebook
6. Abra o arquivo .ipynb desejado e execute as células em ordem com `Shift` + `Enter`
