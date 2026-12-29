---
Заметка создана: "2026-09-21"
---
## Напряженность поля полусферы в центре полусферы

$$
dE_k = k\frac{dq_k}{r^2}\cdot\frac{h}{r} =
k\frac{dq_k}{R^3}\cdot h
$$

$$
dq_k = \sigma\cdot dS;
\qquad
dS = 2\pi r dl
$$

$$
E = \int dE_k =
\int k\frac{\sigma\cdot 2\pi r dl\cdot h}{R^3} =
\frac{k\sigma 2\pi}{R^3}\int r\cdot dl\cdot h =
$$

$$
= \left|
\begin{gathered}
dl = R d\alpha \\
r = R\sin\alpha \\
h = R\cos\alpha
\end{gathered}
\right| =
$$

$$
= \frac{k\sigma 2\pi}{R^3}
\int R^3\sin\alpha\cos\alpha d\alpha =
$$

$$
= k\sigma 2\pi
\int_0^{\pi/2}\sin\alpha d\sin\alpha =
$$

$$
= \left.k\sigma\pi\sin^2\alpha\right|_0^{\pi/2} =
k\sigma\pi = \frac{\sigma}{4\varepsilon_0}
$$
![[Pasted image 20261229233153.png]]
![[Pasted image 20261229233158.png]]

## Поток вектора напряженности

Поток вектора напряженности – скалярная величина, равная произведению $E_n$ на $dS$.

Поток вектора напряженности – число силовых линий, которые пересекают площадку $dS$.

$$
d\Phi = E dS\cos\alpha
$$

$$
\Phi = \int E dS\cos\alpha
$$

$$
\Phi = ES
$$

$$
\Phi = E\cos\alpha\cdot S
$$
![[Pasted image 20261229233217.png]]
![[Pasted image 20261229233221.png]]

## Пример

**14.53.** Прямоугольная плоская площадка со сторонами, длины $a$ и $b$ которых равны 3 и 2 см соответственно, находится на расстоянии $R = 1$ м от точечного заряда $Q = 1$ мкКл. Площадка ориентирована так, что линии напряженности составляют угол $\beta = 30^\circ$ с ее поверхностью. Найти поток $\Phi_E$ вектора напряженности через площадку.

$$
\Phi_E = E\cos\alpha\cdot S
\quad
\left[\frac{\text{В}}{\text{м}}\cdot\text{м}^2\right]
$$

$$
\Phi = k\frac{q}{r^2}\cdot\cos60^\circ\cdot S
$$

$$
\Phi =
\frac{9\cdot10^9\cdot10^{-6}\cdot0{,}5
\cdot2\cdot3\cdot10^{-4}}{1^2} =
2{,}7\;\text{В}\cdot\text{м}
$$

$$
\Psi = \varepsilon_0\Phi
$$

$$
\vec{D} = \varepsilon\varepsilon_0\vec{E}
$$

$$
\vec{D} = \varepsilon_0\vec{E}\ –\ в\ вакууме.
$$
![[Pasted image 20261229233240.png]]

**14.54.** Электрическое поле создано точечным зарядом $Q = 0{,}1$ мкКл. Определить поток $\Psi$ электрического смещения через круглую площадку радиусом $R = 30$ см. Заряд равноудален от краев площадки и находится на расстоянии $a = 40$ см от ее центра.

$$
\cos\alpha = \frac{a}{r}
$$

$$
r = \sqrt{x^2+a^2}
$$

$$
a = r\cos\alpha
$$

$$
x = r\sin\alpha
$$

$$
dS = 2\pi x dx
$$

$$
\Phi = \int E\cos\alpha dS =
\int k\frac{q}{r^2}\cdot
2\pi x dx\cdot\cos\alpha =
$$

$$
= kq2\pi\int\frac{ax dx}{r^3} =
$$

$$
= kq2\pi a\int_0^R
\frac{x dx}{(x^2+a^2)^{3/2}} =
$$
![[Pasted image 20261229233305.png]]

## Теорема Гаусса для вектора E

Поток вектора напряженности сквозь **замкнутую** поверхность равен сумме зарядов **внутри** этой поверхности, делить на $\varepsilon_0$.

$$
\oint_S E_n dS = \frac{\sum q_i}{\varepsilon_0}
$$

$$
\rho = \frac{dq}{dV}
$$

$$
dq = \rho dV
$$

$$
\oint_S E_n dS = \frac{\int\rho dV}{\varepsilon_0}
$$
![[Pasted image 20261229233343.png]]

## Пример

Внутри куба находятся 3 заряда – 1, 2, 3 нКл. Найдите поток напряженности через куб.

$$
\Phi_{\text{куб}} =
\frac{\sum q}{\varepsilon_0} =
\frac{(1+2+3)\cdot10^{-9}}{8{,}85\cdot10^{-12}} =
$$
![[Pasted image 20261229233400.png]]

## Вывод E протяженного заряда с помощью т. Гаусса

Алгоритм:

1. Придумать замкнутую поверхность, внутрь которой можно поместить заряд.
2. Записать поток через поверхность.
3. Записать заряд внутри поверхности.
4. Собрать т. Гаусса.
5. Выразить E.

## Напряженность поля бесконечно длинной нити

1. Цилиндр.

2. 

$$
\Phi = E 2\pi r L
$$

$$
S_{\text{бок}} = 2\pi r L
$$

3.

$$
\sum q = \tau L
$$

$\tau$ – линейная плотность заряда.

4.

$$
E 2\pi r L = \frac{\tau L}{\varepsilon_0}
$$

5.

$$
E = \frac{\tau}{2\pi\varepsilon_0r}
$$

Напряженность поля бесконечной заряженной нити на расстоянии $r$ от нити.
![[Pasted image 20261229233424.png]]

## Напряженность поля бесконечной плоскости

Заряд распределен равномерно.

1. Цилиндр.

2.

$$
\Phi = 2E\cdot S
$$

3.

$$
\sum q = \sigma\cdot S
$$

4.

$$
2ES = \frac{\sigma S}{\varepsilon_0}
$$

5.

$$
E = \frac{\sigma}{2\varepsilon_0}\ -\ Напряженность\ поля\ бесконечной\ плоскости.
$$
![[Pasted image 20261229233433.png]]