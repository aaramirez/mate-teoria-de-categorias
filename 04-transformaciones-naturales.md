---
titulo: "Transformaciones naturales y equivalencias de categorías"
curso: "Teoría de categorías"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformaciones naturales y equivalencias de categorías

*Un espacio de dimensión finita es isomorfo a su dual y también a su doble dual. Pero para escribir el primer isomorfismo hay que elegir una base, y el segundo se escribe sin elegir nada. Eilenberg y Mac Lane inventaron las categorías para poder decir esa diferencia. La respuesta es un cuadrado que conmuta para cada flecha: la transformación natural, una flecha entre funtores. Con ella se componen funtores de dos maneras y se define cuándo dos categorías son, para todo efecto, la misma.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) las flechas unían objetos y en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) los **funtores** unían categorías. Este capítulo sube un piso más: hay flechas que unen funtores. Son las que permiten decir con precisión la frase «este isomorfismo no depende de elecciones», y son la razón histórica de que exista la teoría. Con ellas se define cuándo dos categorías son «la misma», que no es cuando tienen los mismos objetos, sino cuando tienen las mismas flechas salvo copias repetidas.

## Lo que Eilenberg y Mac Lane querían definir: el isomorfismo natural con el doble dual

En 1942 Samuel Eilenberg y Saunders Mac Lane publicaron «Natural isomorphisms in group theory», y en 1945 «General theory of natural equivalences». El orden en que se necesitaban los conceptos era el contrario del orden en que hoy se enseñan: querían definir «natural»; para eso necesitaban comparar funtores; y para definir funtor necesitaban categorías. El ejemplo que los movía está en el álgebra lineal de cualquier primer curso.

Sea $V$ un espacio vectorial de dimensión finita sobre un cuerpo $K$ y $V^*=\operatorname{Hom}(V,K)$ su **espacio dual** (*dual space*), el de las formas lineales ([Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html)). Como $V$ y $V^*$ tienen la misma dimensión, son isomorfos. Como $V$ y el **doble dual** (*double dual*) $V^{**}$ también la tienen, lo son igualmente. Los dos isomorfismos, sin embargo, no se parecen:

- para $V\to V^*$ se elige una base $b_1,\dots,b_n$ y se manda $b_i\mapsto b_i^*$, donde $b_i^*(b_j)$ vale $1$ si $i=j$ y $0$ si no;
- para $V\to V^{**}$ se escribe $v\mapsto\operatorname{ev}_v$, con $\operatorname{ev}_v(\varphi)=\varphi(v)$. No hay base, no hay nada que elegir.

> **Imagínalo así.** Para traducir un nombre al código de una agencia hace falta un libro de códigos: cambias de libro y cambia el resultado. Para decir «el nombre de esta persona leído en voz alta» no hace falta ningún libro. El primer procedimiento depende de una elección; el segundo, no. La pregunta del capítulo es cómo demostrar que algo **necesariamente** depende de elecciones, y no solo que nadie encontró la manera sin ellas.

*Diagrama: **Dos isomorfismos que no se parecen.** Arriba, de $V$ a $V^*$ hay que pasar por una base: con la base $B$ sale una flecha y con otra base $B'$ sale otra distinta. Abajo, de $V$ a $V^{**}$ hay una sola flecha, la evaluación, escrita sin elegir nada.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-1))

La idea de Eilenberg y Mac Lane fue mirar lo que pasa al **mover** el espacio con una transformación lineal $f:V\to W$. Un procedimiento natural tiene que dar lo mismo si primero se aplica y después se mueve, o si primero se mueve y después se aplica. Esa condición es un cuadrado, y la siguiente sección lo define en cualquier categoría.

## La definición y el cuadrado de naturalidad

**Definición 4.1** (transformación natural). Sean $F,G:\mathcal C\to\mathcal D$ dos funtores. Una **transformación natural** (*natural transformation*) $\alpha:F\Rightarrow G$ es una familia de flechas $\alpha_A:FA\to GA$ de $\mathcal D$, una por cada objeto $A$ de $\mathcal C$ (sus **componentes**, *components*), tal que para cada flecha $f:A\to B$ de $\mathcal C$

$$
Gf\circ\alpha_A=\alpha_B\circ Ff .\tag{4.1}
$$

Si además cada componente es un isomorfismo, $\alpha$ es un **isomorfismo natural** (*natural isomorphism*) y se escribe $F\cong G$.

La ecuación [(4.1)](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#eq:cat04-cuadrado) se lee como el **cuadrado de naturalidad** (*naturality square*): salir de $FA$, aplicar la componente y luego $Gf$, o aplicar $Ff$ y luego la componente, deja en el mismo lugar de $GB$.

*Diagrama: **El cuadrado de naturalidad.** A la izquierda, la flecha $f:A\to B$ en $\mathcal C$. A la derecha, en $\mathcal D$, los dos caminos de $FA$ a $GB$: por arriba $\alpha_A$ y $Gf$; por abajo $Ff$ y $\alpha_B$. La transformación es natural si conmuta para **cada** $f$, no para una.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-2))

La condición es un requisito sobre muchas flechas a la vez. Una componente suelta puede ser cualquier flecha; lo difícil es que las componentes se entiendan entre sí a través de todas las flechas de $\mathcal C$.

**Observación 4.2** (La galería). Los funtores a $\mathbf{Set}$ del [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) ($\operatorname{List}$, partes $\mathcal P$ y $\mathcal P^{op}$, opcional $\operatorname{Opc}(X)=1+X$, distribuciones $\mathcal D$) vuelven aquí: entre ellos viven las transformaciones más concretas, las funciones polimórficas de un programa. También vuelve $\mathbf BG$, un grupo visto como categoría de un objeto ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)).

**Ejemplo 4.3** (el concepto en los cuatro mundos). **Conjuntos.** $\eta_X:X\to\mathcal PX$, $x\mapsto\{x\}$, de la identidad en las partes (con imagen directa). Para $f:X\to Y$, $f[\{x\}]=\{f(x)\}$: conmuta.

**Grupos.** La proyección $\eta_G:G\to G^{ab}=G/[G,G]$ en la **abelianización** (*abelianization*): la definición de $f^{ab}$ es precisamente $f^{ab}\circ\eta_G=\eta_H\circ f$.

**Espacios.** Si $\delta X$ es el conjunto de puntos de $X$ con la topología discreta, la función identidad $\varepsilon_X:\delta X\to X$ es continua y natural: $f\circ\varepsilon_X=\varepsilon_Y\circ\delta f$ porque son la misma función.

**Tipos.** `head_opcional :: List a -> Opc a` devuelve el primer elemento de una lista, o nada. Primero aplicar `map f` y tomar la cabeza da lo mismo que tomar la cabeza y aplicar `f` dentro del opcional.

