---
Заметка создана: "2026-10-05"
---
## Напряженность поля сферы

$$
E = k\frac{q_{\text{сф}}}{r^2}
$$

$$
q_{\text{сф}} = \sigma\cdot4\pi R^2
$$

### Снаружи

1. Поверхность – сфера.

2.

$$
\Phi_E = E\cdot4\pi r^2
$$

3.

$$
\sum q = q_{\text{сф}}
$$

4.

$$
\Phi_E = \frac{\sum q}{\varepsilon_0}
\Rightarrow
E\cdot4\pi r^2 = \frac{q_{\text{сф}}}{\varepsilon_0}
$$

$$
E_{\text{сф}}^{\text{снар}} =
\frac{q_{\text{сф}}}{4\pi\varepsilon_0r^2}
$$

### Внутри

1. Поверхность – сфера.

2.

$$
\Phi_E = E\cdot4\pi r^2
$$

3.

$$
\sum q = 0
$$

$$
E_{\text{сф}}^{\text{внутр}} = 0
$$
![[Pasted image 20261229233748.png]]
![[Pasted image 20261229233754.png]]


## Напряженность поля шара

$$
q_{\text{ш}} = \rho\cdot V_{\text{ш}} =
\rho\frac{4\pi}{3}R^3
$$

$\rho$ – объемная плотность заряда.

### Снаружи

1. Поверхность – сфера.

2.

$$
\Phi_E = E\cdot4\pi r^2
$$

3.

$$
\sum q = q_{\text{ш}}
$$

4.

$$
E_{\text{ш}}^{\text{снар}} =
\frac{q_{\text{ш}}}{4\pi\varepsilon_0r^2}
$$

### Внутри

1. Поверхность – сфера.

2.

$$
\Phi_E = E\cdot4\pi r^2
$$

3.

$$
\sum q = \rho\cdot\frac{4\pi r^3}{3}
$$

4.

$$
E\cdot4\pi r^2 =
\frac{4\pi r^3\cdot\rho}{3\varepsilon_0}
$$

$$
E_{\text{ш}}^{\text{внутр}} =
\frac{\rho r}{3\varepsilon_0}
$$
![[Pasted image 20261229233806.png]]
![[Pasted image 20261229233811.png]]

## Работа сил электростатического поля

$$
A = \int dA
$$

$$
dA = F_r dr
$$

$$
F = k\frac{q_1q_2}{r^2}
$$

$$
A = \int_{r_1}^{r_2}k\frac{q_1q_2}{r^2}dr =
\left(k\frac{q_1q_2}{r_1}-
k\frac{q_1q_2}{r_2}\right) =
q_2\left(k\frac{q_1}{r_1}-
k\frac{q_1}{r_2}\right)
$$

$$
W_1 = k\frac{q_1q_2}{r_1};
\qquad
W_2 = k\frac{q_1q_2}{r_2}
$$

$W$ – потенциальная энергия.

$$
A = W_1-W_2
$$

$$
A = -\Delta W
$$

$$
\varphi_1 = k\frac{q_1}{r_1};
\qquad
\varphi_2 = k\frac{q_1}{r_2}
$$

$$
A = q_2(\varphi_1-\varphi_2)
$$

$$
A = -q_2\Delta\varphi
$$

## Потенциал

Потенциал поля в точке – потенциальная энергия единичного заряда, помещенного в эту точку.

$$
\varphi = \frac{W}{q}
$$

Потенциал в точке – работа по перемещению единичного заряда из этой точки в бесконечность (т.к. $\varphi_\infty\sim 0$).

$$
A_{1\to\infty} = q(\varphi_1-\varphi_\infty)
$$

## Потенциал и энергия системы зарядов

$$
\varphi = \frac{W}{q}
$$

Пусть источник поля – несколько зарядов. Найти энергию этой системы:

$$
W = \frac{1}{2}\sum_{i=1}^{N}\varphi_iq_i
$$

Пусть источник поля – несколько зарядов.

$$
\varphi_A = \sum\varphi_i
$$

$$
\varphi_A =
k\frac{q_1}{r_1}+
k\frac{q_2}{r_2}+
k\frac{q_3}{r_3}
$$

Пусть в т. А помещен $q_{\text{проб}} = q_A$.

$$
W_{q_A} = q_A\cdot\varphi_A
$$
![[Pasted image 20261229233844.png]]

## Связь потенциала и напряженности ($\varphi$ и $\vec{E}$)

Градиент:

- вектор;
- оператор;
- производная.

$$
\vec{\nabla} =
\frac{\partial}{\partial x}i+
\frac{\partial}{\partial y}j+
\frac{\partial}{\partial z}k
$$

Работа:

