# #1

Всего троек $total = \binom{n}{3}$, сгенерируем число number от $1$ до $total$. Возьмем, биекцию из $Z_{total}$ в $\{(a, b, c): 1 \le a \lt b \lt c \le n\}$:

```
total
total = n * (n - 1) * (n - 2) / 6
number = randint(1, total)

```

# #2

Отсортируем числа, найдем совпадающие. Пусть $\pi_i$ - множество чисел $x_i$. Для каждого простого числа, найдем вероятности каждой степени. Пусть число $p_i$ мы выбрали $\alpha_i$ раз, тогда количество делителей равно $\prod{(\alpha_i + 1)}$, т.к. выбор чисел независим, можно рассматривать $\alpha_i$ как независимые величины, следовательно $\mathbb{E}[\prod{(\alpha_i + 1)}] = \prod{(\mathbb{E}[\alpha_i] + 1)}$. Т.к. $\alpha_i = \sum_{j:x_j=\pi_i}{\mathbf{1}_j}$, где $\mathbf{1}_j$ - индикатор события "число $x_j$ выбрано". Тогда $\mathbb{E}[\alpha_i]=\sum_{j:x_j=\pi_i}{\mathbb{E}[\mathbf{1}_j]}=\sum_{j:x_j=\pi_i}{p_j} = S_i$. Сгруппировав числа по равенству, посчитаем сумму S_i. Тогда ответ считается так:

$ans = \prod{(\mathbb{E}[\alpha_i] + 1)} = \prod{(S_i + 1)}$

Время работы: $\Theta(n \log n)$, т.к. сортировка + линейные проходы для подсчета $S_i$ и произведения в ответе

# #3

# #4

Пусть $P(A_i)=p \gt 0$. Тогда $0 = P(A_i \cap A_j \cap A_k) = p * P(A_i | (A_j \cap A_k)) \Rightarrow 1=P(\overline{A_i \cap A_j \cap A_k})=|_{t=1-p}^{B_i=\overline{A_i}}|=P(B_i \cup B_j \cup B_k) = P(B_i) + P(B_j) + P(B_k) - P(B_i \cap B_j) - P(B_j \cap B_k) - P(B_i \cap B_k) + P(B_i \cap B_j \cap B_k) = 3 t - 3 t P(B_i | B_j) + t * P(B_i | (B_j \cap B_k)) = 3t - 3t^2 + t * P(B_i | (B_j \cap B_k))$

# #5

# #6

# #7

# #8

# #9