| Mundo | Componente | Por qué conmuta |
|---|---|---|
| $\mathbf{Set}$ | $x\mapsto\{x\}$ | imagen |
| $\mathbf{Grp}$ | $g\mapsto g[G,G]$ | define $f^{ab}$ |
| $\mathbf{Top}$ | identidad | es $f$ |
| $\mathbf{Tip}$ | cabeza | sigue primera |

*Diagrama: **Los cuatro mundos, cada uno con su cuadrado.** Las flechas verticales son $f$ vista por cada funtor y las horizontales son las componentes: unitario en $\mathbf{Set}$, abelianización en $\mathbf{Grp}$, identidad desde la topología discreta en $\mathbf{Top}$ y la cabeza de una lista en $\mathbf{Tip}$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-3))

**Ejemplo 4.4** (el determinante es natural). Para anillos conmutativos, el **grupo lineal general** (*general linear group*) $\operatorname{GL}_n(R)$, de las matrices $n\times n$ invertibles, y el grupo de unidades $R^\times$ son funtores a $\mathbf{Grp}$. El determinante $\det_R:\operatorname{GL}_n(R)\to R^\times$ es natural: un homomorfismo de anillos $\varphi:R\to S$ cumple $\varphi(\det A)=\det(\varphi A)$, porque $\det$ es un polinomio con coeficientes enteros en las entradas. La fórmula es la misma para todos los anillos: eso es la naturalidad.

> **Laboratorio interactivo: El cuadrado de naturalidad: elige una transformación, una función f y una entrada, y compara los dos caminos**
>
> Elige una familia $\alpha$ (invertir una lista, tomar la cabeza, formar el unitario, duplicar u ordenar), define $f:\{1,2,3\}\to\{1,2,3\}$ eligiendo la imagen de cada elemento y elige la entrada. El diagrama calcula $Gf(\alpha_X(v))$ y $\alpha_Y(Ff(v))$; si los dos caminos no coinciden, las dos flechas que llegan a $GY$ se ponen en naranja. La lectura cuenta, para la $f$ elegida, en cuántas entradas coinciden.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-lab-1

Un detalle importante: el cuadrado puede conmutar para **esta** $f$ y fallar para otra. Para demostrar que una familia es natural hay que cubrir todas las $f$; para refutarlo basta una.

> **Laboratorio interactivo: Una «naturalidad» falsa: el laboratorio propone ocho familias de flechas y tú buscas la que rompe el cuadrado**
>
> Cada familia se anuncia con un nombre y una regla. Elige $f:\{1,2,3\}\to\{1,2,3\}$ y una entrada hasta que los dos caminos del cuadrado difieran. Si crees que una familia **es** natural, declárala: el laboratorio recorre las $27$ funciones y todas las entradas cortas y te dice solo si tenías razón. No todas las familias son falsas, y en algunas el cuadrado se cierra en la mayoría de las $f$.
>

>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-lab-2

*Diagrama: **Cómo decidir si una familia es natural.** Primero se comprueba que hay dos funtores del mismo origen y destino y una componente por objeto. Luego se toma una flecha cualquiera $f$ y se comparan los dos caminos con elementos genéricos. Si alguno difiere, ese $f$ y ese elemento son el contraejemplo; si la cuenta vale para todo $f$, la familia es natural.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-4))

### Práctica (en la terminal): Naturalidad de `reverse`, `head_opcional` y `sorted` con funciones al azar

Usa la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `naturalidad.py` y ejecútalo con `python naturalidad.py`. Cada candidata es una pareja: la componente `alpha` y el `fmap` de su funtor de salida.

```
"""¿Conmuta el cuadrado? Naturalidad de reverse, head_opcional y sorted con funciones al azar.

Uso: python naturalidad.py
"""
import random

azar = random.Random(2026)
NADA = ("Nada",)

def fmap_lista(f, xs):
    return [f(x) for x in xs]

def fmap_opcional(f, o):
    return NADA if o == NADA else ("Solo", f(o[1]))

def reverse(xs):
    return xs[::-1]

def head_opcional(xs):
    return ("Solo", xs[0]) if xs else NADA

# cada candidata: (nombre, componente alpha, fmap del funtor de salida)
CANDIDATAS = [
    ("reverse", reverse, fmap_lista),
    ("head_opcional", head_opcional, fmap_opcional),
    ("sorted", sorted, fmap_lista),
]

def funcion_al_azar():
    tabla = [azar.randrange(5) for _ in range(5)]
    return tabla, tabla.__getitem__

def contraejemplos(alpha, fmap_salida, pruebas=1000):
    fallos = []
    for _ in range(pruebas):
        tabla, f = funcion_al_azar()
        xs = [azar.randrange(5) for _ in range(azar.randrange(5))]
        izquierda = fmap_salida(f, alpha(xs))   # primero alpha, después fmap(f)
        derecha = alpha(fmap_lista(f, xs))      # primero fmap(f), después alpha
        if izquierda != derecha:
            fallos.append((tabla, xs, izquierda, derecha))
    return fallos

for nombre, alpha, fmap_salida in CANDIDATAS:
    fallos = contraejemplos(alpha, fmap_salida)
    print(f"{nombre}: {len(fallos)} fallos en 1000 pruebas")
    if fallos:
        tabla, xs, izq, der = min(fallos, key=lambda c: (len(c[1]), c[1]))
        print(f"  f = {tabla}  (f(i) es el lugar i),  xs = {xs}")
        print(f"  fmap(f)(alpha(xs)) = {izq}")
        print(f"  alpha(fmap(f)(xs)) = {der}")
```

2. La salida en esta máquina:

```
reverse: 0 fallos en 1000 pruebas
head_opcional: 0 fallos en 1000 pruebas
sorted: 289 fallos en 1000 pruebas
  f = [4, 0, 1, 1, 4]  (f(i) es el lugar i),  xs = [0, 1]
  fmap(f)(alpha(xs)) = [4, 0]
  alpha(fmap(f)(xs)) = [0, 4]
```

**Qué observar:** `reverse` y `head_opcional` no miran los valores: reordenan posiciones o toman una, así que `fmap(f)` pasa a través de ellas. `sorted` compara los valores y $f$ puede invertir el orden: con $f(0)=4$ y $f(1)=0$, ordenar y luego aplicar $f$ no es aplicar $f$ y luego ordenar. Cero fallos en mil pruebas no demuestra nada; un solo fallo sí refuta. (Si $f$ fuera creciente, `sorted` pasaría el cuadrado: por eso la prueba usa funciones arbitrarias.)

Los lenguajes con **polimorfismo paramétrico** (*parametric polymorphism*: una función genérica que no puede inspeccionar el tipo) garantizan naturalidad para sus funciones totales: es el contenido de los «teoremas gratis» del [cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html). `sorted` no es paramétrica en ese sentido, porque necesita comparar.

## V ≅ V* sin elección natural y V ≅ V** con elección natural, en dimensión finita (lo dual está en Álgebra lineal avanzada)

