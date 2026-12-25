---
titulo: "Mónadas y sus álgebras"
curso: "Teoría de categorías"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Mónadas y sus álgebras

*Una lista de listas se puede aplanar en una lista. Un sorteo que decide qué dado lanzar se resume en una sola distribución. Una palabra escrita con palabras vuelve a ser una palabra. Las tres cosas son la misma estructura: un endofuntor que añade algo, una forma de meter un dato dentro y una forma de aplanar dos capas en una. Se llama mónada, sale de cada adjunción y sus álgebras recuperan los monoides y los grupos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html) dos funtores que van y vienen, $F\dashv G$, traducen flechas de un lado a otro. Si vas y vuelves, $GF$, no regresas al punto de partida: quedas en la misma categoría con algo de más. Este capítulo estudia ese «algo de más»: qué estructura tiene, cómo se componen las funciones que lo producen y qué objetos saben deshacerlo.

## La definición: un endofuntor con unidad y multiplicación, y las leyes

> **Imagínalo así.** Piensa en un servicio de envíos que mete cosas en cajas. Sabe empaquetar un objeto suelto (lo pone en una caja con solo ese objeto) y sabe qué hacer con una caja que contiene cajas: las abre y junta el contenido en una sola. No importa en qué orden abras cuando hay tres niveles, y abrir una caja que acabas de poner no cambia nada. Empaquetar es la **unidad**; abrir y juntar, la **multiplicación**.

**Definición 10.1** (mónada). Una **mónada** (*monad*) sobre una categoría $\mathcal C$ es una terna $(T,\eta,\mu)$ formada por un **endofuntor** (*endofunctor*) $T:\mathcal C\to\mathcal C$ ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) y dos transformaciones naturales ([cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)): la **unidad** (*unit*) $\eta:\operatorname{id}_{\mathcal C}\Rightarrow T$ y la **multiplicación** (*multiplication*) $\mu:TT\Rightarrow T$, tales que para todo objeto $A$

$$
\mu_A\circ T\mu_A=\mu_A\circ\mu_{TA}\tag{10.1}
$$

$$
\begin{gathered}\mu_A\circ\eta_{TA}=\operatorname{id}_{TA},\\ \mu_A\circ T\eta_A=\operatorname{id}_{TA}\end{gathered}\tag{10.2}
$$

La ecuación [(10.1)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-asoc) es la **asociatividad**: con tres capas, $TTTA$, da igual aplanar primero las dos de dentro ($T\mu_A$) o las dos de fuera ($\mu_{TA}$). La ecuación [(10.2)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-unidad) dice que $\eta$ es **neutra** por los dos lados: tanto si envuelves por fuera ($\eta_{TA}$) como si envuelves cada cosa de dentro ($T\eta_A$), al aplanar recuperas lo que tenías.

*Diagrama: **Envolver y aplanar.** Con la mónada lista, un elemento suelto, la lista que lo contiene (η) y una lista de listas que μ aplana en una sola lista conservando el orden.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-1))

El nombre viene de **monoide** (*monoid*, [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): un monoide tiene $m:M\times M\to M$ y un neutro con las mismas dos leyes. Una mónada es lo mismo con «composición de endofuntores» en lugar de producto de conjuntos; el [cap. 13](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html) precisa la frase «un monoide en la categoría de los endofuntores».

*Diagrama: **Las leyes como diagramas.** Arriba, el cuadrado de la asociatividad, de $TTTA$ a $TA$ por dos caminos. Abajo, los dos triángulos de la unidad, que comparten la flecha $\mu$ y van a la identidad de $TA$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-2))

**Ejemplo 10.2** (la mónada Opc). En $\mathbf{Set}$, $\operatorname{Opc}(X)=1+X$: un elemento de $X$ o «nada». La unidad $\eta_X(x)$ es «algo $x$». La multiplicación $\mu_X:1+(1+X)\to 1+X$ junta los dos «nada»: «nada» va a «nada», «algo nada» va a «nada» y «algo (algo $x$)» va a «algo $x$». Sirve para cálculos que pueden fallar: con dos capas de posible fallo, basta saber si hubo alguno.

**Observación 10.3** (La galería). **Los funtores a $\mathbf{Set}$** (entraron en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): $\operatorname{List}X$ son las listas finitas de elementos de $X$; $\mathcal PX$, sus subconjuntos; $\operatorname{Opc}X=1+X$; y $\mathcal DX$, las distribuciones de probabilidad de soporte finito sobre $X$. En este capítulo los cuatro reciben unidad y multiplicación y pasan a ser mónadas.

Fíjate en que la definición pide **más** que un endofuntor: la elección de $\mu$ es un dato, y no cualquier elección cumple las leyes. El laboratorio permite probar la multiplicación correcta y algunos impostores.

> **Laboratorio interactivo: Las leyes de la mónada: elige una mónada y verifica con diagramas la asociatividad y las identidades sobre ejemplos concretos**
>
> Elige la mónada (lista, «opcional», conjunto de partes o distribuciones) y la multiplicación: la correcta o un impostor. El diagrama muestra el cuadrado de asociatividad o los triángulos de unidad y, debajo, el valor de tu ejemplo en cada vértice, por los dos caminos. Las flechas se ponen verdes si los caminos coinciden en ese ejemplo y del color de aviso si no. La lectura prueba además 300 ejemplos al azar; con «Otra semilla» cambian.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-lab-1

*Diagrama: **Los cuatro mundos.** Una mónada en conjuntos (listas), en grupos (abelianizar), en espacios topológicos (añadir un tiempo de ejecución) y en tipos (`Maybe`), con su unidad y su multiplicación.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-3))

En los cuatro mundos hay mónadas y no se parecen tanto como su definición:

- $\mathbf{Set}$: la lista, $\operatorname{Opc}$, las partes y las distribuciones.
- $\mathbf{Grp}$: la **abelianización** (*abelianization*), $TG=G^{ab}=G/[G,G]$, con $\eta_G$ el cociente y $\mu_G:(G^{ab})^{ab}\to G^{ab}$ el isomorfismo evidente (abelianizar dos veces no añade nada). Con $S_3$ de la galería, $TS_3\cong\mathbb Z/2$.
- $\mathbf{Top}$: $TX=X\times[0,\infty)$, un resultado con su tiempo de ejecución; $\eta_X(x)=(x,0)$ y $\mu_X((x,s),t)=(x,s+t)$. Ambas son continuas, y las leyes son $0+t=t$, $t+0=t$ y la asociatividad de la suma.
- $\mathbf{Tip}$: un constructor de tipos con `return` y `join`, como `Maybe` o la lista.

## Cada adjunción da una mónada, con demostración

