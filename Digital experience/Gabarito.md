# Gabarito Oficial: Sistemas Digitais

---

### Questão 1: Conversão de Bases e Complemento de Dois

**Resolução Passo a Passo:**

* **a) $213_{10}$ para Binário e Hexadecimal:**
  * **Binário:** Divisões sucessivas por 2 (ou decomposição em potências de 2: $128 + 64 + 16 + 4 + 1$):
    $$213_{10} = 11010101_2$$
  * **Hexadecimal:** Agrupando o binário em quadras (4 bits) da direita para a esquerda:
    * $1101_2 = 13_{10} = \text{D}_{16}$
    * $0101_2 = 5_{10} = 5_{16}$
    * $$213_{10} = \text{D}5_{16}$$

* **b) $A7F_{16}$ para Octal:**
  1. Converter Hexadecimal para Binário (4 bits por dígito):
     $$\text{A}_{16} = 1010_2, \quad 7_{16} = 0111_2, \quad \text{F}_{16} = 1111_2 \implies 101001111111_2$$
  2. Agrupar em trios (3 bits) da direita para a esquerda para obter Octal:
     $$101 \mid 001 \mid 111 \mid 111_2 \implies 5 \mid 1 \mid 7 \mid 7_8 = 5177_8$$

* **c) $-45_{10}$ em Complemento de Dois (8 bits):**
  1. Representação binária do número positivo $+45_{10}$ em 8 bits:
     $$+45_{10} = 00101101_2$$
  2. Inverter todos os bits (Complemento de Um):
     $$11010010_2$$
  3. Somar $1$ ao resultado (Complemento de Dois):
     $$11010010_2 + 1 = 11010011_2$$
     $$-45_{10} = 11010011_2$$

---

### Questão 2: Álgebra Booleana e Teoremas de De Morgan

Dada a expressão: $F(A, B, C) = \overline{A \cdot B} \cdot (A + \overline{C}) + A \cdot B \cdot C$

**Resolução Passo a Passo:**

* **a) Simplificação Algébrica:**
  1. Aplicar De Morgan no primeiro termo: $\overline{A \cdot B} = \overline{A} + \overline{B}$
     $$F = (\overline{A} + \overline{B}) \cdot (A + \overline{C}) + A \cdot B \cdot C$$
  2. Aplicar a distributiva:
     $$F = \overline{A}\cdot A + \overline{A}\cdot\overline{C} + \overline{B}\cdot A + \overline{B}\cdot\overline{C} + A\cdot B\cdot C$$
  3. Como $\overline{A}\cdot A = 0$:
     $$F = \overline{A}\overline{C} + A\overline{B} + \overline{B}\overline{C} + ABC$$
  4. Agrupar os termos $A\overline{B} + ABC = A(\overline{B} + BC) = A(\overline{B} + C) = A\overline{B} + AC$:
     $$F = \overline{A}\overline{C} + A\overline{B} + AC + \overline{B}\overline{C}$$
  5. Agrupar $\overline{A}\overline{C} + AC = A \odot C$ (XNOR). A expressão simplificada final é:
     $$F = \overline{A}\overline{C} + A\overline{B} + AC \quad \text{ou} \quad F = \overline{A}\overline{C} + \overline{B}\overline{C} + AC$$

* **b) Tabela Verdade:**

| $A$ | $B$ | $C$ | $A \cdot B$ | $\overline{A \cdot B}$ | $A + \overline{C}$ | Termo 1 | $A \cdot B \cdot C$ | **$F$** |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | **1** |
| 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | **0** |
| 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | **1** |
| 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | **0** |
| 1 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | **1** |
| 1 | 0 | 1 | 0 | 1 | 1 | 1 | 0 | **1** |
| 1 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | **0** |
| 1 | 1 | 1 | 1 | 0 | 1 | 0 | 1 | **1** |

---

### Questão 3: Portas Lógicas Universais

Dada a função: $S = (A \cdot B) + \overline{C}$

**Resolução Passo a Passo:**
1. Aplicar a dupla negação na expressão inteira:
   $$S = \overline{\overline{(A \cdot B) + \overline{C}}}$$
2. Aplicar o Teorema de De Morgan na barra inferior:
   $$S = \overline{\overline{A \cdot B} \cdot \overline{\overline{C}}} = \overline{\overline{A \cdot B} \cdot C}$$
3. **Implementação com portas NAND:**
   * **NAND 1:** Recebe as entradas $A$ e $B \implies \text{Saída } N_1 = \overline{A \cdot B}$
   * **NAND 2:** Recebe a saída $N_1$ e a entrada $C \implies \text{Saída } S = \overline{N_1 \cdot C} = \overline{\overline{A \cdot B} \cdot C}$
   
   *(Apenas **2 portas NAND** são necessárias).*

---

### Questão 4: Simplificação via Mapa de Karnaugh (K-Map)

Dada $F(A, B, C, D) = \sum m(0, 2, 5, 7, 8, 10, 13, 15)$

**Resolução Passo a Passo:**

* **a) e b) Montagem da Grelha e Agrupamentos:**

```
       CD  00   01   11   10
   AB    +----+----+----+----+
   00    | 1  | 0  | 0  | 1  |  -> m0, m2
         +----+----+----+----+
   01    | 0  | 1  | 1  | 0  |  -> m5, m7
         +----+----+----+----+
   11    | 0  | 1  | 1  | 0  |  -> m13, m15
         +----+----+----+----+
   10    | 1  | 0  | 0  | 1  |  -> m8, m10
         +----+----+----+----+
```

* **Grupo 1 (Cantos - Quad de 4 mintermos):** $m(0, 2, 8, 10)$
  * Elimina $A, C \implies$ Resta **$\overline{B}\cdot\overline{D}$**
* **Grupo 2 (Centro - Quad de 4 mintermos):** $m(5, 7, 13, 15)$
  * Elimina $A, C \implies$ Resta **$B\cdot D$**

* **c) Expressão Simplificada (SOP):**
  $$F(A, B, C, D) = \overline{B}\overline{D} + BD$$

---

### Questão 5: Somador Completo (*Full Adder*)

**Resolução Passo a Passo:**

* **a) Equações Booleanas:**
  * **Soma ($S$):** Ou-Exclusivo entre as três entradas:
    $$S = A \oplus B \oplus C_{\text{in}}$$
  * **Aviso de Transporte ($C_{\text{out}}$):**
    $$C_{\text{out}} = (A \cdot B) + C_{\text{in}} \cdot (A \oplus B) \quad \text{ou} \quad C_{\text{out}} = A\cdot B + A\cdot C_{\text{in}} + B\cdot C_{\text{in}}$$

* **b) Estrutura Interna:**
  Um *Full Adder* é construído utilizando exatamente **2 Meio-Somadores (*Half Adders*)** e **1 porta OR** (para combinar os *carries* parciais).

---

### Questão 6: Multiplexadores (MUX)

Dada $F(A, B, C) = \sum m(1, 3, 4, 7)$

**Resolução Passo a Passo:**
1. Conectar as variáveis aos seletores: $S_2 = A$, $S_1 = B$, $S_0 = C$.
2. As entradas de dados $D_0$ a $D_7$ do MUX $8:1$ correspondem aos mintermos de $0$ a $7$.
3. Se o mintermo está presente na função, a entrada recebe nível alto (**1**); caso contrário, recebe nível baixo (**0**):
   * $D_0 = 0$
   * $D_1 = 1$
   * $D_2 = 0$
   * $D_3 = 1$
   * $D_4 = 1$
   * $D_5 = 0$
   * $D_6 = 0$
   * $D_7 = 1$

---

