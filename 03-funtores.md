---
titulo: "Funtores: flechas entre categorías"
curso: "Teoría de categorías"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funtores: flechas entre categorías

*Un diccionario no traduce solo palabras: si la traducción es buena, también conserva cómo se arman las frases. Un funtor hace eso entre categorías: manda objetos a objetos y flechas a flechas sin romper la composición ni las identidades. Con él aparecen las construcciones que repites sin saberlo (olvidar la estructura, fabricar el objeto libre, tomar preimágenes, preguntar qué flechas salen de un objeto) y se puede decir con precisión qué conserva y qué pierde cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) una categoría es una colección (una clase) de objetos con flechas que se componen. En el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) se vieron propiedades dichas solo con flechas: monomorfismos, epimorfismos, isomorfismos. Falta la pregunta siguiente, la que define este curso: **si una categoría es una estructura, ¿cuáles son las flechas entre categorías?** La respuesta es el **funtor** (*functor*), y casi toda construcción que has hecho en álgebra, topología o programación es uno.

## La definición: objetos a objetos, flechas a flechas, respetando composición e identidad

> **Imagínalo así.** Un plano de metro traduce la ciudad: cada estación va a un punto del dibujo y cada tramo de vía va a una línea. No importa que las distancias se deformen; sí importa que ir de una estación a otra y luego a una tercera corresponda en el plano a seguir las dos líneas una tras otra, y que «quedarse quieto» siga siendo quedarse quieto. Un funtor es una traducción así entre mundos de flechas: puede olvidar detalles y puede juntar cosas distintas, pero no puede romper los recorridos.

**Definición 3.1** (funtor). Sean $\mathcal C$ y $\mathcal D$ categorías. Un **funtor** (*functor*) $F:\mathcal C\to\mathcal D$ asigna a cada objeto $A$ de $\mathcal C$ un objeto $FA$ de $\mathcal D$, y a cada flecha $f:A\to B$ una flecha $Ff:FA\to FB$, de modo que

$$
\begin{gathered}F(\operatorname{id}_A)=\operatorname{id}_{FA},\\ F(g\circ f)=Fg\circ Ff\end{gathered}\tag{3.1}
$$

para todo objeto $A$ y todo par componible $f:A\to B$, $g:B\to C$. También se le llama funtor **covariante** (*covariant*). Un funtor $\mathcal C\to\mathcal C$ es un **endofuntor** (*endofunctor*).

Fíjate en que $F$ hace dos cosas a la vez, y que la segunda está atada a la primera: $Ff$ tiene que salir de $F(\operatorname{dom}f)$ y llegar a $F(\operatorname{cod}f)$. Las leyes [(3.1)](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#eq:cat03-leyes) dicen que **todo diagrama conmutativo de $\mathcal C$ se traduce en un diagrama conmutativo de $\mathcal D$**: si $g\circ f=h$, entonces $Fg\circ Ff=Fh$.

*Diagrama: **El funtor traslada el triángulo completo.** Arriba, el triángulo $\mathcal T$ con $f$, $g$ y $h=g\circ f$. Abajo, su imagen en otra categoría, con las flechas $Ff$, $Fg$ y $Fh$. Las flechas punteadas indican qué va a dónde. La ley de composición es la que obliga a que $Fh$ sea $Fg\circ Ff$ y no cualquier flecha de $FA$ a $FC$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-1))

**Observación 3.2** (La galería). **El triángulo $\mathcal T$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): objetos $A,B,C$, flechas $f:A\to B$, $g:B\to C$ y $h=g\circ f$, seis flechas con las identidades. Un funtor $\mathcal T\to\mathcal D$ es exactamente un par de flechas componibles de $\mathcal D$: elegidas $Ff$ y $Fg$, las identidades y $Fh=Fg\circ Ff$ quedan forzadas. El laboratorio empieza aquí.

**Observación 3.3** (La galería). **$\operatorname{Div}(12)$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): los divisores $1,2,3,4,6,12$, con una flecha $a\to b$ cuando $a$ divide a $b$; son 18 flechas con las identidades.

> **Laboratorio interactivo: Arma un funtor: manda cada objeto y cada flecha de una categoría a otra y comprueba si se respeta la composición**
>
> Arrastra un objeto del triángulo (arriba) sobre un objeto de la categoría de destino (abajo), o toca primero uno y luego el otro. Para una flecha, toca la flecha de arriba y luego la de abajo (para mandarla a una identidad, toca el objeto); las listas de abajo hacen lo mismo con el teclado. Las identidades van solas a identidades, porque la ley lo exige. La lectura dice si los extremos están bien y si $F(g\circ f)=Fg\circ Ff$, con las dos flechas calculadas. Al cargar, el origen es $\mathcal T$ y el destino $\operatorname{Div}(12)$, con los 18 pares $a\mid b$ como flechas. La lectura cuenta cuántos funtores hay del origen al destino.
>
> Arrastra un objeto de arriba sobre uno de abajo, o toca uno y luego el otro. Para una flecha: toca la de arriba y después la de abajo (o un objeto, para mandarla a su identidad).
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-lab-1

*Diagrama: **Cómo decidir si una asignación es un funtor.** Un diagrama de flujo: se comprueba, en orden, que cada flecha $f:A\to B$ vaya a una flecha $FA\to FB$, que las identidades vayan a identidades y que cada composición se conserve. El primer fallo basta para rechazar, y conviene anotarlo como contraejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-2))

Algunos ejemplos que ya conoces, sin que se llamaran así:

**Ejemplo 3.4** (funtores entre categorías pequeñas)