Recuerda ([cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)): $F\dashv G$, con $F:\mathcal C\to\mathcal D$, es un par de funtores con unidad $\eta:\operatorname{id}_{\mathcal C}\Rightarrow GF$ y counidad (*counit*) $\varepsilon:FG\Rightarrow\operatorname{id}_{\mathcal D}$ que cumplen las **identidades triangulares** (*triangle identities*)

$$
\begin{gathered}\varepsilon_{FA}\circ F\eta_A=\operatorname{id}_{FA},\\ G\varepsilon_D\circ\eta_{GD}=\operatorname{id}_{GD}.\end{gathered}\tag{10.3}
$$

**Teorema 10.4** (toda adjunción da una mónada). Si $F\dashv G$ con unidad $\eta$ y counidad $\varepsilon$, entonces $T=GF$, con unidad $\eta$ y multiplicación $\mu_A=G\varepsilon_{FA}$, es una mónada sobre $\mathcal C$.

La idea: $\mu$ usa la counidad para «cancelar» el par $FG$ que queda en medio de $GFGF$, y cada ley es una identidad triangular o la naturalidad de $\varepsilon$.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-teo-adj).** **$\mu$ es natural.** Sea $f:A\to B$. Por la naturalidad de $\varepsilon$ aplicada a la flecha $Ff:FA\to FB$ de $\mathcal D$, $Ff\circ\varepsilon_{FA}=\varepsilon_{FB}\circ FGFf$. Aplicando $G$, que respeta la composición, $GFf\circ G\varepsilon_{FA}=G\varepsilon_{FB}\circ GFGFf$, es decir, $Tf\circ\mu_A=\mu_B\circ TTf$.

**Unidad izquierda.** $\mu_A\circ\eta_{TA}=G\varepsilon_{FA}\circ\eta_{GFA}$, que es $\operatorname{id}_{GFA}$ por la segunda identidad de [(10.3)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-triang) con $D=FA$.

**Unidad derecha.** $\mu_A\circ T\eta_A=G\varepsilon_{FA}\circ GF\eta_A=G(\varepsilon_{FA}\circ F\eta_A)=G(\operatorname{id}_{FA})=\operatorname{id}_{TA}$, por la primera identidad triangular.

**Asociatividad.** Aplica la naturalidad de $\varepsilon$ a la flecha $h=\varepsilon_{FA}:FGFA\to FA$. El cuadrado dice $h\circ\varepsilon_{FGFA}=\varepsilon_{FA}\circ FGh$, o sea

$$
\varepsilon_{FA}\circ\varepsilon_{FGFA}=\varepsilon_{FA}\circ FG\varepsilon_{FA}.
$$

Aplicando $G$: a la izquierda queda $G\varepsilon_{FA}\circ G\varepsilon_{FGFA}=\mu_A\circ\mu_{TA}$; a la derecha, $G\varepsilon_{FA}\circ GFG\varepsilon_{FA}=\mu_A\circ T\mu_A$. Son [(10.1)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-asoc). $\blacksquare$

∎

*Diagrama: **El cuadrado que da la asociatividad.** La naturalidad de $\varepsilon$ aplicada a la propia flecha $\varepsilon_{FA}$. Al aplicar $G$ a sus cuatro lados sale el cuadrado de la mónada.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-4))

*Diagrama: **De una adjunción a una mónada.** Identifica $F$, $G$, $\eta$ y $\varepsilon$; compón $T=GF$; conserva $\eta$; define $\mu_A=G\varepsilon_{FA}$; y lee qué significa $\mu$ en elementos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-5))

El ejemplo central sale de la galería: $F\dashv U$, grupo libre y olvidadizo, entre $\mathbf{Set}$ y $\mathbf{Grp}$.

**Observación 10.5** (La galería). **El grupo libre** $F(X)$ (entró en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) está formado por las palabras reducidas en las letras de $X$ y sus inversas, y **los grupos pequeños** $\mathbb Z/2,\dots,S_3$ son la otra pieza. La counidad $\varepsilon_G:F(UG)\to G$ **evalúa** una palabra: multiplica sus letras en $G$.

Aquí $T=UF$ manda un conjunto $X$ al conjunto de palabras reducidas, $\eta_X(x)$ es la palabra de una letra y $\mu_X=U\varepsilon_{FX}$ toma una palabra cuyas letras son palabras y la evalúa en $F(X)$: concatena y reduce. Con una sola letra hay $1,2,2,2$ palabras de longitud $0,1,2,3$; con dos, $1,4,12,36,108$ de longitud $0$ a $4$.

> **Laboratorio interactivo: De la adjunción a la mónada: elige libre-olvidadizo en grupos y mira el endofuntor GF y su multiplicación**
>
> Elige una o dos letras. Arma palabras pequeñas con los botones de letras y añádelas, como un solo símbolo o como su inverso, a una palabra de segundo nivel. La lectura muestra el resultado de $\mu$: primero las palabras pegadas y luego cada cancelación. El diagrama resalta la parte que actúa en tu último paso, y una tabla cuenta las palabras reducidas por longitud.
>
> 1. Escribe una palabra de TX con las letras. 2. Úsala como un solo símbolo (o su inverso) de una palabra de TTX.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-lab-2

## Ejemplos matemáticos: la lista, el conjunto de partes, las distribuciones de probabilidad y el ultrafiltro

Las mónadas de la galería se pueden comprobar a mano, sin adjunción. En los cuatro casos hay que dar $T$ en flechas, $\eta$ y $\mu$.

| Mónada | $TX$ | $\eta_X(x)$ | $\mu_X$ |
|---|---|---|---|
| Lista | listas finitas | $[x]$ | concatenar |
| Partes | subconjuntos | $\{x\}$ | unir |
| Distribuciones | $p:X\to[0,1]$ de soporte finito, suma 1 | $\delta_x$ | promediar |
| Ultrafiltro | ultrafiltros sobre $X$ | principal en $x$ | ver abajo |

*Diagrama: **Unidad y multiplicación en tres ejemplos.** El mismo patrón con datos concretos: la lista concatena, las partes unen y las distribuciones promedian con los pesos de fuera.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-6))

### La lista

**Proposición 10.6** (la lista es una mónada). $(\operatorname{List},\eta,\mu)$, con $\eta_X(x)=[x]$ y $\mu_X[l_1,\dots,l_n]=l_1\mathbin{+\!\!+}\cdots\mathbin{+\!\!+}l_n$ (concatenación, con $\mu[\,]=[\,]$), es una mónada sobre $\mathbf{Set}$.

**Demostración · [Proposición 10.6](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-prop-lista).** **Naturalidad:** $\operatorname{List}f$ aplica $f$ letra a letra, así que conserva la concatenación; luego $\operatorname{List}f(\mu L)=\mu(\operatorname{List}\operatorname{List}f\,L)$. La de $\eta$ es $\operatorname{List}f[x]=[f(x)]$. **Unidad:** $\mu[l]=l$, y $\mu(\operatorname{List}\eta\,[x_1,\dots,x_n])=\mu[[x_1],\dots,[x_n]]=[x_1,\dots,x_n]$. **Asociatividad:** $\mu$ convierte concatenaciones en concatenaciones, $\mu(L\mathbin{+\!\!+}M)=\mu L\mathbin{+\!\!+}\mu M$, por la asociatividad de $\mathbin{+\!\!+}$. Entonces, para $[L_1,\dots,L_n]\in\operatorname{List}^3X$,

