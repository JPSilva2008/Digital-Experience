# Lista de Exercícios: Sistemas Digitais

---

### Questão 1: Conversão de Bases e Complemento de Dois
Efetue as seguintes conversões e operações numéricas:
* **a)** Converta o número decimal $213_{10}$ para a sua representação em **Binário** e **Hexadecimal**.
* **b)** Converta o número hexadecimal $A7F_{16}$ para **Octal**.
* **c)** Represente o número decimal $-45_{10}$ em binário de **8 bits** utilizando a representação em **Complemento de Dois**.

---

### Questão 2: Álgebra Booleana e Teoremas de De Morgan
Dada a expressão booleana $F(A, B, C) = \overline{A \cdot B} \cdot (A + \overline{C}) + A \cdot B \cdot C$:
* **a)** Aplique as leis e teoremas da Álgebra de Boole (incluindo os Teoremas de De Morgan) para simplificar a expressão $F$ ao seu formato mínimo.
* **b)** Escreva a tabela verdade correspondente à função $F$.

---

### Questão 3: Portas Lógicas Universais
Qualquer circuito combinacional pode ser construído exclusivamente utilizando portas **NAND** ou **NOR**.
* Considere a função booleana $S = (A \cdot B) + \overline{C}$. Desenhe o diagrama lógico ou descreva a implementação desse circuito utilizando **apenas portas NAND de 2 entradas**.

---

### Questão 4: Simplificação via Mapa de Karnaugh (K-Map)
Minimize a função booleana de 4 variáveis $F(A, B, C, D) = \sum m(0, 2, 5, 7, 8, 10, 13, 15)$ utilizando o Mapa de Karnaugh:
* **a)** Monte a grelha do Mapa de Karnaugh $4 \times 4$ com os mintermos preenchidos.
* **b)** Desenhe os agrupamentos (enlaces) de maior tamanho possível.
* **c)** Escreva a expressão simplificada na forma de **Soma de Produtos (SOP)**.

---

### Questão 5: Somador Completo (*Full Adder*)
O Somador Completo é um bloco combinacional fundamental na construção de ULA (Unidade Lógica e Aritmética).
* **a)** Deduza as equações booleanas para a **Soma** ($S$) e o **Aviso de Transporte de Saída** ($C_{\text{out}}$) em função das entradas $A$, $B$ e $C_{\text{in}}$.
* **b)** Quantos meio-somadores (*Half Adders*) e portas lógicas adicionais são necessários para construir um *Full Adder*?

---

### Questão 6: Multiplexadores (MUX)
Um multiplexador de $8:1$ possui 8 linhas de entrada de dados ($D_0$ a $D_7$), 3 linhas de seleção ($S_2, S_1, S_0$) e 1 saída $Y$.
* Descreva como implementar a função booleana $F(A, B, C) = \sum m(1, 3, 4, 7)$ utilizando esse MUX de $8:1$, indicando claramente o que deve ser conectado em cada entrada de dados e de seleção.

---