- **Identidad** $\operatorname{Id}_{\mathcal C}$ y **constante** $\Delta_D$, que manda todo objeto a $D$ y toda flecha a $\operatorname{id}_D$.
- **Entre órdenes** vistos como categorías: un funtor es una función **monótona** (*monotone*), porque la flecha $a\to b$ (es decir $a\le b$) tiene que ir a una flecha $Fa\to Fb$. Como hay a lo más una flecha entre dos objetos, las leyes [(3.1)](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#eq:cat03-leyes) salen solas.
- **Entre monoides** vistos como categorías de un objeto: un funtor es un **homomorfismo de monoides**, porque [(3.1)](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#eq:cat03-leyes) dice justamente $F(e)=e$ y $F(xy)=F(x)F(y)$. Entre grupos, un homomorfismo ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)).

**Proposición 3.5** (funtores de un grupo a Set). Sea $G$ un grupo y $\mathbf BG$ su categoría de un objeto. Un funtor $F:\mathbf BG\to\mathbf{Set}$ es lo mismo que un conjunto $X=F(\ast)$ con una **acción** (*action*) izquierda de $G$, con $g\cdot x=F(g)(x)$.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-prop-accion).** La composición en $\mathbf BG$ es el producto de $G$, así que [(3.1)](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#eq:cat03-leyes) dice $F(e)=\operatorname{id}_X$ y $F(gh)=F(g)\circ F(h)$; es decir, $e\cdot x=x$ y $(gh)\cdot x=g\cdot(h\cdot x)$, los dos axiomas de una acción ([acciones de grupos](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html)). Al revés, una acción define $F(g)(x)=g\cdot x$, que cumple las dos leyes. $\blacksquare$

∎

**Observación 3.6** (La galería). **Los funtores a $\mathbf{Set}$** entran aquí y vuelven en los caps. 4, 7, 10 y 11. **$\operatorname{List}$**: $X\mapsto$ listas finitas de elementos de $X$; $\operatorname{List}f$ aplica $f$ a cada elemento. **$\mathcal P$**: $X\mapsto$ sus subconjuntos; $\mathcal Pf(S)=f(S)$. **$\mathcal P^{op}$**: la preimagen (más abajo). **$\operatorname{Opc}$** (*Maybe*, «opcional»): $X\mapsto 1+X$, un elemento de $X$ o «nada»; $\operatorname{Opc}f$ aplica $f$ si hay elemento y deja «nada» como está. **$\mathcal D$**: distribuciones finitas, es decir funciones $p:X\to[0,1]$ con soporte finito y suma 1; $\mathcal Df$ es la distribución del resultado, $(\mathcal Df)(p)(y)=\sum_{f(x)=y}p(x)$. **El grupo $G$ como $\mathbf BG$** (entró en el cap. 1): aquí sus funtores a $\mathbf{Set}$ son las acciones.

**Proposición 3.7** (D es un funtor). $\mathcal D$ respeta identidades y composición.

**Demostración · [Proposición 3.7](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-prop-distribuciones).** Primero, $\mathcal Df(p)$ es una distribución: es no negativa, su soporte está en la imagen del soporte de $p$ (finito) y $\sum_y\sum_{f(x)=y}p(x)=\sum_xp(x)=1$, porque cada $x$ cae en exactamente un $y$. Con $f=\operatorname{id}$, la suma solo tiene el término $x=y$. Para $f:X\to Y$, $g:Y\to Z$ y $z\in Z$:

$$
\mathcal Dg(\mathcal Df\,p)(z)=\sum_{g(y)=z}\ \sum_{f(x)=y}p(x)=\sum_{g(f(x))=z}p(x)=\mathcal D(g\circ f)(p)(z),
$$

porque los conjuntos $f^{-1}(y)$ con $g(y)=z$ son disjuntos y su unión es $(g\circ f)^{-1}(z)$. $\blacksquare$

∎

$\operatorname{List}$, $\operatorname{Opc}$ y $\mathcal P$ se comprueban igual: aplicar $g$ después de $f$ a cada elemento es aplicar $g\circ f$, y no cambia la longitud de una lista ni convierte «nada» en algo. En $\mathbf{Tip}$, los **constructores de tipos** con su `fmap` son endofuntores: a un tipo `a` le asignan `[a]` o `Maybe a`, y a una función `a -> b` le asignan otra. No todo constructor lo es: hace falta un `fmap` que cumpla las dos leyes.

*Diagrama: **Los cuatro mundos.** Qué es un funtor entre ellos y a partir de ellos. En cada ficha (conjuntos, grupos, espacios topológicos y tipos), un endofuntor conocido, el funtor olvidadizo hacia $\mathbf{Set}$, el funtor libre que lo acompaña cuando lo hay y un funtor hom que recupera los elementos. Los dos últimos renglones se explican en las secciones que siguen.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-3))

Cada ley se puede romper por separado o las dos a la vez. La siguiente práctica lo muestra con el funtor lista y dos impostores que parecen funtores.

### Práctica (en la terminal): ¿Qué ley rompe un fmap que hace trampas con las listas largas?

Vas a programar el funtor lista y dos impostores, y a probar las dos leyes con 2000 ejemplos al azar. Trabaja en la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado; no hace falta instalar nada más.

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Antes de ejecutar, decide para cada impostor qué ley va a fallar: identidad, composición o las dos. `fmap_invierte` aplica `f` y da vuelta el resultado si la lista tiene más de 5 elementos; `fmap_vacia` devuelve la lista vacía en ese caso.
2. Guarda el programa como `funtor_lista.py` y ejecútalo con `python funtor_lista.py`.

```
"""El funtor lista y sus dos leyes, probadas al azar. Uso: python funtor_lista.py"""
import random
import sys

sys.stdout.reconfigure(encoding="utf-8")
LARGO = 5  # «larga» quiere decir más de 5 elementos

def fmap(f, xs):
    """El funtor lista en las flechas: aplica f a cada elemento."""
    return [f(x) for x in xs]

def fmap_invierte(f, xs):
    """Falso funtor: invierte el resultado, pero solo si la lista es larga."""
    ys = [f(x) for x in xs]
    return ys[::-1] if len(ys) > LARGO else ys

def fmap_vacia(f, xs):
    """Otro falso funtor: a las listas largas las deja vacías."""
    return [] if len(xs) > LARGO else [f(x) for x in xs]

def identidad(x):
    return x

def compuesta(g, f):
    return lambda x: g(f(x))

FUNCIONES = [lambda x: x + 1, lambda x: 2 * x, lambda x: x * x, lambda x: x % 3, lambda x: -x]

def probar(m, largo_max, ensayos=2000):
    """Cuenta las fallas de cada ley y guarda el primer contraejemplo."""
    azar = random.Random(2026)
    fallas = {"identidad": 0, "composición": 0}
    primero = {}
    for _ in range(ensayos):
        xs = [azar.randint(-9, 9) for _ in range(azar.randint(0, largo_max))]
        f, g = azar.choice(FUNCIONES), azar.choice(FUNCIONES)
        casos = {"identidad": (m(identidad, xs), xs),
                 "composición": (m(compuesta(g, f), xs), m(g, m(f, xs)))}
        for ley, (izq, der) in casos.items():
            if izq != der:
                fallas[ley] += 1
                primero.setdefault(ley, (xs, izq, der))
    return fallas, primero

if __name__ == "__main__":
    for nombre, m, largo_max in [("fmap", fmap, 10),
                                 ("fmap_invierte", fmap_invierte, 10),
                                 ("fmap_invierte, listas cortas", fmap_invierte, LARGO),
                                 ("fmap_vacia", fmap_vacia, 10)]:
        fallas, primero = probar(m, largo_max)
        print(f"{nombre}: {fallas}")
        for ley, (xs, izq, der) in primero.items():
            print(f"  {ley}: xs={xs}")
            print(f"    izquierda {izq}")
            print(f"    derecha   {der}")
```

La salida (con Python 3 en esta máquina) es:

```
fmap: {'identidad': 0, 'composición': 0}
fmap_invierte: {'identidad': 905, 'composición': 893}
  identidad: xs=[-6, -2, 8, 4, 9, 8, 6, 9, 5, -2]
    izquierda [-2, 5, 9, 6, 8, 9, 4, 8, -2, -6]
    derecha   [-6, -2, 8, 4, 9, 8, 6, 9, 5, -2]
  composición: xs=[-6, -2, 8, 4, 9, 8, 6, 9, 5, -2]
    izquierda [1, -6, -10, -7, -9, -10, -5, -9, 1, 5]
    derecha   [5, 1, -9, -5, -10, -9, -7, -10, -6, 1]
fmap_invierte, listas cortas: {'identidad': 0, 'composición': 0}
fmap_vacia: {'identidad': 905, 'composición': 0}
  identidad: xs=[-6, -2, 8, 4, 9, 8, 6, 9, 5, -2]
    izquierda []
    derecha   [-6, -2, 8, 4, 9, 8, 6, 9, 5, -2]
```

**Qué observar:** `fmap_invierte` rompe **las dos** leyes. La identidad, porque en una lista larga devuelve la lista al revés y no la misma. La composición, porque a la izquierda `fmap(g∘f)` invierte una vez y a la derecha `fmap(g)∘fmap(f)` invierte dos veces (`fmap(f)` no cambia la longitud, así que la segunda también ve una lista larga), y dos inversiones se cancelan: los dos lados son uno el revés del otro. Falla un poco menos veces (893 contra 905) porque cuando el resultado es un palíndromo, por ejemplo tras `x % 3`, invertir no se nota. Con listas de a lo sumo 5 elementos no se ve nada: una prueba al azar mal elegida habría aprobado al impostor. `fmap_vacia` rompe solo la identidad: vaciar dos veces es vaciar una.