$$
\mu(\operatorname{List}\mu\,[L_1,\dots,L_n])=\mu L_1\mathbin{+\!\!+}\cdots\mathbin{+\!\!+}\mu L_n=\mu(L_1\mathbin{+\!\!+}\cdots\mathbin{+\!\!+}L_n),
$$

y lo de la derecha es $\mu(\mu_{\operatorname{List}X}[L_1,\dots,L_n])$. $\blacksquare$

∎

Es la mónada de la adjunción **monoide libre ⊣ olvidadizo**: las listas son el monoide libre.

### El conjunto de partes

$\mathcal Pf(S)=f(S)$, $\eta(x)=\{x\}$ y $\mu(\mathcal S)=\bigcup\mathcal S$. Las leyes son identidades de conjuntos: $\bigcup\{S\}=S$; $\bigcup\{\{x\}:x\in S\}=S$; y para una familia de familias, $\bigcup_{\mathcal A\in\mathbb A}\bigcup\mathcal A=\bigcup\bigl(\bigcup\mathbb A\bigr)$, porque $x$ está en cualquiera de los dos lados si existen $\mathcal A\in\mathbb A$ y $S\in\mathcal A$ con $x\in S$. La naturalidad es $f(\bigcup\mathcal S)=\bigcup_{S\in\mathcal S}f(S)$.

### Las distribuciones finitas

Aquí $\eta_X(x)=\delta_x$ (toda la masa en $x$) y, para una distribución $P$ sobre distribuciones,

$$
\mu_X(P)(x)=\sum_{p}P(p)\,p(x).\tag{10.4}
$$

Se sortea una distribución $p$ según $P$ y luego un resultado según $p$.

**Proposición 10.7** (las distribuciones son una mónada). $(\mathcal D,\delta,\mu)$ es una mónada sobre $\mathbf{Set}$.

