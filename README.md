# Classificador Perceptron de Camada Única 🧠

Este repositório contém a implementação em Python de um neurônio Perceptron de uma única camada, utilizando a biblioteca **NumPy**. O projeto foi desenvolvido como parte das atividades práticas da disciplina **Inteligência Computacional Aplicada** no programa de **Mestrado**, tendo como objetivo resolver um problema clássico de classificação binária linearmente separável.

## Especificações do Modelo

O classificador foi projetado seguindo os parâmetros estruturais descritos no problema:
* **Entradas ($x_1, x_2$)**: Coordenadas bidimensionais das amostras.
* **Entrada Fixa (Bias)**: $x_0 = +1$ com peso associado $w_0$.
* **Saída Desejada ($d$)**: Classe binária (0 ou 1).
* **Pesos Iniciais**: Todos inicializados em zero ($[0.0, 0.0, 0.0]$).
* **Taxa de Aprendizagem ($\eta$)**: $1.0$ (igual à unidade).
* **Função de Ativação**: Função Limiar (*Hard Limiter*).

## 🚀 Como Executar o Projeto

1. Certifique-se de ter o **NumPy** instalado no seu ambiente:
```bash
pip install numpy
```

2. Execute o script principal do Perceptron:
```bash
python main.py
```

## 📊 Resultados do Treinamento

O algoritmo processou os dados da tabela de forma sequencial e atingiu a **convergência completa (zero erros) na Época 2**. Veja a saída registrada no terminal:

```text
===========================================
       RESULTADO FINAL DO TREINAMENTO
===========================================
 Peso do Bias (w0 ou b) : -1.00
 Peso da Entrada x1 (w1): -2.00
 Peso da Entrada x2 (w2): -2.00
===========================================
 Equação do Combinador Linear:
 v = (-1.00)*1 + (-2.00)*x1 + (-2.00)*x2
===========================================
```

### 📐 Modelo Matemático Final
O potencial de ativação $v$ que determina a fronteira de decisão do neurônio ficou definido pela equação:

$$v = -1 - 2x_1 - 2x_2$$

A decisão final segue a regra da função limiar:
* Se $v \ge 0 \rightarrow$ O neurônio classifica a amostra como **1**.
* Se $v < 0 \rightarrow$ O neurônio classifica a amostra como **0**.