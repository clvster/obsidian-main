---
Заметка создана: "2026-09-14"
---
## Напряженность поля точечного заряда

$$
\vec{E} = k\frac{q}{r^2}\frac{\vec{r}}{r}
$$

$\vec{r}$ – вектор, соединяющий заряд и точку.

$$
r_x = x_A - x_q
$$

$$
r_y = y_A - y_q
$$

$$
r_z = z_A - z_q
$$
![[Pasted image 20261229231744.png]]


## Напряженность поля протяженного заряда

$$
\overrightarrow{dE} = k\frac{dq}{r^2}\frac{\vec{r}}{r}
$$

- Длинный – $dq = \tau dl$.
- Плоский – $dq = \sigma dS$.
- Объемный – $dq = \rho dV$.

Принцип суперпозиции:

$$
\vec{E} = \int \overrightarrow{dE}
$$
![[Pasted image 20261229231808.png]]


## Плотность заряда

### Линейная плотность заряда

$$
\tau = \frac{Q}{L}
$$

$$
\tau = \frac{dq}{dl}
$$

$$
dq = \tau dl
$$

### Поверхностная плотность заряда

$$
\sigma = \frac{Q}{S}
$$

$$
\sigma = \frac{dq}{dS}
$$

$$
dq = \sigma dS
$$

### Объемная плотность заряда

$$
\rho = \frac{Q}{V}
$$

$$
\rho = \frac{dq}{dV}
$$

$$
dq = \rho dV
$$

## 1. Напряженность поля заряженного кольца в точке на перпендикуляре к центру

$$
dE = k\frac{dq}{r^2}
$$

$$
dE_x = dE\sin\alpha
$$

$$
dE_y = dE\cos\alpha
$$

$$
\cos\alpha = \frac{h}{r}
$$

$Q_k$ – заряд всего кольца.

$$
E = \int dE_y =
\int_0^{Q_k} k\frac{dq}{r^2}\frac{h}{r} =
k\frac{Q_kh}{r^3}
$$

### Алгоритм

1. Выделим $dq$.
2. Рисуем и записываем $\overrightarrow{dE}$.
3. Смотрим поведение $dE$ при переходе к др. $dq$.
4. Выбираем, что интегрировать.
5. Интегрируем!
![[Pasted image 20261229231837.png]]


## 2. Напряженность поля отрезка в точке на оси отрезка

$$
dq = \tau dr
$$

$$
dE = k\frac{dq}{r^2}
$$

$$
k\tau\int_a^{a+L}\frac{dr}{r^2}
$$

$$
E = \int dE =
\int k\frac{dq}{r^2} =
\int_a^{a+L}k\frac{\tau dr}{r^2} =
k\tau\left(\frac{1}{a}-\frac{1}{a+L}\right)
$$
![[Pasted image 20261229232927.png]]

## 3. Напряженность поля полукольца в центре полукольца

$$
dl = R\cdot d\alpha
$$

$$
dE = k\frac{dq}{r^2}
$$

$$
dE_x = dE\sin\alpha
$$

Зануляется.

$$
dE_y = dE\cos\alpha
$$

$$
dq = \tau dl = \tau R d\alpha
$$

$$
E = \int dE_y =
\int k\frac{dq}{R^2}\cos\alpha =
\frac{k}{R^2}
\int_{-\pi/2}^{\pi/2}\tau R d\alpha\cos\alpha =
\frac{2k\tau}{R}
$$
![[Pasted image 20261229232944.png]]

## 4. Напряженность поля бесконечно длинной нити

$$
dE = k\frac{dq}{r^2};
\qquad
\int dE_x = 0;
\qquad
dE_y = dE\cos\alpha
$$

$$
E = \int dE_y =
\int k\frac{dq}{r^2}\cos\alpha
$$

$$
dq = \tau dx;
\qquad
dx = \frac{dl}{\cos\alpha};
\qquad
dl = r d\alpha
$$

$$
\cos\alpha = \frac{dl}{dx}
$$

$$
\cos\alpha = \frac{h}{r}
$$

$$
r = \frac{h}{\cos\alpha}
$$

$$
dq = \tau\frac{r d\alpha}{\cos\alpha}
$$

$$
E = \int k\tau
\frac{r d\alpha}{r^2\cos\alpha}
\cos\alpha =
k\tau\int\frac{d\alpha}{r}
$$

$$
E = k\tau\int\frac{\cos\alpha d\alpha}{h} =
\frac{k\tau}{h}
\int_{-\pi/2}^{\pi/2}\cos\alpha d\alpha
$$

$$
E = \frac{2k\tau}{h}
$$

$$
E = \frac{2k\tau}{h} =
\left|k = \frac{1}{4\pi\varepsilon_0}\right| =
\frac{\tau}{2\pi\varepsilon_0h}
$$

$$
E = \frac{k\tau}{h}\int\cos\alpha d\alpha\ –\ база\ для\ родственников.
$$
![[Pasted image 20261229232957.png]]


## 6. Напряженность поля луча

$$
dq = \tau dx
$$

$$
|E| = \sqrt{E_x^2+E_y^2}
$$

$$
E_x = \int_0^{\pi/2}dE\sin\alpha;
\qquad
E_y = \int_0^{\pi/2}dE\cos\alpha
$$

$$
E_x = \frac{k\tau}{h}
$$

$$
E_y = \frac{k\tau}{h}
$$
![[Pasted image 20261229233044.png]]

## 5. Напряженность поля отрезка на перпендикуляре к середине

$$
E = \frac{k\tau}{h}\int_{-\beta}^{\beta}
\cos\alpha d\alpha =
\frac{2k\tau}{h}\int_0^\beta
\cos\alpha d\alpha =
\frac{2k\tau}{h}\sin\beta
$$

$$
\sin\beta =
\frac{L/2}{\sqrt{h^2+\frac{L^2}{4}}}
$$
![[Pasted image 20261229233100.png]]

## 7. Напряженность поля диска на перпендикуляре к середине

$$
dq = \sigma dS
$$

$$
dS = dl\cdot dr
$$

$$
E = k\sigma\iint
\frac{dl dr}{x^2}\cos\alpha =
k\sigma\int\frac{dr}{x^2}\cos\alpha
\int_0^{2\pi r}dl
$$

$$
\int_0^{2\pi r}dl = 2\pi r;
\qquad
\cos\alpha = \frac{h}{x}
$$

$$
E = k\sigma\int\frac{2\pi r}{x^2}
\frac{h}{x}dr =
\left|x = (r^2+h^2)^{\frac{1}{2}}\right| =
2\pi hk\sigma\int_0^R
\frac{r dr}{(r^2+h^2)^{3/2}}
$$

$$
E = 2\pi hk\sigma\int_0^R
\frac{1}{2}\frac{d(r^2+h^2)}{(r^2+h^2)^{3/2}} =
\ldots
$$
![[Pasted image 20261229233114.png]]