**Demostración · [Proposición 10.7](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-prop-dist).** $\mu(P)$ es una distribución: es no negativa, su soporte está en la unión de los soportes de las $p$ del soporte de $P$ (finita) y $\sum_x\mu(P)(x)=\sum_pP(p)\sum_xp(x)=1$. **Naturalidad:** $\mathcal Df(\mu P)(y)=\sum_{f(x)=y}\sum_pP(p)p(x)=\sum_pP(p)\,(\mathcal Df\,p)(y)=\sum_qq(y)\sum_{\mathcal Df\,p=q}P(p)$, que es $\mu(\mathcal D\mathcal Df\,P)(y)$; y $\mathcal Df\,\delta_x=\delta_{f(x)}$. **Unidad:** $\mu(\delta_p)=p$, y $\mu(\mathcal D\delta\,p)(x)=\sum_{x'}p(x')\,\delta_{x'}(x)=p(x)$. **Asociatividad:** sea $\Theta\in\mathcal D^3X$. Entonces

$$
\mu(\mu\,\Theta)(x)=\sum_p\Bigl(\sum_Q\Theta(Q)\,Q(p)\Bigr)p(x)=\sum_Q\Theta(Q)\sum_pQ(p)\,p(x),
$$

y la suma interior es $\mu(Q)(x)$. El resultado es $\sum_Q\Theta(Q)\,\mu(Q)(x)=\mu(\mathcal D\mu\,\Theta)(x)$, agrupando las $Q$ con el mismo $\mu(Q)$. Las sumas son finitas, así que el orden se puede cambiar. $\blacksquare$

∎

Ejemplo: mitad de las veces una moneda justa y mitad una cargada con $3/4$ de cara. Entonces $\mu$ da cara con $\tfrac12\cdot\tfrac12+\tfrac12\cdot\tfrac34=5/8$ y sello con $3/8$.

> **Laboratorio interactivo: La mónada de distribuciones: lanza dados en secuencia y mira cómo la multiplicación promedia distribuciones de distribuciones**
>
> Arriba, elige con qué probabilidad sale la moneda justa y cuán cargada está la otra: las dos distribuciones de entrada se promedian en una sola, que es $\mu$. Abajo, elige cuántos dados lanzar (de 1 a 4): cada dado nuevo es un paso de composición y la gráfica muestra la distribución de la suma; «Lanzar 500 veces» compara las frecuencias simuladas, con semilla 2026.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-lab-3

### Práctica (en la terminal): ¿Coincide la suma de tres dados por bind con la convolución?

Vas a escribir la mónada $\mathcal D$ con diccionarios y fracciones exactas, a calcular la suma de tres dados encadenando `bind` (la operación $p\mathbin{\texttt{>>=}}k=\mu(\mathcal Dk\,p)$) y a probar las leyes con 1000 ejemplos al azar. Usa la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado.

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Antes de ejecutar, estima cuántas de las 216 tiradas suman 7.
2. Guarda el programa como `distribuciones.py` y ejecútalo con `python distribuciones.py`.

```
"""La mónada de distribuciones finitas con diccionarios. Uso: python distribuciones.py"""
import random
import sys
from fractions import Fraction

sys.stdout.reconfigure(encoding="utf-8")

def unidad(x):
    """η: toda la probabilidad en x."""
    return {x: Fraction(1)}

def bind(p, k):
    """Sortea x según p y después sortea según k(x). Es μ después de D(k)."""
    q = {}
    for x, px in p.items():
        for y, py in k(x).items():
            q[y] = q.get(y, 0) + px * py
    return q

def mu(P):
    """μ: una distribución de distribuciones, dada como lista de pares (peso, p)."""
    return bind({i: w for i, (w, _) in enumerate(P)}, lambda i: P[i][1])

def convolucion(p, q):
    """Distribución de la suma de dos variables independientes, sin mónada."""
    r = {}
    for a, pa in p.items():
        for b, pb in q.items():
            r[a + b] = r.get(a + b, 0) + pa * pb
    return r

def al_azar(azar):
    """Una distribución al azar sobre algunos números de 0 a 4."""
    xs = azar.sample(range(5), azar.randint(1, 3))
    pesos = [azar.randint(1, 5) for _ in xs]
    return {x: Fraction(w, sum(pesos)) for x, w in zip(xs, pesos)}

def nucleo(azar):
    """Una flecha de Kleisli al azar: a cada número de 0 a 4, una distribución."""
    tabla = [al_azar(azar) for _ in range(5)]
    return tabla.__getitem__

if __name__ == "__main__":
    dado = {cara: Fraction(1, 6) for cara in range(1, 7)}
    tres = bind(dado, lambda a: bind(dado, lambda b: bind(dado, lambda c: unidad(a + b + c))))
    print("suma de tres dados, en partes de 216:")
    print(" ", [int(tres[s] * 216) for s in range(3, 19)])
    print("P(suma = 10) =", tres[10], "=", float(tres[10]))
    print("coincide con la convolución:", tres == convolucion(convolucion(dado, dado), dado))

    justa = {"cara": Fraction(1, 2), "sello": Fraction(1, 2)}
    cargada = {"cara": Fraction(3, 4), "sello": Fraction(1, 4)}
    mezcla = mu([(Fraction(1, 2), justa), (Fraction(1, 2), cargada)])
    print("μ de las dos monedas:", {k: str(v) for k, v in mezcla.items()})

    azar = random.Random(2026)
    fallas = {"izquierda": 0, "derecha": 0, "asociatividad": 0}
    for _ in range(1000):
        p, f, g = al_azar(azar), nucleo(azar), nucleo(azar)
        x = azar.randrange(5)
        fallas["izquierda"] += bind(unidad(x), f) != f(x)
        fallas["derecha"] += bind(p, unidad) != p
        fallas["asociatividad"] += bind(bind(p, f), g) != bind(p, lambda y: bind(f(y), g))
    print("leyes en 1000 ensayos, fallas:", fallas)
```

La salida (con Python 3 en esta máquina) es:

```
suma de tres dados, en partes de 216:
  [1, 3, 6, 10, 15, 21, 25, 27, 27, 25, 21, 15, 10, 6, 3, 1]
P(suma = 10) = 1/8 = 0.125
coincide con la convolución: True
μ de las dos monedas: {'cara': '5/8', 'sello': '3/8'}
leyes en 1000 ensayos, fallas: {'izquierda': 0, 'derecha': 0, 'asociatividad': 0}
```

**Qué observar:** las leyes no fallan en ningún ensayo (con `Fraction` no hay redondeos) y el resultado coincide con la convolución: encadenar `bind` es convolucionar cuando cada paso no depende del resultado anterior. `bind` permite más, porque `k(x)` puede depender de `x`. La suma 7 aparece en 15 de 216 tiradas, y la 10, en 27 ($0{,}125$).

### El ultrafiltro

Un **ultrafiltro** (*ultrafilter*) sobre $X$ es una familia $\mathcal U$ de subconjuntos que no contiene $\varnothing$, es cerrada bajo intersecciones finitas y superconjuntos, y para cada $A\subseteq X$ contiene a $A$ o a su complemento. Se lee como «una noción coherente de *casi todo*». Sea $\beta X$ el conjunto de ultrafiltros. Con $\beta f(\mathcal U)=\{B:f^{-1}(B)\in\mathcal U\}$, $\eta(x)=\{A:x\in A\}$ (el **principal** en $x$) y

$$
\begin{gathered}\mu(\mathbb U)=\{A\subseteq X:\ \hat A\in\mathbb U\},\\ \hat A=\{\mathcal U\in\beta X:A\in\mathcal U\},\end{gathered}
$$

se obtiene la **mónada de ultrafiltros** (*ultrafilter monad*); como $\beta$ admite una única estructura de mónada ([Leinster](https://arxiv.org/abs/1209.3606), corolario 1.8, debido a Börger) y estas $\eta$ y $\mu$ son naturales, cumplen las leyes. Si $X$ es finito, todo ultrafiltro es principal y $\beta X\cong X$: lo interesante aparece en conjuntos infinitos, donde los no principales existen solo gracias a una forma del [axioma de elección](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html).

## La categoría de Kleisli: componer flechas con efectos

Una función $f:A\to TB$ devuelve algo envuelto: varias respuestas, una distribución, un posible fallo. No se puede componer directamente con $g:B\to TC$, porque $f$ entrega un $TB$ y $g$ espera un $B$. La mónada lo resuelve: aplica $g$ dentro y aplana.

**Definición 10.8** (categoría de Kleisli). La **categoría de Kleisli** (*Kleisli category*) $\mathcal C_T$ tiene los mismos objetos que $\mathcal C$. Una flecha $f:A\rightsquigarrow B$ de $\mathcal C_T$ es una flecha $f:A\to TB$ de $\mathcal C$. La identidad de $A$ es $\eta_A$ y la composición de $f:A\rightsquigarrow B$ con $g:B\rightsquigarrow C$ es

$$
g\circ_Tf=\mu_C\circ Tg\circ f.\tag{10.5}
$$

*Diagrama: **La composición de Kleisli en tres pasos.** $f$ produce un resultado envuelto en $TB$, $Tg$ aplica $g$ dentro de la envoltura y $\mu_C$ quita la capa sobrante.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-7))

**Teorema 10.9** (Kleisli es una categoría). $\mathcal C_T$, con esa composición e identidades, es una categoría.

**Demostración · [Teorema 10.9](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-teo-kleisli).** Sean $f:A\to TB$, $g:B\to TC$, $k:C\to TD$. **Identidad derecha:** $f\circ_T\eta_A=\mu_B\circ Tf\circ\eta_A=\mu_B\circ\eta_{TB}\circ f=f$, usando la naturalidad de $\eta$ ($Tf\circ\eta_A=\eta_{TB}\circ f$) y la unidad. **Identidad izquierda:** $\eta_B\circ_Tf=\mu_B\circ T\eta_B\circ f=f$. **Asociatividad:**

$$
\begin{aligned}
k\circ_T(g\circ_Tf)&=\mu\circ Tk\circ\mu\circ Tg\circ f\\
&=\mu\circ\mu\circ TTk\circ Tg\circ f\\
&=\mu\circ T\mu\circ TTk\circ Tg\circ f\\
&=\mu\circ T(\mu\circ Tk\circ g)\circ f\\
&=(k\circ_Tg)\circ_Tf.
\end{aligned}
$$

Los pasos usan, en orden, que $\mu$ es natural, la asociatividad y que $T$ es funtor (los subíndices de $\mu$ se omiten). $\blacksquare$

∎

Observa que cada paso usa una sola cosa: una ley de la mónada, la naturalidad o que $T$ es funtor. Lo contrario también vale, con $\eta$ y $\mu$ naturales: si la composición [(10.5)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-kleisli) define una categoría, las leyes de la mónada se cumplen (ejercicio 9).

Las categorías de Kleisli de la galería son categorías conocidas: $\mathbf{Set}_{\mathcal P}$ es $\mathbf{Rel}$, la de las relaciones del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) (una función $A\to\mathcal PB$ es una relación, y $\circ_{\mathcal P}$ es su composición); $\mathbf{Set}_{\operatorname{Opc}}$ son las funciones parciales; y $\mathbf{Set}_{\mathcal D}$ son los núcleos de Markov (*Markov kernels*), que entre conjuntos finitos son matrices estocásticas.

