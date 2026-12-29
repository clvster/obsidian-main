---
Заметка создана: 2026-10-19
---
## Пьезоэффект

Это свойство некоторых диэлектрических материалов создавать электрический заряд при механическом воздействии или, наоборот, изменять форму под действием электрического поля.

## Сегнетоэлектрики

– вещества, которые сохраняют поляризацию при снятии внешнего E поля.

Петля гистерезиса:

- Остаточная поляризованность.
- Коэрцитивная сила.
- Точка насыщения.

$P$ – поляризованность.

$E$ – внешнее поле.
![[Pasted image 20261229234506.png]]

## Преломление E и D на границе двух диэлектриков

$$
D_{1n} = D_{2n}
$$

$$
\varepsilon_1\varepsilon_0 E_{1n} =
\varepsilon_2\varepsilon_0 E_{2n}
$$

$$
\frac{E_{1n}}{E_{2n}} =
\frac{\varepsilon_2}{\varepsilon_1}
$$

$$
E_{1\tau} = E_{2\tau}
$$

$$
\frac{D_{1\tau}}{\varepsilon_1\varepsilon_0} =
\frac{D_{2\tau}}{\varepsilon_2\varepsilon_0}
$$

$$
\frac{D_{1\tau}}{D_{2\tau}} =
\frac{\varepsilon_1}{\varepsilon_2}
$$
![[Pasted image 20261229234517.png]]

## Способы расчета потенциала

$$
A = q_p\int_1^2 E dr =
q_p\left(\frac{kq}{r_1}-\frac{kq}{r_2}\right) =
q_p(\varphi_1-\varphi_2)
$$

### По принципу суперпозиции, через dq

$$
\varphi_{\text{тз}} = k\frac{q}{r}
$$

$$
d\varphi = k\frac{dq}{r}
$$

$$
\varphi = \int d\varphi
$$

### Через разность потенциалов с бесконечностью

$$
\Delta\varphi = \varphi-\varphi_\infty =
\int_0^\infty E dr
$$

$$
\varphi_\infty = 0
$$

## Электроемкость

Электроемкость – способность проводника накапливать заряд.

$$
q = CU
$$

## Про потенциал шара

На поверхности шара:

$$
\varphi_R = k\frac{q_{\text{ш}}}{R}
$$

### Шар

$$
E^{\text{вн}} = \frac{\rho r}{3\varepsilon_0}
$$

$$
E^{\text{сн}} = k\frac{q_{\text{ш}}}{r^2}
$$

$$
\varphi_R = k\frac{q_{\text{ш}}}{R}
$$

$$
\varphi = k\frac{q_{\text{ш}}}{r}
$$
![[Pasted image 20261229234543.png]]

### Сфера

$$
E^{\text{вн}} = 0
$$

$$
\varphi^{\text{вн}} = \operatorname{const} =
\varphi_{\text{пов}} =
k\frac{q_{\text{ш}}}{R}
$$
![[Pasted image 20261229234555.png]]

## Электроемкость шара. Вывод

$$
q = CU
$$

$$
U = \Delta\varphi =
\varphi_{\text{ш}} =
\varphi_{\text{пов}} =
\frac{kq_{\text{ш}}}{\varepsilon R} =
\frac{q_{\text{ш}}}{4\pi\varepsilon_0\varepsilon R}
$$

$$
q_{\text{ш}} =
C\frac{q_{\text{ш}}}{4\pi\varepsilon_0\varepsilon R}
$$

$$
C = 4\pi\varepsilon\varepsilon_0 R
$$

## Электроемкость сферического конденсатора. Вывод

$$
q = CU
$$

$\Delta\varphi$ – разность потенциалов между сферами.

$$
U = \Delta\varphi =
\int E_1 dr =
\int_{R_1}^{R_2}k\frac{q_{\text{сф},1}}{\varepsilon r^2}dr =
\frac{kq}{\varepsilon}
\left(\frac{1}{R_1}-\frac{1}{R_2}\right)
$$

$$
q = C\frac{q(R_2-R_1)}
{4\pi\varepsilon_0\varepsilon R_1R_2}
$$

$$
C = \frac{4\pi\varepsilon_0\varepsilon R_1R_2}
{R_2-R_1}
$$
![[Pasted image 20261229234609.png]]

## Электроемкость цилиндрического конденсатора. Вывод

$$
E_{\text{внутри}} =
\frac{2k\tau}{r\varepsilon} =
\frac{\tau}{2\pi\varepsilon_0\varepsilon r}
$$

$$
\Delta\varphi =
\int_{R_1}^{R_2}
\frac{\tau dr}{2\pi\varepsilon_0\varepsilon r} =
\frac{\tau}{2\pi\varepsilon_0\varepsilon}
\ln\frac{R_2}{R_1}
$$

$$
\tau = \frac{q}{L}
$$

$$
q = CU
$$

$$
q = C\frac{q\ln\frac{R_2}{R_1}}
{L2\pi\varepsilon_0\varepsilon}
$$

$$
C = \frac{L\cdot2\pi\varepsilon_0\varepsilon}
{\ln\frac{R_2}{R_1}}
$$
![[Pasted image 20261229234619.png]]

## Энергия конденсатора (энергия ЭП)

$$
W_k = \frac{QU}{2}
$$

$$
Q = CU
$$

$$
W_k = \frac{CU^2}{2}
$$

$$
W_k = \frac{Q^2}{2C}
$$

$$
W_q = q\cdot\varphi
$$

$$
W_{\text{системы зарядов}} =
\sum\frac{1}{2}q_i\varphi_i
$$

## Объемная плотность энергии

$$
\omega = \frac{W}{V}
$$