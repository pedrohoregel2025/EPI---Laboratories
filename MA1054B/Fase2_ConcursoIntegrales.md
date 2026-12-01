# Fase2_ConcursoIntegrales

**MA1054 · Cálculo diferencial e integral**  
Concurso de Integrales · Fase 2 · Solucionario

Las cinco integrales son indefinidas. En cada resultado, C representa una constante arbitraria de integración.

## 1. Integral de 1 / √(9 + x²)

$$
I_1=\int\frac{dx}{\sqrt{9+x^2}}.
$$

**Paso 1. Elegir la sustitución.** La suma 9 + x² sugiere usar 1 + tan² θ = sec² θ. Tomamos x = 3 tan θ con −π/2 < θ < π/2. En este intervalo la secante es positiva, por lo que

$$
dx=3\sec^2\theta\,d\theta,\qquad
\sqrt{9+x^2}=3\sqrt{1+\tan^2\theta}=3\sec\theta.
$$

**Paso 2. Integrar la secante.** Al sustituir y cancelar factores, obtenemos

$$
I_1=\int\frac{3\sec^2\theta}{3\sec\theta}\,d\theta
=\int\sec\theta\,d\theta.
$$

Multiplicamos por (sec θ + tan θ) tanto arriba como abajo. El numerador que resulta es la derivada del denominador, así que aparece un logaritmo:

$$
I_1=\int\frac{\sec\theta\tan\theta+\sec^2\theta}
{\sec\theta+\tan\theta}\,d\theta
=\ln\lvert\sec\theta+\tan\theta\rvert+C.
$$

**Paso 3. Volver a x.** Tenemos tan θ = x/3 y sec θ = √(9 + x²)/3. Como √(9 + x²) > |x|, la suma √(9 + x²) + x es positiva para todo x real. El factor 1/3 dentro del logaritmo aporta la constante −ln 3, que se incorpora a C.

$$
\boxed{I_1=\ln\!\left(x+\sqrt{9+x^2}\right)+C}
$$

## 2. Integral de tan⁴ x

$$
I_2=\int\tan^4 x\,dx.
$$

**Paso 1. Reducir la potencia.** Usamos tan² x = sec² x − 1 en uno de los dos factores. Así aparece sec² x dx, el diferencial de tan x.

$$
\tan^4 x=\tan^2 x(\sec^2 x-1)
=\tan^2 x\sec^2 x-\tan^2 x.
$$

**Paso 2. Integrar el primer término.** Con u = tan x y du = sec² x dx se obtiene

$$
\int\tan^2 x\sec^2 x\,dx=\int u^2\,du=\frac{\tan^3 x}{3}+C_1.
$$

**Paso 3. Integrar el segundo término y restar.** Aplicamos de nuevo la identidad:

$$
\int\tan^2 x\,dx=\int(\sec^2 x-1)\,dx=\tan x-x+C_2.
$$

El signo menos afecta a ambos términos de tan x − x. Al reunir las constantes,

$$
\boxed{I_2=\frac{\tan^3 x}{3}-\tan x+x+C}
$$

La expresión es válida en cada intervalo donde cos x ≠ 0.

## 3. Integral de x / √(9 − x²)

$$
I_3=\int\frac{x}{\sqrt{9-x^2}}\,dx.
$$

**Paso 1. Reconocer la derivada del radicando.** La derivada de 9 − x² es −2x. El factor x dx del numerador permite hacer la sustitución directa

$$
u=9-x^2,\qquad du=-2x\,dx,\qquad x\,dx=-\frac12\,du.
$$

**Paso 2. Aplicar la regla de la potencia.**

$$
I_3=-\frac12\int u^{-1/2}\,du
=-\frac12\left(\frac{u^{1/2}}{1/2}\right)+C
=-\sqrt{u}+C.
$$

**Paso 3. Recuperar la variable original.** Sustituimos u = 9 − x². El denominador de la integral exige −3 < x < 3.

$$
\boxed{I_3=-\sqrt{9-x^2}+C}
$$

## 4. Integral de cos⁵ x

$$
I_4=\int\cos^5 x\,dx.
$$

**Paso 1. Separar un factor de coseno.** Como el exponente es impar, reservamos cos x dx para el diferencial y escribimos los otros cuatro factores en términos del seno:

$$
\cos^5 x\,dx=(\cos^2 x)^2\cos x\,dx
=(1-\sin^2 x)^2\cos x\,dx.
$$

**Paso 2. Transformar la integral en un polinomio.** Tomamos u = sin x, por lo que du = cos x dx. Al desarrollar el cuadrado obtenemos

$$
I_4=\int(1-u^2)^2\,du=\int(1-2u^2+u^4)\,du.
$$

**Paso 3. Integrar término a término y volver a x.**

$$
I_4=u-\frac{2}{3}u^3+\frac15u^5+C.
$$

$$
\boxed{I_4=\sin x-\frac23\sin^3 x+\frac15\sin^5 x+C}
$$

## 5. Integral de x² / √(9 − x²)

$$
I_5=\int\frac{x^2}{\sqrt{9-x^2}}\,dx,\qquad -3<x<3.
$$

**Paso 1. Elegir una sustitución que simplifique la raíz.** Aquí el numerador contiene x². Si tomáramos u = 9 − x² como en el ejercicio 3, el diferencial absorbería un solo factor de x. Elegimos x = 3 sin θ para aprovechar 1 − sin² θ = cos² θ. Tomando −π/2 < θ < π/2, tenemos cos θ > 0 y

$$
dx=3\cos\theta\,d\theta,\qquad
\sqrt{9-x^2}=\sqrt{9(1-\sin^2\theta)}=3\cos\theta.
$$

**Paso 2. Sustituir y reducir la potencia.** El factor 3 cos θ del diferencial se cancela con el denominador. Usamos después la identidad de ángulo doble:

$$
I_5=\int\frac{9\sin^2\theta}{3\cos\theta}
(3\cos\theta)\,d\theta
=9\int\sin^2\theta\,d\theta
=\frac92\int(1-\cos 2\theta)\,d\theta.
$$

**Paso 3. Integrar en θ.** Como ∫ cos(2θ) dθ = ½ sin(2θ) + C, resulta

$$
I_5=\frac92\theta-\frac94\sin(2\theta)+C.
$$

**Paso 4. Regresar a x.** La sustitución da θ = arcsin(x/3). Para el segundo término usamos

$$
\sin(2\theta)=2\sin\theta\cos\theta
=2\left(\frac{x}{3}\right)\left(\frac{\sqrt{9-x^2}}{3}\right)
=\frac{2x\sqrt{9-x^2}}{9}.
$$

Por tanto,

$$
\boxed{I_5=\frac92\arcsin\!\left(\frac{x}{3}\right)
-\frac{x}{2}\sqrt{9-x^2}+C}
$$

## Resumen de resultados

| Ejercicio | Integral | Resultado |
|---|---|---|
| 1 | ∫ dx / √(9 + x²) | ln(x + √(9 + x²)) + C |
| 2 | ∫ tan⁴ x dx | (tan³ x)/3 − tan x + x + C |
| 3 | ∫ [x / √(9 − x²)] dx | −√(9 − x²) + C |
| 4 | ∫ cos⁵ x dx | sin x − (2/3) sin³ x + (1/5) sin⁵ x + C |
| 5 | ∫ [x² / √(9 − x²)] dx | (9/2) arcsin(x/3) − (x/2) √(9 − x²) + C |
