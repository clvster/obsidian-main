---
Заметка создана: 2026-12-09
---
## Дифференциальная форма теоремы Гаусса
$$
\oint_S E\,dS = \frac{\sum q}{\varepsilon_0}
$$

$$
\sum q = \int \rho\,dV
$$

$\rho$ – объемная плотность заряда.

Теорема Гаусса в дифференциальной форме:

$$
\operatorname{div}\vec{E}
= \frac{\rho}{\varepsilon_0}
$$

$$
\operatorname{div}\vec{D} = \rho
$$

Теорема о циркуляции:

$$
\oint_L E\,dl = 0
$$

В дифференциальной форме:

$$
\operatorname{rot}\vec{E} = 0
$$

$$
\operatorname{curl}\vec{E} = 0
$$

## Магнитное поле кольца с током в точке на оси
![[Pasted image 20261229235853.png]]

$$
B_{\text{к}\perp}
=
\frac{\mu\mu_0}{2}
\frac{IR^2}{(R^2+h^2)^{3/2}}
$$

Вывод:

$$
B_{\text{к}\perp}
=
\int dB_y
=
\int dB\cos\beta
$$

$$
=
\int_0^{2\pi R}
\frac{\mu\mu_0}{4\pi}
\frac{I\,dl}{r^2}
\cos\beta
$$

$$
r = \sqrt{h^2+R^2}
$$

$$
\cos\beta = \frac{R}{r}
$$

## Магнитное поле прямого тока

![[Pasted image 20261229235911.png]]

$$
dx = r\,d\alpha
$$

$$
\sin\alpha = \frac{dx}{dl}
$$

$$
\sin\alpha = \frac{d}{r}
$$

$$
dl = \frac{dx}{\sin\alpha}
= \frac{r\,d\alpha}{\sin\alpha}
$$

$$
r = \frac{d}{\sin\alpha}
$$

Вывод:

$$
B_{\text{п}}
=
\int dB
=
\int
\frac{\mu\mu_0}{4\pi}
\frac{I\sin\alpha\,dl}{r^2}
$$

$$
=
\frac{\mu\mu_0 I}{4\pi}
\int
\frac{\sin\alpha}{r^2}
\frac{r\,d\alpha}{\sin\alpha}
$$

$$
=
\frac{\mu\mu_0 I}{4\pi}
\int\frac{d\alpha}{r}
$$

$$
=
\frac{\mu\mu_0 I}{4\pi}
\int_0^\pi\frac{\sin\alpha\,d\alpha}{d}
$$

$$
=
\frac{\mu\mu_0 I}{2\pi d}
$$

$$
\boxed{
B_{\text{п}} = \frac{\mu\mu_0 I}{2\pi d}
}
$$

## Пример

### Задача 3.120

Определите индукцию магнитного поля в центре проволочной квадратной рамки со стороной $a = 15$ см, если по рамке течет ток $I = 5$ А.

![[Pasted image 20261229235925.png]]

Решение:

$$
B_{\text{кв}} = 4B_{\text{отр}}
$$

$$
\mu_0 = 4\pi\cdot10^{-7}
$$

$$
d = \frac{a}{2}
$$

$$
\alpha_1 = 45^\circ
$$

$$
\alpha_2 = 180^\circ-\alpha_1
$$

$$
B_{\text{отр}}
=
\frac{\mu\mu_0 I}{4\pi d}
(\cos\alpha_1-\cos\alpha_2)
$$

$$
B_{\text{отр}}
=
\frac{\mu\mu_0 I}{4\pi d}
\cdot2\cos\alpha_1
$$

$$
B_{\text{кв}}
=
\frac{4\cdot4\pi\cdot10^{-7}\cdot5\cdot10^2}
{4\pi\cdot7,5}
\cdot2\cdot\frac{\sqrt{2}}{2}
$$

$$
= 3,77\cdot10^{-5}
\approx 38\text{ мкТл}
$$
![[Pasted image 20261229235932.png]]

## Пример

### Задача 21.31

Бесконечно длинный тонкий проводник с током $I = 50$ А имеет изгиб (плоскую петлю) радиусом $R = 10$ см. Определить в точке O магнитную индукцию B поля, создаваемого этим током, в случаях а–е, изображенных на рис. 21.15.

![[Pasted image 20261229235948.png]]

а)

$$
B = B_{\text{полукольца}}
$$

б)

$$
B = B_{\text{полук}} + 2B_{\text{луч}}
= B_{\text{полук}} + B_{\text{пр}}
$$

в)

$$
B = \frac{3}{4}B_{\text{кц}} + B_{\text{луч}}
$$

г)

$$
B = B_{\text{кц}} - B_{\text{пр}}
$$

д)

$$
B = B_{\text{кц}} + B_{\text{пр}}
$$

е)

## Пример

Как изменится B в центре проволочного кольца радиусом R, если кольцо переделать в квадрат?

Решение:

Периметр:

$$
2\pi R = 4a
$$

$$
a = \frac{\pi R}{2}
$$

$$
d = \frac{\pi R}{4}
$$

Магнитная индукция в центре квадратной рамки:

$$
B_{\text{кв}}
=
4\frac{\mu\mu_0 I}{4\pi}
\frac{\sqrt{2}}{d}
$$

$$
B_{\text{кв}}
=
\frac{16\sqrt{2}\mu\mu_0 I}{4\pi\cdot\pi R}
$$

Магнитная индукция в центре кольца:

$$
B_{\text{кц}}
=
\frac{\mu\mu_0 I}{2R}
$$

Отношение:

$$
\frac{B_{\text{кв}}}{B_{\text{кц}}}
=
\frac{16\sqrt{2}\cdot2}{4\pi^2}
$$

$$
=
\frac{8\sqrt{2}}{\pi^2}
=
\frac{11,3}{9,86}
\approx1,15
$$