El segundo impostor enseña algo general. Si $F$ respeta la composición, $F(\operatorname{id})\circ F(\operatorname{id})=F(\operatorname{id})$, así que $F(\operatorname{id})$ es **idempotente** (*idempotent*: hacerla dos veces es hacerla una). Vaciar las listas largas lo es, y por eso puede cumplir la composición sin cumplir la identidad. Invertirlas no lo es (dos inversiones devuelven la original), así que no podía cumplirla.

## Funtores olvidadizos y funtores libres: el grupo libre y el espacio vectorial libre

Un **funtor olvidadizo** (*forgetful functor*) borra parte de la estructura y deja lo demás. $U:\mathbf{Grp}\to\mathbf{Set}$ manda un grupo a su conjunto de elementos y un homomorfismo a la misma función; $U:\mathbf{Top}\to\mathbf{Set}$ y $U:\mathbf{Vect}_K\to\mathbf{Set}$ hacen lo mismo, y hay olvidos parciales, como $\mathbf{Ring}\to\mathbf{Ab}$ (borra el producto). Que sea un funtor es inmediato: no cambia las funciones, así que conserva composición e identidad. Lo interesante es el camino contrario: fabricar la estructura más libre posible sobre un conjunto de letras.

Sea $X$ un conjunto y $X^{-1}$ otra copia con símbolos $x^{-1}$. Una **palabra reducida** (*reduced word*) es una lista finita de símbolos de $X\cup X^{-1}$ sin $x$ junto a $x^{-1}$. Sea $W$ el conjunto de las palabras reducidas, con la vacía $\varnothing$. Queremos multiplicar concatenando y cancelando. Que eso sea asociativo parece obvio y no lo es: hay que probar que el orden en que canceles no importa. El truco, de van der Waerden, es hacer actuar las letras sobre $W$.

**Teorema 3.8** (el grupo libre). $W$ es un grupo con el producto $u\ast v=$ «concatenar y cancelar hasta que quede reducida», y el resultado no depende del orden de las cancelaciones. Se escribe $F(X)$ y se llama el **grupo libre** (*free group*) sobre $X$.

**Demostración · [Teorema 3.8](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-teo-libre).** Para cada símbolo $y\in X\cup X^{-1}$ define $\sigma_y:W\to W$: si $w$ empieza por $y^{-1}$, se borra ese símbolo; si no, se antepone $y$. El resultado sigue reducido. Además $\sigma_y\circ\sigma_{y^{-1}}=\operatorname{id}_W$: si $w$ empieza por $y$, $\sigma_{y^{-1}}$ borra la $y$ (lo que queda no empieza por $y^{-1}$, porque $w$ era reducida) y $\sigma_y$ la repone; si no, $\sigma_{y^{-1}}$ antepone $y^{-1}$ y $\sigma_y$ la borra. Entonces cada $\sigma_y$ es una permutación de $W$, y sea $\Gamma$ el subgrupo de las permutaciones de $W$ que generan. Define $\Phi:W\to\Gamma$ por $\Phi(y_1\cdots y_n)=\sigma_{y_1}\circ\dots\circ\sigma_{y_n}$.

*Inyectiva:* aplicada a $\varnothing$, $\sigma_{y_n}$ antepone $y_n$, luego $\sigma_{y_{n-1}}$ antepone $y_{n-1}$ (no cancela, porque la palabra es reducida), y así: $\Phi(w)(\varnothing)=w$. *Sobreyectiva:* un elemento de $\Gamma$ es un producto de $\sigma_y$ (la inversa de $\sigma_y$ es $\sigma_{y^{-1}}$); si en el producto aparece $\sigma_y\sigma_{y^{-1}}$, se borra, y tras finitos pasos queda el producto de una palabra reducida.

Entonces $\Phi$ es una biyección, y $\Gamma$ es un grupo. Transportamos su producto a $W$: $u\ast v=\Phi^{-1}(\Phi u\circ\Phi v)$. Cualquier serie de cancelaciones sobre la concatenación $uv$ no cambia la permutación y termina en una palabra reducida; como $\Phi$ es inyectiva, todas terminan en la misma. Así $u\ast v$ está bien definido y $W$ es un grupo, con neutro $\varnothing$. $\blacksquare$

∎

Sea $\eta_X:X\to UF(X)$ la inclusión de las letras. La propiedad que justifica el nombre «libre» es que **no hay ninguna relación que se cumpla de más**: basta decir adónde van las letras.

**Teorema 3.9** (propiedad universal del grupo libre). Para todo grupo $G$ y toda función $f:X\to UG$ existe un único homomorfismo $\hat f:F(X)\to G$ con $U\hat f\circ\eta_X=f$.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-teo-extension).** Pon $\hat f(y_1\cdots y_n)=f(y_1)\cdots f(y_n)$, con $f(x^{-1})=f(x)^{-1}$. Cancelar un par $xx^{-1}$ no cambia el valor en $G$, así que $\hat f(u\ast v)=\hat f(u)\hat f(v)$: es un homomorfismo, y $\hat f(x)=f(x)$. Es único porque todo elemento de $F(X)$ es producto de letras y de sus inversos, y un homomorfismo queda determinado por las letras. $\blacksquare$

∎

*Diagrama: **La flecha única hacia el olvidadizo.** A la izquierda, en $\mathbf{Set}$, la función $f$ que manda cada letra a un elemento de $G$ y la inclusión $\eta_X$. A la derecha, en $\mathbf{Grp}$, el homomorfismo $\hat f$ de $F(X)$ a $G$, con línea discontinua y «∃!»: existe y es único. El triángulo de abajo conmuta.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-4))

Para que $F$ sea un funtor hay que decir qué hace con las funciones $h:X\to Y$: $Fh$ es la extensión de $\eta_Y\circ h$, o sea, la que **sustituye** cada letra $x$ por $h(x)$ (y $x^{-1}$ por $h(x)^{-1}$) y cancela. La funtorialidad sale de la unicidad, sin calcular nada.

**Proposición 3.10** (F es un funtor). $F:\mathbf{Set}\to\mathbf{Grp}$ respeta identidades y composición.

**Demostración · [Proposición 3.10](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-prop-f-funtor).** $F(\operatorname{id}_X)$ y $\operatorname{id}_{F(X)}$ son homomorfismos que coinciden en las letras: por unicidad ([Teorema 3.9](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-teo-extension)), son iguales. Para $h:X\to Y$ y $k:Y\to Z$, $Fk\circ Fh$ y $F(k\circ h)$ son homomorfismos $F(X)\to F(Z)$ que mandan $x$ a $k(h(x))$: también son iguales. $\blacksquare$

∎

**Observación 3.11** (La galería). **Los grupos pequeños** $\mathbb Z/2,\mathbb Z/3,\mathbb Z/4,\mathbb Z/6$, $V_4$ (el grupo de Klein) y $S_3$ (las permutaciones de tres cosas) entran aquí y vuelven en los caps. 5, 8 y 10. **El grupo libre** tiene infinitos elementos aunque $X$ sea finito: con una letra las palabras reducidas de longitud $0,1,2,3,4$ son $1,2,2,2,2$; con dos letras, $1,4,12,36,108$ (la primera letra tiene 4 opciones y cada una de las siguientes, 3).