Ahora se puede decir qué significa que no exista un isomorfismo natural. Primero hay que arreglar un problema de tipos. La identidad de $\mathbf{Vect}_K$ es un funtor covariante, pero el dual es **contravariante** ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): $f:V\to W$ da $f^*:W^*\to V^*$, $f^*\psi=\psi\circ f$. No tiene sentido una transformación $\operatorname{id}\Rightarrow(-)^*$, porque los dos funtores no salen de la misma categoría con el mismo sentido.

La salida es trabajar en el **grupoide** (*groupoid*, categoría donde toda flecha es iso) $\mathcal C=\mathbf{FinVect}_K^{\cong}$: espacios de dimensión finita con isomorfismos. Allí se puede volver covariante el dual, invirtiendo. El **funtor contragrediente** (*contragredient*) $D:\mathcal C\to\mathbf{Vect}_K$ es

$$
\begin{aligned}DV&=V^*,\\ Df&=(f^{-1})^*:V^*\to W^* .\end{aligned}\tag{4.2}
$$

(es lo mismo que $(f^*)^{-1}$). Y $I:\mathcal C\to\mathbf{Vect}_K$ es la inclusión. Ahora ambos son covariantes y la pregunta es legítima.

**Teorema 4.5** (no hay isomorfismo natural de V con su dual). Sea $K$ cualquier cuerpo. No existe un isomorfismo natural $\alpha:I\Rightarrow D$.

La idea: la naturalidad para los automorfismos obliga a una forma bilineal invariante por **todo** $\operatorname{GL}(V)$, y en dimensión $3$ eso solo lo cumple la forma nula.

**Demostración · [Teorema 4.5](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-sin-dual).** Supongamos que existe $\alpha$. Basta mirar el espacio $V=K^3$. Para un automorfismo $f:V\to V$, el cuadrado [(4.1)](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#eq:cat04-cuadrado) dice $(f^{-1})^*\circ\alpha_V=\alpha_V\circ f$, es decir $\alpha_V=f^*\circ\alpha_V\circ f$. Con la **forma bilineal** (*bilinear form*) $b(u,v)=\alpha_V(u)(v)$, esto es

$$
b(fu,fv)=b(u,v).\tag{4.3}
$$

Esto vale para todo $f\in\operatorname{GL}(V)$. Como $\alpha_V$ es un isomorfismo, $b\ne0$. Sea $e_1,e_2,e_3$ la base canónica y, para $i\ne j$, la **transvección** (*transvection*) $t_{ij}$ que manda $e_j$ a $e_j+e_i$ y deja fijos los otros vectores de la base; es invertible. Sea $k$ cualquiera e $i$ cualquiera. Como hay tres índices, existe $j$ distinto de $i$ y de $k$. Entonces $t_{ij}e_k=e_k$ y $t_{ij}e_j=e_j+e_i$, y [(4.3)](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#eq:cat04-invariante) con $u=e_k$, $v=e_j$ da

$$
\begin{aligned}b(e_k,e_j)&=b(e_k,e_j+e_i)\\&=b(e_k,e_j)+b(e_k,e_i),\end{aligned}
$$

o sea $b(e_k,e_i)=0$. Como $k$ e $i$ eran arbitrarios, $b=0$. Contradicción. $\blacksquare$

∎

*Diagrama: **La demostración en cuatro pasos.** La naturalidad para automorfismos convierte $\alpha_V$ en una forma bilineal invariante; las transvecciones fuerzan $b(e_k,e_i)=0$ para todo $k$ e $i$; una forma nula no es un isomorfismo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-5))

**Observación 4.6** (por qué en dimensión tres). En dimensiones pequeñas y cuerpos muy pequeños sí hay formas invariantes: en $\mathbb F_2$ de dimensión $1$ y $2$ y en $\mathbb F_3$ de dimensión $1$. En $\mathbb F_2^2$ es $b(u,v)=u_1v_2+u_2v_1$, porque todo automorfismo tiene determinante $1$. Por eso el teorema habla de la familia completa: basta un objeto que la rompa.

También se puede decir sin grupoide, para **todas** las flechas. Una familia $\alpha_V:V\to V^*$ es **dinatural** (*dinatural*) si $\alpha_V=f^*\circ\alpha_W\circ f$ para cada $f:V\to W$, que es el cuadrado [(4.1)](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#eq:cat04-cuadrado) con $f^*$ recorrido al revés. Con $f=0:V\to V$ se obtiene $\alpha_V=0$: no hay ninguna dinatural que sea iso en algún $V\ne0$. El teorema de arriba es más fuerte, porque pide la condición solo para los isomorfismos.

Con el doble dual ocurre lo contrario. $(-)^{**}$ es covariante y $f^{**}(\xi)=\xi\circ f^*$.

**Teorema 4.7** (la evaluación es natural). La familia $\operatorname{ev}_V:V\to V^{**}$, $\operatorname{ev}_V(v)(\varphi)=\varphi(v)$, es una transformación natural $\operatorname{id}\Rightarrow(-)^{**}$ en $\mathbf{Vect}_K$. En dimensión finita es un isomorfismo natural.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-doble-dual).** Sea $f:V\to W$ lineal, $v\in V$ y $\psi\in W^*$. Por un camino, $\big(f^{**}(\operatorname{ev}_Vv)\big)(\psi)=(\operatorname{ev}_Vv)(f^*\psi)=(\psi\circ f)(v)=\psi(fv)$. Por el otro, $\operatorname{ev}_W(fv)(\psi)=\psi(fv)$. Coinciden: el cuadrado conmuta para toda $f$, también para las que no son invertibles. Si $\dim V<\infty$: si $v\ne0$ hay $\varphi$ con $\varphi(v)=1$ (se completa $v$ a una base), así que $\operatorname{ev}_V$ es inyectiva, y $\dim V^{**}=\dim V$, luego es biyectiva. $\blacksquare$

∎

En dimensión infinita $\operatorname{ev}_V$ sigue siendo natural e inyectiva, pero deja de ser sobreyectiva ([Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html)). La naturalidad es una propiedad de la fórmula; la iso, de la dimensión.

*Diagrama: **El doble dual y sus dos caminos.** Un vector $v$ recorre los dos caminos del cuadrado de $\operatorname{ev}$. En ambos la respuesta a la forma $\psi$ es el número $\psi(fv)$, por eso coinciden sin elegir nada.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-6))

> **Laboratorio interactivo: El doble dual frente al dual: cambia la base y mira cómo el isomorfismo con V* se mueve y el de V** se queda quieto**
>
> Mueve las coordenadas de $b_1$ y $b_2$ en $\mathbb R^2$. El panel de $V$ dibuja la base y un vector $v$; el de $V^*$, la base dual y la imagen $\varphi_B(v)$ del isomorfismo $b_i\mapsto b_i^*$; el de $V^{**}$, la imagen de $v$ por $b_i\mapsto b_i^{**}$. La lectura escribe las dos matrices. Arranca con $b_1=(2,1)$ y $b_2=(1,1)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-lab-3

