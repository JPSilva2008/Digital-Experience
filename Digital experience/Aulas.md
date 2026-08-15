# Diretório de Estudos: Sistemas Digitais e Circuitos Combinacionais

---

## 1. Sistemas Numéricos e Conversões (Aulas 01 e 02)

### Principais Bases
* **Binário (Base 2):** Usa apenas os dígitos `0` e `1`. Cada dígito é um *bit*.
* **Hexadecimal (Base 16):** Usa de `0` a `9` e as letras `A` (10) até `F` (15). Muito usado para simplificar binários.

### Conversões Rápidas
* **Base $N$ para Decimal:** Multiplica-se cada dígito pela base elevada à sua respectiva posição (da direita para a esquerda, começando em 0).
  $$\text{Ex: } 1011_2 = (1 \cdot 2^3) + (0 \cdot 2^2) + (1 \cdot 2^1) + (1 \cdot 2^0) = 8 + 0 + 2 + 1 = 11_{10}$$
* **Decimal para Base $N$:** Divisões sucessivas pela base até o quociente ser 0. O número convertido é lido pegando os restos de baixo para cima.

---

## 2. Portas Lógicas Fundamentais (Aulas 03, 04 e 08)

As portas lógicas são os blocos construtivos básicos de qualquer circuito digital.

| Porta Lógica | Operação Lógica | Expressão Booleana | Regra de Ouro |
| :--- | :--- | :--- | :--- |
| **NOT** (Inversora) | Inversão | $S = \overline{A}$ | Inverte o bit de entrada (0 vira 1, 1 vira 0). |
| **AND** ($E$) | Conjunção | $S = A \cdot B$ | A saída só é **1** se **todas** as entradas forem 1. |
| **OR** ($OU$) | Disjunção | $S = A + B$ | A saída é **1** se **pelo menos uma** entrada for 1. |
| **NAND** (Não-E) | AND Invertido | $S = \overline{A \cdot B}$ | Saída é **0** apenas se todas as entradas forem 1. |
| **NOR** (Não-OU) | OR Invertido | $S = \overline{A + B}$ | Saída é **1** apenas se todas as entradas forem 0. |
| **XOR** (OU Exclusivo) | Diferença | $S = A \oplus B$ | Saída é **1** se as entradas forem **diferentes**. |
| **XNOR** (Coincidência)| Igualdade | $S = \overline{A \oplus B}$ | Saída é **1** se as entradas forem **iguais**. |


---

## 3. Álgebra Booleana e Simplificação (Aulas 05 e 06)

### Teoremas de De Morgan (Indispensáveis para Provas)
Eles explicam como quebrar a barra de inversão de expressões inteiras:
1. **Primeira Lei:** A barra quebra e o sinal de vezes vira mais.
   $$\overline{A \cdot B} = \overline{A} + \overline{B}$$
2. **Segunda Lei:** A barra quebra e o sinal de mais vira vezes.
   $$\overline{A + B} = \overline{A} \cdot \overline{B}$$

### Propriedades de Identidade e Absorção
* $A \cdot 0 = 0 \quad$ e $\quad A + 1 = 1$
* $A \cdot 1 = A \quad$ e $\quad A + 0 = A$
* $A \cdot \overline{A} = 0 \quad$ e $\quad A + \overline{A} = 1$
* **Absorção:** $A + (A \cdot B) = A$

---

## 4. Mapa de Karnaugh (Aula 07)

Método gráfico usado para simplificar expressões booleanas sem precisar aplicar teoremas algébricos passo a passo.

### Regras de Agrupamento
1. Monte o mapa com células representando os termos da tabela verdade (2 variáveis = 4 células, 3 variáveis = 8 células, 4 variáveis = 16 células).
2. Agrupe os bits `1` vizinhos em laços que contenham potências de 2 elementos ($1, 2, 4, 8 \text{ ou } 16$). **Nunca faça laços de 3 ou 5 elementos.**
3. Faça os maiores laços possíveis e permita que eles se cruzem/compartilhem elementos.
4. **Leitura do Laço:** A variável que mudar de estado (ex: de $A$ para $\overline{A}$) dentro do mesmo laço é **eliminada**. A que se mantiver igual sobrevive para a resposta final.


---

## 5. Aritmética Binária e Circuitos Somadores (Aulas 09 e 10)

### Operações Básicas
* $0 + 0 = 0$
* $0 + 1 = 1$
* $1 + 1 = 0$ (e "vai um" para a próxima coluna, ou seja, $10_2$)
* $1 + 1 + 1 = 1$ (e "vai um" para a próxima coluna, ou seja, $11_2$)

### Circuitos Somadores e Subtratores
* **Meio-Somador (Half-Adder):** Soma dois bits de entrada ($A$ e $B$). Gera dois resultados: a Soma ($S = A \oplus B$) e o "Vai um" ($C_{out} = A \cdot B$). Não aceita um "vai um" vindo de uma soma anterior.
* **Somador Completo (Full-Adder):** Soma três bits ($A$, $B$ e o $C_{in}$ vindo da coluna anterior). É o circuito real usado para somar números de vários bits em cascata.

---

## 6. Circuitos Combinacionais Avançados (Aula 11)

### Multiplexador (MUX)
* **O que faz:** Funciona como uma chave seletora de dados. Ele tem várias entradas de dados, mas **apenas uma única saída**.
* **Como escolhe:** Entradas de controle (seleção) decidem qual das entradas de dados será espelhada na saída. Se você tem $n$ variáveis de seleção, consegue controlar $2^n$ entradas de dados.

### Demultiplexador (DEMUX)
* **O que faz:** O inverso exato do MUX. Ele possui **apenas uma entrada de dados** e várias saídas possíveis.
* **Como escolhe:** As variáveis de controle definem para qual das saídas o dado de entrada será enviado.