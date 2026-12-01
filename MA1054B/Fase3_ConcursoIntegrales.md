# Fase3_ConcursoIntegrales

**MA1054 · Concurso de Integrales · Fase 3**

En cada ejercicio, C representa una constante de integración. La notación sen designa la función seno y exp(u) equivale a e elevado a u.

## 1. Integral de cos(x) · cos³(sen x)

$$
I_1=\int \cos x\,\cos^3(\sin x)\,dx.
$$

**Paso 1. Identificar la función interior.** Dentro del coseno aparece sen x, cuya derivada es el factor cos x que lo acompaña. Tomamos u = sen x y du = cos x dx. La integral se reduce a

$$
I_1=\int\cos^3 u\,du.
$$

**Paso 2. Separar un factor de coseno.** Reservamos cos u para el diferencial y usamos la identidad cos² u = 1 − sen² u en los dos factores restantes.

$$
I_1=\int(1-\sin^2 u)\cos u\,du.
$$

**Paso 3. Integrar y deshacer las dos sustituciones.** Con v = sen u y dv = cos u du obtenemos

$$
I_1=\int(1-v^2)\,dv=v-\frac{v^3}{3}+C.
$$

Como u = sen x, se tiene v = sen(sen x). Por tanto,

$$
\boxed{I_1=\sin(\sin x)-\frac{[\sin(\sin x)]^3}{3}+C}
$$

## 2. Integral de t · sen t · cos t

$$
I_2=\int t\sin t\cos t\,dt.
$$

**Paso 1. Usar el ángulo doble.** La identidad sen(2t) = 2 sen t cos t permite escribir

$$
I_2=\frac12\int t\sin(2t)\,dt.
$$

**Paso 2. Elegir los factores para integrar por partes.** Tomamos u = t porque su derivada es 1. Al integrar el otro factor, dividimos entre 2 por el argumento 2t.

$$
u=t,\qquad du=dt,\qquad dv=\sin(2t)\,dt,\qquad v=-\frac{\cos(2t)}{2}.
$$

**Paso 3. Aplicar la fórmula y simplificar.** Usamos la fórmula de integración por partes y conservamos el factor ½ que estaba fuera de la integral.

$$
I_2=\frac12\left(uv-\int v\,du\right)
=-\frac{t\cos(2t)}4+\frac14\int\cos(2t)\,dt.
$$

La última integral aporta otro factor ½ al integrar el coseno.

$$
\boxed{I_2=-\frac{t\cos(2t)}4+\frac{\sin(2t)}8+C}
$$

## 3. Integral de exp(x + eˣ)

$$
I_3=\int e^{x+e^x}\,dx.
$$

**Paso 1. Separar la suma del exponente.** La propiedad de las potencias convierte la exponencial en un producto.

$$
e^{x+e^x}=e^x\,e^{e^x}.
$$

**Paso 2. Sustituir la función interior.** Tomamos u = eˣ. Su diferencial es du = eˣ dx, exactamente el factor que acompaña a la segunda exponencial.

$$
I_3=\int e^u\,du=e^u+C.
$$

**Paso 3. Volver a x.** Al sustituir u por eˣ obtenemos

$$
\boxed{I_3=e^{e^x}+C}
$$

## 4. Integral de (3x² − 2) / (x² − 2x − 8)

$$
I_4=\int\frac{3x^2-2}{x^2-2x-8}\,dx.
$$

**Paso 1. Dividir los polinomios.** Numerador y denominador tienen el mismo grado. El cociente es 3 y el residuo se obtiene al restar tres veces el denominador.

$$
(3x^2-2)-3(x^2-2x-8)=6x+22.
$$

Por tanto,

$$
\frac{3x^2-2}{x^2-2x-8}=3+\frac{6x+22}{x^2-2x-8}.
$$

**Paso 2. Descomponer la fracción restante.** El denominador se factoriza como (x − 4)(x + 2). Buscamos dos constantes A y B tales que

$$
\frac{6x+22}{(x-4)(x+2)}=\frac{A}{x-4}+\frac{B}{x+2}.
$$

Al multiplicar por ambos factores obtenemos la identidad polinómica

$$
6x+22=A(x+2)+B(x-4).
$$

**Paso 3. Calcular los coeficientes.** Evaluamos la identidad en las raíces de los factores. En cada caso se anula uno de los dos términos.