$$
\begin{cases}
dA = -q d\varphi \\
dA = F dr
\end{cases}
$$

$$
-q d\varphi = Eq dr
$$

$$
E = -\frac{d\varphi}{dr}
$$

– связь между модулем $E$ и $\varphi$.

$$
\varphi = k\frac{q}{r}
\Rightarrow
E = -\frac{d\varphi}{dr} = k\frac{q}{r^2}
$$

$$
\vec{E} = -\vec{\nabla}\varphi
$$

$$
E_x = -\frac{\partial\varphi}{\partial x}
$$

$$
E_y = -\frac{\partial\varphi}{\partial y}
$$

$$
E_z = -\frac{\partial\varphi}{\partial z}
$$

$$
-d\varphi = E dr
$$

$$
-\Delta\varphi = \int E dr
$$

## Электростатическое поле – потенциальное (консервативное)

Поле является потенциальным, если работа сил этого поля по замкнутому контуру равна нулю.

$$
A = \int_{r_1}^{r_1}k\frac{q_1q_2}{r^2}dr =
\left(k\frac{q_1q_2}{r_1}-
k\frac{q_1q_2}{r_1}\right) = 0
$$

## Теорема о циркуляции

Циркуляция – интеграл вдоль замкнутого контура.

Теорема о циркуляции – одно из уравнений Максвелла.

Запишем работу вдоль замкнутого контура через вектор напряженности $F = qE$.

$$
A = \oint_L qE dl = 0
$$

$$
\oint_L E dl = 0
$$

Теорема о циркуляции для E:

**Циркуляция E электростатического поля равна нулю.**

В нестатических E теорема о циркуляции меняется.

## Расчет разности потенциалов по напряженности

$$
A = \int_{r_1}^{r_2}qE dr =
q(\varphi_1-\varphi_2)
$$

$$
\Delta\varphi = (\varphi_1-\varphi_2) =
\int_{r_1}^{r_2}E dr
$$

$$
\Delta\varphi = \varphi_2-\varphi_1 =
-\int_{r_1}^{r_2}E dr
$$

## Расчет разности потенциалов по напряженности

**3.38.** Электростатическое поле создается равномерно заряженной сферической поверхностью радиусом $R = 10$ см с общим зарядом $Q = 15$ нКл. Определите разность потенциалов между двумя точками этого поля, лежащими на расстояниях $r_1 = 5$ см и $r_2 = 15$ см от поверхности сферы.

Ответ: $\Delta\varphi = 360$ В.

$$
E_{\text{сф}}^{\text{снар}} =
k\frac{q_{\text{сф}}}{r^2}
$$

$$
\Delta\varphi = \varphi_1-\varphi_2 =
\int_{r_1}^{r_2}E dr =
\int_{0{,}15}^{0{,}25}k\frac{q_{\text{сф}}}{r^2}dr =
$$

$$
= \left.kq_{\text{сф}}
\left(-\frac{1}{r}\right)\right|_{0{,}15}^{0{,}25} =
$$

$$
= 9\cdot10^9\cdot15\cdot10^{-9}
\left(\frac{1}{0{,}15}-\frac{1}{0{,}25}\right) =
$$

$$
= 9(100-60) = 360\;\text{В}
$$

## Расчет разности потенциалов по напряженности

**3.24.** Электростатическое поле создается положительно заряженной бесконечной нитью с постоянной линейной плотностью $\tau = 1$ нКл/см.

Какую скорость приобретет электрон, приблизившись под действием поля к нити вдоль линии напряженности с расстояния $r_1 = 1{,}5$ см до $r_2 = 1$ см?

$$
\Delta W_{\text{кин}} = A =
-q\Delta\varphi =
-q\int_{r_1}^{r_2}E dr
$$

$$
E_{\text{нити}} = \frac{2k\tau}{r}
$$

$$
\Delta W_{\text{кин}} =
W_{\text{кин}2}-W_{\text{кин}1} =
\frac{mv^2}{2}
$$

$$
W_{\text{кин}1} = 0
$$

$$
A = q2k\tau\int_{r_2}^{r_1}\frac{dr}{r} =
\left.2k\tau q\ln r\right|_{r_2}^{r_1} =
2k\tau q\ln\frac{1{,}5}{1}
$$

$$
v =
$$
![[Pasted image 20261229233934.png]]

## Диполь

Диполь – система из двух зарядов одинаковой величины и разного знака, расположенные близко друг к другу, по сравнению с расстоянием до точки.

$$
E = k\frac{q}{r^3}\sqrt{1+3\cos^2\alpha}
$$

$$
\vec{p} = q\vec{l}
$$
![[Pasted image 20261229233948.png]]