> **Laboratorio interactivo: Composición de Kleisli: encadena funciones que devuelven listas o distribuciones y mira el resultado aplanado**
>
> Elige la mónada, tres funciones $f$, $g$ y $k$ y un número de entrada. El árbol muestra cada nivel antes de aplanar y la lectura da $k\circ_T g\circ_T f$ agrupando de las dos maneras. Al cargar usa listas, con $f=g=k(x)=[x,x+1]$; con dos pasos desde 1 salen $[1,2,2,3]$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-lab-4

En programación, $\circ_T$ es la composición `>=>` de Haskell (módulo `Control.Monad`), y $x\mathbin{\texttt{>>=}}f$ es $\mu(Tf\,x)$. `SelectMany` de LINQ (*Language-Integrated Query*, las consultas integradas en C#), `flatMap` de Scala y de JavaScript y `and_then` de `Option` en Rust son la misma operación; el operador `?` de Rust la escribe en línea recta. Las promesas de JavaScript no son del todo una mónada, porque `then` aplana siempre: no se puede tener una promesa de una promesa. Cómo se usan las mónadas al programar está en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html). La programación probabilística usa la mónada $\mathcal D$ (o la de Giry, sobre espacios medibles) como su `bind`. La biblioteca mathlib de Lean define `CategoryTheory.Monad`, `CategoryTheory.Adjunction.toMonad` y `CategoryTheory.Kleisli`.

## Álgebras de Eilenberg-Moore: los monoides como álgebras de la mónada lista

Kleisli mira las flechas que **producen** envolturas. Ahora al revés: ¿qué objetos saben **deshacerlas**?

**Definición 10.10** (álgebra de una mónada). Una **$T$-álgebra** o **álgebra de Eilenberg-Moore** (*Eilenberg-Moore algebra*) es un par $(A,h)$ con $h:TA\to A$ (la **estructura**) tal que

$$
h\circ\eta_A=\operatorname{id}_A,\qquad h\circ\mu_A=h\circ Th.\tag{10.6}
$$

Un **morfismo de álgebras** $f:(A,h)\to(B,k)$ es una flecha $f:A\to B$ con $f\circ h=k\circ Tf$. Con ellos se forma la categoría $\mathcal C^T$.

La primera ecuación dice que evaluar una envoltura trivial devuelve el contenido; la segunda, que da igual aplanar primero y evaluar, o evaluar cada caja y luego evaluar el resultado. Que $\mathcal C^T$ es una categoría es inmediato: si $f$ y $g$ son morfismos, $g\circ f\circ h=g\circ k\circ Tf=l\circ Tg\circ Tf=l\circ T(g\circ f)$.

*Diagrama: **Los dos diagramas de un álgebra.** El triángulo dice $h\circ\eta=\operatorname{id}$ y el cuadrado, $h\circ\mu=h\circ Th$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-8))

**Observación 10.11** (La galería). **Los monoides de 3 elementos** $\{1,a,b\}$ (entraron en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): de las 81 tablas con neutro $1$ fijo, 11 son asociativas, 7 salvo isomorfismo. El laboratorio arranca en $\mathbb Z/3$: $aa=b$, $ab=ba=1$, $bb=a$.

> **Laboratorio interactivo: Un monoide como álgebra: elige una operación sobre listas y mira si cumple los diagramas de álgebra de la mónada lista**
>
> Elige una función $h$ de las listas sobre $\{1,a,b\}$ en $\{1,a,b\}$: «plegar» con la tabla que tú edites (empezando por el valor de la lista vacía) u otras reglas, como tomar el último elemento. Antes de pulsar «Comprobar», decide si $h$ es un álgebra. La lectura prueba los dos diagramas en todas las listas cortas y muestra el primer contraejemplo. Cada tabla que edites es un intento más.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-lab-5

**Teorema 10.12** (las álgebras de la lista son los monoides). La categoría $\mathbf{Set}^{\operatorname{List}}$ es isomorfa a la categoría $\mathbf{Mon}$ de monoides y homomorfismos.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-teo-monoides).** **De un monoide a un álgebra.** Sea $(M,\cdot,e)$ y $h[x_1,\dots,x_n]=x_1\cdots x_n$, con $h[\,]=e$. Entonces $h[x]=x$. Además $h(l\mathbin{+\!\!+}m)=h(l)\cdot h(m)$, por inducción en la longitud de $l$ usando asociatividad y neutro. Luego $h(\mu[l_1,\dots,l_n])=h(l_1)\cdots h(l_n)=h(\operatorname{List}h[l_1,\dots,l_n])$.

**De un álgebra a un monoide.** Sea $(A,h)$. Define $e=h[\,]$ y $x\cdot y=h[x,y]$. Por [(10.6)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-alg), $h[x]=x$. **Neutro:** $e\cdot x=h[h[\,],h[x]]=h(\operatorname{List}h\,[[\,],[x]])=h(\mu[[\,],[x]])=h[x]=x$; del otro lado es igual. **Asociatividad:** $(x\cdot y)\cdot z=h[h[x,y],h[z]]=h(\mu[[x,y],[z]])=h[x,y,z]$, y $x\cdot(y\cdot z)=h[h[x],h[y,z]]=h(\mu[[x],[y,z]])=h[x,y,z]$. **La estructura es el producto:** por inducción, $h(x:l)=h(\mu[[x],l])=h[h[x],h(l)]=x\cdot h(l)$, con $h[\,]=e$. Al revés, si se parte de un monoide, $h[\,]=e$ y $h[x,y]=xy$, así que se recupera el mismo monoide: las dos construcciones son inversas.

**Morfismos.** Si $f$ es homomorfismo, $f(x_1\cdots x_n)=f(x_1)\cdots f(x_n)$, que es $f\circ h=k\circ\operatorname{List}f$. Si $f$ es morfismo de álgebras, aplicando esa igualdad a $[\,]$ da $f(e)=e'$, y a $[x,y]$ da $f(x\cdot y)=f(x)\cdot f(y)$. $\blacksquare$

∎

Los grupos salen igual, con la mónada $T=UF$ de las palabras del grupo libre.

**Proposición 10.13** (las álgebras de la mónada de palabras son los grupos). Si $(X,h)$ es un álgebra de $T=UF$, entonces $X$ es un grupo con $x\cdot y=h([x][y])$ y $h$ evalúa cada palabra en él. Recíprocamente, todo grupo da un álgebra, $h=U\varepsilon_G$. Los morfismos de álgebras son los homomorfismos.