> **Laboratorio interactivo: El funtor libre: escribe palabras con letras, mira cómo se cancelan y cómo una función se extiende a homomorfismo**
>
> Con los botones escribe una palabra en las letras $a$, $b$ y sus inversos; el laboratorio la reduce al vuelo y la dibuja como un camino en el árbol de palabras reducidas (cada nodo tiene cuatro vecinos, menos las puntas). Elige un grupo pequeño y adónde van $a$ y $b$: la lectura evalúa la palabra letra por letra y también la palabra reducida, y deben dar lo mismo. Con las listas $h(a)$ y $h(b)$ renombras las letras y ves $Fh(w)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-lab-2

Lo mismo se hace con espacios vectoriales. El **espacio vectorial libre** (*free vector space*) $K^{(X)}$ son las funciones $X\to K$ con finitos valores no nulos; su base son las $\delta_x$. Una función $h:X\to Y$ se extiende linealmente por $K^{(h)}\big(\sum a_x\delta_x\big)=\sum a_x\delta_{h(x)}$, y la función $f:X\to V$ tiene una única extensión lineal $\sum a_x\delta_x\mapsto\sum a_xf(x)$, porque las $\delta_x$ son una base. La funtorialidad se prueba igual: dos aplicaciones lineales que coinciden en la base son iguales. El mismo esquema da el **monoide libre** (*free monoid*): las listas. $U\circ F_{\text{mon}}$ es $\operatorname{List}$.

**Observación 3.12** (La galería). **El grafo $Q$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): vértices $1,2,3$ y aristas $a:1\to2$, $b:2\to3$, $c:1\to3$; su categoría libre tiene 7 flechas. Su propiedad universal dice que un funtor desde ella a $\mathcal C$ es lo mismo que elegir un objeto de $\mathcal C$ para cada vértice y, para cada arista, una flecha entre los objetos elegidos, sin más condiciones: $b\circ a$ va a la composición, y $c$ puede ir a otra flecha. Se demostró en un ejercicio del cap. 1.

No toda asignación de objetos se puede completar a un funtor. El **centro** $Z(G)$ (los elementos que conmutan con todos) es el ejemplo clásico.

**Proposición 3.13** (el centro no es un funtor). No existe un funtor $F:\mathbf{Grp}\to\mathbf{Grp}$ con $F(G)=Z(G)$.

**Demostración · [Proposición 3.13](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-prop-centro).** Sea $i:\mathbb Z/2\to S_3$ la inclusión generada por una transposición y $s:S_3\to\mathbb Z/2$ el signo ([permutaciones](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html)). Entonces $s\circ i=\operatorname{id}_{\mathbb Z/2}$. Si $F$ existiera, $F(s)\circ F(i)=F(\operatorname{id})=\operatorname{id}_{Z(\mathbb Z/2)}$, con $Z(\mathbb Z/2)=\mathbb Z/2$. Pero $Z(S_3)$ es trivial, así que la composición pasa por un grupo de un elemento y es constante: contradicción. $\blacksquare$

∎

En cambio, la **abelianización** (*abelianization*) $G^{ab}=G/[G,G]$, donde $[G,G]$ es el subgrupo generado por los conmutadores (*commutators*) $aba^{-1}b^{-1}$, sí lo es: un homomorfismo $f$ manda conmutadores a conmutadores, así que $f([G,G])\subseteq[H,H]$ e induce $f^{ab}(a[G,G])=f(a)[H,H]$, que respeta identidades y composiciones porque lo hace en los representantes. Para $S_3$ queda $S_3^{ab}\cong\mathbb Z/2$.

## Funtores contravariantes: el dual de un espacio vectorial y el conjunto de partes

A veces la construcción da la vuelta a las flechas: de $f:A\to B$ sale una flecha $FB\to FA$.

**Definición 3.14** (funtor contravariante). Un **funtor contravariante** (*contravariant functor*) de $\mathcal C$ a $\mathcal D$ es un funtor $F:\mathcal C^{op}\to\mathcal D$, donde $\mathcal C^{op}$ es la categoría opuesta del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html). En términos de $\mathcal C$: a cada $f:A\to B$ le asigna $Ff:FB\to FA$, con $F(\operatorname{id}_A)=\operatorname{id}_{FA}$ y $F(g\circ f)=Ff\circ Fg$.

El orden invertido en la segunda ley es forzoso: $g\circ f$ en $\mathcal C$ es $f\circ g$ en $\mathcal C^{op}$. Dos ejemplos, uno de cada mundo familiar.

**Las partes con preimagen.** $\mathcal P^{op}(X)=\mathcal P(X)$, y a $f:X\to Y$ le corresponde $f^{-1}:\mathcal P(Y)\to\mathcal P(X)$, $T\mapsto\{x:f(x)\in T\}$. Es funtorial: $x\in(g\circ f)^{-1}(T)$ quiere decir $g(f(x))\in T$, es decir $f(x)\in g^{-1}(T)$, es decir $x\in f^{-1}(g^{-1}(T))$. Luego $(g\circ f)^{-1}=f^{-1}\circ g^{-1}$, y $\operatorname{id}^{-1}=\operatorname{id}$. La preimagen y la imagen directa son dos funtores distintos sobre los mismos objetos ([funciones como conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html)).

**El dual.** $V^*=\operatorname{Hom}(V,K)$ (las formas lineales, ver [el espacio dual](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html)) y a $T:V\to W$ le corresponde la **traspuesta** (*transpose*) $T^*:W^*\to V^*$, $\varphi\mapsto\varphi\circ T$. Como $(S\circ T)^*\varphi=\varphi\circ S\circ T=T^*(S^*\varphi)$, es contravariante. En bases y bases duales, la matriz de $T^*$ es la traspuesta de la de $T$, y la ley $(ST)^{\mathsf T}=T^{\mathsf T}S^{\mathsf T}$ es la funtorialidad.

*Diagrama: **Las flechas se dan la vuelta.** Arriba, dos funciones componibles $f:X\to Y$ y $g:Y\to Z$. Abajo, las preimágenes van en sentido contrario, $g^{-1}$ primero y $f^{-1}$ después, y la preimagen de la composición es $f^{-1}\circ g^{-1}$. Al final, lo mismo con el dual: $(S\circ T)^*=T^*\circ S^*$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-5))

> **Laboratorio interactivo: Contravariante: aplica el conjunto de partes a una función y mira la preimagen ir en sentido contrario**
>
> Elige $f:X\to Y$ y $g:Y\to Z$ con las listas. Luego toca elementos de $Z$ para armar un subconjunto $T$: se sombrea $g^{-1}(T)$ en $Y$ y $f^{-1}(g^{-1}(T))$ en $X$, y la lectura compara con $(g\circ f)^{-1}(T)$. Cambia el modo a «imagen directa» para elegir un subconjunto de $X$ y ver el funtor covariante, que va en la otra dirección.
>
> Toca los elementos resaltables (con anillo) para armar el subconjunto.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-lab-3

La preimagen conserva más que la imagen: respeta uniones, intersecciones y complementos, mientras la imagen directa solo respeta uniones (ejercicio 3).

## Los funtores hom: Hom(A, −) y Hom(−, B)