Con la base $b_1=(2,1)$, $b_2=(1,1)$, la matriz en las bases canónicas de $\varphi_B$ es $(PP^{\mathsf T})^{-1}=\begin{pmatrix}2&-3\\-3&5\end{pmatrix}$, con $P$ la matriz de columnas $b_1,b_2$. Con la base canónica es la identidad. La de $V\to V^{**}$ es siempre la identidad. Que $\varphi_B$ cambie al cambiar $B$ es la versión numérica de la falta de naturalidad.

## La categoría de funtores [C, D] y la composición vertical y horizontal

Las transformaciones naturales se componen. Primero «una encima de otra».

**Proposición 4.8** (composición vertical y categoría de funtores). Si $\alpha:F\Rightarrow G$ y $\beta:G\Rightarrow H$ son naturales, $(\beta\circ\alpha)_A=\beta_A\circ\alpha_A$ es natural $F\Rightarrow H$ (**composición vertical**, *vertical composition*). Los funtores $\mathcal C\to\mathcal D$, con las transformaciones naturales como flechas, forman una categoría, la **categoría de funtores** (*functor category*) $[\mathcal C,\mathcal D]$.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-vertical).** Para $f:A\to B$: $Hf\circ\beta_A\circ\alpha_A=\beta_B\circ Gf\circ\alpha_A=\beta_B\circ\alpha_B\circ Ff$, usando la naturalidad de $\beta$ y luego la de $\alpha$. La identidad de $F$ es la familia $\operatorname{id}_{FA}$, natural porque $Ff\circ\operatorname{id}_{FA}=\operatorname{id}_{FB}\circ Ff$. La asociatividad y las identidades se cumplen componente a componente porque valen en $\mathcal D$. $\blacksquare$

∎

Sobre el tamaño: si $\mathcal C$ es pequeña y $\mathcal D$ es localmente pequeña, $[\mathcal C,\mathcal D]$ es localmente pequeña ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)).

**Proposición 4.9** (iso natural es iso en cada componente). Una transformación $\alpha:F\Rightarrow G$ es un isomorfismo en $[\mathcal C,\mathcal D]$ si y solo si cada $\alpha_A$ lo es en $\mathcal D$.

**Demostración · [Proposición 4.9](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-componentes).** ($\Rightarrow$) Si $\beta$ es inversa de $\alpha$, entonces $\beta_A\circ\alpha_A=\operatorname{id}$ y $\alpha_A\circ\beta_A=\operatorname{id}$.

($\Leftarrow$) Sea $\beta_A=\alpha_A^{-1}$. Falta ver que la familia es natural. De $Gf\circ\alpha_A=\alpha_B\circ Ff$, componiendo por la izquierda con $\alpha_B^{-1}$ y por la derecha con $\alpha_A^{-1}$, sale $\alpha_B^{-1}\circ Gf=Ff\circ\alpha_A^{-1}$, que es el cuadrado de $\beta$. $\blacksquare$

∎

**Ejemplo 4.10** (categorías de funtores conocidas). Si $\mathbf 2$ es la categoría con dos objetos y una flecha entre ellos, $[\mathbf 2,\mathcal D]$ es la categoría de las flechas de $\mathcal D$: un objeto es una flecha y un morfismo es un cuadrado conmutativo. Si $\mathbf BG$ es un grupo visto como categoría de un objeto, un funtor $\mathbf BG\to\mathbf{Set}$ es un conjunto con una [acción de $G$](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html), y una transformación natural es una función **equivariante** (*equivariant*): $h(g\cdot x)=g\cdot h(x)$.

Además de «encima», se componen «de lado». Dados $\alpha:F\Rightarrow G$ entre funtores $\mathcal C\to\mathcal D$ y $\gamma:J\Rightarrow K$ entre funtores $\mathcal D\to\mathcal E$, la **composición horizontal** (*horizontal composition*) $\gamma*\alpha:JF\Rightarrow KG$ tiene componentes

$$
\begin{aligned}(\gamma*\alpha)_A&=\gamma_{GA}\circ J(\alpha_A)\\&=K(\alpha_A)\circ\gamma_{FA}.\end{aligned}\tag{4.4}
$$

Las dos expresiones coinciden por la naturalidad de $\gamma$ en la flecha $\alpha_A:FA\to GA$. Y $\gamma*\alpha$ es natural: para $f:A\to B$, $KGf\circ\gamma_{GA}\circ J\alpha_A=\gamma_{GB}\circ JGf\circ J\alpha_A=\gamma_{GB}\circ J\alpha_B\circ JFf$, por naturalidad de $\gamma$ en $Gf$, y luego por la de $\alpha$ y porque $J$ es funtor. Los casos con una identidad se llaman **bigotes** (*whiskering*): $(J\alpha)_A=J(\alpha_A)$ y $(\gamma F)_A=\gamma_{FA}$.

*Diagrama: **Dos maneras de pegar celdas.** Arriba, la composición vertical: dos transformaciones entre tres funtores de $\mathcal C$ a $\mathcal D$. En medio, la horizontal: una tras otra, de $\mathcal C$ a $\mathcal D$ y de $\mathcal D$ a $\mathcal E$. Abajo, la rejilla de cuatro celdas de la ley de intercambio, que se puede pegar por filas o por columnas.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-7))

**Teorema 4.11** (ley de intercambio). Sean $\alpha:F\Rightarrow G$, $\beta:G\Rightarrow H$ entre funtores $\mathcal C\to\mathcal D$, y $\gamma:J\Rightarrow K$, $\delta:K\Rightarrow L$ entre funtores $\mathcal D\to\mathcal E$. Entonces

$$
\begin{aligned}&(\delta\circ\gamma)*(\beta\circ\alpha)\\&\quad=(\delta*\beta)\circ(\gamma*\alpha).\end{aligned}\tag{4.5}
$$

