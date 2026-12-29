---
Заметка создана: 2026-11-02
---
## Еще немного про теорему Гаусса

Т.к. вектора P и D также описывают величину электрического поля, то теорему Гаусса можно записать и для них.

Для $\vec{E}_{\text{в}}$ (в вакууме):

$$
\boxed{
\oint E_{\text{в}}\,dS = \frac{\sum q}{\varepsilon_0}
}
$$

$$
E = \frac{E_{\text{в}}}{\varepsilon}
$$

$$
E_{\text{в}} = \varepsilon E
$$

$$
\oint \varepsilon E\,dS = \frac{\sum q}{\varepsilon_0}
$$

Для $E$:

$$
\boxed{
\oint E\,dS = \frac{\sum q}{\varepsilon\varepsilon_0}
}
$$

### Теорема Гаусса для вектора электрического смещения D

$$
\vec{D} = \varepsilon\varepsilon_0\vec{E}
$$

$$
\oint \frac{D}{\varepsilon\varepsilon_0}\,dS
= \frac{\sum q}{\varepsilon\varepsilon_0}
$$

$$
\boxed{
\oint D\,dS = \sum q
}
$$

$\sum q$ – свободные заряды.

### Теорема Гаусса для вектора поляризации P

$$
\vec{P} = \chi\varepsilon_0\vec{E}
= (\varepsilon-1)\varepsilon_0\vec{E}
$$

$$
\oint \frac{P}{(\varepsilon-1)\varepsilon_0}\,dS
= \frac{\sum q}{\varepsilon\varepsilon_0}
$$

$$
\oint P\,dS
= \frac{\varepsilon-1}{\varepsilon}\sum q
= \sum q'
$$

$\sum q'$ – связанные заряды.

## Дифференциальная форма теоремы Гаусса

$$
\oint E_{\text{в}}\,dS
= \frac{\sum q}{\varepsilon_0}
$$

$$
\sum q = \int \rho\,dV
$$

$\rho$ – объемная плотность заряда.

$$
\boxed{
\oint_S E_{\text{в}}\,dS
= \frac{\int \rho\,dV}{\varepsilon_0}
}
$$

В дифференциальной форме:

$$
\boxed{
\operatorname{div}\vec{E}_{\text{в}}
= \frac{\rho}{\varepsilon_0}
}
$$

$$
\operatorname{div}\vec{D} = \rho
$$

$$
\operatorname{div}\vec{P} = \rho'
$$

### Дивергенция

$\operatorname{div}\vec{E}$ – дивергенция, математическая операция скалярного произведения.

$$
\operatorname{div}\vec{E}
= (\vec{\nabla},\vec{E})
$$

$$
\vec{\nabla}
\left(
\frac{\partial}{\partial x},
\frac{\partial}{\partial y},
\frac{\partial}{\partial z}
\right)
=
\frac{\partial}{\partial x}\vec{i}
+
\frac{\partial}{\partial y}\vec{j}
+
\frac{\partial}{\partial z}\vec{k}
$$

$\vec{\nabla}$ – вектор-градиент.

$$
\operatorname{div}\vec{E}
=
(\vec{\nabla},\vec{E})
=
\frac{\partial E_x}{\partial x}
+
\frac{\partial E_y}{\partial y}
+
\frac{\partial E_z}{\partial z}
$$

## А что такое магнитик?

![[Pasted image 20261229235602.png]]

## Силовая характеристика магнитного поля

Вектор магнитной индукции – вектор $\vec{B}$.

![[Pasted image 20261229235634.png]]

## Закон Био-Савара-Лапласа

Определяет величину $\vec{B}$ от источника $I$ на расстоянии $r$.

$$
\boxed{
d\vec{B}
=
\frac{\mu\mu_0}{4\pi}
\frac{I[d\vec{l},\vec{r}]}{r^3}
}
$$

Провод длиной $dl$ с током $I$ создает на расстоянии $r$ магнитное поле величиной $dB$.

$d\vec{l}$ – вектор, направление которого определяется направлением силы тока.

$\mu$ – магнитная проницаемость.

$$
\mu_0 = 4\pi\cdot10^{-7}\text{ Гн/м}
$$

Модуль вектора магнитной индукции:

$$
|d\vec{B}|
=
\frac{\mu\mu_0}{4\pi}
\frac{I\,dl\sin\alpha}{r^2}
$$

$\alpha$ – угол между $d\vec{l}$ и $\vec{r}$.

![[Pasted image 20261229235701.png]]

## Магнитное поле кольца с током в центре кольца
![[Pasted image 20261229235714.png]]

$$
r = R
$$

$$
\sin\alpha = 1
$$

$$
B_{\text{кц}}
=
\int |dB|
=
\int_0^{2\pi R}
\frac{\mu\mu_0 I}{4\pi}
\frac{dl}{R^2}
$$

$$
B_{\text{кц}}
=
\frac{\mu\mu_0 I}{4\pi}
\frac{2\pi R}{R^2}
=
\frac{\mu\mu_0 I}{2R}
$$

$$
\boxed{
B_{\text{кц}} = \frac{\mu\mu_0 I}{2R}
}
$$

## Магнитное поле кольца с током в точке на оси
![[Pasted image 20261229235736.png]]

$$
dB_y = dB\cos\alpha
$$

$$
\cos\alpha = \frac{R}{r}
$$

$$
B = \int dB_y
$$

$$
B =
\int_0^{2\pi R}
\frac{\mu\mu_0}{4\pi}
\frac{I\,dl}{r^2}
\cos\alpha
$$

$$
B_{\text{к}\perp}
=
\frac{\mu\mu_0}{4\pi}
\frac{I\cdot2\pi R\cdot R}{(R^2+h^2)^{3/2}}
$$

$$
\boxed{
B_{\text{к}\perp}
=
\frac{\mu\mu_0 IR^2}{2(R^2+h^2)^{3/2}}
}
$$