Cada objeto $A$ de una categoría tiene una pregunta asociada: ¿qué flechas salen de él? La respuesta es un funtor. Para que sea un **conjunto** se pide que la categoría sea **localmente pequeña** (*locally small*, [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): que $\operatorname{Hom}(A,B)$ sea un conjunto para cada par.

**Definición 3.15** (funtores hom). En $\mathcal C$ localmente pequeña y con $A$ fijo, el **funtor hom** (*hom functor*) $\operatorname{Hom}(A,-):\mathcal C\to\mathbf{Set}$ manda $X$ a $\operatorname{Hom}(A,X)$ y $f:X\to Y$ a $f_*=f\circ-$, es decir $u\mapsto f\circ u$. Con $B$ fijo, $\operatorname{Hom}(-,B):\mathcal C^{op}\to\mathbf{Set}$ manda $X$ a $\operatorname{Hom}(X,B)$ y $f:X\to Y$ a $f^*=-\circ f$, es decir $v\mapsto v\circ f$.

**Proposición 3.16** (son funtores). $\operatorname{Hom}(A,-)$ es un funtor covariante y $\operatorname{Hom}(-,B)$ uno contravariante. Además, para $f:X'\to X$ y $g:B\to B'$, se cumple $g_*\circ f^*=f^*\circ g_*$ como funciones $\operatorname{Hom}(X,B)\to\operatorname{Hom}(X',B')$.

**Demostración · [Proposición 3.16](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-prop-hom).** $(\operatorname{id}_X)_*u=\operatorname{id}\circ u=u$, y $(g\circ f)_*u=(g\circ f)\circ u=g\circ(f\circ u)=g_*(f_*u)$: son la identidad y la asociatividad de $\mathcal C$. Igual $(\operatorname{id})^*v=v$ y $(g\circ f)^*v=v\circ g\circ f=f^*(g^*v)$, con el orden invertido. La última igualdad es $g\circ(u\circ f)=(g\circ u)\circ f$: otra vez la asociatividad. $\blacksquare$

∎

Las dos formas se juntan en un solo funtor $\operatorname{Hom}:\mathcal C^{op}\times\mathcal C\to\mathbf{Set}$. Nota que aquí no se usa nada especial de $\mathcal C$: las leyes de categoría **son** las leyes de funtor de los hom.

*Diagrama: **Componer por detrás o por delante.** Arriba, $\operatorname{Hom}(A,-)$: una flecha $u:A\to X$ se prolonga con $f:X\to Y$ para dar $f\circ u$. Abajo, $\operatorname{Hom}(-,B)$: una flecha $v:Y\to B$ se precede con $f:X\to Y$ para dar $v\circ f$, y el sentido entre los conjuntos se invierte.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-6))

> **Laboratorio interactivo: Hom en vivo: elige un objeto A y mira la función que Hom(A, −) asigna a cada flecha**
>
> Elige la categoría y el objeto $A$. Toca una flecha $f:X\to Y$ del dibujo, o elígela en la lista (en la categoría de grupos cada línea del dibujo lleva cuántas flechas hay, y cada toque pasa a la siguiente): abajo, los elementos de $\operatorname{Hom}(A,X)$ a la izquierda van a $\operatorname{Hom}(A,Y)$ a la derecha, por $u\mapsto f\circ u$. Cambia a $\operatorname{Hom}(-,A)$ y mira cómo las columnas se cruzan. La lectura revisa las dos leyes sobre **todas** las flechas y composiciones. Al cargar, la categoría es el triángulo $\mathcal T$ con $A$ como objeto.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-lab-4

En los ejemplos algebraicos el hom tiene una cara concreta. Un homomorfismo $\mathbb Z/n\to H$ queda dado por la imagen $h$ del 1, con la condición $h^n=e$, así que $\operatorname{Hom}_{\mathbf{Grp}}(\mathbb Z/n,H)\cong\{h\in H:h^n=e\}$. Con $H=S_3$ y $n=2$ son 4 elementos: la identidad y las tres transposiciones. Y $\operatorname{Hom}_{\mathbf{Grp}}(\mathbb Z,H)\cong UH$: el funtor olvidadizo de $\mathbf{Grp}$ **es** un funtor hom. Del mismo modo, $\operatorname{Hom}_{\mathbf{Set}}(1,X)\cong X$ (un punto recupera los elementos), $\operatorname{Hom}_{\mathbf{Top}}(1,X)$ es el conjunto de puntos, y en $\mathbf{Tip}$ las funciones desde el tipo de un solo valor, `() -> a`, son los valores de `a`. A un funtor isomorfo a un hom se le llama representable, y de eso trata el [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html).

*Diagrama: **Cuántos homomorfismos hay entre grupos pequeños.** La tabla de $\lvert\operatorname{Hom}(G,H)\rvert$, con $G$ en las filas y $H$ en las columnas, para $\mathbb Z/2$, $\mathbb Z/3$, $\mathbb Z/4$, $\mathbb Z/6$, $V_4$ y $S_3$. La intensidad del color crece con el número. La fila de $G$ es el funtor $\operatorname{Hom}(G,-)$ aplicado a los seis objetos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-7))

Por ejemplo, $\lvert\operatorname{Hom}(V_4,S_3)\rvert=10$: hay que mandar los dos generadores a dos elementos de orden 1 o 2 que conmuten, y en $S_3$ son el par trivial, 3 pares con la segunda entrada trivial, 3 con la primera trivial y 3 con la misma transposición en ambas. Otro dato que volverá: un homomorfismo de $S_3$ a un grupo abeliano pasa por $S_3^{ab}=\mathbb Z/2$.

Un caso especial para la galería: en $\mathbf BG$, $\operatorname{Hom}(\ast,-)$ manda el único objeto al conjunto $G$ y la flecha $g$ a la función $u\mapsto gu$, la **acción regular izquierda** (*left regular action*). El [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html) la convierte en el teorema de Cayley.

## Funtores fieles, plenos y esencialmente sobreyectivos

Un funtor puede juntar flechas, inventar menos flechas de las que hay, o no alcanzar objetos. Estas tres preguntas se hacen flecha por flecha.

**Definición 3.17** (fiel, pleno, esencialmente sobreyectivo). Para cada par $A,B$, $F$ define una función $F_{A,B}:\operatorname{Hom}(A,B)\to\operatorname{Hom}(FA,FB)$. El funtor es **fiel** (*faithful*) si todas las $F_{A,B}$ son inyectivas, **pleno** (*full*) si todas son sobreyectivas, **plenamente fiel** (*fully faithful*) si son biyectivas, y **esencialmente sobreyectivo** (*essentially surjective*) si todo objeto $D$ de $\mathcal D$ es isomorfo a algún $FA$.

La fidelidad es local: dos flechas con extremos distintos pueden tener la misma imagen sin que el funtor deje de ser fiel. Y «esencialmente» significa salvo isomorfismo, no igualdad.

*Diagrama: **Las tres preguntas.** Cada panel muestra los conjuntos de flechas $\operatorname{Hom}(A,B)$ y $\operatorname{Hom}(FA,FB)$ como puntos. Fiel: no hay dos puntos a la izquierda con la misma imagen. Pleno: ningún punto de la derecha queda sin llegada. Esencialmente sobreyectivo: cada objeto de $\mathcal D$ está unido por un isomorfismo a algún $FA$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-8))

Antes de leer los ejemplos, pruébalos.

> **Laboratorio interactivo: Fiel, pleno o ninguno: apuesta por un funtor y comprueba cada propiedad con flechas concretas**
>
> Elige un funtor y marca tus tres apuestas (fiel, pleno, esencialmente sobreyectivo). Para explorar, elige objetos $A,B$ del origen y cuenta las flechas de los dos lados; «Ver una flecha al azar del destino» dibuja una flecha entre sus imágenes y dice si viene del origen, y puedes buscar si un objeto del destino es imagen de alguno. Cuando apuestes, pulsa «Comprobar»: cada veredicto viene con el contraejemplo o la razón.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-lab-5