**Demostración · [Proposición 10.13](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-prop-grupos).** $[x]$ es la palabra de una letra, así que $h[x]=x$. Sean $u,v$ palabras y considera la palabra de dos letras $[u][v]$, cuyas «letras» son las palabras $u$ y $v$. Entonces $\mu([u][v])=u*v$ (concatenar y reducir) y $Th([u][v])=[h(u)][h(v)]$. La segunda ley de [(10.6)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-alg) da $h(u*v)=h(u)\cdot h(v)$. Como $*$ es asociativa, $(x\cdot y)\cdot z=h([x][y][z])=x\cdot(y\cdot z)$. Con $e=h(\varnothing)$: $e\cdot x=h(\varnothing*[x])=x$ y $x\cdot e=x$. Y $x\cdot h([x]^{-1})=h([x]*[x]^{-1})=h(\varnothing)=e$, igual al otro lado. Así $X$ es un grupo y $h(u*v)=h(u)h(v)$ con $h[x]=x$: $h$ es la evaluación. Para un grupo $G$, $\varepsilon_G$ es un homomorfismo $F(UG)\to G$, así que cumple las dos leyes por las identidades triangulares y la naturalidad de $\varepsilon$. Los morfismos: $f\circ h=k\circ Tf$ sobre $[x][y]$ da $f(xy)=f(x)f(y)$; y todo homomorfismo conmuta con la evaluación. Por último, de $h=U\varepsilon_G$ se recupera $G$, porque $h([x][y])=xy$. $\blacksquare$

∎

Para otras mónadas, las álgebras de $\operatorname{Opc}$ son los conjuntos con un punto marcado (ejercicio 4); las de $\mathcal P$, los retículos completos por supremos, con $h=\sup$; las de $\mathcal D$, los conjuntos convexos abstractos, donde $h$ calcula la media ponderada.

## Toda mónada viene de una adjunción: Kleisli y Eilenberg-Moore como los extremos

El [Teorema 10.4](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-teo-adj) tiene un recíproco: cada mónada sale de alguna adjunción, y hay dos construcciones canónicas.

**Teorema 10.14** (adjunción de Eilenberg-Moore). Sean $F^TA=(TA,\mu_A)$, $F^Tf=Tf$, y $U^T(A,h)=A$. Entonces $F^T\dashv U^T$ y la mónada que genera es $(T,\eta,\mu)$.

**Demostración · [Teorema 10.14](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-teo-em).** $(TA,\mu_A)$ es un álgebra: $\mu_A\circ\eta_{TA}=\operatorname{id}$ y $\mu_A\circ\mu_{TA}=\mu_A\circ T\mu_A$ son las leyes de la mónada. $Tf$ es morfismo por la naturalidad de $\mu$. Para la adjunción hay que dar una biyección natural $\mathcal C^T(F^TA,(B,k))\cong\mathcal C(A,B)$. A un morfismo $\varphi:TA\to B$ asígnale $\varphi\circ\eta_A$; a $g:A\to B$, la flecha $k\circ Tg$. Esta es morfismo: $k\circ Tg\circ\mu_A=k\circ\mu_B\circ TTg=k\circ Tk\circ TTg=k\circ T(k\circ Tg)$. Son inversas: $k\circ Tg\circ\eta_A=k\circ\eta_B\circ g=g$, y para un morfismo $\varphi$, $k\circ T(\varphi\circ\eta_A)=\varphi\circ\mu_A\circ T\eta_A=\varphi$. La naturalidad en $A$ y en el álgebra se ve porque ambas asignaciones son composiciones. La unidad es $\eta_A$ (la imagen de $\operatorname{id}_{F^TA}$), $U^TF^T=T$ y la counidad en $F^TA$ es $\mu_A$, así que $U^T\varepsilon_{F^TA}=\mu_A$. $\blacksquare$

∎

**Teorema 10.15** (adjunción de Kleisli). Sean $F_TA=A$, $F_Tf=\eta_B\circ f$, $G_TB=TB$ y $G_Tg=\mu_C\circ Tg$ (para $g:B\to TC$). Entonces $F_T\dashv G_T$ y su mónada es $(T,\eta,\mu)$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-teo-kl-adj).** $F_T$ es funtor: $F_T\operatorname{id}=\eta$, y $F_Tg\circ_TF_Tf=\mu\circ T(\eta\circ g)\circ\eta\circ f=\mu\circ T\eta\circ Tg\circ\eta\circ f=Tg\circ\eta\circ f=\eta\circ g\circ f=F_T(g\circ f)$. $G_T$ es funtor: $G_T\eta_B=\mu_B\circ T\eta_B=\operatorname{id}$, y $G_T(k\circ_Tg)=\mu\circ T(\mu\circ Tk\circ g)=\mu\circ T\mu\circ TTk\circ Tg=\mu\circ\mu\circ TTk\circ Tg=\mu\circ Tk\circ\mu\circ Tg=G_Tk\circ G_Tg$. La adjunción es casi gratis: $\mathcal C_T(F_TA,B)=\mathcal C(A,TB)=\mathcal C(A,G_TB)$, y la biyección, que es la identidad, es natural por la naturalidad de $\eta$. Luego $G_TF_TA=TA$, $G_TF_Tf=\mu\circ T(\eta\circ f)=Tf$ y la multiplicación es $\mu$. $\blacksquare$

∎

Entre todas las adjunciones $F:\mathcal C\rightleftarrows\mathcal D:G$ que dan la mónada $T$, hay funtores $L:\mathcal C_T\to\mathcal D$ y $K:\mathcal D\to\mathcal C^T$ que respetan $F$ y $G$, y son únicos: Kleisli es la **inicial** y Eilenberg-Moore la **terminal**. El **funtor de comparación** (*comparison functor*) es $Kd=(Gd,G\varepsilon_d)$: $(Gd,G\varepsilon_d)$ es un álgebra por la identidad triangular y la naturalidad de $\varepsilon$, y $Kg=Gg$ es morfismo por la naturalidad de $\varepsilon$; además $U^TK=G$ y $KF=F^T$. $L$ manda $A$ a $FA$ y $g:A\to TB=GFB$ a su traspuesta $\varepsilon_{FB}\circ Fg$. La unicidad está en la referencia de Riehl.

*Diagrama: **Los dos extremos.** $\mathcal C_T$ a la izquierda, cualquier $\mathcal D$ con adjunción en medio y $\mathcal C^T$ a la derecha, todos sobre $\mathcal C$. Las flechas discontinuas $L$ y $K$ son las únicas que respetan los funtores.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-9))