**Demostración · [Teorema 4.11](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-intercambio).** En el objeto $A$, por [(4.4)](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#eq:cat04-horizontal), el lado izquierdo es $(\delta\circ\gamma)_{HA}\circ J(\beta_A\circ\alpha_A)=\delta_{HA}\circ\gamma_{HA}\circ J\beta_A\circ J\alpha_A$. El derecho es $\delta_{HA}\circ K\beta_A\circ\gamma_{GA}\circ J\alpha_A$. Por la naturalidad de $\gamma$ en $\beta_A:GA\to HA$, $K\beta_A\circ\gamma_{GA}=\gamma_{HA}\circ J\beta_A$, y los dos lados quedan iguales. $\blacksquare$

∎

> **Laboratorio interactivo: Composición vertical y horizontal: apila transformaciones naturales en un diagrama de dos celdas y mira la ley de intercambio**
>
> Elige seis funtores entre lista y opcional y las cuatro transformaciones $\alpha,\beta,\gamma,\delta$. El laboratorio toma un valor de $JF\{1,\dots,5\}$, lo lleva por las dos expresiones de [(4.5)](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#eq:cat04-intercambio) y por las dos de [(4.4)](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#eq:cat04-horizontal) y muestra cada paso. «Otra semilla» cambia el valor de entrada.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-lab-4

## Equivalencia de categorías frente a isomorfismo

Dos categorías son **isomorfas** (*isomorphic*) si hay funtores $F:\mathcal C\to\mathcal D$ y $G:\mathcal D\to\mathcal C$ con $GF=\operatorname{id}$ y $FG=\operatorname{id}$. Es demasiado exigente: pide que los objetos se correspondan uno a uno, aunque en una categoría dos objetos isomorfos son indistinguibles desde dentro.

**Definición 4.12** (equivalencia). Un funtor $F:\mathcal C\to\mathcal D$ es una **equivalencia** (*equivalence*) si hay un funtor $G:\mathcal D\to\mathcal C$ (un **casi inverso**, *quasi-inverse*) e isomorfismos naturales $\eta:\operatorname{id}_{\mathcal C}\cong GF$ y $\varepsilon:FG\cong\operatorname{id}_{\mathcal D}$. Se escribe $\mathcal C\simeq\mathcal D$.

El cambio es exactamente «igual» por «naturalmente isomorfo».

**Ejemplo 4.13** (equivalentes y no isomorfas). Sea $\mathbf 1$ la categoría de un objeto y su identidad, e $\mathbf I$ la de dos objetos $a,b$ con una flecha en cada sentido entre ellos, inversas una de la otra. No son isomorfas: tienen distinto número de objetos. Son equivalentes: $F:\mathbf 1\to\mathbf I$ elige $a$, $G$ es el único funtor a $\mathbf 1$, $GF=\operatorname{id}$, y $\varepsilon:FG\Rightarrow\operatorname{id}$ tiene $\varepsilon_a=\operatorname{id}_a$ y $\varepsilon_b:a\to b$, la flecha que los une (natural porque entre dos objetos de $\mathbf I$ hay una sola flecha).

*Diagrama: **Isomorfismo frente a equivalencia.** Arriba, $\mathbf 1$ e $\mathbf I$: un punto frente a dos puntos unidos por flechas inversas. Abajo, una categoría con dos clases de objetos isomorfos y su **esqueleto** (un representante por clase), que conserva todas las flechas entre clases.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-8))

Una equivalencia conserva todo lo que se dice con flechas salvo isomorfismo: isomorfismos, monos, epis, objetos terminales (ejercicio 6). No conserva cuántos objetos hay.

## Teorema: un funtor es equivalencia si y solo si es fiel, pleno y esencialmente sobreyectivo

Verificar la definición pide construir $G$ y dos transformaciones. El teorema dice que basta mirar $F$. Del [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html): $F$ es **fiel** (*faithful*) si $\operatorname{Hom}(A,B)\to\operatorname{Hom}(FA,FB)$ es inyectiva, **pleno** (*full*) si es sobreyectiva, y **esencialmente sobreyectivo** (*essentially surjective*) si todo $D$ de $\mathcal D$ es isomorfo a algún $FA$.

**Teorema 4.14** (caracterización de las equivalencias). Un funtor $F:\mathcal C\to\mathcal D$ es una equivalencia si y solo si es fiel, pleno y esencialmente sobreyectivo. La implicación «si» usa una forma del axioma de elección para clases, porque hay que elegir un objeto y un isomorfismo para cada objeto de $\mathcal D$ a la vez ([elección](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)).

La idea: de una equivalencia, las dos transformaciones permiten deshacer $F$ sobre las flechas. Al revés, $F$ fiel y pleno permite definir $G$ sobre las flechas: hay exactamente una que hace conmutar.

**Demostración · [Teorema 4.14](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-ffe).** **($\Rightarrow$)** Sean $G,\eta,\varepsilon$ como en [Definición 4.12](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-equivalencia).

*Esencialmente sobreyectivo:* $\varepsilon_D:F(GD)\to D$ es un isomorfismo.