**Ejemplo 3.18** (los ejemplos, resueltos)

- $U:\mathbf{Grp}\to\mathbf{Set}$ es **fiel** (un homomorfismo es una función, y dos distintos como homomorfismos son distintas funciones) y **no pleno**: la función de $\mathbb Z/2$ que intercambia $0$ y $1$ no manda el neutro al neutro. Tampoco es esencialmente sobreyectivo: ningún grupo tiene conjunto vacío, y $\varnothing$ no es isomorfo (biyectivo) a un conjunto no vacío. Los conjuntos no vacíos sí admiten alguna estructura de grupo, pero para los infinitos arbitrarios eso usa el axioma de elección.
- La inclusión $\mathbf{Ab}\to\mathbf{Grp}$ es **plenamente fiel** (entre abelianos, los homomorfismos de grupos son los mismos) y **no** esencialmente sobreyectiva, porque $S_3$ no es abeliano. Una **subcategoría plena** (*full subcategory*) es eso: se toman algunos objetos y todas las flechas entre ellos.
- La reducción $\mathbf B\mathbb Z/4\to\mathbf B\mathbb Z/2$ (módulo 2) es **plena** y **no fiel**: $0$ y $2$ van a $0$. Es esencialmente sobreyectiva porque hay un solo objeto.
- El funtor libre $F:\mathbf{Set}\to\mathbf{Grp}$ es fiel (recuerda qué letra va a qué letra) y no pleno: $F\{x\}\cong\mathbb Z$ tiene el homomorfismo $x\mapsto x^2$, que no viene de ninguna función. No es esencialmente sobreyectivo, porque un grupo libre no trivial es infinito y $\mathbb Z/2$ es finito y no trivial.

En $\mathbf{Top}$, el olvidadizo también es fiel y no pleno (no toda función es continua), y la topología discreta da el funtor libre. En $\mathbf{Tip}$ no hay estructura que olvidar: el funtor natural hacia $\mathbf{Set}$ manda un tipo al conjunto de sus valores y es fiel porque dos funciones con los mismos valores son la misma flecha, pero no pleno, pues no toda función entre conjuntos infinitos es programable.

## Los funtores conservan isomorfismos, no necesariamente monos ni epis

Lo que se dice con una ecuación sobre composiciones sobrevive a un funtor. Lo que se dice con un «para todo» no, porque en $\mathcal D$ hay más flechas que comprobar.

**Proposición 3.19** (se conservan isos, secciones y retracciones). Sea $F:\mathcal C\to\mathcal D$. Si $r\circ s=\operatorname{id}$ (con $s$ sección y $r$ retracción, [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)), entonces $Fr\circ Fs=\operatorname{id}$. En particular, $F$ lleva secciones a secciones, retracciones a retracciones e isomorfismos a isomorfismos, con $F(f^{-1})=(Ff)^{-1}$.

**Demostración · [Proposición 3.19](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-prop-conserva).** $Fr\circ Fs=F(r\circ s)=F(\operatorname{id})=\operatorname{id}$. Un isomorfismo $f$ cumple $f^{-1}\circ f=\operatorname{id}_A$ y $f\circ f^{-1}=\operatorname{id}_B$; aplicando $F$ a las dos resulta que $F(f^{-1})$ es inversa de $Ff$. $\blacksquare$

∎

Es la herramienta más usada en topología: si dos espacios son homeomorfos, sus grupos fundamentales en puntos base que se correspondan son isomorfos ([cap. 12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html)). Con monos y epis no pasa lo mismo.

**Ejemplo 3.20** (tres contraejemplos)

- **Un mono que se pierde.** La abelianización manda la inclusión $\mathbb Z/3\hookrightarrow S_3$ (un mono) a la flecha $\mathbb Z/3\to\mathbb Z/2$, que es trivial porque $\mathbb Z/3$ cae en $[S_3,S_3]=A_3$. Deja de ser mono.
- **Un epi que se pierde.** $U:\mathbf{Ring}\to\mathbf{Set}$ manda $\mathbb Z\to\mathbb Q$, epi de anillos ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)), a una función no sobreyectiva.
- **El mínimo posible.** En la categoría «una flecha» $0\to1$, su flecha es mono y epi; un funtor a $\mathbf{Set}$ puede mandarla a **cualquier** función, por ejemplo la constante de $\{1,2\}$ a un punto.

$\operatorname{Hom}(A,-)$ conserva monos (decir que $m$ es mono es decir que $m_*$ es inyectiva), pero **no** epis: la reducción $\mathbb Z/4\to\mathbb Z/2$ es sobreyectiva, los dos elementos de $\operatorname{Hom}(\mathbb Z/2,\mathbb Z/4)$ son el trivial y $1\mapsto2$, y al componer con la reducción ambos dan el trivial; el homomorfismo $\operatorname{id}$ de $\operatorname{Hom}(\mathbb Z/2,\mathbb Z/2)$ queda sin preimagen.

*Diagrama: **Lo que sobrevive y lo que no.** Arriba, conservan: isomorfismos, secciones, retracciones, porque son ecuaciones. Abajo, no conservan: el mono $\mathbb Z/3\to S_3$ al abelianizar y el epi $\mathbb Z/4\to\mathbb Z/2$ al aplicar $\operatorname{Hom}(\mathbb Z/2,-)$, con los elementos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-9))

En cambio, al revés, un funtor con buenas propiedades **refleja** (*reflects*) propiedades: si la imagen las tiene, el original también.

**Proposición 3.21** (lo que se refleja). (a) Un funtor fiel refleja monos y epis. (b) Un funtor plenamente fiel refleja isomorfismos; en particular, si $FA\cong FB$, entonces $A\cong B$.

**Demostración · [Proposición 3.21](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-prop-refleja).** (a) Sea $Fm$ mono y $m\circ a=m\circ b$. Entonces $Fm\circ Fa=Fm\circ Fb$, así que $Fa=Fb$, y por fidelidad $a=b$. Para epis, igual, con $e$ a la derecha (es el enunciado dual).

(b) Sea $m:A\to B$ con $Fm$ iso e inversa $h:FB\to FA$. Por plenitud hay $k:B\to A$ con $Fk=h$. Entonces $F(k\circ m)=h\circ Fm=\operatorname{id}_{FA}=F(\operatorname{id}_A)$, y la fidelidad da $k\circ m=\operatorname{id}_A$; igual $m\circ k=\operatorname{id}_B$. Para el final: un iso $\theta:FA\to FB$ es $Fm$ para algún $m$ (plenitud), y $m$ es iso por lo anterior. $\blacksquare$

∎

La fidelidad sola no basta para (b): $U:\mathbf{Grp}\to\mathbf{Set}$ es fiel, $\mathbb Z/4$ y $V_4$ tienen conjuntos biyectivos y no son isomorfos.

## La categoría de las categorías pequeñas, Cat

Los funtores se componen: $(G\circ F)A=G(FA)$ y $(G\circ F)f=G(Ff)$. La composición es un funtor porque $G(F(g\circ f))=G(Fg\circ Ff)=GFg\circ GFf$ y $GF\operatorname{id}=\operatorname{id}$; la identidad $\operatorname{Id}_{\mathcal C}$ es neutra y la composición es asociativa porque se hace objeto a objeto y flecha a flecha. Así que hay una categoría cuyos objetos son categorías.

**Definición 3.22** (Cat). $\mathbf{Cat}$ es la categoría de las **categorías pequeñas** (*small categories*: las que tienen un conjunto de objetos y de flechas) y los funtores entre ellas.

