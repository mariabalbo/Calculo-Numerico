<div align="center">

# Cálculo Numérico

**Atividades da disciplina de Cálculo Numérico (UNIFESP, 2º semestre de 2026), resolvidas em Python**

Erros numéricos · Estabilidade · Raízes de equações · Sistemas lineares · Interpolação

[![Python 3](https://img.shields.io/badge/Python-3-306998?style=flat-square&logo=python&logoColor=white)](#como-executar)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=flat-square&logo=jupyter&logoColor=white)](#atividades)
[![Google Colab](https://img.shields.io/badge/Google_Colab-Executar-F9AB00?style=flat-square&logo=googlecolab&logoColor=black)](#como-executar)

[Atividades](#atividades) · [Como executar](#como-executar) · [Materiais complementares](#materiais-complementares)

</div>

## Atividades

Cada notebook reúne o enunciado, o código e a discussão dos resultados de uma atividade.

| Notebook | Conteúdo | Executar |
| :--- | :--- | :---: |
| [Atividade 1](Atividade1_CN.ipynb) | **Erros numéricos.** Erro absoluto, relativo e percentual; truncamento versus arredondamento; propagação de erros em cálculos encadeados. | [Colab][colab-1] |
| [Atividade 2](Atividade2_CN.ipynb) | **Estabilidade e overflow.** Simulação de difusão de velocidade entre placas, verificação do limite de estabilidade do passo de tempo e detecção de overflow em `float32` e `float64`. | [Colab][colab-2] |
| [Atividade 3](Atividade3_CN.ipynb) | **Raízes de funções.** Implementação e comparação dos métodos da bisseção, Newton–Raphson e secante em quatro funções-teste. | [Colab][colab-3] |
| [Atividade 4](Atividade4_CN.ipynb) | **Eliminação de Gauss.** Resolução passo a passo de um sistema 3×3, com animação das operações sobre a matriz aumentada. | [Colab][colab-4] |
| [Atividade 5](Atividade5_CN.ipynb) | **Sistemas lineares.** Forma matricial, eliminação de Gauss implementada em Python e aplicação a um modelo de balanço térmico. | [Colab][colab-5] |
| [Atividade 6](Atividade6_CN.ipynb) | **Método de Gauss–Seidel.** Solução iterativa de um sistema linear com tolerância de 10⁻⁵ e acompanhamento das iterações (questões 5 a 7). Resolução manual em [PDF](Atividade6_CN.pdf). | [Colab][colab-6] |
| [Atividade 7](Atividade7_CN.ipynb) | **Interpolação polinomial.** Atividade guiada sobre interpolação e extrapolação, construção do polinômio interpolador e efeito do grau. | [Colab][colab-7] |

As Atividades 1, 2 e 3 foram feitas em dupla com Victoria Ayumi Kose.

## Como executar

### No Google Colab

1. Clique em **Colab** na linha da atividade.
2. No menu **Ambiente de execução**, escolha **Executar tudo**, ou rode uma célula de cada vez para acompanhar os resultados.

### No computador

Com Git e Python 3 instalados:

```bash
git clone https://github.com/mariabalbo/Calculo-Numerico.git
cd Calculo-Numerico
python -m pip install jupyterlab numpy pandas matplotlib scipy
python -m jupyterlab
```

Algumas células (download de GIFs e tabelas na Atividade 3) usam `google.colab.files` e só funcionam no Colab.

## Materiais complementares

- [Stencil: funções básicas em Python (PDF)](Stencil_Funcoes_Python.pdf): resumo manuscrito das funções nativas usadas na disciplina (`print`, `input`, `round`, `abs`, `len`, `enumerate` etc.)
- [Atividade 6: resolução manual (PDF)](Atividade6_CN.pdf)
- [Minha Literatura Matemática (PDF)](Minha%20Literatura%20Matem%C3%A1tica.pdf): leitura de *When I Heard the Learn'd Astronomer*, de Walt Whitman (1865), relacionada aos temas da disciplina

[colab-1]: https://colab.research.google.com/github/mariabalbo/Calculo-Numerico/blob/main/Atividade1_CN.ipynb
[colab-2]: https://colab.research.google.com/github/mariabalbo/Calculo-Numerico/blob/main/Atividade2_CN.ipynb
[colab-3]: https://colab.research.google.com/github/mariabalbo/Calculo-Numerico/blob/main/Atividade3_CN.ipynb
[colab-4]: https://colab.research.google.com/github/mariabalbo/Calculo-Numerico/blob/main/Atividade4_CN.ipynb
[colab-5]: https://colab.research.google.com/github/mariabalbo/Calculo-Numerico/blob/main/Atividade5_CN.ipynb
[colab-6]: https://colab.research.google.com/github/mariabalbo/Calculo-Numerico/blob/main/Atividade6_CN.ipynb
[colab-7]: https://colab.research.google.com/github/mariabalbo/Calculo-Numerico/blob/main/Atividade7_CN.ipynb