$$
x=4:\quad 46=6A\quad\Rightarrow\quad A=\frac{23}{3}.
$$

$$
x=-2:\quad 10=-6B\quad\Rightarrow\quad B=-\frac53.
$$

**Paso 4. Integrar término a término.** Cada fracción simple produce un logaritmo porque su denominador tiene derivada 1.

$$
I_4=\int\left(3+\frac{23}{3(x-4)}-\frac{5}{3(x+2)}\right)dx.
$$

$$
\boxed{I_4=3x+\frac{23}{3}\ln|x-4|-\frac53\ln|x+2|+C}
$$

Esta fórmula se aplica en cada intervalo que excluye los puntos x = −2 y x = 4.

## 5. Integral de √x · exp(√x)

$$
I_5=\int\sqrt{x}\,e^{\sqrt{x}}\,dx.
$$

**Paso 1. Eliminar la raíz.** Tomamos u = √x, de modo que x = u² y dx = 2u du. Un factor u proviene de la raíz y el otro proviene del diferencial.

$$
I_5=2\int u^2 e^u\,du.
$$

**Paso 2. Integrar por partes una primera vez.** Derivamos u² e integramos la exponencial. Así reducimos el grado del polinomio.

$$
\int u^2e^u\,du=u^2e^u-2\int ue^u\,du.
$$

**Paso 3. Integrar por partes una segunda vez.** Ahora derivamos u e integramos de nuevo la exponencial.

$$
\int ue^u\,du=ue^u-\int e^u\,du=ue^u-e^u+C_1.
$$

**Paso 4. Reunir los términos y volver a x.** Recuperamos el factor 2 del primer paso e incorporamos las constantes en C.

$$
I_5=2\left[u^2e^u-2(ue^u-e^u)\right]+C
=2e^u(u^2-2u+2)+C.
$$

$$
\boxed{I_5=2e^{\sqrt{x}}\left(x-2\sqrt{x}+2\right)+C}
$$

## 6. Integral de √((1 − x) / (1 + x))

$$
I_6=\int\sqrt{\frac{1-x}{1+x}}\,dx.
$$

**Paso 1. Simplificar la raíz.** El integrando es real para −1 < x ≤ 1. Trabajamos en el interior del intervalo, donde 1 − x es positivo. Multiplicamos numerador y denominador por 1 − x dentro de la raíz.

$$
\sqrt{\frac{1-x}{1+x}}
=\sqrt{\frac{(1-x)^2}{1-x^2}}
=\frac{1-x}{\sqrt{1-x^2}}.
$$

**Paso 2. Separar dos integrales.** La primera corresponde a la derivada del arcoseno. En la segunda aparece el factor x, proporcional a la derivada del radicando.

$$
I_6=\int\frac{dx}{\sqrt{1-x^2}}-\int\frac{x}{\sqrt{1-x^2}}\,dx,
\qquad
\int\frac{dx}{\sqrt{1-x^2}}=\arcsin x+C_1.
$$

**Paso 3. Resolver la segunda integral.** Con u = 1 − x² tenemos du = −2x dx. Por tanto,

$$
\int\frac{x}{\sqrt{1-x^2}}\,dx
=-\frac12\int u^{-1/2}\,du
=-\sqrt{1-x^2}+C_2.
$$

**Paso 4. Combinar los resultados.** La segunda integral se resta. Como su primitiva tiene signo negativo, la raíz aparece con signo positivo en el resultado.

$$
\boxed{I_6=\arcsin x+\sqrt{1-x^2}+C}
$$

La primitiva se obtuvo para −1 < x < 1 y se extiende por continuidad a x = 1.

## Resumen de resultados

| Inciso | Integrando | Antiderivada |
|---|---|---|
| 1 | cos x · cos³(sen x) | sen(sen x) − [sen(sen x)]³/3 + C |
| 2 | t · sen t · cos t | −t cos(2t)/4 + sen(2t)/8 + C |
| 3 | exp(x + eˣ) | exp(eˣ) + C |
| 4 | (3x² − 2)/(x² − 2x − 8) | 3x + (23/3) ln∣x − 4∣ − (5/3) ln∣x + 2∣ + C |
| 5 | √x · exp(√x) | 2 exp(√x) · (x − 2√x + 2) + C |
| 6 | √((1 − x)/(1 + x)) | arcsen(x) + √(1 − x²) + C |
