---
Заметка создана: "2026-10-12"
---
## Диполь

Диполь – система из двух зарядов одинаковой величины и разного знака, расположенные близко друг к другу, по сравнению с расстоянием до точки.

$$
|\vec{E}| = k\frac{q}{r^3}\sqrt{1+3\cos^2\alpha}
$$

$$
\vec{p} = q\vec{l}
$$

- $\vec{p}$ – дипольный момент.
- $\vec{l}$ – плечо диполя.
![[Pasted image 20261229234050.png]]
![[Pasted image 20261229234055.png]]


## Электрическое поле в диэлектрике

Поляризация диэлектрика – ориентация молекул диэлектрика во внешнем поле (против внешнего поля).

Диэлектрик в отсутствии поля:

$$
\sum\vec{p} = 0
$$

$$
E = E_0-E' = \frac{E_0}{\varepsilon}
$$

- $E_0$ – внешнее поле.
- $E'$ – внутреннее поле.
- $E$ – суммарное поле.
- $\sigma'$ – поверхностная плотность связанных зарядов.
![[Pasted image 20261229234110.png]]
![[Pasted image 20261229234119.png]]


## Вектор поляризации (поляризованность)

$$
\vec{P} = \varkappa\varepsilon_0\vec{E}
$$

$$
\varkappa = \varepsilon-1
$$

$$
P = (\varepsilon-1)\varepsilon_0E
$$

$$
P = \frac{\sum p_i}{V}
$$

$$
\sigma' = P
$$

$\sigma'$ – поверхностная плотность связанных зарядов.
![[Pasted image 20261229234133.png]]

## Вектор электрического смещения

$$
\vec{D} = \varepsilon_0\vec{E}+\vec{P}
$$

$$
\varepsilon_0E = D-P
$$

$$
\vec{D} = \varepsilon\varepsilon_0\vec{E}
$$

- $D$ – определяется только свободными зарядами.
- $P$ – только связанными.
- $E$ – и свободными, и связанными.
![[Pasted image 20261229234150.png]]

## Электрическое поле в проводнике

В проводнике, помещенном во внешнее поле, свободные заряды перераспределяются по поверхности проводника таким образом, что полностью компенсируют внешнее поле.
![[Pasted image 20261229234158.png]]

## Заряженный проводник

Если проводник зарядить, то «лишние» заряды распределяться по поверхности, чтобы сила, действующая на каждый заряд была равна нулю.
![[Pasted image 20261229234207.png]]

## Электростатическая индукция

Если поднести к поверхности проводника заряд (не касаясь), то свободные заряды притянуться (или оттолкнуться) от этого места.
![[Pasted image 20261229234215.png]]

## Электроемкость (свойство проводников накапливать заряд)

Электроемкость – способность проводника накапливать заряд.

$$
q = CU
$$

$$
U = R\cdot I
$$

$$
R = \rho\frac{L}{S}
$$

$$
\Phi_B = LI
$$

$L$ – индуктивность.

От чего зависит электроёмкость:

- от площади обкладок;
- от расстояния между обкладками;
- от вещества диэлектрика.

## Электроемкость плоского конденсатора. Вывод

1.

$$
q = CU
$$

2.

$$
U = \Delta\varphi;
\qquad
\Delta\varphi = \int_1^2 E dr
$$

$$
E_{\text{сум}} =
\frac{\sigma}{2\varepsilon_0\varepsilon}+
\frac{|-\sigma|}{2\varepsilon_0\varepsilon} =
\frac{\sigma}{\varepsilon_0\varepsilon}
$$

$$
\Delta\varphi =
\int_0^d\frac{\sigma}{\varepsilon\varepsilon_0}dr =
\frac{\sigma}{\varepsilon\varepsilon_0}\int_0^d dr =
\frac{\sigma d}{\varepsilon\varepsilon_0}
$$

$$
q = C\frac{\sigma d}{\varepsilon\varepsilon_0};
\qquad
\sigma = \frac{q}{S}
$$

$$
q = C\frac{qd}{S\varepsilon\varepsilon_0}
$$

$$
C = \frac{\varepsilon\varepsilon_0S}{d}
$$
![[Pasted image 20261229234232.png]]

## Электроемкость шара. Вывод

1.

$$
q = CU
$$

2.

$$
U = \Delta\varphi =
\varphi_{\text{ш}}-\varphi_\infty =
k\frac{q_{\text{ш}}}{\varepsilon R}
$$

$$
\varphi_\infty = 0
$$

Потенциал:

$$
\varphi = k\frac{q}{r}
$$

$$
\varphi_{\text{ш}} =
\frac{q_{\text{ш}}}{4\pi\varepsilon_0\varepsilon R}
$$

3.

$$
q_{\text{ш}} =
C\frac{q_{\text{ш}}}{4\pi\varepsilon_0\varepsilon R}
$$

$$
C = 4\pi\varepsilon_0\varepsilon R
$$
![[Pasted image 20261229234242.png]]