*Fiel:* si $f,f':A\to B$ cumplen $Ff=Ff'$, entonces $GFf=GFf'$. Por naturalidad de $\eta$, $\eta_B\circ f=GFf\circ\eta_A=GFf'\circ\eta_A=\eta_B\circ f'$, y como $\eta_B$ es iso, $f=f'$. El mismo argumento, con $\varepsilon$, muestra que $G$ es fiel: si $Gg=Gg'$ entonces $FGg=FGg'$ y $g\circ\varepsilon_D=\varepsilon_{D'}\circ FGg$.

*Pleno:* sea $g:FA\to FB$. Se define $f=\eta_B^{-1}\circ Gg\circ\eta_A:A\to B$. Entonces $\eta_B\circ f=Gg\circ\eta_A$, y por la naturalidad de $\eta$ en $f$, $\eta_B\circ f=GFf\circ\eta_A$. Como $\eta_A$ es iso, $GFf=Gg$, y como $G$ es fiel, $Ff=g$.

**($\Leftarrow$)** Sea $F$ fiel, pleno y esencialmente sobreyectivo. Para cada $D$ se **elige** un objeto $GD$ y un isomorfismo $\varepsilon_D:FGD\to D$.

*$G$ en flechas.* Para $g:D\to D'$, sea $Gg:GD\to GD'$ la **única** flecha con

$$
F(Gg)=\varepsilon_{D'}^{-1}\circ g\circ\varepsilon_D .\tag{4.6}
$$

Existe porque $F$ es pleno y es única porque es fiel.

*$G$ es funtor.* $F(G\,\operatorname{id}_D)=\varepsilon_D^{-1}\circ\varepsilon_D=\operatorname{id}=F(\operatorname{id}_{GD})$, así que $G\,\operatorname{id}_D=\operatorname{id}_{GD}$ por fidelidad. Para $g:D\to D'$ y $g':D'\to D''$, $F(Gg'\circ Gg)=(\varepsilon_{D''}^{-1}g'\varepsilon_{D'})(\varepsilon_{D'}^{-1}g\,\varepsilon_D)=\varepsilon_{D''}^{-1}(g'\circ g)\varepsilon_D=F(G(g'\circ g))$, y por fidelidad $Gg'\circ Gg=G(g'\circ g)$.

*$\varepsilon$ es natural* porque [(4.6)](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#eq:cat04-def-g) dice exactamente $\varepsilon_{D'}\circ FGg=g\circ\varepsilon_D$.

*$\eta$.* Para cada $A$, sea $\eta_A:A\to GFA$ la única flecha con $F\eta_A=\varepsilon_{FA}^{-1}$. Es iso: sea $k:GFA\to A$ la única con $Fk=\varepsilon_{FA}$; entonces $F(k\circ\eta_A)=\operatorname{id}_{FA}=F\operatorname{id}_A$ y $F(\eta_A\circ k)=\operatorname{id}=F\operatorname{id}_{GFA}$, y la fidelidad da $k=\eta_A^{-1}$.

*$\eta$ es natural.* Para $f:A\to B$ se comparan las imágenes por $F$. Por naturalidad de $\varepsilon$, $\varepsilon_{FB}\circ FGFf=Ff\circ\varepsilon_{FA}$, así que $F(GFf\circ\eta_A)=FGFf\circ\varepsilon_{FA}^{-1}=\varepsilon_{FB}^{-1}\circ Ff=F(\eta_B\circ f)$. Por fidelidad, $GFf\circ\eta_A=\eta_B\circ f$. $\blacksquare$

∎

*Diagrama: **Cómo decidir si un funtor es equivalencia.** Tres preguntas en orden: ¿todo objeto de la categoría de llegada es isomorfo a un valor de $F$? ¿Cada conjunto de flechas se envía sin juntar dos (fiel)? ¿Cubre todas las flechas (pleno)? Tres «sí» dan equivalencia; un «no» señala un contraejemplo concreto.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-9))

**Corolario 4.15** (el esqueleto). Sea $\mathcal S$ la subcategoría **plena** de $\mathcal C$ (con todas las flechas entre sus objetos) formada por un representante de cada clase de isomorfismo. Entonces la inclusión $\mathcal S\to\mathcal C$ es una equivalencia. $\mathcal S$ es un **esqueleto** (*skeleton*) de $\mathcal C$.

**Demostración · [Corolario 4.15](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-esqueleto).** La inclusión de una subcategoría plena es fiel y plena, y es esencialmente sobreyectiva por la elección de los representantes. Se aplica [Teorema 4.14](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-ffe). $\blacksquare$

∎

## Ejemplos: las matrices y los espacios vectoriales de dimensión finita; la dualidad de Stone en una sección

**Teorema 4.16** (las matrices son el álgebra lineal de dimensión finita). Sea $\mathbf{Mat}_K$ la categoría cuyos objetos son los naturales y cuyas flechas $n\to m$ son las matrices $m\times n$, con $B\circ A=BA$. El funtor $F:\mathbf{Mat}_K\to\mathbf{FinVect}_K$, $Fn=K^n$, $FA(x)=Ax$, es una equivalencia.

**Demostración · [Teorema 4.16](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-matrices).** *Funtor:* $F(\operatorname{id}_n)$ es la identidad y $F(BA)x=B(Ax)$. *Fiel:* $A$ queda determinada por las imágenes de la base canónica, que son sus columnas. *Pleno:* toda lineal $T:K^n\to K^m$ es $x\mapsto Ax$, con $A$ de columnas $Te_j$. *Esencialmente sobreyectivo:* un espacio de dimensión $n$ tiene una base y por tanto es isomorfo a $K^n$. Se aplica [Teorema 4.14](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-ffe). $\blacksquare$

∎

Las categorías no son isomorfas: $\mathbf{Mat}_K$ tiene un objeto por cada natural y $\mathbf{FinVect}_K$ tiene una clase propia de espacios. El casi inverso $G$ elige una base en cada $V$ y escribe la matriz: depende de las elecciones, pero dos elecciones distintas dan funtores **naturalmente isomorfos** (ejercicio 8). Ese es el sentido exacto de «cambiar de base no cambia las matemáticas».

> **Laboratorio interactivo: La equivalencia de las matrices: compara la categoría de matrices con la de espacios de dimensión finita y mira el esqueleto**
>
> Arrastra los espacios ($\mathbb R$, $\mathbb C$ como espacio real, los polinomios $\mathcal P_1$ y $\mathcal P_2$ y $\mathbb R^3$) y mira cómo $G$ los lleva a su dimensión. Elige origen, destino, un tercer espacio y la base de cada uno. La lectura da la matriz de la transformación en esas bases, comprueba que $G(S\circ T)=G(S)\,G(T)$ y escribe el isomorfismo natural que relaciona las matrices con las de la base estándar.
>
> Los espacios se arrastran; toca uno para elegirlo como origen V y otro como destino W.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-lab-5

La segunda equivalencia es de otra clase: invierte las flechas. Un **álgebra de Boole** (*Boolean algebra*) finita es un conjunto con $\wedge$, $\vee$, $\neg$, $0$ y $1$ que cumple las leyes de las partes de un conjunto ([órdenes y álgebras de Boole](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)). Sea $\mathbf{FinBool}$ la categoría de las finitas con sus homomorfismos.

**Teorema 4.17** (dualidad de Stone finita). El funtor $\mathcal P:\mathbf{FinSet}^{op}\to\mathbf{FinBool}$, que manda $X$ a $\mathcal PX$ y $f:X\to Y$ a la preimagen $f^{-1}:\mathcal PY\to\mathcal PX$, es una equivalencia.

**Demostración · [Teorema 4.17](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-stone).** *Fiel:* $f(x)=y$ si y solo si $x\in f^{-1}\{y\}$, así que $f^{-1}$ determina $f$. *Pleno:* sea $h:\mathcal PY\to\mathcal PX$ un homomorfismo. Los conjuntos $h\{y\}$ son disjuntos (porque $h$ conserva $\wedge$ y $0$) y su unión es $X$ (conserva $\vee$ finitos y $1$). Se define $f(x)$ como el único $y$ con $x\in h\{y\}$. Entonces $h(S)=\bigcup_{y\in S}h\{y\}=f^{-1}(S)$.

*Esencialmente sobreyectivo:* sea $B$ finita y llamemos **átomo** (*atom*) a un $a\ne0$ sin nada entre $0$ y él; sea $\operatorname{At}(b)$ el conjunto de átomos $\le b$. Como $B$ es finita, todo $b\ne0$ tiene un átomo debajo. Sea $s=\bigvee\operatorname{At}(b)\le b$: si $b\wedge\neg s\ne0$ habría un átomo $a$ debajo, que está en $\operatorname{At}(b)$ y por tanto bajo $s$ y bajo $\neg s$, imposible. Así $b=s$. Si $a$ es átomo, $a\le b\vee c$ implica $a\le b$ o $a\le c$ (si $a\wedge b=a\wedge c=0$ entonces $a=0$), y $a\le\neg b$ si y solo si $a\not\le b$. Por tanto $b\mapsto\operatorname{At}(b)$ es un homomorfismo $B\to\mathcal P(\text{átomos})$. Es inyectivo porque $b=\bigvee\operatorname{At}(b)$, y sobreyectivo porque para un conjunto $S$ de átomos, $\operatorname{At}(\bigvee S)=S$. Por [Teorema 4.14](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-ffe), $\mathcal P$ es una equivalencia. $\blacksquare$

∎

**Ejemplo 4.18** (las cifras en tamaño 3 y 2). Hay $2^3=8$ funciones $\{1,2,3\}\to\{x,y\}$ y $8$ homomorfismos de álgebras de Boole $\mathcal P(2)\to\mathcal P(3)$. Cada homomorfismo $h$ está dado por $h\{x\}$, que puede ser cualquiera de los $8$ subconjuntos de $\{1,2,3\}$, con $h\{y\}$ su complemento.

Sin la hipótesis de finitud el teorema se vuelve de topología: el **teorema de representación de Stone** (1936), «Stone general», dice que las álgebras de Boole son equivalentes, con las flechas invertidas, a los **espacios de Stone** (compactos, de Hausdorff y totalmente disconexos) con las funciones continuas ([Stone](https://en.wikipedia.org/wiki/Stone%27s_representation_theorem_for_Boolean_algebras)). El caso finito de arriba es el de la topología discreta.

*Diagrama: **Dos equivalencias.** Arriba, matrices y espacios vectoriales: un natural por cada dimensión frente a muchos espacios. Abajo, la dualidad de Stone finita: una función $f$ entre conjuntos frente a la preimagen $f^{-1}$ entre álgebras, que va en sentido contrario.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#04-diagrama-10))

> **En la práctica.** **Lo natural en el software.** En Haskell, `reverse` y `listToMaybe` (la cabeza opcional) son transformaciones naturales entre funtores de la biblioteca ([Data.List](https://hackage.haskell.org/package/base/docs/Data-List.html), [Data.Maybe](https://hackage.haskell.org/package/base/docs/Data-Maybe.html)); la parametricidad hace que el compilador no permita escribir una `head` que dependa de los valores. En mathlib, el asistente de demostración, una transformación natural es `CategoryTheory.NatTrans`, con los campos `app` (las componentes) y `naturality`, y un funtor que es equivalencia es `CategoryTheory.Functor.IsEquivalence`, definido por fiel, pleno y esencialmente sobreyectivo, igual que el teorema de arriba; la naturalidad de la evaluación al doble dual está como `Module.Dual.eval_naturality`. En las bases de datos categóricas (Catlab.jl) una base de datos entera es un funtor de un esquema a $\mathbf{Set}$ (cada tabla es la imagen de un objeto) y un homomorfismo de datos es una transformación natural.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Para la base $b_1=(1,0)$, $b_2=(1,1)$ de $\mathbb R^2$, escribe la matriz en las bases canónicas de $\varphi_B:V\to V^*$, $b_i\mapsto b_i^*$, y compárala con la identidad.

**Pista.** Es $(PP^{\mathsf T})^{-1}$, con $P$ la matriz de columnas $b_1,b_2$.

**Solución.** $P=\begin{pmatrix}1&1\\0&1\end{pmatrix}$, $PP^{\mathsf T}=\begin{pmatrix}2&1\\1&1\end{pmatrix}$ e inversa $\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$. No es la identidad: la flecha cambió al cambiar de base.

**Ejercicio 4.2** ★☆☆. Sea $\alpha:\operatorname{List}\Rightarrow\operatorname{List}$ que duplica la lista, $\alpha(xs)=xs{+}{+}xs$. Demuestra que es natural.

**Pista**

`map f` conserva la concatenación.

**Solución.** $\operatorname{map}f(xs{+}{+}xs)=\operatorname{map}f(xs){+}{+}\operatorname{map}f(xs)=\alpha(\operatorname{map}f(xs))$. La primera igualdad es la de `map` con la concatenación, que se prueba por inducción en la primera lista.

**Ejercicio 4.3** ★★☆. El complemento $c_X:\mathcal PX\to\mathcal PX$, $S\mapsto X\setminus S$. ¿Es natural para $\mathcal P$ covariante (imagen directa)? ¿Y para $\mathcal P^{op}$ (preimagen)?

**Pista.** Prueba con una función que no sea sobreyectiva.

**Solución.** Con preimagen sí: $f^{-1}(Y\setminus T)=X\setminus f^{-1}T$. Con imagen directa no: para $f:\{1\}\to\{1,2\}$ inclusión y $S=\varnothing$, $f[\{1\}]=\{1\}$, pero $\{1,2\}\setminus f[\varnothing]=\{1,2\}$. El cuadrado tampoco conmuta si $f$ no es inyectiva: toma $S=\{x\}$ con $f(x)=f(x')$ y $x\ne x'$; entonces $f(x)$ está en $f[X\setminus S]$ pero no en $Y\setminus f[S]$.

**Ejercicio 4.4** ★★☆. Demuestra que la única transformación natural $\alpha:\operatorname{id}_{\mathbf{Set}}\Rightarrow\operatorname{id}_{\mathbf{Set}}$ es la identidad.

**Pista.** Toma, para $x\in X$, la función $1\to X$ que elige $x$.

**Solución.** En $1=\{\ast\}$ solo hay una función, así que $\alpha_1=\operatorname{id}$. Para $x\in X$ sea $\hat x:1\to X$ con $\hat x(\ast)=x$. El cuadrado dice $\alpha_X\circ\hat x=\hat x\circ\alpha_1=\hat x$: $\alpha_X(x)=x$.

**Ejercicio 4.5** ★★☆. Sea $G=\mathbb Z/3$ actuando sobre sí mismo por la izquierda. ¿Cuántas transformaciones naturales hay de esta acción, vista como funtor $\mathbf BG\to\mathbf{Set}$, a sí misma?

**Pista.** Son las funciones $h:G\to G$ con $h(g+x)=g+h(x)$. Mira $h(0)$.

**Solución.** $h(g)=h(g+0)=g+h(0)$: $h$ queda fijada por $h(0)$, y todo valor sirve porque $h(x)=x+c$ es equivariante. Hay $3$, las traslaciones. El [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html) explica por qué el conteo da $\lvert G\rvert$.

**Ejercicio 4.6** ★★☆. Demuestra que si $F:\mathcal C\to\mathcal D$ es una equivalencia y $1$ es terminal en $\mathcal C$, entonces $F1$ es terminal en $\mathcal D$.

**Pista.** $F$ es pleno, fiel y esencialmente sobreyectivo: cuenta $\operatorname{Hom}(D,F1)$.

**Solución.** Para $D$ de $\mathcal D$ hay $A$ con $FA\cong D$. Componer con ese iso da una biyección $\operatorname{Hom}(D,F1)\cong\operatorname{Hom}(FA,F1)$, y por plenitud y fidelidad $\operatorname{Hom}(FA,F1)\cong\operatorname{Hom}(A,1)$, que tiene un elemento.

**Ejercicio 4.7** ★★★. Demuestra que las únicas transformaciones naturales $\alpha:\operatorname{id}_{\mathbf{Grp}}\Rightarrow\operatorname{id}_{\mathbf{Grp}}$ son la identidad y la trivial.

**Pista.** Usa los homomorfismos $\mathbb Z\to G$, $1\mapsto g$, y luego el grupo libre en dos letras.

**Solución.** $\alpha_{\mathbb Z}$ es un homomorfismo $\mathbb Z\to\mathbb Z$: multiplicar por un $n$. Para $g\in G$, sea $\hat g:\mathbb Z\to G$, $k\mapsto g^k$; la naturalidad da $\alpha_G(g)=\alpha_G(\hat g1)=\hat g(\alpha_{\mathbb Z}1)=g^n$. Así $\alpha_G(g)=g^n$ para todo grupo y $\alpha_G$ debe ser homomorfismo. En el grupo libre en $a,b$, $(ab)^n=a^nb^n$ solo vale para $n=0$ y $n=1$: para $n\ge2$ la palabra reducida $abab\dots$ es distinta de $a\dots ab\dots b$; para $n=-1$, $(ab)^{-1}=b^{-1}a^{-1}\ne a^{-1}b^{-1}$, y para $n\le-2$ las palabras $b^{-1}a^{-1}b^{-1}a^{-1}\dots$ y $a^nb^n$ también difieren. Con $n=1$ es la identidad y con $n=0$ la trivial, y las dos son naturales.

**Ejercicio 4.8** ★★★. Demuestra que si $G$ y $G'$ son casi inversos de $F$, entonces $G\cong G'$.

**Pista.** Usa $\varepsilon:FG\cong\operatorname{id}$ y $\eta':\operatorname{id}\cong G'F$, con bigotes.

**Solución.** La familia $\theta_D=G'(\varepsilon_D)\circ\eta'_{GD}:GD\to G'D$ es la composición vertical de los bigotes $\eta'G$ y $G'\varepsilon$, así que es natural. Cada factor es iso porque los funtores conservan isos, luego $\theta$ es un iso natural por [Proposición 4.9](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-componentes).

**Ejercicio 4.9** ★★☆. La derivada $D:\mathcal P_2\to\mathcal P_2$. Escribe $G(D)$ con la base $1,x,1+x^2$ en origen y destino, en la equivalencia de las matrices.

**Pista.** Calcula $D(1+x^2)$ y exprésalo en la base.

**Solución.** $D1=0$, $Dx=1$ y $D(1+x^2)=2x$. En la base $1,x,1+x^2$, las columnas son $(0,0,0)$, $(1,0,0)$ y $(0,2,0)$: la matriz es $\begin{pmatrix}0&1&0\\0&0&2\\0&0&0\end{pmatrix}$.

**Ejercicio 4.10** ★★☆. Un homomorfismo $h:\mathcal P\{x,y\}\to\mathcal P\{1,2,3\}$ cumple $h\{x\}=\{1,3\}$. Halla la $f$ con $h=f^{-1}$.

**Pista.** $h\{y\}$ es el complemento, y $f(i)$ es el único elemento cuyo $h$ contiene a $i$.

**Solución.** $h\{y\}=\{2\}$, así que $f(1)=x$, $f(2)=y$, $f(3)=x$.

## Con la IA

### Prompt para la IA: Ponme a prueba con naturalidad

```
Proponme una familia de funciones entre dos funtores de Set (listas, partes, opcional). Yo diré si es natural y, si digo que no, daré una función f y un elemento que rompan el cuadrado. Corrígeme paso a paso y no me des el contraejemplo hasta que falle dos veces.
```

### Prompt para la IA: Revisa mi demostración de una equivalencia

```
Te voy a dar un funtor y mi prueba de que es una equivalencia. Revisa que demuestre fiel, pleno y esencialmente sobreyectivo para flechas y objetos arbitrarios, y que no use que el casi inverso sea una inversa estricta. Señala el primer hueco sin completarlo.
```

## La idea clave

Una transformación natural compara dos funtores con una flecha en cada objeto, y pide que el cuadrado conmute para cada flecha. La condición separa $V\cong V^{**}$, escrito con una fórmula, de $V\cong V^*$, que ninguna familia puede hacer natural. Las transformaciones forman las flechas de $[\mathcal C,\mathcal D]$, se componen de dos maneras compatibles, y con ellas se define la equivalencia, que es fiel, pleno y esencialmente sobreyectivo. **Natural quiere decir que no depende de elecciones: el cuadrado conmuta para cada flecha.**

## Pruébate

### Pruébate

- **¿Qué pide una transformación natural $\alpha:F\Rightarrow G$?**
  Respuesta: Una componente $\alpha_A:FA\to GA$ por objeto y que $Gf\circ\alpha_A=\alpha_B\circ Ff$ para cada $f:A\to B$.
- **¿Por qué no basta que $V$ y $V^*$ tengan la misma dimensión para que haya un isomorfismo natural?**
  Respuesta: Porque la naturalidad para los automorfismos obliga a una forma invariante, y en dimensión $3$ solo lo es la nula.
- **¿Por qué `sorted` no es natural?**
  Respuesta: Compara valores: una $f$ no creciente cambia el orden y los dos caminos difieren.
- **¿Qué dice la ley de intercambio?**
  Respuesta: $(\delta\circ\gamma)*(\beta\circ\alpha)=(\delta*\beta)\circ(\gamma*\alpha)$.
- **¿Qué tres propiedades caracterizan una equivalencia?**
  Respuesta: Fiel, pleno y esencialmente sobreyectivo.
- **¿Son isomorfas $\mathbf{Mat}_K$ y $\mathbf{FinVect}_K$?**
  Respuesta: No, pero sí equivalentes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una 2-categoría, y por qué $\mathbf{Cat}$ con funtores y transformaciones naturales es el primer ejemplo?
   Pista: busca «strict 2-category Cat natural transformations».
2. ¿Qué pide la dinaturalidad entre funtores de dos variables, y qué son los finales y cofinales (ends y coends)?
   Pista: busca «dinatural transformation» y «end calculus».
3. ¿Cuál es la dualidad de Gelfand entre espacios compactos y C*-álgebras conmutativas?
   Pista: busca «Gelfand duality».
4. ¿Por qué en teoría de tipos homotópica los objetos isomorfos de ciertas categorías son iguales?
   Pista: busca «univalent categories».

## Para saber más

### Para saber más

- [Natural transformation](https://en.wikipedia.org/wiki/Natural_transformation) · la definición, las composiciones y el ejemplo del doble dual, en inglés
- [Equivalence of categories](https://en.wikipedia.org/wiki/Equivalence_of_categories) · equivalencia frente a isomorfismo y la caracterización por fiel, pleno y esencialmente sobreyectivo, en inglés
- [natural transformation (nLab)](https://ncatlab.org/nlab/show/natural+transformation) · la definición y sus composiciones desde el punto de vista de las 2-categorías, en inglés
- [equivalence of categories (nLab)](https://ncatlab.org/nlab/show/equivalence+of+categories) · variantes de la noción y el papel de la elección, en inglés
- [Basic Category Theory, de Tom Leinster](https://arxiv.org/abs/1612.09375) · libro de acceso libre; los funtores y la naturalidad en el capítulo 1, en inglés
- [Category Theory in Context, de Emily Riehl](https://emilyriehl.github.io/files/context.pdf) · libro de acceso libre con naturalidad y equivalencia al principio, en inglés
- [Stone duality](https://en.wikipedia.org/wiki/Stone_duality) · las dualidades entre álgebras y espacios, en inglés
- [Mathlib: NatTrans](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/NatTrans.html) · la transformación natural en el asistente Lean