El funtor $K_T:\mathcal C_T\to\mathcal C^T$ que se obtiene con $\mathcal D=\mathcal C_T$ manda $A$ a $(TA,\mu_A)$ y $g:A\to TB$ a $\mu_B\circ Tg$. Por la biyección del [Teorema 10.14](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#cat10-teo-em), es **fiel y pleno**: $\mathcal C_T$ es la categoría de las álgebras **libres**. Para la lista, los morfismos entre monoides libres son lo mismo que funciones de las letras en listas.

## Categorías monádicas sobre Set: grupos, anillos y espacios compactos de Hausdorff

**Definición 10.16** (funtor monádico). Un funtor $G:\mathcal D\to\mathcal C$ con adjunto izquierdo es **monádico** (*monadic*) si el funtor de comparación $K:\mathcal D\to\mathcal C^T$ es una equivalencia ([cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)).

Una categoría monádica sobre $\mathbf{Set}$ es, en el fondo, «conjuntos con operaciones sujetas a ecuaciones» (con operaciones quizá infinitarias): todo lo que la estructura es, se sabe evaluando expresiones.

| Categoría sobre $\mathbf{Set}$ | $T X$ | ¿Monádica? |
|---|---|---|
| Monoides | listas | sí (probado arriba) |
| Grupos | palabras reducidas | sí (probado arriba) |
| Anillos | polinomios no conmutativos con coeficientes enteros | sí |
| Compactos de Hausdorff | ultrafiltros | sí (Manes) |
| Espacios topológicos | $X$ | no |
| Cuerpos | no hay cuerpo libre | no |

Que los anillos son monádicos está en el corolario 5.5.3 del libro de [Riehl](https://emilyriehl.github.io/files/context.pdf), junto con monoides y grupos. El teorema de **Manes** dice que las álgebras de la mónada de ultrafiltros son los espacios **compactos de Hausdorff** ([compacidad](https://aaramirez.github.io/mate-topologia/08-compacidad.html)): la estructura $h:\beta X\to X$ manda cada ultrafiltro a su límite. Que sea única es la condición de Hausdorff y que exista, la compacidad. La demostración está en [Goubault-Larrecq](https://topology.lmf.cnrs.fr/?p=5575), que deja un paso sobre los morfismos; el corolario 5.5.6 de Riehl prueba que estos espacios son monádicos. Es sorprendente: una categoría de topología resulta ser algebraica.

$\mathbf{Top}$ no lo es. El adjunto izquierdo de $U:\mathbf{Top}\to\mathbf{Set}$ da la topología discreta, así que $T=UF=\operatorname{id}$, sus álgebras son solo los conjuntos y $K=U$ olvida la topología: no es equivalencia, porque no es pleno (hay funciones entre los conjuntos que no son continuas). El criterio general es el teorema de monadicidad de **Beck** (*Beck's monadicity theorem*): $G$ es monádico si y solo si tiene adjunto izquierdo, refleja isomorfismos y $\mathcal D$ tiene, y $G$ conserva, ciertos **coecualizadores** (*coequalizers*), los de pares **$G$-escindidos** (*$G$-split*). Se enuncia con la referencia de nLab.

En $\mathbf{Top}$ falla la segunda condición. Toma $X=\{0,1\}$ y la identidad $f$ del espacio discreto en el indiscreto: es continua y $Uf$ es un isomorfismo, pero $f$ no lo es, porque $\{0\}$ es abierto en el discreto y no en el indiscreto y la inversa no es continua. Así $U$ no refleja isomorfismos. En cambio, $U^T$ siempre los refleja (ejercicio 8).

*Diagrama: **¿Es monádico?** Si falta el adjunto izquierdo, no. Si $G$ no refleja isomorfismos, tampoco. Si quedan las dos condiciones, falta la de los coecualizadores de Beck.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#10-diagrama-10))

> **En la práctica.** La idea «una mónada describe una sintaxis y sus álgebras sus interpretaciones» es la base de muchas bibliotecas. En Haskell, `Monad` está en la biblioteca base; en Scala, Cats define `Monad` con `pure` y `flatMap`; en JavaScript, `Array.prototype.flatMap` aplana un nivel. En los tres casos las leyes no las comprueba el compilador: las comprueban pruebas, como las del capítulo.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Para $\operatorname{Opc}$, escribe todos los elementos de $\operatorname{Opc}(\operatorname{Opc}(\{p\}))$ y su imagen por $\mu$.

**Pista.** Hay tres.

**Solución.** «nada» $\mapsto$ «nada»; «algo nada» $\mapsto$ «nada»; «algo (algo $p$)» $\mapsto$ «algo $p$».

**Ejercicio 10.2** ★☆☆. Con $k(x)=[x,x+1]$, calcula $k\circ_{\operatorname{List}}k\circ_{\operatorname{List}}k$ en $1$.

**Pista.** Aplica $k$ a cada elemento de $[1,2,2,3]$ y concatena.

**Solución.** $[1,2,2,3,2,3,3,4]$.

**Ejercicio 10.3** ★☆☆. Se sortea: con probabilidad $1/3$, una moneda justa; con $2/3$, la cargada con $3/4$ de cara. ¿Qué probabilidad de cara da $\mu$?

**Pista.** Usa [(10.4)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-mu-dist).

**Solución.** $\tfrac13\cdot\tfrac12+\tfrac23\cdot\tfrac34=\tfrac16+\tfrac12=\tfrac23$.

**Ejercicio 10.4** ★★☆. Demuestra que las álgebras de $\operatorname{Opc}$ son los conjuntos con un punto marcado.

**Pista.** $h(\text{algo }x)$ queda forzado. ¿Qué queda libre?

**Solución.** La primera ley da $h(\text{algo }x)=x$, así que solo queda elegir $a_0=h(\text{nada})$. La segunda ley en «nada» y en «algo nada»: $\mu$ las manda a «nada», que $h$ lleva a $a_0$; $Th$ manda «nada» a «nada» y «algo nada» a «algo $a_0$», que $h$ lleva a $a_0$. En «algo (algo $x$)» ambos lados dan $x$. Así toda elección de $a_0$ es un álgebra. Los morfismos son las funciones que conservan el punto.

**Ejercicio 10.5** ★★☆. Un orden parcial es una categoría ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)). Demuestra que una mónada sobre él es un **operador de clausura**: $c$ monótono con $x\le c(x)$ y $c(c(x))=c(x)$.

**Pista.** En una categoría delgada, los diagramas conmutan solos.

**Solución.** $T=c$ es funtor, o sea, monótono. $\eta$ es $x\le c(x)$ y $\mu$ es $c(c(x))\le c(x)$. Con $c$ monótono aplicado a $x\le c(x)$ sale $c(x)\le c(c(x))$, luego $c(c(x))=c(x)$. Las leyes son automáticas porque hay a lo más una flecha entre dos objetos. Es el caso de las conexiones de Galois del [cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html).

**Ejercicio 10.6** ★★☆. Con la multiplicación impostora $\mu'[l_1,\dots,l_n]=l_n\mathbin{+\!\!+}\cdots\mathbin{+\!\!+}l_1$, ¿qué ley falla y en qué ejemplo?

**Pista.** Prueba los dos triángulos con $[1,2]$.

**Solución.** $\mu'(\eta[1,2])=[1,2]$, bien. Pero $\mu'(\operatorname{List}\eta\,[1,2])=\mu'[[1],[2]]=[2,1]$: falla la unidad derecha. También falla la asociatividad: en $[[[a],[b]],[[c]]]$, $\mu'\circ T\mu'$ da $[c,b,a]$ y $\mu'\circ\mu'T$ da $[b,a,c]$.

**Ejercicio 10.7** ★★☆. En $\operatorname{Div}(12)$, $h(S)=\operatorname{mcm}S$ (con $h(\varnothing)=1$) da un álgebra de $\mathcal P$ sobre los divisores. Comprueba la segunda ley en $\{\{4,6\},\{2\}\}$.

**Pista.** Calcula los dos caminos.

**Solución.** $\mu$ da $\{2,4,6\}$, con mcm $12$. $Th$ da $\{12,2\}$, con mcm $12$.

**Ejercicio 10.8** ★★★. Demuestra que $U^T:\mathcal C^T\to\mathcal C$ refleja isomorfismos.

**Pista.** Si $f$ es un morfismo de álgebras y es iso en $\mathcal C$, comprueba que $f^{-1}$ es morfismo.

**Solución.** De $f\circ h=k\circ Tf$, componiendo con $f^{-1}$ por la izquierda y con $Tf^{-1}=(Tf)^{-1}$ por la derecha: $h\circ Tf^{-1}=f^{-1}\circ k$. Luego $f^{-1}$ es morfismo y $f$ es iso en $\mathcal C^T$.

**Ejercicio 10.9** ★★★. Sean $T$, $\eta$, $\mu$ con $\eta,\mu$ naturales y tales que [(10.5)](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html#eq:cat10-kleisli) e $\eta$ forman una categoría. Deduce las leyes de la mónada.

**Pista.** Elige flechas de Kleisli que sean identidades de $\mathcal C$: $\operatorname{id}_{TA}:TA\rightsquigarrow A$.

**Solución.** Sea $e_A=\operatorname{id}_{TA}:TA\rightsquigarrow A$. Entonces $\eta_A\circ_Te_A=\mu_A\circ T\eta_A$, que por la identidad izquierda es $\operatorname{id}_{TA}$; y $e_A\circ_T\eta_{TA}=\mu_A\circ\eta_{TA}=\operatorname{id}_{TA}$ por la identidad derecha. Para la asociatividad, compara $e_A\circ_T(e_{TA}\circ_T\operatorname{id}_{TTTA})$ con $(e_A\circ_Te_{TA})\circ_T\operatorname{id}_{TTTA}$: el primero es $\mu_A\circ\mu_{TA}$ y el segundo, $\mu_A\circ T\mu_A$.

## Con la IA

### Prompt para la IA: Ponme a prueba con mónadas

```
Dame un endofuntor conocido con una unidad y una multiplicación propuestas, a veces correctas y a veces no. Yo diré si es mónada y, si no, qué ley falla con un contraejemplo. Corrige mi respuesta sin adelantar la tuya.
```

### Prompt para la IA: Revisa mi demostración de las álgebras

```
Voy a demostrar con mis palabras que las álgebras de la mónada lista son los monoides. Revisa que construya las dos asignaciones, que pruebe que son inversas y que trate los morfismos. Señala el primer hueco sin completarlo.
```

## La idea clave

Una mónada $(T,\eta,\mu)$ es un endofuntor con una forma de envolver y una forma de aplanar; toda adjunción da una, y toda mónada sale de una adjunción. Kleisli compone las funciones que producen envolturas y Eilenberg-Moore reúne los objetos que saben evaluarlas. **Una mónada es una forma de componer cosas que traen algo más: lo que sobra se aplana con la multiplicación.**

## Pruébate

### Pruébate

- **¿Qué datos forman una mónada?**
  Respuesta: Un endofuntor $T$ y transformaciones naturales $\eta:\operatorname{id}\Rightarrow T$ y $\mu:TT\Rightarrow T$ con asociatividad y unidades.
- **¿Cuál es $\mu$ para la mónada de una adjunción $F\dashv G$?**
  Respuesta: $\mu_A=G\varepsilon_{FA}$.
- **¿Qué es la composición de Kleisli?**
  Respuesta: $g\circ_Tf=\mu_C\circ Tg\circ f$.
- **¿Qué es un álgebra de la mónada lista?**
  Respuesta: Un monoide: $h$ multiplica todos los elementos.
- **¿Por qué $\mathbf{Top}$ no es monádica sobre $\mathbf{Set}$?**
  Respuesta: La mónada del olvido y la topología discreta es la identidad, y sus álgebras son los conjuntos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las coálgebras de la comónada $FG$ de una adjunción y cuándo recuperan la categoría de partida?
   Pista: busca «comonadic functor descent».
2. ¿Cómo se combinan dos mónadas y cuándo no se puede?
   Pista: busca «distributive laws of monads Beck».
3. ¿Cómo se define con integrales la multiplicación de la mónada de Giry y qué medibilidad hace falta?
   Pista: busca «Giry monad probability».
4. ¿Qué dice la teoría de Lawvere sobre las mónadas finitarias?
   Pista: busca «Lawvere theory finitary monad».
5. ¿Cómo entraron las mónadas en la semántica de los programas?
   Pista: busca «Moggi notions of computation and monads».

## Para saber más

### Para saber más

- [Monad en nLab](https://ncatlab.org/nlab/show/monad) · la definición y sus variantes, en inglés
- [Ultrafilter monad en nLab](https://ncatlab.org/nlab/show/ultrafilter+monad) · la mónada de ultrafiltros y el teorema de Manes, en inglés
- [Codensity and the ultrafilter monad](https://arxiv.org/abs/1209.3606) · Leinster: por qué los ultrafiltros forman una mónada, en inglés
- [Ultrafilters and Manes' theorem](https://topology.lmf.cnrs.fr/?p=5575) · Jean Goubault-Larrecq: la demostración del teorema de Manes, en inglés
- [Monadicity theorem en nLab](https://ncatlab.org/nlab/show/monadicity+theorem) · el teorema de Beck, en inglés
- [Category Theory in Context](https://emilyriehl.github.io/files/context.pdf) · el libro de Emily Riehl, gratis; el capítulo 5 trata mónadas y álgebras, en inglés
- [Basic Category Theory](https://arxiv.org/abs/1612.09375) · Tom Leinster, para repasar adjunciones, en inglés
- [Adjoint functors and triples](https://doi.org/10.1215/ijm/1256068141) · el artículo de Eilenberg y Moore de 1965, en inglés
- [Monads in mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monad/Basic.html) · la definición formalizada en Lean
- [Control.Monad](https://hackage.haskell.org/package/base/docs/Control-Monad.html) · join, >=> y las leyes en Haskell
- [Monad en Cats](https://typelevel.org/cats/typeclasses/monad.html) · la versión en Scala, en inglés
- [Monads: programmer's definition](https://bartoszmilewski.com/2016/11/21/monads-programmers-definition/) · Bartosz Milewski, en inglés