La restricción a pequeñas tiene motivo: un funtor entre categorías pequeñas es un par de funciones entre conjuntos, así que $\operatorname{Hom}_{\mathbf{Cat}}(\mathcal C,\mathcal D)$ es un conjunto y $\mathbf{Cat}$ es localmente pequeña; pero sus objetos no forman un conjunto, así que $\mathbf{Cat}$ no es pequeña y no es objeto de sí misma. En $\mathbf{Cat}$ el inicial es la categoría vacía, el terminal es la categoría $1$ (un objeto y su identidad), y el producto $\mathcal C\times\mathcal D$ del cap. 1 es su producto. Un isomorfismo en $\mathbf{Cat}$ es un funtor con inverso.

**Proposición 3.23** (isomorfismos de categorías). Un funtor $F$ entre categorías pequeñas es un isomorfismo en $\mathbf{Cat}$ si y solo si es biyectivo en objetos y plenamente fiel.

**Demostración · [Proposición 3.23](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#cat03-prop-iso-cat).** (⇒) Si $G$ es inverso, $F$ es biyectivo en objetos; es fiel porque $G(Ff)=f$, y pleno porque $h:FA\to FB$ es $F(Gh)$, con $Gh:GFA=A\to GFB=B$. (⇐) Define $G$ con $G(D)=F^{-1}(D)$ en objetos y, para $h:D\to E$, $G(h)$ como la única $k$ con $Fk=h$. $G$ es funtor: $F(Gh'\circ Gh)=h'\circ h=F(G(h'\circ h))$ y $F$ es fiel, así que $Gh'\circ Gh=G(h'\circ h)$; igual con las identidades. Por construcción $FG=\operatorname{Id}$ y $GF=\operatorname{Id}$. $\blacksquare$

∎

Un ejemplo que se ve de golpe: en $\operatorname{Div}(12)$, $d\mapsto12/d$ es un isomorfismo $\operatorname{Div}(12)\cong\operatorname{Div}(12)^{op}$, porque $a\mid b$ si y solo si $(12/b)\mid(12/a)$.

*Diagrama: **Un isomorfismo de categorías en Cat.** A la izquierda, el diagrama de Hasse de $\operatorname{Div}(12)$. A la derecha, $\operatorname{Div}(12)^{op}$, con $12/d$ dibujado en el sitio de $d$: sus flechas son las de $\operatorname{Div}(12)$ al revés (de $12$ a $6$ porque $6\mid12$). El funtor $d\mapsto12/d$ lleva cada flecha de la izquierda a la del mismo sitio a la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html#03-diagrama-10))

Los isomorfismos de categorías son demasiado estrictos: muchas categorías «iguales» (matrices y espacios de dimensión finita) no lo son. La noción correcta, la **equivalencia**, pide fiel, pleno y esencialmente sobreyectivo, y necesita las transformaciones naturales del [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html).

> **En la práctica.** **Los funtores están en tu biblioteca estándar.** En Haskell, `Functor` es la clase con `fmap`; su documentación pide la identidad y la composición, y señala que, con parametricidad (*parametricity*), la segunda se deduce de la primera ([`Data.Functor`](https://hackage.haskell.org/package/base/docs/Data-Functor.html), y la [naturalidad como parametricidad](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html)). Scala con [Cats](https://typelevel.org/cats/typeclasses/functor.html) tiene el mismo `Functor`, y Rust ofrece [`Option::map`](https://doc.rust-lang.org/std/option/enum.Option.html), el $\operatorname{Opc}f$ de la galería. En Lean, [mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Functor/Basic.html) define `CategoryTheory.Functor` con los campos `obj`, `map`, `map_id` y `map_comp`: las dos leyes son parte de la definición y no se pueden omitir (allí la composición $f ≫ g$ se escribe en orden de lectura, primero $f$). En bases de datos, **CQL** (*Categorical Query Language*, lenguaje de consultas categórico; [sitio](https://categoricaldata.net/)) toma un esquema como una categoría y los datos como un funtor a conjuntos, y migrar datos es componer con un funtor entre esquemas.

## Ejercicios

**Ejercicio 3.1** ★☆☆. ¿Cuántos funtores hay de $\mathcal T$ a $\operatorname{Div}(30)$, el orden de los divisores de $30$? Explica por qué.

**Pista.** Un funtor es una cadena $a\mid b\mid c$ (identidades incluidas). Cuenta por separado cada primo de $30=2\cdot3\cdot5$.

**Solución.** Son las ternas $a\mid b\mid c$ de divisores de $30=2\cdot3\cdot5$. Para cada primo, el exponente forma una cadena $x_1\le x_2\le x_3$ en $\{0,1\}$: hay 4 (000, 001, 011, 111). Los tres primos son independientes: $4^3=64$ funtores.

**Ejercicio 3.2** ★☆☆. Sea $f:\{1,2,3\}\to\{x,y\}$ con $f(1)=f(2)=x$ y $f(3)=y$. Calcula $\mathcal Pf(\{1\})$, $f^{-1}(\mathcal Pf(\{1\}))$ y $\mathcal D f$ de la distribución uniforme.

**Pista.** Para $\mathcal D$ suma las probabilidades de cada fibra.

**Solución.** $\mathcal Pf(\{1\})=\{x\}$ y $f^{-1}(\{x\})=\{1,2\}$, más grande que $\{1\}$. La uniforme da $1/3$ a cada punto, así que $\mathcal Df$ da $2/3$ a $x$ y $1/3$ a $y$.

**Ejercicio 3.3** ★★☆. Demuestra que la preimagen conserva intersecciones y complementos, y da una función en la que la imagen directa no conserve intersecciones.

**Pista.** Traduce «$x\in f^{-1}(S)$» a «$f(x)\in S$».

**Solución.** $x\in f^{-1}(S\cap T)\iff f(x)\in S\text{ y }f(x)\in T\iff x\in f^{-1}(S)\cap f^{-1}(T)$, y $x\in f^{-1}(Y\setminus S)\iff f(x)\notin S\iff x\notin f^{-1}(S)$. Para la imagen, con la $f$ del ejercicio 2, $S=\{1\}$, $T=\{2\}$: $f(S\cap T)=\varnothing$ pero $f(S)\cap f(T)=\{x\}$.

**Ejercicio 3.4** ★★☆. Calcula $\lvert\operatorname{Hom}(\mathbb Z/4,S_3)\rvert$ y explica por qué coincide con $\lvert\operatorname{Hom}(\mathbb Z/2,S_3)\rvert$.

**Pista.** ¿Qué elementos de $S_3$ cumplen $h^4=e$?

**Solución.** En $S_3$ los órdenes son 1, 2 y 3. $h^4=e$ solo con orden 1 o 2: la identidad y las 3 transposiciones, 4 homomorfismos. Como $\mathbb Z/n\to S_3$ es $h$ con $h^n=e$, y $h^4=e\iff h^2=e$ en $S_3$, los dos conjuntos son el mismo.

**Ejercicio 3.5** ★★☆. Demuestra que `fmap_vacia` cumple la composición en todas las listas y falla la identidad. ¿Puede un falso funtor cumplir la identidad y fallar la composición?

**Pista**

`fmap_vacia` conserva la longitud de las listas cortas. Para la segunda parte, piensa en una modificación que dependa de la función y no de la lista.

**Solución.** Si $\lvert xs\rvert>5$, el lado izquierdo es $[\,]$ y el derecho es $\mathtt{fmap\_vacia}(g,[\,])=[\,]$; si no, ambos son $[g(f(x))]$. La identidad falla en toda lista larga. La respuesta a la pregunta es sí: por ejemplo, $m(f,xs)=$ la lista de $f(x)$ si $f$ es la identidad y la invertida si no lo es. Cumple $m(\operatorname{id},xs)=xs$ y falla la composición con $f=g=$ «sumar 1» en una lista de dos elementos distintos. Un $m$ así mira cuál es la función, algo que un código polimórfico y puro no puede hacer.

**Ejercicio 3.6** ★★☆. ¿Cuántos isomorfismos de categorías $\operatorname{Div}(30)\to\operatorname{Div}(30)^{op}$ hay? Demuéstralo.

**Pista.** Compón cualquiera de ellos con $d\mapsto30/d$ y mira adónde pueden ir $2$, $3$ y $5$.

**Solución.** Hay 6. La función $d\mapsto30/d$ es uno, porque $a\mid b$ si y solo si $(30/b)\mid(30/a)$. Si $F$ es otro, $d\mapsto30/F(d)$ es un automorfismo del orden $\operatorname{Div}(30)$. Un automorfismo deja fijo el mínimo $1$ y permuta los elementos que solo tienen a $1$ por debajo, que son $2,3,5$; y como cada $d$ es el menor elemento que está por encima de los primos que lo dividen, queda determinado por esa permutación. Cada una de las $3!=6$ permutaciones de los primos da un automorfismo, así que hay 6 isomorfismos.

**Ejercicio 3.7** ★★★. Sea $\theta_H:\operatorname{Hom}(\mathbb Z,H)\to UH$, $u\mapsto u(1)$. Demuestra que es biyectiva y que para todo homomorfismo $f:H\to K$ se cumple $Uf\circ\theta_H=\theta_K\circ f_*$.

**Pista.** Un homomorfismo desde $\mathbb Z$ queda dado por la imagen de 1, y cualquier $h$ sirve: $n\mapsto h^n$.

**Solución.** Inyectiva: $u$ queda determinada por $u(1)$, pues $u(n)=u(1)^n$. Sobreyectiva: dado $h$, $n\mapsto h^n$ es un homomorfismo con $1\mapsto h$. Y $Uf(\theta_Hu)=f(u(1))=(f\circ u)(1)=\theta_K(f_*u)$. Esa igualdad, «para toda $f$», es la naturalidad del [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html).

**Ejercicio 3.8** ★★★. Demuestra que si $F$ es fiel y $F(f)$ es una sección en $\mathcal D$, $f$ no tiene por qué ser sección en $\mathcal C$, pero que si además es pleno, sí lo es.

**Pista.** Para el contraejemplo, mira un funtor fiel desde la categoría $0\to1$.

**Solución.** En $0\to1$ no hay flechas $1\to0$, así que su flecha $a$ no es sección. Mandarla a $\{\ast\}\to\{\ast\}$ (la identidad) es un funtor fiel (cada $\operatorname{Hom}$ tiene a lo más un elemento) y $Fa$ es sección. Si $F$ es plenamente fiel y $r\circ Ff=\operatorname{id}_{FA}$, por plenitud $r=Fk$, y $F(k\circ f)=F(\operatorname{id}_A)$, así que por fidelidad $k\circ f=\operatorname{id}_A$.

## Con la IA

### Prompt para la IA: Ponme a prueba con funtores

```
Proponme una asignación de objetos y flechas entre dos categorías que yo conozca (conjuntos, grupos, espacios topológicos, órdenes, tipos) y pregúntame si es un funtor. Si es un impostor, haz que la trampa sea sutil. Yo daré la ley que falla y el contraejemplo; corrige cada paso y pregunta después si es fiel, pleno o esencialmente sobreyectivo.
```

### Prompt para la IA: Revisa mi prueba de funtorialidad

```
Te voy a pasar una construcción que afirma ser un funtor y su demostración. Comprueba que esté definida en las flechas con el dominio y codominio correctos, que la prueba cubra identidades y composiciones y, si es contravariante, que el orden esté invertido. Señala el primer error sin reescribir la demostración completa.
```

## La idea clave

Un funtor no traduce objetos sueltos: traduce flechas y respeta cómo se componen, y con ellas todos los diagramas. Olvidar estructura, fabricar el objeto libre, tomar preimágenes, preguntar qué flechas salen de un objeto y aplicar una función dentro de una lista son el mismo gesto. Lo que se escribe como una ecuación (isomorfismo, sección) sobrevive al viaje; lo que se escribe con un «para todo» (mono, epi) puede perderse, salvo que el funtor sea fiel o pleno en la dirección correcta. **Un funtor traslada una situación completa de una categoría a otra y conserva cómo se componen sus flechas.**

## Pruébate

### Pruébate

- **¿Cuáles son las dos leyes de un funtor covariante?**
  Respuesta: $F(\operatorname{id}_A)=\operatorname{id}_{FA}$ y $F(g\circ f)=Fg\circ Ff$.
- **¿Qué es un funtor de $\mathbf BG$ a $\mathbf{Set}$?**
  Respuesta: Una acción izquierda de $G$ en un conjunto.
- **¿Cuántas palabras reducidas de longitud 2 hay en el grupo libre de dos letras?**
  Respuesta: $4\cdot3=12$.
- **¿Por qué el centro de un grupo no es un funtor?**
  Respuesta: $\mathbb Z/2\to S_3\to\mathbb Z/2$ es la identidad y el centro de $S_3$ es trivial.
- **¿Qué se conserva siempre: monos, epis o isomorfismos?**
  Respuesta: Los isomorfismos (y las secciones y retracciones); monos y epis no.
- **¿Qué pide un isomorfismo de categorías?**
  Respuesta: Ser biyectivo en objetos y plenamente fiel.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Existe un funtor fiel de la categoría de espacios salvo homotopía a $\mathbf{Set}$?
   Pista: busca «Freyd homotopy category is not concrete».
2. ¿Cómo se consigue un funtor como el grupo fundamental sin elegir un punto base?
   Pista: busca «fundamental groupoid functor».
3. ¿Hay un funtor libre de $\mathbf{Set}$ a la categoría de los cuerpos?
   Pista: busca «no free field adjoint forgetful».
4. ¿Qué dice el teorema de Nielsen-Schreier sobre los subgrupos de un grupo libre?
   Pista: busca «Nielsen Schreier theorem».
5. ¿Qué le agrega un funtor **aplicativo** (*applicative functor*) a un `Functor`?
   Pista: busca «Applicative functors with effects McBride Paterson».

## Para saber más

### Para saber más

- [Functor](https://en.wikipedia.org/wiki/Functor) · definición, variantes y ejemplos, en inglés
- [Free group](https://en.wikipedia.org/wiki/Free_group) · palabras reducidas y propiedad universal, en inglés
- [Full and faithful functors](https://en.wikipedia.org/wiki/Full_and_faithful_functors) · las propiedades locales de un funtor, en inglés
- [Hom functor](https://en.wikipedia.org/wiki/Hom_functor) · los funtores hom covariante y contravariante, en inglés
- [Forgetful functor](https://en.wikipedia.org/wiki/Forgetful_functor) · los funtores olvidadizos y sus libres, en inglés
- [functor en nLab](https://ncatlab.org/nlab/show/functor) · la definición en un marco general, en inglés
- [Data.Functor](https://hackage.haskell.org/package/base/docs/Data-Functor.html) · las leyes de fmap en Haskell, en inglés
- [Functorial Data Migration](https://arxiv.org/abs/1009.1166) · el artículo de Spivak sobre esquemas como categorías, en inglés
