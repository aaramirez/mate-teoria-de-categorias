# Teoría de categorías

> Categorías, funtores y transformaciones naturales, límites y colímites, el lema de Yoneda, adjunciones, categorías cartesianas cerradas, mónadas, álgebras iniciales y la topología algebraica vista con flechas, con las demostraciones completas de los teoremas centrales.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-teoria-de-categorias/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Categorías y funtores

El lenguaje: objetos, flechas, composición, y las flechas entre categorías y entre funtores.

### 01. Categorías: objetos, flechas y composición

La definición, un catálogo de ejemplos y la idea de que una estructura se conoce por sus flechas.

- Eilenberg y Mac Lane (1945): una teoría inventada para hablar de lo natural
- La definición: objetos, morfismos, composición asociativa e identidades
- Las grandes: Set, Grp, Ring, Top, Vect_K y las funciones continuas, lineales y homomorfismos
- Las pequeñas: un orden parcial es una categoría y un monoide es una categoría con un objeto (los órdenes están en Lógica y conjuntos)
- Categorías de relaciones, de matrices y de caminos en un grafo
- Construcciones: la categoría opuesta, el producto de categorías y las categorías coma
- Tamaño: categorías pequeñas, localmente pequeñas y grandes

**Laboratorios**

- El constructor de categorías: dibuja objetos y flechas, define las composiciones y mira qué falta para que sea categoría
- La tabla de composición: llena la tabla de un monoide de tres elementos y mira cómo se vuelve una categoría de un objeto
- El orden como categoría: dibuja un diagrama de Hasse y mira las flechas implícitas que agrega la transitividad
- Caminos en un grafo: elige un grafo dirigido y mira la categoría libre que genera, con la composición como concatenación
- Dar vuelta las flechas: aplica «opuesta» a cualquier categoría dibujada y mira qué se convierte en qué

**Prácticas**

- En Python, representa una categoría finita con diccionarios (objetos, flechas, dominio, codominio y tabla de composición) y escribe una función que verifique asociatividad e identidades. Qué observar: el contraejemplo exacto que devuelve cuando borras una composición.

**La idea clave:** Una categoría es cualquier cosa con flechas que se componen de manera asociativa y tienen identidades.

### 02. Morfismos especiales, objetos universales y dualidad

Monomorfismos, epimorfismos e isomorfismos definidos sin mirar elementos, objetos iniciales y terminales, y el principio de dualidad.

- Isomorfismos: la noción correcta de «el mismo»
- Monomorfismos y epimorfismos: inyectivo y sobreyectivo sin elementos
- Un epimorfismo que no es sobreyectivo: Z → Q en la categoría de anillos
- Secciones, retracciones y epimorfismos que se parten (el axioma de elección en Set)
- Objetos iniciales y terminales, y su unicidad salvo único isomorfismo, con demostración
- Elementos generalizados: flechas desde un objeto de prueba
- El principio de dualidad: cada teorema demostrado regala otro

**Laboratorios**

- ¿Mono o epi? Elige una flecha en Set, Grp, Ring o Top y prueba pares de flechas paralelas hasta que el laboratorio confirme o refute
- La inclusión Z → Q: dos homomorfismos de anillos que coinciden en Z y la página demuestra que coinciden en Q
- Buscar el terminal: en una categoría dibujada, señala un objeto y mira si de cada otro llega exactamente una flecha
- El espejo de la dualidad: escribe un enunciado con flechas y mira su dual traducido palabra por palabra

**Prácticas**

- En Python, sobre la categoría finita del capítulo anterior, escribe funciones que detecten monomorfismos, epimorfismos, objetos iniciales y terminales. Qué observar: que en un orden parcial toda flecha es mono y epi, y aun así no todas son isomorfismos.

**La idea clave:** En una categoría las propiedades se dicen con flechas, y cada enunciado tiene un dual que también es verdadero.

### 03. Funtores: flechas entre categorías

Funtores covariantes y contravariantes, los olvidadizos, los libres y los representables, y qué conservan.

- La definición: objetos a objetos, flechas a flechas, respetando composición e identidad
- Funtores olvidadizos y funtores libres: el grupo libre y el espacio vectorial libre
- Funtores contravariantes: el dual de un espacio vectorial y el conjunto de partes
- Los funtores hom: Hom(A, −) y Hom(−, B)
- Funtores fieles, plenos y esencialmente sobreyectivos
- Los funtores conservan isomorfismos, no necesariamente monos ni epis
- La categoría de las categorías pequeñas, Cat

**Laboratorios**

- Arma un funtor: arrastra cada objeto y cada flecha de una categoría a otra y mira si se respeta la composición
- El funtor libre: elige un conjunto de letras y mira las palabras del grupo libre que genera, y cómo cada función se extiende a homomorfismo
- Contravariante: aplica el conjunto de partes a una función y mira la preimagen ir en sentido contrario
- Hom en vivo: elige un objeto A en una categoría finita y mira la función que Hom(A, −) asigna a cada flecha
- Fiel, pleno o ninguno: compara el olvidadizo de Grp a Set con la inclusión de grupos abelianos en grupos

**Prácticas**

- En Python, implementa el funtor lista: `fmap(f, xs)` y comprueba con pruebas aleatorias que `fmap(g∘f) == fmap(g)∘fmap(f)` y `fmap(id) == id`. Qué observar: qué ley se rompe si `fmap` invierte la lista solo cuando es larga.

**La idea clave:** Un funtor traslada una situación completa de una categoría a otra y conserva cómo se componen sus flechas.

### 04. Transformaciones naturales y equivalencias de categorías

Lo natural precisado: flechas entre funtores, el doble dual, las categorías de funtores y cuándo dos categorías son la misma.

- Lo que Eilenberg y Mac Lane querían definir: el isomorfismo natural con el doble dual
- La definición y el cuadrado de naturalidad
- V ≅ V* sin elección natural y V ≅ V** con elección natural, en dimensión finita (lo dual está en Álgebra lineal avanzada)
- La categoría de funtores [C, D] y la composición vertical y horizontal
- Equivalencia de categorías frente a isomorfismo
- Teorema: un funtor es equivalencia si y solo si es fiel, pleno y esencialmente sobreyectivo
- Ejemplos: las matrices y los espacios vectoriales de dimensión finita; la dualidad de Stone en una sección

**Laboratorios**

- El cuadrado de naturalidad: elige una componente y una flecha y mira si los dos caminos del cuadrado coinciden
- El doble dual frente al dual: cambia de base y mira cómo el isomorfismo con V* se mueve y el de V** se queda quieto
- Composición vertical y horizontal: apila transformaciones naturales en un diagrama de dos celdas y mira la ley de intercambio
- La equivalencia de las matrices: compara la categoría de matrices con la de espacios de dimensión finita y mira el esqueleto
- Una «naturalidad» falsa: el laboratorio propone una familia de flechas y tú buscas la flecha que rompe el cuadrado

**Prácticas**

- En Python, implementa `reverse` y `head_opcional` como transformaciones del funtor lista a lista y a «opcional», y comprueba la naturalidad con funciones al azar. Qué observar: que `fmap(f)` y la transformación conmutan, y que una función que mira los valores (como ordenar) no lo hace.

**La idea clave:** Natural quiere decir que no depende de elecciones: el cuadrado conmuta para cada flecha.

## Parte 2 · Construcciones universales

Productos, sumas, intersecciones, cocientes y pegados son casos de una sola idea: el límite y el colímite.

### 05. Propiedades universales: productos y coproductos

Definir un objeto por cómo se relaciona con todos los demás: el producto, el coproducto y sus formas en cada categoría.

- Una propiedad universal define un objeto salvo único isomorfismo
- El producto: el par ordenado, el producto de grupos y la topología producto (en Topología)
- El coproducto: unión disjunta, producto libre de grupos y suma directa
- En un orden parcial: el producto es el ínfimo y el coproducto el supremo
- Productos y coproductos infinitos, y cuándo no existen
- Objetos cero y categorías con biproductos: los espacios vectoriales
- Los tipos producto y suma de un lenguaje (los tipos algebraicos están en Lenguajes de programación)

**Laboratorios**

- El producto como cono: arrastra un objeto de prueba con dos flechas y mira la flecha única que aparece hacia el producto
- Un mismo diagrama en cuatro mundos: el producto en Set, Grp, Top y un orden parcial, lado a lado
- El producto libre de grupos: combina generadores de Z/2 y Z/3 y mira crecer las palabras reducidas
- ¿Hay producto? En una categoría finita dibujada, elige dos objetos y el laboratorio busca el candidato o el contraejemplo
- La unicidad salvo isomorfismo: construye dos productos distintos del mismo par y mira el isomorfismo canónico entre ellos

**Prácticas**

- En Python, construye el producto y el coproducto de conjuntos finitos con sus proyecciones e inclusiones, y la flecha única ⟨f, g⟩ y [f, g]. Qué observar: que la flecha única queda determinada por las dos componentes y por ninguna otra cosa.

**La idea clave:** Un objeto definido por una propiedad universal queda determinado salvo un único isomorfismo.

### 06. Límites y colímites

Ecualizadores, productos fibrados, coecualizadores y pegados, el teorema de existencia de límites y los límites dirigidos.

- Diagramas como funtores y conos sobre un diagrama
- Ecualizadores y coecualizadores: el núcleo y el cociente
- Productos fibrados y sumas amalgamadas: la intersección, la preimagen y el pegado de espacios
- El límite y el colímite en general
- Teorema: con productos y ecualizadores hay todos los límites, con demostración
- Límites dirigidos e inversos: los enteros p-ádicos como límite y Q como colímite
- Los funtores hom conservan límites; qué funtores conmutan con qué

**Laboratorios**

- El constructor de diagramas: dibuja un diagrama en Set con conjuntos pequeños y mira su límite y su colímite calculados
- El pegado de espacios: elige dos espacios y una parte común y mira la suma amalgamada (un círculo de dos intervalos, una esfera de dos discos)
- Los p-ádicos como límite: elige p y mira la torre Z/p, Z/p², Z/p³ y un entero p-ádico como hilo que la recorre
- El límite con productos y ecualizadores: sigue la demostración sobre un diagrama concreto y mira el subconjunto que se recorta
- El coecualizador: dos funciones paralelas y el cociente que identifica sus imágenes, con las clases coloreadas

**Prácticas**

- En Python, calcula el límite de un diagrama finito de conjuntos como el subconjunto del producto de las familias compatibles. Qué observar: que el producto fibrado de dos funciones a un mismo conjunto es el conjunto de pares que coinciden en el destino.

**La idea clave:** Todo lo que se construye «con lo que es compatible» es un límite y todo lo que se construye «pegando» es un colímite.

## Parte 3 · Yoneda y adjunciones

Un objeto es lo que ven de él los demás, y los funtores libres y olvidadizos son las dos caras de una adjunción.

### 07. Funtores representables y el lema de Yoneda

Un objeto queda determinado por las flechas que llegan a él: el lema de Yoneda con demostración y sus consecuencias.

- Funtores representables y elementos universales
- El lema de Yoneda: Nat(Hom(A, −), F) ≅ F(A), con demostración completa
- La inmersión de Yoneda es plena y fiel
- Corolario: el teorema de Cayley de grupos, visto como Yoneda (Cayley está en Álgebra abstracta)
- Determinar un objeto por sus elementos generalizados
- Propiedades universales como representabilidad
- Yoneda en programación: la codificación de Church y las continuaciones

**Laboratorios**

- Yoneda en una categoría finita: elige un funtor a Set y un elemento de F(A), y mira la única transformación natural que genera
- Cayley con Yoneda: elige un grupo pequeño y mira cómo cada elemento se vuelve una permutación de la tabla
- La vista desde los demás: oculta un objeto de una categoría y reconstrúyelo solo con los conjuntos Hom(−, A)
- Representable o no: el laboratorio propone funtores (partes, olvidadizo, constante) y tú buscas el objeto que los representa
- Church en el navegador: codifica pares y booleanos como funciones y mira por qué el tipo ∀R. (A → R) → R equivale a A

**Prácticas**

- En Haskell (GHCi en el navegador) o en Python con funciones, implementa `hacia(a) = lambda k: k(a)` y `desde(h) = h(id)` y comprueba que son inversas. Qué observar: que es el lema de Yoneda para el funtor identidad.

**La idea clave:** Un objeto queda determinado por cómo lo ven todos los demás: las flechas hacia él lo describen por completo.

### 08. Adjunciones

Pares de funtores que se corresponden: la definición por conjuntos hom y por unidad y counidad, los ejemplos clásicos y la conservación de límites.

- Libre y olvidadizo: la flecha universal hacia el olvidadizo
- La definición: Hom(F A, B) ≅ Hom(A, G B) natural en A y B
- Unidad, counidad y las identidades triangulares, y la equivalencia de las tres definiciones
- Ejemplos: el producto y la exponencial, la abelianización, Stone-Čech, la imagen y la preimagen
- Conexiones de Galois: adjunciones entre órdenes, y la correspondencia de Galois (en Álgebra abstracta)
- Los adjuntos derechos conservan límites, con demostración
- El teorema del funtor adjunto, enunciado y un uso

**Laboratorios**

- Libre y olvidadizo lado a lado: elige un conjunto y un grupo y mira la biyección entre funciones y homomorfismos
- Las identidades triangulares: sigue el camino F → FGF → F en un ejemplo y mira cómo se anula
- Currificar: arrastra una función de dos variables y mira su versión de una variable que devuelve funciones
- Una conexión de Galois: entre subconjuntos de un plano y polinomios que se anulan, mira la imagen y la preimagen cerrarse
- Adjunto derecho conserva límites: aplica un adjunto derecho a un producto fibrado y mira que sigue siéndolo; prueba con un adjunto izquierdo y mira que falla

**Prácticas**

- En Python, escribe `curry` y `uncurry` y comprueba que son inversas sobre funciones de enteros. Qué observar: que es la adjunción entre el producto por B y las funciones desde B en la categoría de conjuntos.

**La idea clave:** Las adjunciones están en todas partes: cada construcción «libre» es un adjunto izquierdo de un olvido.

### 09. Categorías cartesianas cerradas y topos

Las categorías donde las funciones son objetos, su relación con el cálculo lambda tipado y los topos como universos de conjuntos alternativos.

- Objetos exponenciales y la evaluación
- Categorías cartesianas cerradas: Set, Cat y los conjuntos parcialmente ordenados con implicación
- El cálculo lambda tipado como lenguaje de una cartesiana cerrada (el cálculo lambda está en Lenguajes de programación)
- La lógica intuicionista y las álgebras de Heyting (Curry-Howard está en Lógica simbólica)
- El clasificador de subobjetos y los topos elementales
- Ejemplos: los haces sobre un espacio y los conjuntos que varían en el tiempo
- Un topos donde el tercero excluido falla

**Laboratorios**

- La evaluación: elige conjuntos A y B, arma el exponencial B^A y mira la flecha de evaluación por casos
- Diagrama a lambda término: arrastra flechas en una cartesiana cerrada y mira el término del cálculo lambda que les corresponde
- El álgebra de Heyting de los abiertos: en un espacio pequeño, calcula la negación de un abierto y mira que su doble negación no lo devuelve
- El clasificador de subobjetos: en Set es {0, 1}; en la categoría de grafos mira los cinco valores de verdad que aparecen
- Conjuntos en el tiempo: arma un conjunto que cambia en tres etapas y mira por qué «p o no p» no vale en la etapa inicial

**Prácticas**

- En Python, calcula las operaciones de Heyting (∧, ∨, →, ¬) sobre los abiertos de una topología finita que elijas. Qué observar: los abiertos U para los que U ∨ ¬U no es todo el espacio.

**La idea clave:** Si las funciones entre objetos son a su vez objetos, la categoría ya habla el idioma del cálculo lambda.

## Parte 4 · Mónadas y programación

Las mónadas nacen de las adjunciones; las álgebras iniciales explican la recursión.

### 10. Mónadas y sus álgebras

La mónada que genera toda adjunción, las categorías de Kleisli y de Eilenberg-Moore, y los grupos como álgebras de una mónada.

- La definición: un endofuntor con unidad y multiplicación, y las leyes
- Cada adjunción da una mónada, con demostración
- Ejemplos matemáticos: la lista, el conjunto de partes, las distribuciones de probabilidad y el ultrafiltro
- La categoría de Kleisli: componer flechas con efectos
- Álgebras de Eilenberg-Moore: los monoides como álgebras de la mónada lista
- Toda mónada viene de una adjunción: Kleisli y Eilenberg-Moore como los extremos
- Categorías monádicas sobre Set: grupos, anillos y espacios compactos de Hausdorff

**Laboratorios**

- Las leyes de la mónada: elige una mónada y verifica con diagramas la asociatividad y las identidades sobre ejemplos concretos
- Composición de Kleisli: encadena funciones que devuelven listas o distribuciones y mira el resultado aplanado
- La mónada de distribuciones: lanza dados en secuencia y mira cómo la multiplicación promedia distribuciones de distribuciones
- Un monoide como álgebra: elige una operación sobre listas y mira si cumple los diagramas de álgebra de la mónada lista
- De la adjunción a la mónada: elige libre-olvidadizo en grupos y mira el endofuntor GF y su multiplicación

**Prácticas**

- En Python, implementa la mónada de distribuciones finitas con diccionarios (`unidad`, `bind`) y calcula la suma de tres dados encadenando `bind`. Qué observar: que las leyes de la mónada se cumplen con pruebas aleatorias y que el resultado coincide con la convolución.

**La idea clave:** Una mónada es una forma de componer cosas que traen algo más: lo que sobra se aplana con la multiplicación.

### 11. Categorías y programación funcional: funtores, álgebras iniciales y recursión

Lo que la teoría aporta al programa: funtores y naturalidad como parametricidad, álgebras iniciales, catamorfismos y comónadas.

- La categoría de los tipos y las funciones de un lenguaje funcional
- Los funtores de la biblioteca: lista, opcional, árbol; y las mónadas como herramienta (en Lenguajes de programación)
- La naturalidad como parametricidad: teoremas gratis de Wadler
- F-álgebras, el álgebra inicial y el lema de Lambek, con demostración
- Los naturales, las listas y los árboles como álgebras iniciales
- Catamorfismos (*fold*) y anamorfismos (*unfold*), y la fusión
- Coálgebras, flujos infinitos y comónadas en una sección

**Laboratorios**

- Un tipo recursivo como punto fijo: elige un funtor polinomial y mira desplegarse los valores del tipo inicial nivel por nivel
- El catamorfismo: define un álgebra (suma, longitud, altura) y mira el *fold* recorrer un árbol que dibujas
- Teoremas gratis: elige una función polimórfica y el laboratorio genera la ley que cumple sin mirar su código
- La fusión: compara `fold` después de `map` con un solo `fold`, paso a paso, sobre la misma lista
- Un flujo infinito: arma una coálgebra (Fibonacci, los primos) y mira el *unfold* producir términos bajo pedido

**Prácticas**

- En Python, escribe un `cata` genérico para árboles binarios y úsalo para la suma, la altura y el número de hojas. Qué observar: que las tres funciones solo difieren en el álgebra, y que `cata` hace toda la recursión.
- En Haskell (GHCi en el navegador), define `data ListF a r = Nil | Cons a r` y `cata` con `Fix`. Qué observar: que `length` y `sum` caben en una línea cada uno.

**La idea clave:** Un tipo recursivo es un álgebra inicial, y toda función definida por recursión estructural es su único morfismo a otra álgebra.

## Parte 5 · Categorías en la matemática

Donde la teoría se inventó: la topología algebraica, y donde hoy se dibuja: las categorías monoidales.

### 12. Categorías en topología algebraica

El grupo fundamental como funtor, el grupoide fundamental, Seifert-van Kampen como suma amalgamada y la homología como funtor.

- La idea: convertir espacios en grupos y funciones continuas en homomorfismos
- Homotopía de caminos y el grupoide fundamental (los espacios y los cocientes están en Topología)
- El grupo fundamental como funtor; el del círculo es Z, con demostración por levantamiento
- Funtorialidad en acción: el teorema del punto fijo de Brouwer en el disco
- Seifert-van Kampen como suma amalgamada de grupos
- La categoría de homotopía y las equivalencias homotópicas
- Complejos de cadenas y la homología como funtor, en una mirada

**Laboratorios**

- Caminos que se deforman: arrastra un lazo en el plano con agujeros y mira cuándo se puede contraer y cuándo no
- El número de vueltas: dibuja un lazo alrededor del origen y mira el levantamiento a la recta y su entero
- Brouwer por funtores: intenta retraer el disco sobre su borde y mira el diagrama de grupos que lo prohíbe
- Van Kampen: pega dos espacios por una parte común y mira cómo se pegan sus grupos fundamentales (la figura ocho, el toro)
- La homología de un complejo pequeño: elige triángulos y aristas y mira los ciclos que no son bordes

**Prácticas**

- En Python con NumPy, calcula el número de vueltas de un lazo poligonal alrededor de un punto sumando los ángulos. Qué observar: que el entero no cambia al deformar el lazo sin cruzar el punto, la invariancia homotópica que hace de π₁ un funtor.

**La idea clave:** Un funtor de espacios a grupos convierte un problema de topología en uno de álgebra, y lo que el álgebra prohíbe, la topología también.

### 13. Categorías monoidales y diagramas de cuerdas

Categorías con un producto tensorial, la coherencia de Mac Lane, los diagramas de cuerdas y sus usos en circuitos, probabilidad y física.

- El producto tensorial abstracto: asociador, unidades y los diagramas de coherencia
- El teorema de coherencia de Mac Lane: todos los diagramas razonables conmutan
- Categorías monoidales simétricas y trenzadas
- Diagramas de cuerdas: componer en serie y en paralelo dibujando
- Dualidad compacta: dobleces de cuerda y la traza
- Usos: circuitos, redes de procesos, probabilidad categórica y el cálculo ZX de la computación cuántica
- Hacia dónde sigue la teoría: categorías superiores y teoría de tipos homotópica, en una mirada

**Laboratorios**

- El editor de diagramas de cuerdas: conecta cajas en serie y en paralelo y mira la expresión algebraica que corresponde
- La ley de intercambio dibujada: desliza una caja hacia arriba por su cuerda y mira que el diagrama es el mismo
- Trenzas: cruza cuerdas en un diagrama trenzado y compara con el caso simétrico, donde cruzar dos veces es no cruzar
- El serpenteo: dobla una cuerda en una categoría compacta y mira cómo se endereza (la identidad zigzag)
- Un circuito como diagrama: arma compuertas con cuerdas y compara la evaluación del diagrama con la tabla de verdad

**Prácticas**

- En Python con NumPy, representa cajas como matrices, la composición como producto y el paralelo como `np.kron`, y comprueba la ley de intercambio (f ⊗ g)(h ⊗ k) = fh ⊗ gk. Qué observar: que los diagramas de cuerdas son un dibujo de esta álgebra de matrices.

**La idea clave:** En una categoría monoidal las ecuaciones se demuestran deformando dibujos.

---

# Categorías: objetos, flechas y composición

*Las funciones entre conjuntos, los homomorfismos entre grupos, las funciones continuas entre espacios y las funciones de un programa tienen algo en común: se encadenan una tras otra, el encadenamiento no depende de cómo se agrupa y cada objeto tiene una flecha que no hace nada. Una categoría es exactamente eso, sin mirar qué hay dentro de los objetos. Este capítulo da la definición, construye el catálogo de ejemplos que recorrerá el curso (las grandes, las pequeñas, las de relaciones, matrices y caminos), enseña a fabricar categorías nuevas y termina con la pregunta del tamaño.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html.

El material de Matemática está en proceso de curado: puede tener errores.

En [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) compusiste homomorfismos; en [Topología](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html), funciones continuas; en un programa, funciones con tipos. En los tres sitios la composición de dos flechas vuelve a ser una flecha, da igual cómo agrupes tres y hay una que no hace nada. La teoría de categorías toma esas tres reglas como axiomas y ve qué se puede demostrar usando **solo** las flechas. El premio: un teorema demostrado una vez vale en todos los mundos donde se cumplan las reglas.

## Eilenberg y Mac Lane (1945): una teoría inventada para hablar de lo natural

> **Imagínalo así.** Un mapa de metro no dice de qué está hecha cada estación: dice qué estaciones se conectan y cómo se encadenan los tramos. Con eso basta para planear un viaje. Una categoría es un mapa de ese tipo para una parte de las matemáticas: puntos (los objetos), tramos con sentido (las flechas) y una regla para encadenarlos.

Samuel Eilenberg y Saunders Mac Lane trabajaban en topología algebraica. Ahí aparecen a la vez muchas construcciones que a cada espacio le asignan un grupo, y a cada función continua un homomorfismo. Algunos isomorfismos (*isomorphisms*) entre esas construcciones se podían escribir sin elegir nada, y otros dependían de elegir una base o un generador. A los primeros los llamaban **naturales** (*natural*), y querían una definición precisa de esa palabra.

Su artículo de 1945, *General theory of natural equivalences*, la dio en tres escalones. Para decir qué es un isomorfismo natural hay que comparar dos construcciones; para decir qué es una construcción hay que decir de dónde sale y a dónde llega; y eso es una **categoría** (*category*). Las construcciones son los **funtores** (*functors*, [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) y las comparaciones entre ellas, las **transformaciones naturales** (*natural transformations*, [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)). Las categorías nacieron, pues, como el suelo necesario para hablar de lo natural.

Después la teoría creció por su cuenta. Grothendieck la usó en 1957 para reorganizar el álgebra homológica; Daniel Kan definió las **adjunciones** (*adjunctions*, [cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)) en 1958; y en los años sesenta William Lawvere propuso hacer lógica y conjuntos con categorías.

*Diagrama: **De dónde sale cada palabra.** Arriba, la línea de tiempo: el trabajo de 1945 sobre lo natural, el álgebra homológica de Grothendieck, las adjunciones de Kan y la lógica categórica de Lawvere. Abajo, los tres escalones en el orden en que se necesitan: primero la categoría, sobre ella el funtor y sobre este la transformación natural, que era lo que se quería definir.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-1))

Hoy las categorías son también una herramienta de ingeniería: la biblioteca mathlib del asistente de demostración (*proof assistant*) Lean tiene una clase `Category` sobre la que se escriben miles de teoremas; Haskell tiene `Control.Category` en su biblioteca base; Catlab.jl modela en Julia sistemas compuestos con categorías, y CQL (*Categorical Query Language*, lenguaje de consultas categórico) trata la migración de datos entre esquemas de bases de datos como funtores. Ojo al leer código: mathlib escribe la composición al revés que este curso, `f ≫ g` para «primero $f$, después $g$».

## La definición: objetos, morfismos, composición asociativa e identidades

**Definición 1.1** (categoría). Una **categoría** $\mathcal C$ consta de:

1. una clase $\operatorname{Ob}\mathcal C$ de **objetos** (*objects*);
2. para cada par de objetos $A,B$, una colección $\operatorname{Hom}_{\mathcal C}(A,B)$ de **morfismos** (*morphisms*) o **flechas** (*arrows*), que se escriben $f:A\to B$; $A$ es el **dominio** (*domain*) de $f$ y $B$ su **codominio** (*codomain*), y cada flecha tiene un solo dominio y un solo codominio;
3. una **composición** (*composition*): si $f:A\to B$ y $g:B\to C$, una flecha $g\circ f:A\to C$ («primero $f$, después $g$»);
4. para cada objeto $A$, una **identidad** (*identity*) $\operatorname{id}_A:A\to A$.

Deben cumplirse dos leyes. **Asociatividad**: si $f:A\to B$, $g:B\to C$ y $h:C\to D$,

$$
h\circ(g\circ f)=(h\circ g)\circ f.\tag{1.1}
$$

**Identidad**: para toda $f:A\to B$,

$$
f\circ\operatorname{id}_A=f=\operatorname{id}_B\circ f.\tag{1.2}
$$

Tres cosas que la definición **no** dice. No dice que los objetos tengan elementos, ni que las flechas sean funciones, ni que $g\circ f$ se calcule de alguna manera: solo que existe, con los extremos correctos, y que las dos leyes se cumplen. Y la composición solo está definida cuando el codominio de la primera flecha es el dominio de la segunda; $f\circ g$ puede no existir aunque $g\circ f$ exista.

Por la asociatividad [(1.1)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-asoc) se escribe $h\circ g\circ f$ sin paréntesis. Un **diagrama** de objetos y flechas **conmuta** (*commutes*) si dos caminos cualesquiera entre los mismos objetos dan la misma flecha al componer.

*Diagrama: **Las piezas de una categoría, sobre el triángulo.** Tres objetos, las flechas $f$, $g$ y $h=g\circ f$ (la composición, que cierra el triángulo y hace que conmute) y los tres lazos de identidad. Debajo, las dos leyes: asociatividad e identidad.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-2))

**Proposición 1.2** (la identidad es única). En una categoría cada objeto $A$ tiene una sola identidad: si $e:A\to A$ cumple $f\circ e=f$ para toda flecha $f$ que sale de $A$ y $e\circ g=g$ para toda flecha $g$ que llega a $A$, entonces $e=\operatorname{id}_A$.

**Demostración · [Proposición 1.2](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-id-unica).** Por la propiedad de $e$ aplicada a la flecha $g=\operatorname{id}_A$, que llega a $A$: $e\circ\operatorname{id}_A=\operatorname{id}_A$. Por la ley [(1.2)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-unidad) aplicada a $f=e$: $e\circ\operatorname{id}_A=e$. Luego $e=\operatorname{id}_A$. $\blacksquare$

∎

Por eso basta con dar los objetos, las flechas y la composición: las identidades, si existen, están determinadas.

**Ejemplo 1.3** (el triángulo 𝒯). El **triángulo** $\mathcal T$ tiene objetos $A,B,C$, flechas $f:A\to B$, $g:B\to C$ y $h=g\circ f:A\to C$, y las tres identidades: 3 objetos y 6 flechas. Los pares componibles sin identidades se reducen a uno, $(g,f)$, y la asociatividad solo involucra ternas con alguna identidad, que se cumplen por [(1.2)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-unidad).

**Observación 1.4** (La galería). **El triángulo $\mathcal T$** (entra aquí; vuelve en los [caps. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html), [3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) y [7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)) es la categoría más pequeña donde una composición dice algo: $g\circ f$ es una flecha con nombre propio, $h$.

Un contraejemplo: tres puntos con solo $f:A\to B$ y $g:B\to C$ y las identidades **no** forman una categoría, porque falta $g\circ f$. No es un defecto del dibujo: es una flecha que la definición exige.

> **Laboratorio interactivo: El constructor de categorías: dibuja objetos y flechas, define las composiciones y mira qué falta**
>
> Elige un punto de partida y agrega objetos y flechas. Para cada par de flechas componibles, la tabla pide decir cuál es su composición (las identidades se componen solas). La lectura dice si ya es una categoría y, si no, qué composiciones faltan o qué terna incumple la asociatividad. El laboratorio arranca en el triángulo $\mathcal T$: 3 objetos y 6 flechas.
>
> Arrastra los objetos. Elige abajo la composición g∘f (primero f, después g) de cada par componible.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-1

El mismo procedimiento sirve para cualquier categoría finita, y se puede escribir como un algoritmo.

*Diagrama: **Verificar una categoría finita.** Primero los extremos, después que toda pareja componible tenga composición con los extremos correctos, luego las identidades y al final la asociatividad en cada terna encadenada. El primer fallo que aparece es el diagnóstico.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-3))

## Las grandes: Set, Grp, Ring, Top, Vect_K y las funciones continuas, lineales y homomorfismos

Las categorías de estructuras matemáticas se obtienen casi todas con la misma receta.

**Proposición 1.5** (conjuntos con estructura). Sea una clase de «conjuntos con estructura» y, para cada par de ellos, un conjunto de funciones **admisibles** tales que (i) la función identidad de cada uno es admisible y (ii) la composición de dos admisibles es admisible. Entonces esos objetos y esas funciones, con la composición de funciones, forman una categoría.

**Demostración · [Proposición 1.5](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-estructuradas).** La composición está definida y da flechas de la clase por (ii); las identidades están por (i). La asociatividad y la identidad son las de la composición de funciones: para todo $x$, $(h\circ(g\circ f))(x)=h(g(f(x)))=((h\circ g)\circ f)(x)$, y $f(\operatorname{id}(x))=f(x)=\operatorname{id}(f(x))$. $\blacksquare$

∎

Así que solo hay que comprobar, en cada caso, los puntos (i) y (ii).

| Categoría | Objetos | Flechas |
|---|---|---|
| $\mathbf{Set}$ | conjuntos | funciones |
| $\mathbf{Grp}$ | grupos | homomorfismos |
| $\mathbf{Ab}$ | grupos abelianos | homomorfismos |
| $\mathbf{Ring}$ | anillos con $1$ | homomorfismos que conservan $1$ |
| $\mathbf{Top}$ | espacios topológicos | funciones continuas |
| $\mathbf{Vect}_K$ | espacios sobre $K$ | funciones lineales |

**Demostración · [Proposición 1.5](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-estructuradas).** **Los casos de la tabla.** $\mathbf{Set}$: no hay condición. $\mathbf{Grp}$ (y $\mathbf{Ab}$, con los mismos homomorfismos): la identidad respeta la operación, y $(g\circ f)(xy)=g(f(x)f(y))=(g\circ f)(x)\,(g\circ f)(y)$. $\mathbf{Ring}$: además de eso para la suma y el producto, $(g\circ f)(1)=g(1)=1$. $\mathbf{Vect}_K$: $(g\circ f)(\lambda x+y)=g(\lambda f(x)+f(y))=\lambda(g\circ f)(x)+(g\circ f)(y)$. $\mathbf{Top}$: la identidad es continua, y si $U$ es abierto, $(g\circ f)^{-1}(U)=f^{-1}(g^{-1}(U))$ es abierto porque $g^{-1}(U)$ lo es. $\blacksquare$

∎

Fíjate en que la flecha **incluye** su codominio: la inclusión $\mathbb N\to\mathbb Z$ y la identidad de $\mathbb N$ tienen la misma tabla de valores y son flechas distintas. Fíjate también en la condición del $1$ en $\mathbf{Ring}$: sin ella, la función constante $0$ sería un homomorfismo y la categoría cambiaría (se ve en el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)). El anillo cero, donde $1=0$, es un objeto de $\mathbf{Ring}$.

La cuarta categoría que acompaña todo el curso viene de la programación.

**Definición 1.6** (la categoría Tip). $\mathbf{Tip}$ es la categoría cuyos objetos son los **tipos** (*types*) de un lenguaje funcional y cuyas flechas $A\to B$ son las funciones **totales y puras** (*total*, *pure*: terminan para toda entrada y no hacen nada más que devolver un valor) de tipo $A\to B$. Dos flechas son iguales si devuelven lo mismo en cada entrada. La composición es la de funciones y la identidad es `id`.

Las funciones totales y puras cumplen (i) y (ii): `id` es total y pura, y la composición `g . f` de dos totales y puras también. Con tipos reales de Haskell hay un matiz: existen programas que no terminan (se denotan $\bot$), y con ellos y con la función `seq` se pueden distinguir funciones que aquí deberían ser iguales. Por eso en $\mathbf{Tip}$ se ignoran (el [cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) vuelve a ello). Hay, por ejemplo, exactamente 4 flechas de `Bool` a `Bool`: la identidad, la negación y las dos constantes.

Los tipos parecen conjuntos y $\mathbf{Tip}$ se parece a una parte de $\mathbf{Set}$, pero no la tomamos como tal: solo tiene las funciones que se pueden programar. Los tipos algebraicos están en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html).

*Diagrama: **Los cuatro mundos.** Conjuntos, grupos, espacios topológicos y tipos, con lo que es un objeto, lo que es una flecha y un ejemplo de composición en cada uno. Son los cuatro que se comparan a lo largo del curso: lo que cambia es la condición que se pide a las flechas.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-4))

Una observación que da el tono del curso: **los elementos se recuperan con flechas**. En $\mathbf{Set}$, dar un elemento de $X$ es dar una función desde un conjunto de un punto $1=\{\ast\}$. En $\mathbf{Grp}$, dar un elemento $x\in G$ es dar el homomorfismo $\mathbb Z\to G$ con $1\mapsto x$, porque ese homomorfismo queda determinado por $x$ (manda $n\mapsto x^n$; ver [homomorfismos](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)). En $\mathbf{Top}$, un punto es una función continua desde el espacio de un punto. Una estructura se conoce por sus flechas.

## Las pequeñas: un orden parcial es una categoría y un monoide es una categoría con un objeto (los órdenes están en Lógica y conjuntos)

No todas las categorías son catálogos de estructuras. Una sola estructura puede **ser** una categoría.

### Un monoide es una categoría de un objeto

Un **monoide** (*monoid*) es un conjunto $M$ con una operación asociativa y un elemento neutro $e$. No se piden inversos: $(\mathbb N,+,0)$ es un monoide, y también las palabras sobre un alfabeto con la concatenación.

**Proposición 1.7** (monoides y categorías de un objeto). Dar un monoide $(M,\cdot,e)$ es lo mismo que dar una categoría con un solo objeto $\ast$ (con $\operatorname{Hom}(\ast,\ast)$ un conjunto): las flechas son los elementos de $M$, la composición es $x\circ y=x\cdot y$ y la identidad es $e$.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-monoide).** De monoide a categoría: hay un solo objeto, así que toda pareja de flechas es componible, y $x\circ y=x\cdot y$ cae en $\operatorname{Hom}(\ast,\ast)=M$. La asociatividad y la identidad de la categoría son literalmente las del monoide. De categoría a monoide: si $\operatorname{Ob}=\{\ast\}$, la composición es una operación en $M=\operatorname{Hom}(\ast,\ast)$, asociativa por [(1.1)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-asoc) y con neutro $\operatorname{id}_\ast$ por [(1.2)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-unidad). Las dos construcciones se deshacen una a otra: cada una guarda el mismo conjunto, la misma operación y el mismo neutro. $\blacksquare$

∎

Un grupo $G$ es un monoide donde todo elemento tiene inverso; la categoría de un objeto que le corresponde se escribe $\mathbf BG$. En $\mathbf BG$ toda flecha es un isomorfismo, porque tiene una flecha inversa (los isomorfismos se estudian en el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)). Los grupos se repasan en [Grupos](https://aaramirez.github.io/mate-algebra/01-grupos.html).

**Observación 1.8** (La galería). **Un grupo como categoría $\mathbf BG$** (entra aquí; vuelve en los [caps. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html), donde sus funtores a $\mathbf{Set}$ son las acciones, y [7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html), donde el teorema de Cayley resulta ser un caso de Yoneda) es un solo objeto $\ast$ con una flecha por elemento del grupo.

*Diagrama: **Un monoide, dos dibujos.** Arriba, la tabla de multiplicar de $\mathbb Z/3$; debajo, la categoría de un objeto que le corresponde: los elementos son lazos sobre $\ast$, el neutro es la identidad y componer dos lazos es mirar la casilla de la tabla.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-5))

> **Laboratorio interactivo: La tabla de composición: llena la tabla de un monoide de tres elementos y mira cómo se vuelve una categoría de un objeto**
>
> Los elementos son $1$, $a$ y $b$, con $1$ neutro; tú decides los cuatro productos $aa$, $ab$, $ba$ y $bb$. La lectura comprueba la asociatividad en las 27 ternas, señala la primera que falla y, cuando hay categoría, dice si además es un grupo. El laboratorio arranca en $\mathbb Z/3$.
>
> Fila ∘ columna. La fila y la columna de 1 están fijas porque 1 es la identidad.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-2

**Observación 1.9** (La galería). **Los monoides de tres elementos $\{1,a,b\}$** (entran aquí; vuelven en el [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html), con Cayley): de las $3^4=81$ tablas posibles con $1$ neutro, **11** son asociativas, y salvo cambiar los nombres de $a$ y $b$ quedan **7** monoides distintos. El único grupo es $\mathbb Z/3$.

### Un orden es una categoría con a lo sumo una flecha entre dos objetos

Un **preorden** (*preorder*) es una relación $\le$ reflexiva y transitiva; si además $x\le y$ y $y\le x$ obligan $x=y$, es un **orden parcial** (*partial order*). Los órdenes están en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html).

**Proposición 1.10** (preórdenes y categorías delgadas). Una categoría es **delgada** (*thin*) si cada $\operatorname{Hom}(x,y)$ tiene a lo sumo un elemento. Dar un preorden sobre un conjunto $P$ es lo mismo que dar una categoría delgada con conjunto de objetos $P$: hay flecha $x\to y$ exactamente cuando $x\le y$.

**Demostración · [Proposición 1.10](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-preorden).** Dado el preorden, hay a lo sumo una flecha por par, así que la composición no tiene nada que elegir: de $x\le y$ y $y\le z$ sale $x\le z$ (transitividad), que es la única flecha posible $x\to z$; la reflexividad da las identidades. Las dos leyes de la categoría se cumplen solas, porque ambos miembros son flechas con los mismos extremos y solo hay una. Al revés, dada la categoría delgada, defina $x\le y$ si $\operatorname{Hom}(x,y)\ne\varnothing$: las identidades dan reflexividad y la composición da transitividad. Las dos construcciones son inversas. $\blacksquare$

∎

Un orden parcial es entonces una categoría delgada en la que dos objetos distintos no tienen flechas en ambos sentidos.

**Ejemplo 1.11** (los divisores de 12). $\operatorname{Div}(12)$ tiene por objetos $1,2,3,4,6,12$ y una flecha $a\to b$ si $a\mid b$. Con las identidades son **18 flechas**. El diagrama de Hasse (*Hasse diagram*) dibuja solo las 7 relaciones que no se deducen de otras: $1$–$2$, $1$–$3$, $2$–$4$, $2$–$6$, $3$–$6$, $4$–$12$ y $6$–$12$. Las $18-6-7=5$ restantes, como $1\to12$, existen como composiciones.

**Observación 1.12** (La galería). **$\operatorname{Div}(12)$** (entra aquí; vuelve en los [caps. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html), [5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html), donde el producto es el máximo común divisor, y [8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)) es la categoría donde casi todo se calcula a mano.

*Diagrama: **El dibujo y la categoría.** A la izquierda, el diagrama de Hasse de $\operatorname{Div}(12)$, con 7 aristas. A la derecha, todas las flechas entre objetos distintos: las 7 de Hasse y las 5 que aporta la composición. Con las 6 identidades son 18.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-6))

> **Laboratorio interactivo: El orden como categoría: dibuja un diagrama de Hasse y mira las flechas implícitas que agrega la transitividad**
>
> Toca un elemento y después otro para poner o quitar la arista «el primero es menor que el segundo». El laboratorio calcula la clausura reflexiva y transitiva y dibuja las flechas que la composición obliga a tener. El laboratorio arranca en $\operatorname{Div}(12)$: 6 objetos y 18 flechas.
>
> Toca un elemento y después otro: pone (o quita) la arista «el primero es menor que el segundo». Lo menor va abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-3

La práctica siguiente lo hace en código, en un módulo que los demás capítulos reutilizan.

### Práctica (en la terminal): Categorías finitas en Python: verificar y romper una categoría

Crea la carpeta del curso, con su entorno virtual, y guarda en ella `catfin.py`.

```
# Windows
mkdir $HOME\categorias
cd $HOME\categorias
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install numpy

# macOS y Linux
mkdir -p ~/categorias
cd ~/categorias
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy
```

En Windows, si PowerShell no deja activar el entorno, ejecuta antes `Set-ExecutionPolicy -Scope Process RemoteSigned`. Guarda este archivo como `catfin.py` en la carpeta:

```
"""Categorías finitas con diccionarios. Módulo del curso «Teoría de categorías» (lo crea el capítulo 1)."""
from itertools import product

class Categoria:
    """flechas: {nombre: (dominio, codominio)}; comp: {(g, f): g∘f}. Las identidades se llaman id_A y se agregan solas."""

    def __init__(self, objetos, flechas, comp):
        self.objetos = list(objetos)
        self.flechas = {f"id_{a}": (a, a) for a in self.objetos}
        self.flechas.update(flechas)
        self.comp = dict(comp)
        for f, (a, b) in self.flechas.items():
            self.comp.setdefault((f, f"id_{a}"), f)
            self.comp.setdefault((f"id_{b}", f), f)

    def dom(self, f):
        return self.flechas[f][0]

    def cod(self, f):
        return self.flechas[f][1]

    def hom(self, a, b):
        return [f for f, (x, y) in self.flechas.items() if (x, y) == (a, b)]

    def componibles(self):
        return [(g, f) for g, f in product(self.flechas, repeat=2) if self.dom(g) == self.cod(f)]

def verificar(c):
    """Devuelve la lista de fallos; vacía si es una categoría."""
    fallos = []
    for g, f in c.componibles():
        h = c.comp.get((g, f))
        if h is None:
            fallos.append(f"falta {g}∘{f}")
        elif c.flechas[h] != (c.dom(f), c.cod(g)):
            fallos.append(f"{g}∘{f} = {h} tiene mal los extremos")
    for f, (a, b) in c.flechas.items():
        if c.comp.get((f, f"id_{a}")) != f or c.comp.get((f"id_{b}", f)) != f:
            fallos.append(f"la identidad falla en {f}")
    if fallos:
        return fallos
    for h, g in c.componibles():
        for f in c.flechas:
            if c.cod(f) == c.dom(g) and c.comp[c.comp[h, g], f] != c.comp[h, c.comp[g, f]]:
                fallos.append(f"({h}∘{g})∘{f} ≠ {h}∘({g}∘{f})")
    return fallos

def triangulo():
    return Categoria("ABC", {"f": ("A", "B"), "g": ("B", "C"), "h": ("A", "C")}, {("g", "f"): "h"})

def orden(elementos, menor):
    """El orden parcial como categoría: una flecha a→b si menor(a, b)."""
    el = list(elementos)
    fl = {f"{a}→{b}": (a, b) for a in el for b in el if a != b and menor(a, b)}
    nombre = lambda a, b: f"id_{a}" if a == b else f"{a}→{b}"
    comp = {(nombre(b, c), nombre(a, b)): nombre(a, c)
            for a in el for b in el for c in el if menor(a, b) and menor(b, c)}
    return Categoria(el, fl, comp)

def divisores(n):
    return orden([d for d in range(1, n + 1) if n % d == 0], lambda a, b: b % a == 0)

def monoide(elementos, op, neutro):
    """El monoide como categoría de un objeto «*». El neutro es la identidad id_*."""
    nombre = lambda x: "id_*" if x == neutro else str(x)
    fl = {str(x): ("*", "*") for x in elementos if x != neutro}
    return Categoria("*", fl, {(nombre(x), nombre(y)): nombre(op(x, y)) for x in elementos for y in elementos})

if __name__ == "__main__":
    import sys
    sys.stdout.reconfigure(encoding="utf-8")
    for nombre, c in [("triángulo", triangulo()), ("divisores de 12", divisores(12)),
                      ("Z/3", monoide(range(3), lambda x, y: (x + y) % 3, 0))]:
        print(f"{nombre}: {len(c.objetos)} objetos, {len(c.flechas)} flechas, fallos: {verificar(c)}")
    roto = triangulo()
    del roto.comp["g", "f"]
    print("sin g∘f:", verificar(roto))
```

El archivo tiene tres partes. La clase `Categoria` guarda objetos, flechas con sus extremos y la tabla de composición, y agrega sola las identidades. La función `verificar` recorre los pares componibles, las identidades y las ternas, en el orden del diagrama de flujo, y devuelve la lista de fallos. Las funciones `triangulo`, `orden`, `divisores` y `monoide` construyen las categorías de este capítulo. Ejecútalo:

```
python catfin.py
```

1. Comprueba que salen 3, 6 y 1 objetos, con 6, 18 y 3 flechas, y ningún fallo; la última línea dice `sin g∘f: ['falta g∘f']`.
2. Abre Python (`python`) y rompe otra composición: `from catfin import *`, luego `c = divisores(12)`, `del c.comp["2→4", "1→2"]` y `verificar(c)`.
3. Ahora rompe la asociatividad sin borrar nada: `z = monoide(range(3), lambda x, y: (x + y) % 3, 0)`, después `z.comp["1", "1"] = "1"` y `verificar(z)`.

El programa fija la codificación de salida y puedes redirigirlo a un archivo.

**Qué observar:** el paso 2 devuelve exactamente `['falta 2→4∘1→2']`, la composición que quitaste. El paso 3 no borra nada y aun así devuelve cuatro ternas que incumplen la asociatividad, por ejemplo `(1∘1)∘2 ≠ 1∘(1∘2)`: una tabla completa y bien tipada puede no ser una categoría.

## Categorías de relaciones, de matrices y de caminos en un grafo

En las categorías que siguen las flechas **no son funciones**, y aun así se componen.

### Relaciones

Una **relación** (*relation*) de $A$ a $B$ es un subconjunto $R\subseteq A\times B$; se escribe $a\,R\,b$ (ver [relaciones](https://aaramirez.github.io/mate-logica-y-conjuntos/05-producto-cartesiano-y-relaciones.html)).

**Definición 1.13** (la categoría Rel). $\mathbf{Rel}$ tiene por objetos los conjuntos y por flechas $A\to B$ las relaciones de $A$ a $B$. Si $R:A\to B$ y $S:B\to C$, entonces $S\circ R=\{(a,c): \text{existe } b\in B \text{ con } a\,R\,b \text{ y } b\,S\,c\}$; la identidad de $A$ es la diagonal $\{(a,a)\}$.

**Proposición 1.14** (Rel es una categoría). La composición de relaciones es asociativa y la diagonal es su identidad.

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-rel-cat).** Sean $R:A\to B$, $S:B\to C$ y $T:C\to D$. Tanto $(a,d)\in T\circ(S\circ R)$ como $(a,d)\in(T\circ S)\circ R$ equivalen a «existen $b\in B$ y $c\in C$ con $a\,R\,b$, $b\,S\,c$ y $c\,T\,d$»: en un lado se agrupa primero el $b$ y en el otro el $c$, y el orden de dos «existe» no importa. Para la identidad, $(a,b)\in R\circ\Delta_A$ quiere decir que hay $a'$ con $a=a'$ y $a'\,R\,b$, o sea $a\,R\,b$; igual por el otro lado. $\blacksquare$

∎

Toda función da una relación (su gráfica), y la gráfica de $g\circ f$ es la composición de las gráficas, así que $\mathbf{Set}$ vive dentro de $\mathbf{Rel}$. Pero $\mathbf{Rel}$ tiene más: cada relación $R:A\to B$ tiene una **recíproca** (*converse*) $R^{-1}:B\to A$, aunque $R$ no sea una biyección. No es una inversa: $R^{-1}\circ R$ puede no ser la identidad.

### Matrices

**Definición 1.15** (la categoría Mat_K). $\mathbf{Mat}_K$ tiene por objetos los números $0,1,2,\dots$ y por flechas $n\to m$ las matrices de $m$ filas y $n$ columnas con entradas en el cuerpo $K$. La composición $B\circ A$ es el producto de matrices $BA$ y la identidad de $n$ es $I_n$.

La asociatividad y la identidad son las del producto de matrices. Aquí los objetos no son conjuntos de nada: son tamaños. Que $\mathbf{Mat}_K$ sea «la misma» categoría que la de los espacios de dimensión finita se precisa en el [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html).

*Diagrama: **Componer sin funciones.** Arriba, dos relaciones encadenadas: hay flecha de $a$ a $c$ si existe algún punto intermedio. Abajo, matrices: la composición de $2\to 3$ con $3\to 2$ es el producto, una matriz $2\times2$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-7))

### Caminos en un grafo

Un **grafo dirigido** (*directed graph*) tiene vértices y aristas $u\to v$, con lazos y aristas múltiples permitidos. No es una categoría: faltan las composiciones. La manera más barata de convertirlo en una es inventarlas como **caminos**.

**Definición 1.16** (categoría libre sobre un grafo). Los objetos son los vértices; las flechas $u\to v$ son los **caminos** (*paths*) finitos de aristas de $u$ a $v$, incluido el camino vacío de cada vértice. La composición es la concatenación: si $p$ va de $u$ a $v$ y $q$ de $v$ a $w$, entonces $q\circ p$ recorre $p$ y luego $q$. La identidad de $v$ es el camino vacío.

**Proposición 1.17** (la categoría libre es una categoría). Con la concatenación y los caminos vacíos, los caminos de un grafo forman una categoría.

**Demostración · [Proposición 1.17](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-libre-cat).** Un camino de $u$ a $v$ es una sucesión $(a_1,\dots,a_k)$ de aristas donde el final de cada una es el principio de la siguiente, con $a_1$ desde $u$ y $a_k$ hasta $v$. Concatenar dos caminos que encajan vuelve a dar un camino. La concatenación de sucesiones es asociativa, y concatenar con la sucesión vacía no cambia nada. $\blacksquare$

∎

**Ejemplo 1.18** (el grafo Q). $Q$ tiene vértices $1,2,3$ y aristas $a:1\to2$, $b:2\to3$, $c:1\to3$. Sus caminos son los 3 vacíos, $a$, $b$, $c$ y $b\circ a$: **7** flechas. Ojo: $c$ y $b\circ a$ van de $1$ a $3$ y son flechas **distintas**, porque en una categoría libre no se identifica nada.

**Proposición 1.19** (contar caminos). Sea $M$ la **matriz de adyacencia** (*adjacency matrix*) del grafo, con $M_{uv}$ el número de aristas $u\to v$. El número de caminos de longitud $n$ de $u$ a $v$ es $(M^n)_{uv}$.

**Demostración · [Proposición 1.19](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-conteo).** Inducción en $n$. Para $n=0$, $M^0=I$: un camino vacío de $u$ a $u$ y ninguno entre vértices distintos. Un camino de longitud $n+1$ de $u$ a $v$ es un camino de longitud $n$ de $u$ a algún $w$ seguido de una arista $w\to v$, de manera única; luego el número es $\sum_w(M^n)_{uw}M_{wv}=(M^{n+1})_{uv}$. $\blacksquare$

∎

**Observación 1.20** (La galería). **El grafo $Q$** (entra aquí; vuelve en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) tiene 7 caminos. Si se le añade la arista $d:3\to1$, aparece un ciclo y hay infinitos: por longitud $0,1,2,\dots,8$ hay $3,4,5,7,9,12,16,21,28$.

*Diagrama: **De grafo a categoría.** Arriba, el grafo $Q$ con sus 3 aristas y, junto a él, las 7 flechas de la categoría libre, donde $c$ y $b\circ a$ siguen siendo distintas. Debajo, el número de caminos por longitud cuando se cierra el ciclo con $d$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-8))

> **Laboratorio interactivo: Caminos en un grafo: elige un grafo dirigido y mira la categoría libre que genera**
>
> Elige el grafo y construye un camino tocando aristas, una tras otra. La lectura escribe el camino como composición, cuenta cuántos caminos hay de cada longitud y dice si la categoría libre es finita. El laboratorio arranca en $Q$, con sus 7 caminos.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-4

## Construcciones: la categoría opuesta, el producto de categorías y las categorías coma

Dadas categorías, hay recetas para fabricar otras.

### La opuesta

**Definición 1.21** (categoría opuesta). La **categoría opuesta** (*opposite category*) $\mathcal C^{op}$ tiene los mismos objetos y $\operatorname{Hom}_{\mathcal C^{op}}(A,B)=\operatorname{Hom}_{\mathcal C}(B,A)$. Si $f:B\to A$ en $\mathcal C$, escribimos $f^{op}:A\to B$. La composición es

$$
f^{op}\circ g^{op}=(g\circ f)^{op},\tag{1.3}
$$

con $\operatorname{id}_A^{op}$ como identidad.

**Proposición 1.22** (la opuesta es una categoría). $\mathcal C^{op}$ es una categoría y $(\mathcal C^{op})^{op}=\mathcal C$.

**Demostración · [Proposición 1.22](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-op-cat).** Los extremos cuadran: con $f:A\to B$ y $g:B\to C$ en $\mathcal C$, $g^{op}:C\to B$ y $f^{op}:B\to A$, así que $f^{op}\circ g^{op}:C\to A$, igual que $(g\circ f)^{op}$. Asociatividad: por [(1.3)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-op) aplicada dos veces, $f^{op}\circ(g^{op}\circ h^{op})=((h\circ g)\circ f)^{op}$ y $(f^{op}\circ g^{op})\circ h^{op}=(h\circ(g\circ f))^{op}$, iguales por la asociatividad de $\mathcal C$. Identidad: $f^{op}\circ\operatorname{id}_B^{op}=(\operatorname{id}_B\circ f)^{op}=f^{op}$, e igual por el otro lado. Voltear dos veces devuelve objetos, flechas y composición originales. $\blacksquare$

∎

No se invierte ninguna función: $f^{op}$ es la misma $f$, leída al revés. Si $\mathcal C$ es un preorden, $\mathcal C^{op}$ es el orden contrario; en $\operatorname{Div}(12)^{op}$ hay flecha $x\to y$ cuando $y\mid x$. Para un monoide, $(\mathbf BM)^{op}$ es el monoide con el producto $x\ast y=yx$.

### El producto

**Definición 1.23** (producto de categorías). $\mathcal C\times\mathcal D$ tiene por objetos los pares $(C,D)$ y por flechas $(C,D)\to(C',D')$ los pares $(f,g)$ con $f:C\to C'$ y $g:D\to D'$. Se compone componente a componente: $(f',g')\circ(f,g)=(f'\circ f,\ g'\circ g)$, con identidad $(\operatorname{id}_C,\operatorname{id}_D)$.

Las leyes se cumplen porque cada componente las cumple. Contar es fácil: $\mathcal T\times\mathcal T$ tiene $3\cdot3=9$ objetos y $6\cdot6=36$ flechas. Y $\operatorname{Div}(12)$ es el producto de la cadena $\{1,2,4\}$ por la cadena $\{1,3\}$: la flecha $(d,e)\to(d',e')$ existe si $d\mid d'$ y $e\mid e'$, y corresponde a $d\,e\mid d'e'$, porque $12=4\cdot3$ con $4$ y $3$ coprimos. Se cuentan $6\cdot3=18$ flechas, las de antes.

### Categorías coma

Fijado un objeto $X$, las flechas que llegan a $X$ forman una categoría.

**Definición 1.24** (categoría rebanada). La **categoría rebanada** (*slice category*) $\mathcal C/X$ tiene por objetos las flechas $u:A\to X$, y por flechas de $u$ a $v:B\to X$ las $k:A\to B$ de $\mathcal C$ con $v\circ k=u$. Se componen como en $\mathcal C$. La **categoría bajo $X$** (*coslice category*) $X/\mathcal C$ es la misma idea con las flechas que salen de $X$: los objetos son $u:X\to A$ y las flechas $k:A\to B$ con $k\circ u=v$. En rigor, cada flecha es la terna $(k,u,v)$, para que tenga un solo dominio.

**Proposición 1.25** (la rebanada es una categoría). $\mathcal C/X$ es una categoría.

**Demostración · [Proposición 1.25](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-rebanada-cat).** Si $k:u\to v$ y $l:v\to w$ (con $w:C\to X$), entonces $w\circ(l\circ k)=(w\circ l)\circ k=v\circ k=u$, así que $l\circ k:u\to w$. La identidad $\operatorname{id}_A$ cumple $u\circ\operatorname{id}_A=u$, luego es flecha de $u$ a $u$. Asociatividad e identidad son las de $\mathcal C$. $\blacksquare$

∎

En $\mathbf{Set}/I$, un objeto es un conjunto $A$ repartido en «cajones» indexados por $I$ (la fibra $u^{-1}(i)$): equivale a una familia de conjuntos indexada por $I$. En $1/\mathbf{Set}$ los objetos son los **conjuntos con un punto marcado**. En un preorden, $\mathcal C/x$ es el conjunto de los elementos que están por debajo de $x$: $\operatorname{Div}(12)/4$ tiene los objetos $1,2,4$ y 6 flechas. Y $\mathcal T/C$ tiene tres objetos ($h$, $g$ e $\operatorname{id}_C$) y 6 flechas: las tres identidades, $f:h\to g$, $g:g\to\operatorname{id}_C$ y $h:h\to\operatorname{id}_C$.

La forma general es la **categoría coma** (*comma category*) $(F\downarrow G)$, que usa dos funtores $F:\mathcal A\to\mathcal C$ y $G:\mathcal B\to\mathcal C$ (un **funtor** asigna objetos y flechas respetando composición e identidades; [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): los objetos son ternas $(A,B,u:FA\to GB)$ y las flechas, pares $(a,b)$ con $u'\circ Fa=Gb\circ u$, que se componen par a par. La rebanada es el caso en que $F$ es la identidad y $G$ elige el objeto $X$.

*Diagrama: **Tres construcciones.** Arriba, la opuesta del triángulo: las mismas tres flechas, al revés. En el centro, el producto de dos cadenas, que es $\operatorname{Div}(12)$. Abajo, un objeto de la rebanada es una flecha a $X$ y una flecha entre dos objetos es un triángulo que conmuta.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-9))

> **Laboratorio interactivo: Dar vuelta las flechas: aplica «opuesta» a cualquier categoría dibujada y mira qué se convierte en qué**
>
> Elige una categoría y aprieta «Dar vuelta». Cada flecha cambia de sentido (y de nombre, si lo lleva escrito), y la lectura traduce cada composición a la de la opuesta, con la regla [(1.3)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-op). Toca un objeto para ver qué flechas salen y llegan, antes y después.
>
> Toca un objeto para ver qué flechas salen y llegan. Las identidades no se dibujan.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-5

## Tamaño: categorías pequeñas, localmente pequeñas y grandes

$\mathbf{Set}$ tiene por objetos «todos los conjuntos», y esa colección no es un conjunto.

**Proposición 1.26** (no hay un conjunto de todos los conjuntos). No existe un conjunto $U$ cuyos elementos sean todos los conjuntos.

**Demostración · [Proposición 1.26](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-no-conjunto).** Si existiera, cada subconjunto de $U$ sería un conjunto y por lo tanto un elemento de $U$: $\mathcal P(U)\subseteq U$. La inclusión sería una función inyectiva $\mathcal P(U)\to U$, que contradice el teorema de Cantor ($\lvert\mathcal P(U)\rvert>\lvert U\rvert$). $\blacksquare$

∎

Por eso se habla de **clases** (*classes*), colecciones definidas por una propiedad que no siempre son conjuntos; las paradojas que obligan a distinguirlas están en [Paradojas y los axiomas de Zermelo-Fraenkel](https://aaramirez.github.io/mate-logica-y-conjuntos/11-paradojas-y-zfc.html). Otra salida, equivalente para nuestros fines, es fijar un **universo** (*universe*) de Grothendieck y llamar «pequeño» a lo que está dentro.

**Definición 1.27** (tamaño de una categoría). $\mathcal C$ es **pequeña** (*small*) si $\operatorname{Ob}\mathcal C$ es un conjunto y cada $\operatorname{Hom}(A,B)$ es un conjunto; es **localmente pequeña** (*locally small*) si cada $\operatorname{Hom}(A,B)$ es un conjunto, aunque los objetos formen una clase; y es **grande** (*large*) si no es pequeña.

| Categoría | Pequeña | Localmente pequeña |
|---|---|---|
| $\mathcal T$, $\operatorname{Div}(12)$, $\mathbf BG$, la libre sobre $Q$ | sí | sí |
| $\mathbf{Set}$, $\mathbf{Grp}$, $\mathbf{Ring}$, $\mathbf{Top}$, $\mathbf{Vect}_K$, $\mathbf{Rel}$ | no | sí |
| $\mathbf{Mat}_K$ | sí | sí |
| $\mathbf{Tip}$ | sí, si los tipos forman un conjunto | sí |

$\mathbf{Set}$ es localmente pequeña porque las funciones $A\to B$ son un subconjunto de $\mathcal P(A\times B)$. Y es grande por [Proposición 1.26](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-no-conjunto). En este curso, salvo que se diga otra cosa, las categorías son localmente pequeñas. El tamaño importa cuando se arman categorías de categorías ($\mathbf{Cat}$, [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)), en Yoneda ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)) y en el teorema del funtor adjunto ([cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)).

*Diagrama: **Tres tamaños.** Las categorías pequeñas están dentro de las localmente pequeñas, y éstas dentro de todas; las grandes siguen siendo localmente pequeñas. Los ejemplos del capítulo colocados en su sitio; fuera del recuadro azul quedan las categorías en las que algún Hom ya es una clase.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-10))

> **En la práctica.** Un sistema de tipos, una base de datos o una tubería de datos (*data pipeline*) son categorías en potencia: los tipos o tablas son objetos, las funciones o claves foráneas (*foreign keys*) son flechas, y el requisito de componer sin ambigüedad es la asociatividad. CQL usa exactamente esta lectura para mover datos entre esquemas, y Catlab.jl para componer modelos. El vocabulario sirve cuando necesitas decir qué operación se puede encadenar con cuál.

## Ejercicios

**Ejercicio 1.1** ★☆☆. ¿Cuántas flechas tiene $\operatorname{Div}(30)$, contando identidades? ¿Y $\mathcal T\times\operatorname{Div}(12)$?

**Pista.** En $\operatorname{Div}(n)$ cuenta, para cada $d$, sus divisores. En el producto multiplica.

**Solución.** $\operatorname{Div}(30)$ tiene los 8 divisores $1,2,3,5,6,10,15,30$; cada divisor con $k$ primos distintos tiene $2^k$ divisores, así que hay $1+3\cdot2+3\cdot4+8=27$ flechas (es $3^3$, porque es el producto de tres cadenas de 2 elementos, cada una con 3 flechas). $\mathcal T\times\operatorname{Div}(12)$ tiene $6\cdot18=108$ flechas.

**Ejercicio 1.2** ★☆☆. Di cuáles de estas colecciones son categorías, con la composición usual: (a) conjuntos y funciones inyectivas; (b) conjuntos y funciones no inyectivas; (c) conjuntos finitos y funciones sobreyectivas; (d) grupos y homomorfismos con núcleo trivial.

**Pista.** Mira la identidad y si la composición se queda dentro.

**Solución.** (a) Sí: la identidad es inyectiva y la composición de inyectivas lo es. (b) No: la identidad de un conjunto es inyectiva, así que un objeto quedaría sin identidad. (c) Sí, por el mismo motivo que (a). (d) Sí: núcleo trivial es lo mismo que inyectivo, así que es el caso (a) restringido a grupos.

**Ejercicio 1.3** ★★☆. Con $\{1,a,b\}$ y $1$ neutro, considera la tabla $aa=b$, $ab=1$, $ba=a$, $bb=a$. Demuestra que no es un monoide.

**Pista.** Prueba la terna $(a,a,a)$.

**Solución.** $(aa)a=ba=a$, pero $a(aa)=ab=1$. Como $a\ne1$, la operación no es asociativa. El laboratorio 2 encuentra 6 ternas que fallan de las 27.

**Ejercicio 1.4** ★★☆. Sean $R=\{(1,a),(1,b),(2,b)\}$ de $\{1,2\}$ a $\{a,b\}$ y $S=\{(a,x),(b,y)\}$ de $\{a,b\}$ a $\{x,y\}$. Calcula $S\circ R$ y demuestra que si $f,g$ son funciones, la gráfica de $g\circ f$ es la composición de las gráficas.

**Pista.** Para la segunda parte, el intermediario $b$ es obligado: $b=f(a)$.

**Solución.** $S\circ R=\{(1,x),(1,y),(2,y)\}$: $1$ llega a $x$ por $a$ y a $y$ por $b$; $2$ solo llega a $y$. Para funciones: $(a,c)$ está en la composición de las gráficas si hay $b$ con $b=f(a)$ y $c=g(b)$; ese $b$ existe y es único, y la condición equivale a $c=g(f(a))$, o sea $(a,c)$ en la gráfica de $g\circ f$.

**Ejercicio 1.5** ★★☆. En $Q$ con la arista $d:3\to1$, escribe la matriz de adyacencia, comprueba que hay 7 caminos de longitud 3 y demuestra que hay infinitos caminos en total.

**Pista.** Calcula $M^3$ y suma sus entradas; para lo segundo busca un ciclo.

**Solución.** Con filas y columnas $1,2,3$: $M=\begin{pmatrix}0&1&1\\0&0&1\\1&0&0\end{pmatrix}$. Entonces $M^3=\begin{pmatrix}1&1&1\\0&1&1\\1&0&1\end{pmatrix}$, cuyas entradas suman $7$. Hay infinitos caminos porque $d\circ c$ es un ciclo $1\to1$ de longitud 2, y sus potencias $(d\circ c)^k$ son caminos de longitud $2k$, todos distintos.

**Ejercicio 1.6** ★★☆. Sea $\mathbf{Ring}$ la categoría de anillos con $1$. Demuestra que $\mathbb Z/\mathbf{Ring}$ tiene los mismos objetos y flechas que $\mathbf{Ring}$, en un sentido que debes precisar.

**Pista.** ¿Cuántos homomorfismos de anillos hay de $\mathbb Z$ en un anillo $R$?

**Solución.** Un homomorfismo $\mathbb Z\to R$ debe mandar $1\mapsto1_R$ y por la suma $n\mapsto n\cdot1_R$, así que hay exactamente uno, $u_R$. Cada objeto de $\mathbb Z/\mathbf{Ring}$ es un par $(R,u_R)$, que se identifica con $R$. Una flecha $k:u_R\to u_S$ es un homomorfismo $k:R\to S$ con $k\circ u_R=u_S$, condición que se cumple sola, porque $k\circ u_R$ es un homomorfismo $\mathbb Z\to S$ y solo hay uno. Objetos y flechas se corresponden uno a uno y la composición es la misma.

**Ejercicio 1.7** ★★★. Sea $\mathcal L$ la categoría libre sobre un grafo $\Gamma$ y $\mathcal C$ una categoría. Da a cada vértice $v$ un objeto $Fv$ y a cada arista $a:u\to v$ una flecha $Fa:Fu\to Fv$. Demuestra que hay **una sola** manera de extender esta asignación a todos los caminos de modo que identidades vayan a identidades y composiciones a composiciones.

**Pista.** Un camino de longitud $k$ es la composición de sus $k$ aristas.

**Solución.** Existencia: define $F$ del camino vacío en $v$ como $\operatorname{id}_{Fv}$, y de $(a_1,\dots,a_k)$ como $Fa_k\circ\dots\circ Fa_1$ (sin paréntesis, por asociatividad). Los extremos encajan porque los de las aristas encajan. Al concatenar dos caminos, el producto de flechas se concatena, así que $F(q\circ p)=Fq\circ Fp$, también cuando uno es vacío (por la ley de identidad). Unicidad: el camino $(a_1,\dots,a_k)$ es $a_k\circ\dots\circ a_1$ en $\mathcal L$, así que cualquier extensión que respete composición e identidades está obligada a dar la fórmula anterior. Esa es la propiedad universal de la categoría libre, que reaparece en los [caps. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) y [8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html).

**Ejercicio 1.8** ★★★. Demuestra que $(\mathcal C\times\mathcal D)^{op}$ y $\mathcal C^{op}\times\mathcal D^{op}$ tienen los mismos objetos, flechas y composición.

**Pista.** Escribe qué es una flecha $(C,D)\to(C',D')$ a cada lado.

**Solución.** Los objetos son los pares $(C,D)$ en los dos. Una flecha $(C,D)\to(C',D')$ en $(\mathcal C\times\mathcal D)^{op}$ es una flecha $(C',D')\to(C,D)$ de $\mathcal C\times\mathcal D$, es decir, un par $f:C'\to C$, $g:D'\to D$; y eso es un par $(f^{op},g^{op})$, o sea una flecha de $\mathcal C^{op}\times\mathcal D^{op}$. La composición en ambos lados es la de $\mathcal C$ y $\mathcal D$ con el orden invertido en cada componente, por [(1.3)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-op) y la definición de producto. Las identidades coinciden.

## Con la IA

### Prompt para la IA: Ponme a prueba con categorías

```
Dame una colección de objetos y flechas (con algunas composiciones ya definidas) y pregúntame si es una categoría. Yo diré qué falta: composiciones, identidades o asociatividad. Corrige mi respuesta sin resolverla por mí y da otro caso más difícil cuando acierte.
```

### Prompt para la IA: Revisa mi demostración de que algo es una categoría

```
Te voy a pasar la definición de una categoría que inventé (objetos, flechas, composición e identidades) y mi demostración de las dos leyes. Revisa que las composiciones tengan los extremos correctos, que las identidades estén en la categoría y que la asociatividad no use nada que no haya demostrado. Señala el primer error.
```

## La idea clave

Para tener una categoría no hace falta que los objetos tengan elementos ni que las flechas sean funciones: basta con poder componer. Los conjuntos, los grupos, los espacios y los tipos lo son; también un orden, un monoide, las relaciones, las matrices y los caminos de un grafo. Voltear las flechas, multiplicar categorías o mirar las que llegan a un objeto fabrica categorías nuevas sin demostrar de nuevo las leyes desde cero. **Una categoría es cualquier cosa con flechas que se componen de manera asociativa y tienen identidades.**

## Pruébate

### Pruébate

- **¿Cuándo está definida $g\circ f$?**
  Respuesta: Cuando el codominio de $f$ es el dominio de $g$.
- **¿Por qué un grupo se puede ver como una categoría?**
  Respuesta: Con un solo objeto y una flecha por elemento; la composición es el producto del grupo y el neutro es la identidad.
- **¿Cuántas flechas tiene $\operatorname{Div}(12)$ contando identidades, y cuántas aristas su diagrama de Hasse?**
  Respuesta: 18 flechas y 7 aristas.
- **En la categoría libre sobre $Q$, ¿son $c$ y $b\circ a$ la misma flecha?**
  Respuesta: No: son dos caminos distintos de 1 a 3; no se identifica nada.
- **¿Qué es $f^{op}$?**
  Respuesta: La misma flecha $f:B\to A$ de $\mathcal C$, vista como $A\to B$; no es una inversa.
- **¿Es $\mathbf{Set}$ una categoría pequeña?**
  Respuesta: No: sus objetos no forman un conjunto, aunque cada $\operatorname{Hom}(A,B)$ sí.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace que `seq` en Haskell distinga `undefined` de `\x -> undefined`, y por qué eso rompe la ley de identidad en la «categoría» de los tipos de Haskell?
   Pista: busca «Hask is not a category seq».
2. ¿Qué es un grupoide (*groupoid*) y qué relación tiene con las categorías de un objeto donde toda flecha es invertible?
   Pista: busca «groupoid category theory».
3. ¿Qué pide un universo de Grothendieck y qué axioma de teoría de conjuntos garantiza que existen?
   Pista: busca «Grothendieck universe inaccessible cardinal».
4. ¿Qué es una categoría enriquecida (*enriched category*), donde los Hom son objetos de otra categoría y no conjuntos?
   Pista: busca «enriched category».
5. ¿Qué es una 2-categoría, donde además hay flechas entre flechas?
   Pista: busca «2-category».

## Para saber más

### Para saber más

- [Category (mathematics)](https://en.wikipedia.org/wiki/Category_%28mathematics%29) · la definición, ejemplos y la historia, en inglés
- [Basic Category Theory, de Tom Leinster](https://arxiv.org/abs/1612.09375) · libro introductorio de acceso libre, en inglés
- [Category, en el nLab](https://ncatlab.org/nlab/show/category) · la definición y sus variantes, en inglés
- [Category Theory, Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/category-theory/) · historia y sentido filosófico, en inglés
- [Comma category](https://en.wikipedia.org/wiki/Comma_category) · la categoría coma general y sus casos, en inglés
- [Free category](https://en.wikipedia.org/wiki/Free_category) · la categoría libre sobre un grafo, en inglés
- [Samuel Eilenberg en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Eilenberg/) · vida y obra, en inglés
- [Saunders Mac Lane en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/MacLane/) · vida y obra, en inglés
- [Category en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Category/Basic.html) · la definición tal como está en el asistente de demostración Lean, en inglés
- [Control.Category](https://hackage.haskell.org/package/base/docs/Control-Category.html) · la clase de categorías en la biblioteca base de Haskell, en inglés

---

# Morfismos especiales, objetos universales y dualidad

*En conjuntos se dice «inyectiva» mirando elementos. En una categoría no hay elementos que mirar, solo flechas y composición, y aun así se puede decir cuándo una flecha no pierde información, cuándo dos objetos son el mismo y cuándo un objeto es especial frente a todos los demás. Este capítulo define monomorfismos, epimorfismos, isomorfismos, secciones y retracciones, demuestra qué son en conjuntos, grupos, espacios y tipos, presenta los objetos iniciales y terminales y los elementos generalizados, y termina con el principio de dualidad, que entrega un teorema nuevo por cada uno demostrado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) quedó el lenguaje: objetos, flechas, una composición asociativa e identidades. Con tan poco material parece que no se puede decir casi nada de una flecha concreta, porque no hay elementos ni fórmulas. Sí se puede: se dice **cómo se comporta al componerla con las demás**. Esa es la manera de hablar de todo el curso. Aquí se aplica a las primeras propiedades, se reconoce cada una en los cuatro mundos ($\mathbf{Set}$, $\mathbf{Grp}$, $\mathbf{Top}$ y $\mathbf{Tip}$) y se ve que casi todo viene de a pares.

## Isomorfismos: la noción correcta de «el mismo»

> **Imagínalo así.** Dos planos de una red de metro pueden tener las estaciones dibujadas en lugares distintos y con letras distintas, y ser el mismo plano: hay una manera de traducir estaciones de uno al otro, y otra de volver, sin que se pierda ni se invente ninguna conexión. Lo que importa no es que las estaciones se llamen igual, sino que se pueda ir y volver respetando la estructura.

**Definición 2.1** (isomorfismo). Una flecha $f:A\to B$ es un **isomorfismo** (*isomorphism*) si existe $g:B\to A$ con

$$
g\circ f=\operatorname{id}_A,\quad f\circ g=\operatorname{id}_B .\tag{2.1}
$$

La flecha $g$ es una **inversa** (*inverse*) de $f$. Si hay un isomorfismo $A\to B$, los objetos son **isomorfos** (*isomorphic*) y se escribe $A\cong B$.

Las dos igualdades hacen falta: una sola dice bastante menos, como se ve en la sección sobre secciones y retracciones.

*Diagrama: **Ida y vuelta.** Dos objetos con una flecha $f$ de $A$ a $B$ y otra $g$ de vuelta. Los dos recorridos cerrados son la identidad: salir de $A$, ir a $B$ y volver es no moverse, y lo mismo desde $B$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-1))

**Proposición 2.2** (unicidad de identidades e inversas). (a) Cada objeto tiene una sola identidad. (b) Si $f$ tiene una inversa, es única y se escribe $f^{-1}$. (c) Las identidades son isomorfismos, $(f^{-1})^{-1}=f$, y si $f:A\to B$ y $k:B\to C$ son isomorfismos, $k\circ f$ lo es, con $(k\circ f)^{-1}=f^{-1}\circ k^{-1}$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-inversa-unica).** (a) Es la proposición del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html): si $e$ y $e'$ son identidades de $A$, entonces $e=e\circ e'=e'$: la primera igualdad usa que $e'$ es identidad y la segunda que $e$ lo es. (b) Sean $g$ y $g'$ inversas de $f$. Por asociatividad,

$$
g=g\circ\operatorname{id}_B=g\circ(f\circ g')=(g\circ f)\circ g'=\operatorname{id}_A\circ g'=g'.
$$

(c) $\operatorname{id}_A$ es su propia inversa; las ecuaciones [(2.1)](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#eq:cat02-iso) son simétricas en $f$ y $g$, así que $g=f^{-1}$ tiene inversa $f$. Para la composición, $(f^{-1}\circ k^{-1})\circ(k\circ f)=f^{-1}\circ(k^{-1}\circ k)\circ f=f^{-1}\circ f=\operatorname{id}_A$, y del otro lado igual, $(k\circ f)\circ(f^{-1}\circ k^{-1})=\operatorname{id}_C$. $\blacksquare$

∎

Por (c), «ser isomorfos» es reflexivo, simétrico y transitivo: una relación de equivalencia. En los cuatro mundos se ve así.

**Conjuntos.** Los isomorfismos son las biyecciones. Si $f$ tiene inversa, $f(a)=f(a')$ implica $a=g(f(a))=g(f(a'))=a'$, y todo $b$ es $f(g(b))$. Si $f$ es biyectiva, la función que manda cada $b$ a su única preimagen cumple [(2.1)](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#eq:cat02-iso).

**Grupos.** Son los homomorfismos biyectivos: la inversa de uno de ellos respeta el producto, porque $f\big(f^{-1}(x)f^{-1}(y)\big)=xy$ y aplicando $f^{-1}$ sale $f^{-1}(xy)=f^{-1}(x)f^{-1}(y)$ (los [homomorfismos](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) son de Álgebra abstracta).

**Espacios.** Son los **homeomorfismos** (*homeomorphisms*): continuas, biyectivas y con inversa continua. La última condición no sale gratis. La función $[0,1)\to S^1$, $t\mapsto e^{2\pi it}$, es continua y biyectiva, pero $S^1$ es compacto y $[0,1)$ no, así que no son homeomorfos ([compacidad](https://aaramirez.github.io/mate-topologia/08-compacidad.html)).

**Tipos.** Son dos funciones del lenguaje inversas entre sí. Por ejemplo, el tipo de los pares `(a, b)` es isomorfo a `(b, a)`, con `swap` de ida y de vuelta, y `Either () ()` es isomorfo a `Bool` ([tipos algebraicos](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html)). Que exista la inversa como función matemática no basta: hay que poder escribirla.

**Observación 2.3** (La galería). **$\operatorname{Div}(12)$** (entró en el cap. 1): los divisores $1,2,3,4,6,12$, con una flecha $a\to b$ cuando $a$ divide a $b$. Son 18 flechas contando las identidades. Sus únicos isomorfismos son las 6 identidades: un isomorfismo $a\to b$ pide una flecha de vuelta, o sea $a\mid b$ y $b\mid a$, y entonces $a=b$.

Un isomorfismo es la noción correcta de «el mismo» porque todo lo que se diga con flechas se traslada por él: si $u:A\cong A'$, las flechas que entran o salen de $A'$ se corresponden con las de $A$ componiendo con $u$ o $u^{-1}$, y la composición se conserva. Por eso los objetos se describen «salvo isomorfismo» (*up to isomorphism*).

## Monomorfismos y epimorfismos: inyectivo y sobreyectivo sin elementos

«Inyectiva» dice que no hay dos elementos con la misma imagen. Sin elementos, la idea se traslada a flechas: en lugar de dos puntos, se toman dos flechas que llegan a $A$, y se pregunta si $f$ puede confundirlas.

**Definición 2.4** (monomorfismo y epimorfismo). Una flecha $f:A\to B$ es un **monomorfismo** (*monomorphism*, o **mono**) si para todo objeto $T$ y todo par $g,h:T\to A$,

$$
f\circ g=f\circ h\ \Longrightarrow\ g=h .\tag{2.2}
$$

Es un **epimorfismo** (*epimorphism*, o **epi**) si para todo objeto $W$ y todo par $g,h:B\to W$,

$$
g\circ f=h\circ f\ \Longrightarrow\ g=h .\tag{2.3}
$$

En palabras: un mono se cancela por la izquierda y un epi se cancela por la derecha.

*Diagrama: **Las dos cancelaciones.** Arriba, el caso mono: dos flechas paralelas $g$ y $h$ entran a $A$ y después va $f$; si los dos recorridos compuestos coinciden, $g=h$. Abajo, el caso epi: primero va $f$ y luego dos flechas paralelas salen de $B$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-2))

Para **refutar** basta un par: dos flechas distintas con la misma composición. Para **demostrar** hay que razonar sobre todos los pares posibles. Prueba las dos cosas antes de seguir.

**Observación 2.5** (La galería). El laboratorio adelanta dos piezas de la galería: los grupos pequeños $\mathbb Z/2$, $\mathbb Z/3$, $\mathbb Z/4$ (enteros módulo 2, 3 y 4) y $S_3$ (las permutaciones de tres cosas), que entran en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html), y los conjuntos $A=\{1,2,3\}$ y $B=\{x,y\}$, que entran en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html).

> **Laboratorio interactivo: ¿Mono o epi? Elige una flecha en Set, Grp, Ring o Top y prueba pares de flechas paralelas hasta que el laboratorio confirme o refute**
>
> Elige la categoría, la flecha $f$ y la pregunta. Para «mono», $g$ y $h$ llegan al dominio de $f$ desde un objeto de prueba ($1$, $\mathbb Z$, $\mathbb Z[x]$ o el punto, según el mundo); para «epi», salen del codominio hacia un objeto $W$ que eliges. Pulsa «Probar este par»: si $g\neq h$ dan la misma composición, $f$ queda refutada. Tras tres pares distintos (o todos, si hay menos) puedes pedir «Revisar todos los pares», que confirma o avisa de que aún hay un par que la refuta. La primera flecha de $\mathbf{Set}$ es de $A=\{1,2,3\}$ a $B=\{x,y\}$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-lab-1

Ahora las propiedades generales, que valen en cualquier categoría.

**Proposición 2.6** (iso, mono, epi y composición). (a) Todo isomorfismo es mono y epi. (b) Si $f$ y $k$ son monos, $k\circ f$ es mono; si $k\circ f$ es mono, $f$ es mono. (c) Si $f$ y $k$ son epis, $k\circ f$ es epi; si $k\circ f$ es epi, $k$ es epi.

**Demostración · [Proposición 2.6](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-composicion).** (a) Si $f\circ g=f\circ h$, componiendo a la izquierda con $f^{-1}$ queda $g=h$; si $g\circ f=h\circ f$, componiendo a la derecha con $f^{-1}$, también. (b) Si $(k\circ f)\circ g=(k\circ f)\circ h$, por asociatividad $k\circ(f\circ g)=k\circ(f\circ h)$; como $k$ es mono, $f\circ g=f\circ h$, y como $f$ es mono, $g=h$. Para la segunda parte: si $f\circ g=f\circ h$, entonces $(k\circ f)\circ g=(k\circ f)\circ h$ y $g=h$. (c) Si $g\circ(k\circ f)=h\circ(k\circ f)$, entonces $(g\circ k)\circ f=(h\circ k)\circ f$, de donde $g\circ k=h\circ k$ ($f$ epi) y $g=h$ ($k$ epi). Si $g\circ k=h\circ k$, se compone con $f$ a la derecha y se usa que $k\circ f$ es epi. $\blacksquare$

∎

La recíproca de (a) es falsa en general: **mono y epi no implica iso**. $\operatorname{Div}(12)$ lo muestra de una vez: entre dos divisores hay a lo más una flecha, así que dos flechas paralelas siempre son iguales y **toda** flecha es mono y epi, aunque solo las identidades sean isos. Lo mismo pasa en todo orden visto como categoría ([órdenes](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)).

**Teorema 2.7** (en Set, mono es inyectiva y epi es sobreyectiva). Una función $f:A\to B$ es mono si y solo si es inyectiva, y es epi si y solo si es sobreyectiva.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-set).** **Mono.** Si $f$ es inyectiva y $f\circ g=f\circ h$, para cada $t\in T$ se tiene $f(g(t))=f(h(t))$, luego $g(t)=h(t)$. Si $f$ es mono y $f(a)=f(a')$, sean $g,h:\{\ast\}\to A$ las funciones con valor $a$ y $a'$: $f\circ g=f\circ h$, así que $g=h$ y $a=a'$.

**Epi.** Si $f$ es sobreyectiva y $g\circ f=h\circ f$, cada $b\in B$ es $f(a)$ y $g(b)=g(f(a))=h(f(a))=h(b)$. Si $f$ no es sobreyectiva, hay $b_0$ fuera de la imagen. Sean $g,h:B\to\{0,1\}$ con $g$ constante $0$ y $h$ igual a $1$ en $b_0$ y $0$ en el resto. Son distintas y $g\circ f=h\circ f=0$: $f$ no es epi. $\blacksquare$

∎

En $\mathbf{Grp}$ la parte mono usa el mismo truco con $\mathbb Z$ en lugar del punto; la parte epi pide una idea nueva.

**Teorema 2.8** (en Grp, mono es inyectivo y epi es sobreyectivo). Un homomorfismo $f:G\to K$ es mono si y solo si es inyectivo, y es epi si y solo si es sobreyectivo.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-grp).** En las dos partes, la implicación desde inyectivo o sobreyectivo se prueba como en $\mathbf{Set}$, porque dos homomorfismos son iguales si lo son como funciones.

**Mono implica inyectivo.** Para cada $a\in G$ hay un homomorfismo $\hat a:\mathbb Z\to G$, $n\mapsto a^n$, y es el único con $1\mapsto a$. Si $f(a)=f(a')$, los homomorfismos $f\circ\hat a$ y $f\circ\hat a'$ coinciden en $1$, luego son iguales. Como $f$ es mono, $\hat a=\hat a'$ y $a=a'$.

**Epi implica sobreyectivo.** Sea $H=f(G)$ y supón $H\neq K$. Sea $X$ el conjunto de las [clases laterales](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html) (*cosets*) $Hx$ más un símbolo extra $\ast$, y $\operatorname{Sym}(X)$ el grupo de sus permutaciones. Define $\varphi_1:K\to\operatorname{Sym}(X)$ por $\varphi_1(k)(Hx)=Hxk^{-1}$ y $\varphi_1(k)(\ast)=\ast$. Es un homomorfismo: $\varphi_1(k_1)\big(\varphi_1(k_2)(Hx)\big)=Hxk_2^{-1}k_1^{-1}=\varphi_1(k_1k_2)(Hx)$. Sea $\sigma$ la transposición (*transposition*, intercambio de dos elementos) que intercambia la clase $H$ con $\ast$, y $\varphi_2(k)=\sigma\circ\varphi_1(k)\circ\sigma^{-1}$, que también es un homomorfismo.

Si $h\in H$, $\varphi_1(h)$ deja fijas la clase $H$ (porque $Hh^{-1}=H$) y $\ast$, así que conmuta con $\sigma$: $\varphi_2(h)=\varphi_1(h)$. Por lo tanto $\varphi_1\circ f=\varphi_2\circ f$. Si en cambio $k\notin H$, $\varphi_1(k)(H)=Hk^{-1}\neq H$, mientras que

$$
\varphi_2(k)(H)=\sigma\big(\varphi_1(k)(\ast)\big)=\sigma(\ast)=H .
$$

Luego $\varphi_1\neq\varphi_2$, y $f$ no es epi. $\blacksquare$

∎

*Diagrama: **La demostración de que epi implica sobreyectivo en grupos.** Las clases laterales de la imagen $H$ y un punto extra $\ast$ forman un conjunto $X$. El grupo $K$ lo permuta de dos maneras: la natural, que fija $\ast$, y la misma después de intercambiar $H$ con $\ast$. Coinciden en $H$ y difieren fuera de $H$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-3))

En los otros mundos el criterio cambia según qué objetos de prueba haya.

**Proposición 2.9** (en Top, mono es inyectiva y epi es sobreyectiva). Una continua $f:A\to B$ es mono si y solo si es inyectiva, y epi si y solo si es sobreyectiva.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-top).** Los sentidos «inyectiva $\Rightarrow$ mono» y «sobreyectiva $\Rightarrow$ epi» son los de $\mathbf{Set}$. Si $f$ es mono y $f(a)=f(a')$, las dos funciones del espacio de un punto a $A$ (continuas) dan la misma composición: $a=a'$. Si $f$ no es sobreyectiva, se usan las $g,h:B\to\{0,1\}$ del [Teorema 2.7](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-set), con $\{0,1\}$ con la **topología indiscreta** (*indiscrete topology*: solo el vacío y el total son abiertos), donde toda función es continua. $\blacksquare$

∎

Así, en $\mathbf{Top}$ una biyección continua es mono y epi y no tiene por qué ser iso, como muestra $[0,1)\to S^1$. En $\mathbf{Tip}$ las flechas son funciones, de modo que inyectiva implica mono y sobreyectiva implica epi. La vuelta mono $\Rightarrow$ inyectiva usa las constantes `() -> A` y vale cuando cada valor se puede escribir; la vuelta epi $\Rightarrow$ sobreyectiva necesita programar la prueba de pertenencia a la imagen, lo que se puede con tipos finitos como `Bool`.

En anillos con $1$, mono también equivale a inyectivo: el objeto de prueba es $\mathbb Z[x]$, porque un homomorfismo $\mathbb Z[x]\to R$ es lo mismo que elegir el elemento al que va $x$ ([polinomios](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html)), y se repite la prueba de grupos. La parte epi falla, y es la sección siguiente.

*Diagrama: **Los cuatro mundos (y anillos).** Una ficha por mundo con lo que son mono, epi e isomorfismo en conjuntos, grupos, espacios, tipos y anillos, y el objeto de prueba que detecta los monos en cada uno.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-4))

*Diagrama: **Cómo estudiar una flecha.** Un diagrama de flujo: primero se pregunta si tiene inversa de los dos lados (si la tiene, es iso, mono y epi); si no, se buscan pares paralelos que la confundan por cada lado, y si no los hay se busca una razón general.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-5))

## Un epimorfismo que no es sobreyectivo: Z → Q en la categoría de anillos

En $\mathbf{Ring}$, los anillos son con $1$ y los homomorfismos conservan suma, producto y $1$. Hay una inclusión $i:\mathbb Z\to\mathbb Q$ que claramente no es sobreyectiva: $\tfrac12$ no es un entero. Antes de leer la demostración, intenta construir dos homomorfismos que la separen.

> **Laboratorio interactivo: La inclusión Z → Q: dos homomorfismos de anillos que coinciden en Z y la página demuestra que coinciden en Q**
>
> Elige el anillo de llegada $R$ y una fracción $p/q$. $g$ es la inclusión evidente y tú propones el valor de $h(1/q)$ con los deslizadores, intentando que sea distinto de $g(1/q)$. La lectura comprueba si tu $h$ puede ser un homomorfismo, y «Paso siguiente» recorre la cadena de igualdades con tus números. En $M_2(\mathbb Q)$ los números no conmutan, para que se vea que la conmutatividad no se usa.
>
> g es la inclusión evidente (g(x) = x en ℚ, x·I en las matrices). Tú propones el valor de h(1/q), intentando que sea distinto de g(1/q). En los enteros h no tiene elección: h(n) = g(n).
>
> Tu h(1/q) es (1/q) veces la matriz con estas entradas:
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-lab-2

**Teorema 2.10** (Z → Q es epi en Ring). La inclusión $i:\mathbb Z\to\mathbb Q$ es mono y epi en $\mathbf{Ring}$, y no es isomorfismo.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-zq).** Es mono porque es inyectiva: si $i\circ u=i\circ v$, entonces $u=v$. Para ver que es epi, sean $g,h:\mathbb Q\to R$ con $g\circ i=h\circ i$, es decir $g(n)=h(n)$ para todo entero $n$. Para $q\neq0$,

$$
g(1/q)=g(1/q)\,h(q)\,h(1/q)=g(1/q)\,g(q)\,h(1/q)=g(1)\,h(1/q)=h(1/q).\tag{2.4}
$$

La primera igualdad usa $h(q)h(1/q)=h(1)=1$; la segunda, que $g$ y $h$ coinciden en el entero $q$; la tercera, que $g$ conserva el producto. Entonces, para toda fracción, $g(p/q)=g(p)\,g(1/q)=h(p)\,h(1/q)=h(p/q)$, o sea $g=h$. Finalmente, no es iso: una inversa $\mathbb Q\to\mathbb Z$ tendría que mandar $\tfrac12$ a un entero $y$ con $2y=1$, que no existe. $\blacksquare$

∎

La razón es que un homomorfismo desde $\mathbb Q$ queda determinado por lo que hace en $\mathbb Z$: la inversa de un elemento, si existe, es única. No se dice que $g$ exista para todo $R$; para $R=\mathbb Z/7$ no hay ningún homomorfismo desde $\mathbb Q$, porque $7$ tendría que ser invertible y es cero. Epi es una afirmación sobre **pares**, y con cero o un homomorfismo no hay par que separar. La misma cuenta sirve para la [propiedad universal del cuerpo de fracciones](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html): invertir elementos produce epimorfismos.

Otro epi no sobreyectivo, en espacios: entre espacios de [Hausdorff](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html), una continua $f:A\to B$ con imagen **densa** (*dense*: toda vecindad de todo punto la corta) es epi. Si $g,h:B\to W$ coinciden sobre la imagen y $g(b)\neq h(b)$, sean $U,V$ abiertos disjuntos que separan los dos valores; $g^{-1}(U)\cap h^{-1}(V)$ es un abierto que contiene a $b$, así que corta a la imagen en un $y$, y entonces $g(y)=h(y)$ estaría en $U$ y en $V$. Por eso $\mathbb Q\to\mathbb R$ es epi en la categoría de Hausdorff. No contradice la [Proposición 2.9](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-top): el espacio indiscreto de dos puntos que separaba allí no es de Hausdorff.

## Secciones, retracciones y epimorfismos que se parten (el axioma de elección en Set)

Una sola de las ecuaciones [(2.1)](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#eq:cat02-iso) ya es interesante.

**Definición 2.11** (sección y retracción). Sean $s:A\to B$ y $r:B\to A$ con $r\circ s=\operatorname{id}_A$. Se dice que $s$ es una **sección** (*section*) de $r$ y que $r$ es una **retracción** (*retraction*) de $s$. Una sección se llama también **mono partido** (*split monomorphism*) y una retracción, **epi partido** (*split epimorphism*).

**Teorema 2.12** (las secciones son monos y las retracciones epis). (a) Toda sección es mono y toda retracción es epi. (b) Una sección que además es epi es un isomorfismo. (c) Una retracción que además es mono es un isomorfismo.

**Demostración · [Teorema 2.12](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-partidos).** (a) Sea $r\circ s=\operatorname{id}$. Si $s\circ g=s\circ h$, componiendo con $r$ queda $g=h$: $s$ es mono. Si $g\circ r=h\circ r$, componiendo a la derecha con $s$ queda $g=h$: $r$ es epi. (b) $s$ sección y epi. Se tiene $(s\circ r)\circ s=s\circ(r\circ s)=s=\operatorname{id}_B\circ s$; como $s$ es epi, $s\circ r=\operatorname{id}_B$, y con $r\circ s=\operatorname{id}_A$ es iso. (c) $r$ retracción y mono: $r\circ(s\circ r)=(r\circ s)\circ r=r=r\circ\operatorname{id}_B$; como $r$ es mono, $s\circ r=\operatorname{id}_B$. $\blacksquare$

∎

La pregunta inversa es cuándo un mono o un epi **se parte**. En $\mathbf{Set}$ casi siempre:

- Una inyectiva $s:A\to B$ con $A\neq\varnothing$ tiene retracción, sin elecciones raras: se fija $a_0\in A$, y $r(b)$ es la única preimagen de $b$ si la hay, y $a_0$ si no.
- La única excepción es $\varnothing\to B$ con $B\neq\varnothing$, que es mono y no tiene retracción, porque no hay funciones $B\to\varnothing$.

**Teorema 2.13** (partir epis en Set es el axioma de elección). Son equivalentes: (a) toda función sobreyectiva tiene una sección; (b) el [axioma de elección](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html) (*axiom of choice*): de toda familia de conjuntos no vacíos $(X_i)_{i\in I}$ se puede elegir un elemento de cada uno.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-eleccion).** (b) $\Rightarrow$ (a): si $p:E\to B$ es sobreyectiva, la familia de fibras (*fibers*) $X_b=p^{-1}(b)$ es de conjuntos no vacíos; una elección $s(b)\in X_b$ es una función con $p\circ s=\operatorname{id}_B$. (a) $\Rightarrow$ (b): sea $E=\{(i,x):i\in I,\ x\in X_i\}$ y $p:E\to I$, $p(i,x)=i$, sobreyectiva porque cada $X_i$ es no vacío. Una sección $s$ de $p$ tiene $s(i)=(i,x_i)$ con $x_i\in X_i$: es la elección. $\blacksquare$

∎

*Diagrama: **Una sección elige un representante por fibra.** Una función sobreyectiva aplasta grupos de puntos (las fibras) sobre los puntos de abajo. Una sección va en sentido contrario y toma un punto de cada grupo, de modo que bajar después de elegir devuelve el punto de partida.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-6))

En los demás mundos no basta elegir, porque la sección tiene que respetar la estructura.

- **Grupos.** $\mathbb Z/4\to\mathbb Z/2$, $x\mapsto x\bmod 2$, es epi y **no** se parte: una sección mandaría $1$ a un elemento de orden 1 o 2 de $\mathbb Z/4$ que sea impar, y los de orden 1 o 2 son $0$ y $2$. En cambio el signo $S_3\to\mathbb Z/2$ sí se parte: basta mandar $1$ a una transposición.
- **Espacios.** $p:[0,1]\to S^1$, $t\mapsto e^{2\pi it}$, es sobreyectiva y no tiene sección continua. Si $s$ lo fuera, sería inyectiva (porque $p\circ s=\operatorname{id}$), y como $S^1$ es compacto y conexo, $s(S^1)$ sería un intervalo $[a,b]$ y $s:S^1\to[a,b]$ un homeomorfismo. Quitar un punto interior desconecta $[a,b]$ y no desconecta el círculo ([conexidad](https://aaramirez.github.io/mate-topologia/07-conexidad.html)). No existe tampoco una retracción del disco sobre su borde: es el teorema de Brouwer del [cap. 12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html).
- **Tipos.** Una sección es un par `codificar :: A -> B` y `decodificar :: B -> A` con `decodificar . codificar = id`: serializar y leer de vuelta.
- **Espacios vectoriales.** En $\mathbf{Vect}_K$ todo mono y todo epi se parten, porque hay bases (otra vez con elección en dimensión infinita).

## Objetos iniciales y terminales, y su unicidad salvo único isomorfismo, con demostración

Ahora las propiedades son de **objetos**, y dicen cómo se relaciona uno con todos los demás a la vez.

**Definición 2.14** (objeto inicial, terminal y cero). Un objeto $1$ es **terminal** (*terminal object*) si desde cada objeto $A$ hay exactamente una flecha $A\to1$, que se escribe $!_A$. Un objeto $0$ es **inicial** (*initial object*) si hacia cada objeto $A$ hay exactamente una flecha $0\to A$. Un objeto que es inicial y terminal a la vez es un **objeto cero** (*zero object*).

**Observación 2.15** (La galería). **El triángulo $\mathcal T$** (entró en el cap. 1): objetos $A,B,C$, con $f:A\to B$, $g:B\to C$ y $h=g\circ f$, seis flechas contando las identidades. **$\mathbf B G$** (también del cap. 1) es un grupo $G$ visto como categoría de un objeto $\ast$ con una flecha por elemento. En el laboratorio aparece $\mathbf B(\mathbb Z/2)$.

> **Laboratorio interactivo: Buscar el terminal: en una categoría dibujada, señala un objeto y mira si de cada otro llega exactamente una flecha**
>
> Elige una categoría (arranca en $\operatorname{Div}(12)$) y señala un candidato. El laboratorio marca las flechas que llegan y cuenta, para cada objeto $Y$, cuántas hay en $\operatorname{Hom}(Y,\text{candidato})$; las compuestas e identidades cuentan aunque no estén dibujadas al empezar. Si crees que no hay ninguno, dilo con el botón. También puedes buscar iniciales.
>

>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-lab-3

**Teorema 2.16** (unicidad salvo único isomorfismo). Si $T$ y $T'$ son terminales de la misma categoría, hay un isomorfismo $T\cong T'$, y es el único. Lo mismo para dos objetos iniciales.

**Demostración · [Teorema 2.16](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-unicidad).** Como $T'$ es terminal, hay una única $u:T\to T'$; como $T$ es terminal, hay una única $v:T'\to T$. La composición $v\circ u:T\to T$ es una flecha que llega a $T$, y también lo es $\operatorname{id}_T$; como hay **exactamente una** flecha $T\to T$, $v\circ u=\operatorname{id}_T$. Del mismo modo $u\circ v=\operatorname{id}_{T'}$. Así $u$ es un isomorfismo, y es el único porque hay una sola flecha $T\to T'$. Para los iniciales el argumento es el mismo con las flechas al revés (es la sección de dualidad). $\blacksquare$

∎

*Diagrama: **Unicidad de un objeto terminal.** Dos candidatos $T$ y $T'$ con una flecha única en cada sentido. Las dos composiciones son flechas de un terminal a sí mismo y tienen que ser la identidad, porque solo hay una.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-7))

En los cuatro mundos:

- **Conjuntos.** $\varnothing$ es inicial (la función vacía es la única) y cualquier conjunto de un punto es terminal. No hay objeto cero.
- **Grupos.** El grupo trivial $\{e\}$ es inicial y terminal: es un objeto cero.
- **Espacios.** El espacio vacío es inicial y el de un punto, terminal.
- **Tipos.** El tipo sin valores (`Void` en Haskell) es inicial, con la función `absurd`; `()` es terminal.
- **Anillos.** $\mathbb Z$ es inicial, porque un homomorfismo tiene que mandar $1$ a $1$ y por lo tanto $n$ a $n\cdot 1_R$, que respeta las operaciones. El anillo cero es terminal. No salen homomorfismos del anillo cero a uno donde $1\neq0$, porque tendrían que mandar $0=1$ a la vez a $0$ y a $1$.
- **Órdenes.** En $\operatorname{Div}(12)$, $1$ es inicial y $12$ terminal; en general son el mínimo y el máximo.

*Diagrama: **Iniciales y terminales en los cuatro mundos.** Una tabla con el objeto inicial, el terminal y si hay objeto cero en conjuntos, grupos, espacios, tipos, anillos y un orden.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-8))

**Proposición 2.17** (las flechas que salen de un terminal son secciones). Si $1$ es terminal, toda flecha $x:1\to A$ es una sección, y por lo tanto es mono.

**Demostración · [Proposición 2.17](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-salen-terminal).** La flecha $!_A\circ x:1\to1$ es una flecha que llega al terminal, y solo hay una, $\operatorname{id}_1$. Entonces $!_A\circ x=\operatorname{id}_1$, y el [Teorema 2.12](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-partidos) da que $x$ es mono. $\blacksquare$

∎

### Práctica (en la terminal): Detectores de mono, epi, inicial y terminal en una categoría finita

Vas a escribir funciones que revisan **todos** los pares de una categoría finita. Se reutiliza `catfin.py`, el módulo de la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html). Activa su entorno:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `morfismos.py` junto a `catfin.py` y ejecútalo con `python morfismos.py`.

```
"""Monomorfismos, epimorfismos, isomorfismos y objetos universales en una categoría finita.

Uso: python morfismos.py   (en la misma carpeta que catfin.py)
"""
import sys
from itertools import product

from catfin import Categoria, verificar, triangulo, divisores, monoide

def es_mono(c, f):
    """f∘g = f∘h implica g = h, para todo par g, h que llegue al dominio de f."""
    entran = [g for g in c.flechas if c.cod(g) == c.dom(f)]
    return all(g == h or c.dom(g) != c.dom(h) or c.comp[f, g] != c.comp[f, h]
               for g, h in product(entran, repeat=2))

def es_epi(c, f):
    """g∘f = h∘f implica g = h, para todo par g, h que salga del codominio de f."""
    salen = [g for g in c.flechas if c.dom(g) == c.cod(f)]
    return all(g == h or c.cod(g) != c.cod(h) or c.comp[g, f] != c.comp[h, f]
               for g, h in product(salen, repeat=2))

def es_iso(c, f):
    a, b = c.dom(f), c.cod(f)
    return any(c.comp[g, f] == f"id_{a}" and c.comp[f, g] == f"id_{b}" for g in c.hom(b, a))

def iniciales(c):
    return [a for a in c.objetos if all(len(c.hom(a, x)) == 1 for x in c.objetos)]

def terminales(c):
    return [a for a in c.objetos if all(len(c.hom(x, a)) == 1 for x in c.objetos)]

def informe(nombre, c):
    assert verificar(c) == []
    fl = list(c.flechas)
    print(f"{nombre}: {len(fl)} flechas")
    print(f"  mono: {sum(es_mono(c, f) for f in fl)}  epi: {sum(es_epi(c, f) for f in fl)}"
          f"  iso: {sum(es_iso(c, f) for f in fl)}")
    print(f"  ni mono ni epi: {[f for f in fl if not es_mono(c, f) and not es_epi(c, f)]}")
    print(f"  iniciales: {iniciales(c)}  terminales: {terminales(c)}")

if __name__ == "__main__":
    sys.stdout.reconfigure(encoding="utf-8")
    informe("triángulo", triangulo())
    informe("divisores de 12", divisores(12))
    informe("Z/3", monoide(range(3), lambda x, y: (x + y) % 3, 0))
    informe("{1, a} con a∘a = a", monoide([1, 0], lambda x, y: x * y, 1))
    paralelas = Categoria("ABC", {"s": ("A", "B"), "t": ("A", "B"), "g": ("B", "C"), "k": ("A", "C")},
                          {("g", "s"): "k", ("g", "t"): "k"})
    informe("flechas paralelas", paralelas)
    print("  g es mono:", es_mono(paralelas, "g"), "(g∘s = g∘t con s ≠ t)")
```

2. La salida en esta máquina fue:

```
triángulo: 6 flechas
  mono: 6  epi: 6  iso: 3
  ni mono ni epi: []
  iniciales: ['A']  terminales: ['C']
divisores de 12: 18 flechas
  mono: 18  epi: 18  iso: 6
  ni mono ni epi: []
  iniciales: [1]  terminales: [12]
Z/3: 3 flechas
  mono: 3  epi: 3  iso: 3
  ni mono ni epi: []
  iniciales: []  terminales: []
{1, a} con a∘a = a: 2 flechas
  mono: 1  epi: 1  iso: 1
  ni mono ni epi: ['0']
  iniciales: []  terminales: []
flechas paralelas: 7 flechas
  mono: 6  epi: 7  iso: 3
  ni mono ni epi: []
  iniciales: []  terminales: ['C']
  g es mono: False (g∘s = g∘t con s ≠ t)
```

**Qué observar:** en los dos órdenes (triángulo y divisores de 12) las 6 y las 18 flechas son mono y epi, y sin embargo solo las identidades son isos. En el monoide $\{1,a\}$ la flecha `'0'` (el elemento $a$) no es mono ni epi, porque $a\circ a=a\circ 1$. Y en $\mathbb Z/3$ todo es iso, porque es un grupo. Cambia `paralelas` borrando la igualdad `g∘t = k` (con una flecha nueva) y mira cómo `g` pasa a ser mono.

## Elementos generalizados: flechas desde un objeto de prueba

Un elemento de un conjunto $A$ es lo mismo que una función $1\to A$. La idea de **elemento generalizado** (*generalized element*) es no conformarse con $1$: una flecha $x:T\to A$ es un «elemento de $A$ visto desde $T$», y una $f:A\to B$ actúa sobre él componiendo, $f\circ x$. El objeto $T$ es la **forma** (*shape*) del elemento: un punto, una curva, un intervalo.

Elegir bien el objeto de prueba importa. En $\mathbf{Grp}$ hay un solo homomorfismo $1\to G$, así que los elementos **globales** (*global elements*, los desde el terminal) no distinguen nada; desde $\mathbb Z$, en cambio, cada $a\in G$ aparece una vez. En $\mathbf{Ring}$ es peor: desde el terminal, el anillo cero, no sale ningún homomorfismo a un anillo no nulo, y el objeto de prueba es $\mathbb Z[x]$. Un objeto $T$ que basta para distinguir cualquier par de flechas paralelas se llama **separador** (*separator*): $1$ en $\mathbf{Set}$ y en $\mathbf{Top}$, $\mathbb Z$ en $\mathbf{Grp}$, `()` en tipos cuyos valores se pueden escribir.

*Diagrama: **Ver un objeto desde otro.** Las flechas desde un objeto de prueba $T$ hacia $A$ son los elementos generalizados de $A$; componer con $f$ las lleva a elementos de $B$. Debajo, el objeto de prueba que funciona en cada mundo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-9))

Con esta mirada, las definiciones del capítulo son frases sobre la función $f\circ-:\operatorname{Hom}(T,A)\to\operatorname{Hom}(T,B)$: $f$ es mono si y solo si es inyectiva para todo $T$. También se dice así el isomorfismo.

**Teorema 2.18** (iso se ve en los elementos generalizados). $f:A\to B$ es un isomorfismo si y solo si, para todo objeto $T$, la función $x\mapsto f\circ x$ de $\operatorname{Hom}(T,A)$ en $\operatorname{Hom}(T,B)$ es biyectiva.

**Demostración · [Teorema 2.18](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-iso-elementos).** Si $f$ es iso, $y\mapsto f^{-1}\circ y$ es la inversa de esa función. Recíprocamente, con $T=B$ la sobreyectividad da una $g:B\to A$ con $f\circ g=\operatorname{id}_B$. Con $T=A$, las flechas $g\circ f$ e $\operatorname{id}_A$ tienen la misma imagen: $f\circ(g\circ f)=(f\circ g)\circ f=f=f\circ\operatorname{id}_A$. Por inyectividad, $g\circ f=\operatorname{id}_A$. $\blacksquare$

∎

Es el primer paso de una idea que se cumple entera en el [lema de Yoneda](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html): un objeto queda determinado por lo que ven de él los demás.

## El principio de dualidad: cada teorema demostrado regala otro

Las definiciones del capítulo vienen de a pares: mono y epi, sección y retracción, inicial y terminal. Todos los pares se obtienen de la misma manera, **invirtiendo las flechas**. La [categoría opuesta](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) $\mathcal C^{op}$ tiene los mismos objetos y las mismas flechas, con dominio y codominio intercambiados y la composición en el orden contrario.

**Definición 2.19** (enunciado dual). El **dual** (*dual statement*) de un enunciado sobre una categoría, escrito con objetos, flechas, dominios, codominios, composición e identidades, es el que se obtiene intercambiando «dominio» y «codominio» y escribiendo $g\circ f$ donde decía $f\circ g$.

**Teorema 2.20** (principio de dualidad). Si un enunciado es verdadero en **todas** las categorías, su dual también.

**Demostración · [Teorema 2.20](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-dualidad).** Sea $\varphi$ verdadero en toda categoría y $\varphi^{op}$ su dual. Por construcción, $\varphi^{op}$ es verdadero en $\mathcal C$ exactamente cuando $\varphi$ lo es en $\mathcal C^{op}$, porque en $\mathcal C^{op}$ se invierten precisamente las cosas que el dual cambia. Como $\mathcal C^{op}$ es una categoría, $\varphi$ vale en ella y por lo tanto $\varphi^{op}$ vale en $\mathcal C$. Además $(\mathcal C^{op})^{op}=\mathcal C$, de modo que dualizar dos veces devuelve el enunciado original. $\blacksquare$

∎

> **Laboratorio interactivo: El espejo de la dualidad: escribe un enunciado con flechas y mira su dual traducido palabra por palabra**
>
> Elige un enunciado de partida o escribe el tuyo: declara flechas como `f: A → B`, compón con ∘ y usa palabras como mono, sección o terminal. A la derecha aparece el dual, con lo que cambió resaltado, y los dos diagramas de flechas lado a lado. Con «Pasar el dual a la caja» vuelves a dualizar y compruebas que regresas al original.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-lab-4

*Diagrama: **El espejo.** Una tabla con los pares de conceptos duales (mono y epi, sección y retracción, inicial y terminal) y un teorema demostrado a un lado con el que se obtiene gratis al otro.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-10))

Así quedan demostradas sin trabajo adicional muchas cosas de este capítulo. La segunda mitad de la [Proposición 2.6](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-composicion) es la dual de la primera: de «si $k\circ f$ es mono, $f$ es mono» sale «si $f\circ k$ es epi, $f$ es epi», que con los nombres cambiados es lo que allí se probó aparte. La unicidad del inicial es la dual de la del terminal. Y la dual de la [Proposición 2.17](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-salen-terminal) dice que toda flecha $A\to0$ hacia un inicial es una retracción, y por tanto epi.

**Observación 2.21**. Dualidad habla de **todas** las categorías. No permite pasar una verdad de una categoría concreta a sí misma. En $\mathbf{Set}$ todo epi se parte (con el axioma de elección), pero no todo mono: $\varnothing\to\{\ast\}$ no se parte. Lo que sí vale es que en $\mathbf{Set}^{op}$ todo mono se parte, que es otra categoría.

> **En la práctica.** **Las mismas palabras en software.** La biblioteca matemática de Lean, mathlib, tiene `CategoryTheory.Mono` y `CategoryTheory.Epi` para las cancelaciones, `IsIso` para los isomorfismos, `IsSplitMono` e `IsSplitEpi` para las secciones y retracciones, y `Limits.IsTerminal` e `IsInitial`; los teoremas vienen con su versión para la categoría opuesta (`op`), que es el principio de dualidad puesto en el código. En Haskell, el tipo `Void` y su función `absurd` son el objeto inicial de los tipos. Y en ingeniería de datos, comprobar que una serialización es una sección (`decodificar` después de `codificar` devuelve lo mismo) es una prueba de ida y vuelta (*round-trip test*).

## Ejercicios

**Ejercicio 2.1** ★☆☆. En el triángulo $\mathcal T$, di qué flechas son mono, epi e iso, y cuál es el inicial y cuál el terminal. Justifica en general para cualquier categoría con a lo más una flecha entre cada par de objetos.

**Pista.** ¿Qué pasa con dos flechas paralelas en un orden?

**Solución.** Si entre cada par hay a lo más una flecha, dos flechas paralelas son iguales y la cancelación se cumple siempre: las 6 flechas son mono y epi. Los isos necesitan una flecha de vuelta, así que solo las 3 identidades. $A$ es inicial (hay una flecha a cada objeto: $\operatorname{id}_A$, $f$, $h$) y $C$ terminal ($h$, $g$, $\operatorname{id}_C$).

**Ejercicio 2.2** ★☆☆. Con $A=\{1,2,3\}$ y $B=\{x,y\}$, cuenta los monos $B\to A$ y los epis $A\to B$ de $\mathbf{Set}$.

**Pista.** Cuenta inyectivas y sobreyectivas.

**Solución.** Monos $B\to A$: inyectivas de 2 elementos en 3: $3\cdot 2=6$. Epis $A\to B$: de las $2^3=8$ funciones, se quitan las 2 constantes: $6$.

**Ejercicio 2.3** ★★☆. Demuestra que si $f:A\to B$ y $k:B\to C$ son flechas tales que $f$ y $k\circ f$ son isomorfismos, entonces $k$ es un isomorfismo.

**Pista.** Escribe $k$ en función de $k\circ f$ y $f^{-1}$.

**Solución.** $k=(k\circ f)\circ f^{-1}$, composición de dos isomorfismos, que es iso por la [Proposición 2.2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-inversa-unica). Con los dos sentidos, de dos de las tres flechas $f$, $k$, $k\circ f$ isos sale la tercera.

**Ejercicio 2.4** ★★☆. En la categoría de un objeto $(\mathbb N,+)$, donde las flechas son los naturales y componer es sumar, ¿qué flechas son mono, epi e iso?

**Pista.** Escribe $f\circ g=f\circ h$ como una ecuación de naturales.

**Solución.** Mono: $f+g=f+h\Rightarrow g=h$, cierto para toda $f$; epi: $g+f=h+f\Rightarrow g=h$, también. Iso: hace falta $g$ con $g+f=0$, así que solo $f=0$. Otra categoría donde todo es mono y epi sin ser iso.

**Ejercicio 2.5** ★★☆. Demuestra que no hay ninguna retracción del homomorfismo $\mathbb Z/2\to\mathbb Z/4$, $x\mapsto 2x$, aunque sea mono.

**Pista.** Un homomorfismo $r:\mathbb Z/4\to\mathbb Z/2$ queda fijado por $r(1)$.

**Solución.** Los homomorfismos $\mathbb Z/4\to\mathbb Z/2$ son $x\mapsto 0$ y $x\mapsto x\bmod 2$. Los dos mandan $2$ a $0$, así que $r(2\cdot 1)=0\neq 1$: ninguno cumple $r\circ s=\operatorname{id}$.

**Ejercicio 2.6** ★★☆. Demuestra que la categoría de los cuerpos con homomorfismos de anillos no tiene objeto inicial ni terminal.

**Pista.** ¿Hay homomorfismos entre cuerpos de distinta característica?

**Solución.** Un homomorfismo de cuerpos $f$ es inyectivo: si $x\neq0$, $f(x)f(x^{-1})=f(1)=1\neq0$, así que $f(x)\neq0$. Como conserva $1$, $p\cdot1$ es cero en el dominio exactamente cuando lo es en el codominio: los dos cuerpos tienen la misma característica. Un inicial tendría flechas hacia $\mathbb Q$ (característica 0) y hacia $\mathbb F_2$ (característica 2), y necesitaría las dos características. Lo mismo para un terminal, con flechas que llegan desde ambos.

**Ejercicio 2.7** ★★★. Demuestra que la inclusión $\mathbb Z\to\mathbb Z[\tfrac12]$ (las fracciones con denominador potencia de 2) es epi en $\mathbf{Ring}$.

**Pista.** Repite la cadena [(2.4)](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#eq:cat02-zq) con $q=2^k$.

**Solución.** Sean $g,h:\mathbb Z[\tfrac12]\to R$ iguales en $\mathbb Z$. Para $q=2^k$, $h(q)h(1/q)=1$ y $g(q)=h(q)$, así que $g(1/q)=g(1/q)g(q)h(1/q)=h(1/q)$. Todo elemento es $p\cdot(1/q)$, de modo que $g=h$. El mismo argumento vale para cualquier anillo obtenido invirtiendo elementos.

**Ejercicio 2.8** ★★★. Sea $\mathcal C$ una categoría con objeto inicial $0$ y terminal $1$. Demuestra que tiene objeto cero si y solo si existe una flecha $1\to0$. ¿Qué concluyes para $\mathbf{Set}$?

**Pista.** Con $f:1\to0$ y la única $g:0\to1$, mira las dos composiciones.

**Solución.** Si $Z$ es un objeto cero, $1\cong Z\cong0$ por el [Teorema 2.16](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-unicidad), y hay una flecha $1\to0$. Recíprocamente, sean $f:1\to0$ y $g:0\to1$. La composición $f\circ g$ sale del inicial y llega a él, así que es $\operatorname{id}_0$; $g\circ f$ sale del terminal y llega a él, así que es $\operatorname{id}_1$. Luego $0\cong1$, y $0$ también es terminal: es un objeto cero. En $\mathbf{Set}$ no hay ninguna función $\{\ast\}\to\varnothing$, así que no tiene objeto cero.

## Con la IA

### Prompt para la IA: Refuta o confirma conmigo

```
Dame una categoría pequeña (con objetos, flechas y tabla de composición) y una flecha. Yo diré si es monomorfismo, epimorfismo o isomorfismo. Si digo que no, debo dar un par de flechas paralelas que lo prueben; si digo que sí, debo justificar. Corrígeme paso por paso sin adelantar la respuesta.
```

### Prompt para la IA: Traducir al dual

```
Te doy un enunciado sobre flechas y su demostración. Pídeme primero que escriba el enunciado dual y su demostración, y luego revisa si invertí la composición en todos los sitios y si la demostración dual está bien.
```

## La idea clave

En una categoría no se mira dentro de los objetos: se mira cómo se componen las flechas. Mono y epi son cancelaciones; iso es tener inversa; inicial y terminal son tener exactamente una flecha hacia o desde cada objeto. Y como cada definición se puede leer con las flechas al revés, cada teorema cierto en toda categoría viene con su gemelo. **En una categoría las propiedades se dicen con flechas, y cada enunciado tiene un dual que también es verdadero.**

## Pruébate

### Pruébate

- **¿Qué pide ser monomorfismo?**
  Respuesta: Que $f\circ g=f\circ h$ implique $g=h$, para todo objeto de prueba $T$ y todo par $g,h:T\to A$.
- **¿Es siempre iso una flecha mono y epi? Da un contraejemplo.**
  Respuesta: No: en un orden parcial toda flecha es mono y epi, y $1\to 2$ en $\operatorname{Div}(12)$ no tiene inversa.
- **¿Por qué $\mathbb Z\to\mathbb Q$ es epi en anillos?**
  Respuesta: Porque un homomorfismo desde $\mathbb Q$ queda fijado por sus valores en $\mathbb Z$, ya que la inversa de $q$ es única.
- **¿Qué afirmación sobre $\mathbf{Set}$ equivale al axioma de elección?**
  Respuesta: Que toda función sobreyectiva tiene una sección.
- **¿Cuál es el objeto inicial de $\mathbf{Ring}$ y cuál el terminal?**
  Respuesta: $\mathbb Z$ y el anillo cero.
- **¿Cuántos isomorfismos hay entre dos objetos terminales?**
  Respuesta: Exactamente uno.
- **¿Cuál es el dual de «toda sección es mono»?**
  Respuesta: «Toda retracción es epi».

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un monomorfismo regular y un epimorfismo extremal, y por qué en algunas categorías no todo mono es «bueno»?
   Pista: busca «regular monomorphism» y «extremal epimorphism».
2. ¿Cómo se define un subobjeto como clase de monomorfismos?
   Pista: busca «subobject as equivalence class of monomorphisms».
3. ¿Qué es una **categoría balanceada** (*balanced category*), y lo son la de grupos abelianos y la de espacios de Hausdorff compactos?
   Pista: busca «balanced category mono epi isomorphism».
4. ¿Qué es un objeto **proyectivo** (*projective object*) y qué tiene que ver con partir epimorfismos?
   Pista: busca «projective object category theory».

## Para saber más

### Para saber más

- [Monomorphism](https://en.wikipedia.org/wiki/Monomorphism) · definición, ejemplos y el caso de las categorías algebraicas, en inglés
- [Epimorphism](https://en.wikipedia.org/wiki/Epimorphism) · los epimorfismos que no son sobreyectivos en anillos y espacios, en inglés
- [Initial and terminal objects](https://en.wikipedia.org/wiki/Initial_and_terminal_objects) · ejemplos en muchas categorías, en inglés
- [Section (category theory)](https://en.wikipedia.org/wiki/Section_%28category_theory%29) · secciones y retracciones, en inglés
- [nLab: generalized element](https://ncatlab.org/nlab/show/generalized+element) · elementos desde un objeto de prueba, en inglés
- [Leinster, Basic Category Theory](https://arxiv.org/abs/1612.09375) · libro introductorio de acceso libre, en inglés
- [mathlib4: EpiMono](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/EpiMono.html) · monos y epis partidos formalizados en Lean, en inglés
- [Data.Void en Haskell](https://hackage.haskell.org/package/base/docs/Data-Void.html) · el tipo sin valores y la función absurd, en inglés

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

---

# Propiedades universales: productos y coproductos

*El par ordenado, el producto de grupos, la topología producto y el tipo par de un lenguaje parecen cuatro construcciones distintas. Son una sola: la de un objeto que, entre todos los que apuntan a A y a B, es el mejor. Este capítulo convierte «el mejor» en una definición precisa, la propiedad universal, demuestra que fija el objeto salvo un único isomorfismo y la sigue hasta su reflejo, el coproducto: la unión disjunta, el producto libre de grupos, el supremo de un orden y el tipo suma. También muestra cuándo no existen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) dio objetos, flechas y composición; el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html), los isomorfismos, los objetos iniciales y terminales y el principio de dualidad. Con eso se puede hacer algo que a primera vista suena imposible: **definir un objeto sin decir de qué está hecho**, solo diciendo qué flechas tiene con todos los demás. Los cuatro mundos del curso, $\mathbf{Set}$, $\mathbf{Grp}$, $\mathbf{Top}$ y $\mathbf{Tip}$, van a dar cuatro respuestas a la misma pregunta.

## Una propiedad universal define un objeto salvo único isomorfismo

> **Imagínalo así.** Una ciudad busca su punto de encuentro. No pide «un edificio de tres pisos con techo rojo», pide un lugar que cumpla una condición frente a **todos** los que puedan llegar: desde cualquier barrio hay exactamente un camino hasta él que respeta los dos buses que la gente necesita tomar. No importa de qué material esté hecho. Si dos lugares cumplen la condición, desde cada uno se llega al otro por ese camino único, ida y vuelta, así que para la ciudad son el mismo lugar.

Eso es una **propiedad universal** (*universal property*): se fija una colección de **candidatos**, objetos equipados con ciertas flechas, y se pide uno que sea el mejor de todos, en el sentido de que cada candidato tenga **una y solo una** flecha hacia él (o desde él) que respete sus flechas. La definición tiene dos mitades, y las dos son necesarias:

- **existencia**: para cada candidato hay una flecha que hace lo pedido;
- **unicidad**: no hay ninguna otra que lo haga.

**Definición 5.1** (propiedad universal). Sea $\mathcal K$ una categoría cuyos objetos son los candidatos (cada uno un objeto de $\mathcal C$ junto con ciertas flechas) y cuyas flechas son las de $\mathcal C$ que respetan esos datos. Un candidato tiene la **propiedad universal** si es un objeto terminal de $\mathcal K$ (desde todo candidato le llega exactamente una flecha) o, en la versión dual, un objeto inicial (de él sale exactamente una flecha a cada candidato).

Esta definición no inventa nada: reutiliza los objetos terminales e iniciales del [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html), en una categoría hecha a la medida del problema. De allí sale gratis el resultado que justifica el nombre «el» objeto: si dos objetos son terminales, hay un único isomorfismo entre ellos.

*Diagrama: **El mejor candidato.** Cada candidato tiene una flecha a $A$ y otra a $B$. El que gana recibe de cada uno exactamente una flecha que respeta las dos. Las flechas discontinuas son las que la propiedad universal promete.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-1))

## El producto: el par ordenado, el producto de grupos y la topología producto (en Topología)

El ejemplo central: los candidatos son los objetos que «miran» a la vez hacia $A$ y hacia $B$.

> **Imagínalo así.** Una ficha de inventario debe permitir leer dos cosas: el color y la talla. Muchos sistemas pueden hacerlo, con fichas que guardan datos de más o de menos. La ficha **mínima y completa** es el par (color, talla): cualquier otro sistema que lea color y talla se traduce a pares de una única manera.

**Definición 5.2** (producto). Un **producto** (*product*) de $A$ y $B$ en $\mathcal C$ es un objeto $A\times B$ con dos flechas $\pi_1:A\times B\to A$ y $\pi_2:A\times B\to B$, las **proyecciones**, tales que para todo objeto $X$ y todo par de flechas $f:X\to A$, $g:X\to B$ existe **una única** flecha $u:X\to A\times B$ con

$$
\begin{gathered}\pi_1\circ u=f,\\ \pi_2\circ u=g.\end{gathered}\tag{5.1}
$$

Esa flecha se escribe $\langle f,g\rangle$.

En el lenguaje de la definición anterior, los candidatos son los triples $(X,f,g)$, a los que se llama **conos** (*cone*) sobre $A$ y $B$ (el nombre vuelve en el [cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)). Una flecha de $(X,f,g)$ a $(Y,f',g')$ es un $h:X\to Y$ con $f'\circ h=f$ y $g'\circ h=g$, y el producto es el cono terminal.

*Diagrama: **La propiedad universal del producto.** La flecha discontinua $u=\langle f,g\rangle$ existe, es única y hace conmutar los dos triángulos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-2))

**Observación 5.3** (La galería). **Conjuntos pequeños** (entran aquí; vuelven en el [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html)): $A=\{1,2,3\}$ y $B=\{x,y\}$, con $\lvert A\times B\rvert=6$ y $\lvert A\sqcup B\rvert=5$.

> **Laboratorio interactivo: El producto como cono: arrastra el objeto de prueba, elige sus dos flechas y mira aparecer la flecha única**
>
> Con los conjuntos de la galería, $A=\{1,2,3\}$ y $B=\{x,y\}$. Elige cuántos elementos tiene $X$ y qué valen $f$ y $g$: la flecha $u$ se calcula sola. Cambia $u$ a mano y la lectura cuenta, entre las $6^{\lvert X\rvert}$ funciones posibles, cuántas hacen conmutar los dos triángulos.
>
> Cambia f y g en cada elemento de X. Cambia también u a mano: el diagrama se pone naranja cuando alguno de los dos triángulos deja de conmutar. Los objetos se arrastran.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-1

La condición «una única $u$» se puede decir sin dibujar flechas sueltas, como una correspondencia entre conjuntos.

**Proposición 5.4** (producto y conjuntos hom). Sean $p:P\to A$ y $q:P\to B$. Entonces $(P,p,q)$ es un producto si y solo si, para todo objeto $X$, la función

$$
\begin{gathered}\operatorname{Hom}(X,P)\\ \to\operatorname{Hom}(X,A)\\ \times\operatorname{Hom}(X,B),\\ u\mapsto(p\circ u,\\ q\circ u)\end{gathered}\tag{5.2}
$$

es biyectiva. (Se supone $\mathcal C$ localmente pequeña, para que sean conjuntos.)

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-hom).** La función está definida para cualquier $(P,p,q)$. Es sobreyectiva exactamente cuando para cada par $(f,g)$ hay al menos una $u$ con $p\circ u=f$ y $q\circ u=g$, y es inyectiva exactamente cuando hay a lo sumo una. Las dos cosas juntas para todo $X$ son la definición de producto.

∎

En $\mathbf{Set}$ los elementos de $P$ son las flechas $1\to P$ desde un conjunto de un punto, así que [(5.2)](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#eq:cat05-hom) con $X=1$ dice que un elemento de $A\times B$ es un elemento de $A$ y uno de $B$.

**Teorema 5.5** (el producto es único salvo un único isomorfismo). Si $(P,\pi_1,\pi_2)$ y $(Q,q_1,q_2)$ son productos de $A$ y $B$, hay una única flecha $u:Q\to P$ con $\pi_i\circ u=q_i$, y es un isomorfismo.

La idea: cada uno es un candidato para el otro, y la composición de ida y vuelta compite con la identidad.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-unicidad).** Como $P$ es producto, el cono $(Q,q_1,q_2)$ da una única $u:Q\to P$ con $\pi_i\circ u=q_i$. Como $Q$ es producto, el cono $(P,\pi_1,\pi_2)$ da una única $v:P\to Q$ con $q_i\circ v=\pi_i$. La flecha $u\circ v:P\to P$ cumple $\pi_i\circ(u\circ v)=(\pi_i\circ u)\circ v=q_i\circ v=\pi_i$. La identidad $\operatorname{id}_P$ cumple también $\pi_i\circ\operatorname{id}_P=\pi_i$. Por la unicidad en la propiedad de $P$ aplicada al cono $(P,\pi_1,\pi_2)$, $u\circ v=\operatorname{id}_P$. El mismo argumento con $Q$ da $v\circ u=\operatorname{id}_Q$.

∎

*Diagrama: **La demostración en un dibujo.** $u$ y $v$ salen de las dos propiedades universales, y la unicidad las obliga a ser inversas.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-3))

El teorema dice más que «son isomorfos»: hay **un solo** isomorfismo que respeta las proyecciones. Puede haber muchos isomorfismos que no las respeten. Con $A=\{1,2\}$, el conjunto $A\times A$ tiene $4!=24$ biyecciones consigo mismo, y solo la identidad cumple $\pi_i\circ h=\pi_i$; el intercambio $(a,b)\mapsto(b,a)$ es otra, pero cambia $\pi_1$ por $\pi_2$. Vale también el recíproco.

**Proposición 5.6** (lo isomorfo al producto es producto). Si $(P,\pi_1,\pi_2)$ es producto y $h:Q\to P$ es un isomorfismo, entonces $(Q,\pi_1\circ h,\pi_2\circ h)$ es producto.

**Demostración · [Proposición 5.6](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-transporte).** Dados $f:X\to A$ y $g:X\to B$, sea $w=\langle f,g\rangle:X\to P$. La flecha $h^{-1}\circ w$ cumple $(\pi_i\circ h)\circ h^{-1}\circ w=\pi_i\circ w$, que es $f$ o $g$. Si $u:X\to Q$ cumple $(\pi_i\circ h)\circ u$ igual a $f$ y $g$, entonces $h\circ u$ cumple las ecuaciones de $w$, así que $h\circ u=w$ y $u=h^{-1}\circ w$.

∎

> **Laboratorio interactivo: La unicidad salvo isomorfismo: construye dos productos distintos del mismo par y busca el isomorfismo canónico entre ellos**
>
> $P$ es el conjunto de pares. $Q$ es otro conjunto de seis etiquetas con proyecciones repartidas según la semilla. Construye $u:Q\to P$ eligiendo a qué par va cada etiqueta: la lectura cuenta, entre las 720 biyecciones, cuántas respetan las proyecciones. Con la opción «Q defectuoso» dos etiquetas comparten proyecciones y $Q$ deja de ser un producto.
>
> P es el producto de pares. Q es otro conjunto de seis elementos con sus propias proyecciones q₁ y q₂. Elige a qué par manda u cada etiqueta de Q hasta que las proyecciones coincidan en las seis.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-2

El siguiente dibujo resume cómo se comprueba a mano que algo es un producto.

*Diagrama: **Comprobar un candidato.** Los dos fallos posibles son distintos: que no haya flecha (existencia) o que haya varias (unicidad).* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-4))

Ahora los cuatro mundos. En los cuatro la construcción empieza por el conjunto de pares, pero hay que ganarse las flechas.

**Teorema 5.7** (el producto en los cuatro mundos). (a) En $\mathbf{Set}$, $A\times B=\{(a,b)\}$ con las proyecciones. (b) En $\mathbf{Grp}$, el mismo conjunto con $(g,h)(g',h')=(gg',hh')$. (c) En $\mathbf{Top}$, el mismo conjunto con la topología producto. (d) En $\mathbf{Tip}$, el tipo par `(A, B)` con `fst` y `snd`. En los cuatro casos es un producto.

**Demostración · [Teorema 5.7](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-mundos).** (a) Dadas $f:X\to A$ y $g:X\to B$, la función $u(x)=(f(x),g(x))$ cumple [(5.1)](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#eq:cat05-conmutan). Si $u'$ también la cumple, $u'(x)=(\pi_1(u'(x)),\pi_2(u'(x)))=(f(x),g(x))$, porque un par queda determinado por sus componentes.

(b) Con esa operación $G\times H$ es un grupo (el neutro y los inversos se toman componente a componente) y las proyecciones son homomorfismos. Si $f,g$ son homomorfismos, $u(xy)=(f(x)f(y),g(x)g(y))=u(x)\,u(y)$. La unicidad es la de (a), porque dos homomorfismos iguales como funciones son iguales.

(c) La **topología producto** (*product topology*; en [Topología](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)) tiene por base los «rectángulos» $U\times V$ con $U,V$ abiertos. Las proyecciones son continuas, porque $\pi_1^{-1}(U)=U\times B$. Si $f,g$ son continuas, $u^{-1}(U\times V)=f^{-1}(U)\cap g^{-1}(V)$ es abierto, y la preimagen de una unión es la unión de las preimágenes: $u$ es continua. La unicidad vuelve a ser la de (a).

(d) `u x = (f x, g x)` es una función total si `f` y `g` lo son, y cumple $\operatorname{fst}\circ u=f$, $\operatorname{snd}\circ u=g$. Si $u'$ cumple lo mismo, para cada $x$ el valor $u'(x)$ es un par $p$, y $p=(\operatorname{fst}p,\operatorname{snd}p)$; luego $u'(x)=(f(x),g(x))$. Dos funciones de $\mathbf{Tip}$ con los mismos valores son iguales.

∎

**Observación 5.8** (Lo que se esconde en los tipos reales). El paso $p=(\operatorname{fst}p,\operatorname{snd}p)$ vale para valores definidos. En Haskell, un programa que no termina ($\bot$) como par se distingue de $(\bot,\bot)$, y la unicidad falla. Por eso $\mathbf{Tip}$ usa funciones totales; el [cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) vuelve sobre ello.

*Diagrama: **Los cuatro mundos.** El mismo par de proyecciones, con lo que cada categoría exige a las flechas.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-5))

**Observación 5.9** (La galería). **$\operatorname{Div}(12)$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html); vuelve en el [cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)): los divisores de 12, con una flecha $a\to b$ si $a$ divide a $b$. Aquí entra como cuarto ejemplo del laboratorio; la sección sobre órdenes demuestra lo que allí se ve.

> **Laboratorio interactivo: Un mismo diagrama en cuatro mundos: el producto en Set, Grp, Top y un orden parcial, lado a lado**
>
> Cambia el objeto de prueba y las flechas en cada panel. En grupos, $X$ puede ser $\mathbb Z/2$, $\mathbb Z/3$, $\mathbb Z/6$ o $S_3$; en espacios, $S$ es el espacio de Sierpiński (dos puntos, con un solo abierto no trivial). La lectura compara $\lvert\operatorname{Hom}(X,P)\rvert$ con el producto de los dos conteos, como pide [(5.2)](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#eq:cat05-hom).
>
> En los cuatro paneles el dibujo es el mismo: un objeto de prueba X con dos flechas y la flecha única u hacia el producto. Cambia X, f y g.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-3

La propiedad universal tiene además consecuencias que se demuestran una sola vez para los cuatro mundos.

**Proposición 5.10** (el producto es conmutativo). Si existen los productos, $A\times B\cong B\times A$.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-simetria).** El objeto $A\times B$ con las flechas $(\pi_2,\pi_1)$ es un producto de $B$ y $A$: la única $u$ para el par $(g,f)$ es $\langle f,g\rangle$, porque las dos ecuaciones son las mismas en otro orden. Por el [Teorema 5.5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-unicidad), es isomorfo a $B\times A$.

∎

Igual de rutinarias son la asociatividad y $A\times 1\cong A$ si hay terminal $1$ (ejercicios 3 y 4). Además, $\times$ actúa en flechas: dadas $f:A\to A'$ y $g:B\to B'$, se define $f\times g=\langle f\circ\pi_1,\;g\circ\pi_2\rangle:A\times B\to A'\times B'$.

## El coproducto: unión disjunta, producto libre de grupos y suma directa

El principio de dualidad del [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) dice que dar vuelta todas las flechas de una definición da otra definición, y que cada teorema regala su dual.

> **Imagínalo así.** Un producto pregunta «¿cómo se lee de aquí?»; un coproducto pregunta «¿cómo se entra aquí?». Una ventanilla única recibe solicitudes de dos oficinas. Para decidir qué hacer con cualquier solicitud basta decir qué hacer con las de la primera y qué con las de la segunda, y con eso queda todo decidido.

**Definición 5.11** (coproducto). Un **coproducto** (*coproduct*) de $A$ y $B$ es un objeto $A+B$ con **inclusiones** $\iota_1:A\to A+B$ y $\iota_2:B\to A+B$ tales que para todo par $f:A\to X$, $g:B\to X$ existe una única $[f,g]:A+B\to X$ con $[f,g]\circ\iota_1=f$ y $[f,g]\circ\iota_2=g$.

Es el producto en la categoría opuesta $\mathcal C^{op}$. Por tanto es único salvo un único isomorfismo, sin demostrar nada de nuevo, y $\operatorname{Hom}(A+B,X)\cong\operatorname{Hom}(A,X)\times\operatorname{Hom}(B,X)$.

*Diagrama: **El coproducto es el producto al revés.** A la derecha, la **unión disjunta** (*disjoint union*) de los conjuntos de la galería.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-6))

**Teorema 5.12** (coproductos en Set, Top y Tip). (a) En $\mathbf{Set}$, $A\sqcup B=\{(a,1)\}\cup\{(b,2)\}$. (b) En $\mathbf{Top}$, $A\sqcup B$ con los abiertos $W$ tales que $\iota_1^{-1}(W)$ e $\iota_2^{-1}(W)$ son abiertos. (c) En $\mathbf{Tip}$, `Either A B` con `Left` y `Right`.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-coprod-sencillos).** (a) Las etiquetas $1,2$ hacen disjuntas las dos copias aunque $A$ y $B$ se solapen. Cada elemento es de una sola forma, así que $[f,g](a,1)=f(a)$ y $[f,g](b,2)=g(b)$ define una función, y las dos ecuaciones la obligan: es única.

(b) Las inclusiones son continuas por la definición de la topología. Si $f,g$ son continuas y $O\subseteq X$ es abierto, $\iota_1^{-1}([f,g]^{-1}O)=f^{-1}(O)$ e $\iota_2^{-1}([f,g]^{-1}O)=g^{-1}(O)$ son abiertos, así que $[f,g]^{-1}O$ es abierto.

(c) Todo valor de `Either A B` es `Left a` o `Right b`, de una sola forma. La función que decide por casos es total y es la única que cumple las ecuaciones.

∎

### El producto libre de grupos

En $\mathbf{Grp}$ la unión disjunta no es un grupo: falta multiplicar un elemento de $G$ con uno de $H$, y no hay ninguna relación que deba cumplirse entre ellos.

**Definición 5.13** (palabra reducida). Con $G$ y $H$ disjuntos, una **palabra reducida** (*reduced word*) es una sucesión finita (puede ser vacía) de elementos distintos del neutro de $G$ o de $H$ en la que dos letras seguidas son de grupos distintos.

**Teorema 5.14** (el producto libre es el coproducto en Grp). El conjunto $W$ de las palabras reducidas es un grupo, el **producto libre** (*free product*) $G*H$, y con las inclusiones de $G$ y $H$ como palabras de una letra es su coproducto en $\mathbf{Grp}$.

La idea: probar la asociatividad de «juntar y reducir» es engorroso. El truco de van der Waerden la evita: se hace actuar cada grupo sobre las palabras y se toma el grupo de permutaciones que generan.

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-libre).** Cada palabra $w$ se escribe de una sola manera como $xv$, con $x\in G$ y $v$ una palabra reducida que no empieza con letra de $G$ (si $x=1$, se entiende que no hay letra y $w=v$). Para $g\in G$ sea $\lambda_g(xv)=(gx)v$: «multiplicar por $g$ a la izquierda». Entonces $\lambda_g(\lambda_{g'}(xv))=(gg'x)v=\lambda_{gg'}(xv)$ y $\lambda_1=\operatorname{id}$, de modo que $g\mapsto\lambda_g$ es un homomorfismo de $G$ al grupo de permutaciones de $W$. Lo mismo para $H$. Sea $\Gamma$ el grupo de permutaciones generado por todas las $\lambda_g$ y $\lambda_h$.

Un elemento de $\Gamma$ es un producto $\lambda_{x_1}\circ\dots\circ\lambda_{x_n}$. Juntando las letras seguidas del mismo grupo (por ser homomorfismos) y quitando las identidades, las veces que haga falta (cada paso acorta la sucesión), se llega a $\lambda_{w_1}\circ\dots\circ\lambda_{w_m}$ con $w=w_1\cdots w_m$ reducida. Aplicado a la palabra vacía da exactamente $w$. Por tanto cada elemento de $\Gamma$ corresponde a una sola palabra reducida: $W\leftrightarrow\Gamma$ es una biyección y $W$ hereda la estructura de grupo de $\Gamma$.

Universalidad: sean $f:G\to K$ y $k:H\to K$. A una sucesión de letras $x_1,\dots,x_n$ se le asigna el producto en $K$ de sus imágenes por $f$ o $k$. Los dos pasos de reducción (juntar letras del mismo grupo y borrar neutros) no cambian ese producto, porque $f$ y $k$ son homomorfismos. Entonces $\varphi(x_1\cdots x_n)$, definido como el producto de las imágenes, depende solo del elemento de $\Gamma$ y es multiplicativo: es un homomorfismo $G*H\to K$ que extiende a $f$ y $k$. Es el único, porque las letras generan $G*H$.

∎

**Observación 5.15** (La galería). **$\mathbb Z/2*\mathbb Z/3$** (entra aquí; vuelve en el [cap. 12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html)): letras $a$ (con $a^2=1$) y $b,b^2$ (con $b^3=1$). Es isomorfo a $\operatorname{PSL}_2(\mathbb Z)$, el [grupo modular](https://en.wikipedia.org/wiki/Modular_group).

*Diagrama: **Reducir y contar.** Arriba, cómo se reduce una palabra. Abajo, cuántas palabras reducidas hay de cada longitud: 1, 3, 4, 6, 8, 12, 16, 24, 32.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-7))

> **Laboratorio interactivo: El producto libre de grupos: combina generadores de ℤ/2 y ℤ/3 y mira crecer las palabras reducidas**
>
> Teclea letras y mira cómo se reducen. El árbol tiene una rama por palabra reducida, hasta la longitud que elijas, y resalta el camino de la tuya. La lectura compara con lo que pasaría si $a$ y $b$ conmutaran.
>
> Letras tecleadas:
>
> Palabra reducida:
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-4

### La suma directa

En los grupos abelianos la historia cambia. La **suma directa** (*direct sum*) $G\oplus H$ es el grupo de pares, el mismo que el producto.

**Proposición 5.16** (la suma directa es el coproducto en Ab). En $\mathbf{Ab}$, con $\iota_1(g)=(g,0)$ e $\iota_2(h)=(0,h)$, $G\oplus H$ es un coproducto de $G$ y $H$.

**Demostración · [Proposición 5.16](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-suma-directa).** Dadas $f:G\to K$, $k:H\to K$ con $K$ abeliano, $u(g,h)=f(g)+k(h)$ es homomorfismo porque en $K$ se puede reordenar la suma, y cumple $u\circ\iota_1=f$, $u\circ\iota_2=k$. Toda $u'$ así cumple $u'(g,h)=u'(\iota_1(g))+u'(\iota_2(h))=f(g)+k(h)$.

∎

En $\mathbf{Grp}$ la suma directa **no** es el coproducto, y los conteos de homomorfismos de la galería lo muestran. Si $\mathbb Z/6\cong\mathbb Z/2\oplus\mathbb Z/3$ fuera el coproducto, habría tantos homomorfismos $\mathbb Z/6\to S_3$ como pares de homomorfismos desde $\mathbb Z/2$ y $\mathbb Z/3$. Hay 6 de los primeros y $4\cdot3=12$ pares. El coproducto correcto es $\mathbb Z/2*\mathbb Z/3$, infinito, con 12 homomorfismos a $S_3$.

**Observación 5.17** (La galería). **Grupos pequeños** (entraron en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): las cifras $\lvert\operatorname{Hom}(\mathbb Z/6,S_3)\rvert=6$, $\lvert\operatorname{Hom}(\mathbb Z/2,S_3)\rvert=4$ y $\lvert\operatorname{Hom}(\mathbb Z/3,S_3)\rvert=3$ salen de la tabla de la galería.

Entonces «el» coproducto no es una construcción fija: depende de la categoría. $\mathbb Z/2$ y $\mathbb Z/3$ tienen coproducto $\mathbb Z/6$ entre los abelianos y $\mathbb Z/2*\mathbb Z/3$ entre todos los grupos, porque en $\mathbf{Ab}$ los candidatos son menos.

## En un orden parcial: el producto es el ínfimo y el coproducto el supremo

Un orden parcial (los órdenes están en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)) es una categoría con a lo sumo una flecha entre dos objetos. La unicidad de $u$ es entonces automática, y queda la existencia.

**Proposición 5.18** (producto = ínfimo, coproducto = supremo). En un orden parcial visto como categoría, $p$ es producto de $a$ y $b$ si y solo si $p$ es su **ínfimo** (*infimum*, o *meet*). Dualmente, el coproducto es el **supremo** (*supremum*, o *join*).

**Demostración · [Proposición 5.18](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-orden).** Las proyecciones $p\to a$, $p\to b$ dicen $p\le a$ y $p\le b$. Un cono $(x,f,g)$ es un $x$ con $x\le a$ y $x\le b$, y la flecha $x\to p$ dice $x\le p$. La propiedad universal dice entonces que $p$ es cota inferior y que es mayor o igual que toda cota inferior: es el ínfimo. La unicidad de la flecha está garantizada. El caso del supremo es el dual.

∎

En $\operatorname{Div}(12)$ el ínfimo es el máximo común divisor y el supremo el mínimo común múltiplo: para 4 y 6 el producto es $2$ y el coproducto $12$. El mcd aparece sin hacer cuentas con los números: basta mirar las flechas.

*Diagrama: **Productos y coproductos en un orden.** $1$ también es una cota inferior de 4 y 6, pero no la mayor: pasa por 2.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-8))

Si dos elementos tienen varias cotas inferiores y ninguna es mayor que las demás, no hay ínfimo, y entonces tampoco producto. Los órdenes en que todo par tiene ínfimo y supremo se llaman **retículos** (*lattices*).

## Productos y coproductos infinitos, y cuándo no existen

La definición sirve igual para una familia $(A_i)_{i\in I}$: un producto $\prod_iA_i$ tiene una proyección $\pi_i$ por índice, y para toda familia $f_i:X\to A_i$ hay una única $u$ con $\pi_i\circ u=f_i$. Con $I=\varnothing$ no hay condiciones: $u:X\to\prod$ es única para todo $X$. Luego el **producto vacío es el objeto terminal** y, dualmente, el coproducto vacío es el inicial.

En $\mathbf{Set}$, $\prod_iA_i$ son las funciones de elección $i\mapsto a_i\in A_i$; que no sea vacío cuando todos los $A_i$ son no vacíos es el [axioma de elección](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html). En $\mathbf{Grp}$ también hay productos infinitos, componente a componente. En $\mathbf{Top}$ hay que elegir bien la topología: la de las «cajas» $\prod_iU_i$, con todos los $U_i$ abiertos cualesquiera, **no** da el producto.

**Ejemplo 5.19** (la topología de cajas no sirve). En $\mathbb R^{\mathbb N}$ sea $\Delta(t)=(t,t,t,\dots)$. Cada $\pi_n\circ\Delta=\operatorname{id}$ es continua, así que en el producto $\Delta$ debe ser continua. Con la topología de cajas, $\prod_n(-\tfrac1n,\tfrac1n)$ es abierto, pero su preimagen es $\bigcap_n(-\tfrac1n,\tfrac1n)=\{0\}$, que no es abierto en $\mathbb R$. La topología producto pide que solo finitos $U_i$ sean distintos del total, y entonces las preimágenes son intersecciones finitas.

Y a veces no existe nada. Tres casos, con sus demostraciones.

**Teorema 5.20** (los grupos finitos no tienen todos los coproductos). En la categoría de grupos finitos no existe el coproducto de $\mathbb Z/2$ y $\mathbb Z/2$.

**Demostración · [Teorema 5.20](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-sin-finitos).** Supón que $(P,i_1,i_2)$ lo es. El grupo **diedral** (*dihedral*) $D_n$, de orden $2n$, se genera con dos reflexiones $s$ y $sr$. Los homomorfismos $1\mapsto s$ y $1\mapsto sr$ desde $\mathbb Z/2$ dan $h:P\to D_n$. Su imagen contiene $s$ y $sr$, y por tanto $r=s(sr)$: es todo $D_n$. Así $\lvert P\rvert\ge2n$ para todo $n\ge3$, imposible si $P$ es finito.

∎

En $\mathbf{Grp}$ sí existe: es el producto libre $\mathbb Z/2*\mathbb Z/2$, el diedral infinito. Para los productos: en los conjuntos finitos no hay un producto de una cantidad numerable de copias de $\{0,1\}$, porque sus puntos, las flechas $1\to P$, serían las sucesiones de ceros y unos, que no son numerables. En los cuerpos, $\mathbb F_2\times\mathbb F_3$ no existe: un morfismo de cuerpos $K\to\mathbb F_2$ obliga a que $K$ tenga característica 2, y $K\to\mathbb F_3$ a que tenga característica 3, así que no hay ni un solo cono.

*Diagrama: **Tres maneras de no existir.** Falta tamaño, faltan puntos o no hay candidatos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-9))

¿Podría una categoría **pequeña** tener todos los productos? Sí, pero solo si es un **preorden** (*preorder*).

**Teorema 5.21** (Freyd: pequeña y completa en productos implica preorden). Si $\mathcal C$ es pequeña y tiene todos los productos indexados por conjuntos, entre dos objetos hay a lo sumo una flecha.

**Demostración · [Teorema 5.21](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-freyd).** Supón $f\ne g:A\to B$ y sea $I$ el conjunto de todas las flechas de $\mathcal C$. Sea $P=\prod_{i\in I}B$. Las familias con cada componente igual a $f$ o a $g$ dan flechas distintas $A\to P$, así que $\lvert\operatorname{Hom}(A,P)\rvert\ge2^{\lvert I\rvert}$. Pero $\operatorname{Hom}(A,P)\subseteq I$, y por Cantor $2^{\lvert I\rvert}>\lvert I\rvert$: contradicción.

∎

Antes de leer más, prueba el buscador. Arranca en una categoría nueva, con una flecha de más. También son nuevos el orden de cinco objetos y el preorden; en el triángulo del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) todavía no se ha calculado ningún producto, y $\operatorname{Div}(12)$, ya resuelta, sirve de control.

> **Laboratorio interactivo: ¿Hay producto? En una categoría finita dibujada, elige dos objetos y el laboratorio busca el candidato o el contraejemplo**
>
> Toca objetos para elegir $A$, $B$ y un candidato $P$ con sus proyecciones. Si $P$ no sirve, la lectura muestra el objeto de prueba $X$ y el par de flechas que lo refutan, con cuántas flechas $u$ aparecen. El botón «Buscar» recorre toda la categoría. Predice antes de pulsarlo.
>
> Toca un objeto para elegirlo. Para el candidato P, elige también sus dos proyecciones. Las identidades no se dibujan y hay una por objeto. En los órdenes solo se dibujan las flechas directas del diagrama de Hasse; las compuestas también existen.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-5

### Práctica (en la terminal): Construir el producto y el coproducto en Python y contar las flechas que conmutan

En la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

Guarda este programa como `productos.py` junto a `catfin.py` y ejecútalo con `python productos.py`. Las funciones entre conjuntos finitos son diccionarios; el programa cuenta **por fuerza bruta** todas las funciones que hacen conmutar los triángulos, y al final busca productos en una categoría de `catfin`.

```
import sys
from itertools import product

from catfin import divisores, triangulo

sys.stdout.reconfigure(encoding="utf-8")  # catfin usa «→»

def funciones(X, Y):
    """Todas las funciones X → Y, como diccionarios."""
    for valores in product(Y, repeat=len(X)):
        yield dict(zip(X, valores))

def producto(A, B):
    P = [(a, b) for a in A for b in B]
    return P, {p: p[0] for p in P}, {p: p[1] for p in P}

def par(f, g):
    """⟨f, g⟩ : X → A×B."""
    return {x: (f[x], g[x]) for x in f}

def coproducto(A, B):
    S = [(1, a) for a in A] + [(2, b) for b in B]
    return S, {a: (1, a) for a in A}, {b: (2, b) for b in B}

def copar(f, g):
    """[f, g] : A+B → Y."""
    return {**{(1, a): y for a, y in f.items()}, **{(2, b): y for b, y in g.items()}}

def tras(g, f):
    """La composición g ∘ f."""
    return {x: g[f[x]] for x in f}

A, B, X, Y = [1, 2, 3], ["x", "y"], ["s", "t"], [0, 1]
P, p1, p2 = producto(A, B)
S, i1, i2 = coproducto(A, B)
print("|AxB| =", len(P), " |A+B| =", len(S))

f, g = {"s": 1, "t": 3}, {"s": "y", "t": "x"}
u = par(f, g)
print("<f, g> =", u)
buenas = [h for h in funciones(X, P) if tras(p1, h) == f and tras(p2, h) == g]
print("funciones X -> AxB:", len(P) ** len(X), "; hacen conmutar:", len(buenas), buenas == [u])

h, k = {1: 0, 2: 1, 3: 1}, {"x": 1, "y": 0}
v = copar(h, k)
buenas = [w for w in funciones(S, Y) if tras(w, i1) == h and tras(w, i2) == k]
print("funciones A+B -> Y:", len(Y) ** len(S), "; hacen conmutar:", len(buenas), buenas == [v])

# para TODOS los pares (f, g), no solo para uno
todos = all(sum(tras(p1, w) == f and tras(p2, w) == g for w in funciones(X, P)) == 1
            for f in funciones(X, A) for g in funciones(X, B))
print("unicidad para los", len(A) ** len(X) * len(B) ** len(X), "pares (f, g):", todos)

def productos(c, a, b):
    """Todos los (P, p, q) que son producto de a y b en la categoría finita c."""
    def sirve(P, p, q):
        return all(sum(c.comp[p, w] == f and c.comp[q, w] == g for w in c.hom(X, P)) == 1
                   for X in c.objetos for f in c.hom(X, a) for g in c.hom(X, b))
    return [(P, p, q) for P in c.objetos for p in c.hom(P, a) for q in c.hom(P, b) if sirve(P, p, q)]

print("Div(12), 4 y 6:", productos(divisores(12), 4, 6))
print("triángulo, A y B:", productos(triangulo(), "A", "B"))
```

La salida es:

```
|AxB| = 6  |A+B| = 5
<f, g> = {'s': (1, 'y'), 't': (3, 'x')}
funciones X -> AxB: 36 ; hacen conmutar: 1 True
funciones A+B -> Y: 32 ; hacen conmutar: 1 True
unicidad para los 36 pares (f, g): True
Div(12), 4 y 6: [(2, '2→4', '2→6')]
triángulo, A y B: [('A', 'id_A', 'f')]
```

Qué observar: de las 36 funciones posibles exactamente una conmuta, y es la que se arma con las dos componentes; la flecha única queda determinada por $f$ y $g$ y por ninguna otra cosa. En el triángulo del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) el producto de $A$ y $B$ es $A$ mismo: cambia `"A", "B"` por `"B", "C"` y predice antes de correrlo.

## Objetos cero y categorías con biproductos: los espacios vectoriales

Un **objeto cero** (*zero object*) $0$ es a la vez inicial y terminal. Entonces entre cada par de objetos hay una flecha distinguida $0_{AB}:A\to0\to B$. $\mathbf{Set}$ no tiene cero (su inicial es $\varnothing$ y su terminal un punto); $\mathbf{Grp}$, $\mathbf{Ab}$ y $\mathbf{Vect}_K$ sí.

**Definición 5.22** (biproducto). En una categoría con objeto cero, un **biproducto** (*biproduct*) de $A$ y $B$ es un objeto $A\oplus B$ con $\iota_1,\iota_2,\pi_1,\pi_2$ tal que $(A\oplus B,\pi_1,\pi_2)$ es producto, $(A\oplus B,\iota_1,\iota_2)$ es coproducto, $\pi_i\circ\iota_i=\operatorname{id}$ y $\pi_j\circ\iota_i=0$ si $i\ne j$.

**Teorema 5.23** (en Vect la suma directa es biproducto). En $\mathbf{Vect}_K$, $V\oplus W$ con $\iota_1(v)=(v,0)$, $\iota_2(w)=(0,w)$ y las proyecciones es un biproducto.

**Demostración · [Teorema 5.23](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-vect).** Producto: $\langle f,g\rangle(x)=(fx,gx)$ es lineal y única, como en (a) del [Teorema 5.7](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-mundos). Coproducto: dadas lineales $f:V\to Z$, $g:W\to Z$, la aplicación $[f,g](v,w)=fv+gw$ es lineal, cumple $[f,g]\circ\iota_1=f$ y $[f,g]\circ\iota_2=g$, y es la única porque $(v,w)=\iota_1(v)+\iota_2(w)$. Las ecuaciones de $\pi_j\circ\iota_i$ se leen de las fórmulas.

∎

*Diagrama: **Biproducto y matrices.** Las cuatro ecuaciones y la forma que toma una flecha entre biproductos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-10))

Como $A_1\oplus A_2$ es coproducto, una flecha que sale de él se determina por sus restricciones; como $B_1\oplus B_2$ es producto, una que llega se determina por sus componentes. Luego $h:A_1\oplus A_2\to B_1\oplus B_2$ equivale a la **matriz** de las cuatro flechas $h_{ij}=\pi_i\circ h\circ\iota_j:A_j\to B_i$. En $\mathbf{Vect}_K$ la composición es el producto de matrices: como $\iota_1\circ\pi_1+\iota_2\circ\pi_2=\operatorname{id}$,

$$
\begin{aligned}(k\circ h)_{il}&=\pi_i\circ k\circ h\circ\iota_l\\ &=\sum_{j}(\pi_i\circ k\circ\iota_j)\\ &\qquad\circ(\pi_j\circ h\circ\iota_l)\\ &=\sum_{j}k_{ij}\circ h_{jl}.\end{aligned}\tag{5.3}
$$

También la suma de aplicaciones se reconstruye solo con flechas: $f+g=[\operatorname{id},\operatorname{id}]\circ(f\oplus g)\circ\langle\operatorname{id},\operatorname{id}\rangle$, porque envía $x$ a $(x,x)$, luego a $(fx,gx)$ y por fin a $fx+gx$.

Haya o no biproductos, cuando hay objeto cero, productos y coproductos existe una flecha canónica $G+H\to G\times H$: la de matriz con identidades en la diagonal y ceros fuera. En $\mathbf{Grp}$, para $\mathbb Z/2$ y $\mathbb Z/3$ es $\mathbb Z/2*\mathbb Z/3\to\mathbb Z/6$: sobreyectiva y no iso, porque el dominio es infinito y el codominio no. (Si un factor es el grupo trivial, sí es iso.) Tener biproductos es pedir que esa flecha sea iso. Con infinitos sumandos la igualdad se rompe incluso en $\mathbf{Vect}_K$: la suma directa $\bigoplus_{\mathbb N}K$ son las sucesiones con finitos términos no nulos y es el coproducto; el producto $K^{\mathbb N}$ son todas. La sucesión constante $1$ está en una y no en la otra.

## Los tipos producto y suma de un lenguaje (los tipos algebraicos están en Lenguajes de programación)

Los lenguajes llaman a estas construcciones por otros nombres. Un **tipo producto** es un par, una tupla, un registro o una `struct`; un **tipo suma** es un `enum` con datos, un `Either`, una unión etiquetada (*tagged union*). La tabla es la de los [tipos algebraicos](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html):

| Tipo | Haskell y Rust | Construir y consumir |
|---|---|---|
| $A\times B$ | `(a, b)` · `(A, B)` | $\langle f,g\rangle$ · `fst`, `snd` |
| $A+B$ | `Either` · `Result` | `Left`, `Right` · $[f,g]$ |
| $1$ | `()` · `()` | un valor · nada |
| $0$ | `Void` · `Infallible` | imposible · `absurd` |

El nombre «algebraico» viene de que los tamaños se suman y multiplican: con $\lvert A\rvert=3$ y $\lvert B\rvert=2$, $\lvert A\times B\rvert=6$ y $\lvert A+B\rvert=5$. Algunas leyes del álgebra son isomorfismos de $\mathbf{Set}$ y de $\mathbf{Tip}$.

**Proposición 5.24** (distributividad en Set y Tip). $A\times(B+C)\cong(A\times B)+(A\times C)$.

**Demostración · [Proposición 5.24](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-distributiva).** De izquierda a derecha: `(a, Left b)` va a `Left (a, b)` y `(a, Right c)` a `Right (a, c)`. De derecha a izquierda: `Left (a, b)` va a `(a, Left b)` y `Right (a, c)` a `(a, Right c)`. Las dos son totales y componerlas en cualquier orden devuelve el valor inicial caso por caso.

∎

No es general: en $\mathbf{Vect}_K$ con $\oplus$ como producto y coproducto, $\dim A\oplus(B\oplus C)=a+b+c$ y $\dim(A\oplus B)\oplus(A\oplus C)=2a+b+c$. Una categoría con productos y coproductos donde esta ley vale se llama **distributiva**.

En $\mathbf{Tip}$ la propiedad universal es un contrato de refactorización: si una función devuelve un par, da lo mismo calcular dos funciones por separado, porque solo hay una forma de juntarlas. Y el `match` obliga a tratar cada caso de la suma, que es la otra mitad del mismo contrato.

> **En la práctica.** Rust usa `Option` y `Result` como sumas, y su operador `?` propaga el caso de error. TypeScript modela sumas con [uniones discriminadas](https://www.typescriptlang.org/docs/handbook/2/narrowing.html), que estrechan el tipo según una etiqueta. En Lean, la biblioteca mathlib define las propiedades universales con los nombres [`CategoryTheory.Limits.BinaryFan`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Limits/Shapes/BinaryProducts/BinaryFan.html) para los conos, y [`prod.lift` y `coprod.desc`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Limits/Shapes/BinaryProducts/BinaryProducts.html) para $\langle f,g\rangle$ y $[f,g]$.

## Ejercicios

**Ejercicio 5.1** ★☆☆. En $\operatorname{Div}(12)$, calcula el producto y el coproducto de $3$ y $4$, de $2$ y $6$, y di cuál es el objeto terminal.

**Pista.** Producto es el mcd, coproducto el mcm.

**Solución.** De $3$ y $4$: producto $1$, coproducto $12$. De $2$ y $6$: producto $2$, coproducto $6$. El terminal es $12$, que es el producto vacío.

**Ejercicio 5.2** ★☆☆. Con $X$ de 4 elementos, $A=\{1,2,3\}$ y $B=\{x,y\}$, ¿cuántas funciones $X\to A\times B$ hay? Comprueba [(5.2)](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#eq:cat05-hom) contando los pares.

**Pista.** $\lvert\operatorname{Hom}(X,Y)\rvert=\lvert Y\rvert^{\lvert X\rvert}$.

**Solución.** $6^4=1296$, y $3^4\cdot2^4=81\cdot16=1296$. Cada función corresponde a un solo par.

**Ejercicio 5.3** ★★☆. Demuestra que si $1$ es terminal, $(A,\operatorname{id}_A,!_A)$ es un producto de $A$ y $1$.

**Pista.** Dados $f:X\to A$ y $g:X\to1$, ¿qué puede ser $g$?

**Solución.** Sea $!_A:A\to1$ la única flecha. Como $1$ es terminal, $g=!_X$. La flecha $u=f$ cumple $\operatorname{id}\circ u=f$ y $!_A\circ f=!_X$. Cualquier $u'$ con $\operatorname{id}\circ u'=f$ es $f$. Por el [Teorema 5.5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-unicidad), $A\times1\cong A$.

**Ejercicio 5.4** ★★☆. Demuestra que $(A\times B)\times C\cong A\times(B\times C)$.

**Pista.** Muestra que los dos son productos de la familia de tres objetos.

**Solución.** $(A\times B)\times C$ con $\pi_1\circ\pi_1$, $\pi_2\circ\pi_1$ y $\pi_2$ es un producto de $A,B,C$: dadas $f,g,h$ desde $X$, la única $u$ es $\langle\langle f,g\rangle,h\rangle$, por aplicar dos veces la propiedad. Análogamente $A\times(B\times C)$. Y un producto de una familia es único salvo único iso, con la misma demostración que para dos factores.

**Ejercicio 5.5** ★★☆. En $\mathbf{Set}$, ¿cuándo es sobreyectiva $\pi_1:A\times B\to A$? Da un ejemplo donde no lo sea.

**Pista.** Mira $B=\varnothing$.

**Solución.** Es sobreyectiva si y solo si $B\ne\varnothing$ o $A=\varnothing$. Con $B\ne\varnothing$, dado $a$ toma $(a,b)$. Con $B=\varnothing$ y $A\ne\varnothing$, $A\times B=\varnothing$ y no cubre $A$. Las proyecciones no tienen por qué ser epimorfismos.

**Ejercicio 5.6** ★★☆. Reduce en $\mathbb Z/2*\mathbb Z/3$ la palabra $a\,b\,a\,a\,b\,b\,a$. Después demuestra que hay $3\cdot2^m$ palabras reducidas de longitud $2m+1$.

**Pista.** Las letras alternan entre $a$ y una de $b,b^2$.

**Solución.** $a\,b\,a\,a\,b\,b\,a\to a\,b\,b\,b\,a\to a\,a\to$ vacía: es el neutro. Longitud $2m+1$ con alternancia: si empieza en $a$ hay $m$ posiciones de $\{b,b^2\}$, $2^m$ palabras; si empieza en $b$ hay $m+1$ posiciones, $2^{m+1}$. En total $3\cdot2^m$. Para $m=0,1,2,3$ da $3,6,12,24$.

**Ejercicio 5.7** ★★☆. El grupo de Klein $V_4=\mathbb Z/2\times\mathbb Z/2$ no es el coproducto de $\mathbb Z/2$ consigo mismo en $\mathbf{Grp}$. Usa que $\lvert\operatorname{Hom}(V_4,S_3)\rvert=10$.

**Pista.** ¿Cuántos pares de homomorfismos $\mathbb Z/2\to S_3$ hay?

**Solución.** Si fuera el coproducto, $\lvert\operatorname{Hom}(V_4,S_3)\rvert=\lvert\operatorname{Hom}(\mathbb Z/2,S_3)\rvert^2=4^2=16\ne10$. Los 6 pares que faltan son los de dos transposiciones distintas, que no conmutan.

**Ejercicio 5.8** ★★★. Demuestra que en $\mathbf{Ab}$ la suma directa infinita $\bigoplus_{n\in\mathbb N}\mathbb Z/2$ es el coproducto y que **no** es isomorfa al producto $\prod_{n}\mathbb Z/2$.

**Pista.** Cuenta cardinales.

**Solución.** Dados $f_n:\mathbb Z/2\to K$, $u(x)=\sum_nf_n(x_n)$ es una suma finita (casi todos los $x_n$ son $0$), es homomorfismo y cumple $u\circ\iota_n=f_n$; es única porque los $\iota_n(1)$ generan. La suma directa es numerable (unión numerable de conjuntos finitos) y el producto tiene $2^{\aleph_0}$ elementos, no numerable: no hay biyección.

**Ejercicio 5.9** ★★★. Demuestra que en una categoría con objeto cero y biproductos, $[\operatorname{id},0]:A\oplus B\to A$ coincide con $\pi_1$.

**Pista.** Usa la unicidad del coproducto: ¿qué hacen ambas flechas tras $\iota_1$ y $\iota_2$?

**Solución.** $\pi_1\circ\iota_1=\operatorname{id}$ y $\pi_1\circ\iota_2=0$, que son las ecuaciones que definen $[\operatorname{id},0]$. Por unicidad en la propiedad del coproducto, $\pi_1=[\operatorname{id},0]$.

## Con la IA

### Prompt para la IA: Ponme una propiedad universal

```
Elige una categoría concreta (conjuntos finitos, grupos pequeños, un orden dibujado o tipos) y dos objetos, y pídeme el producto o el coproducto. Yo daré el objeto y las flechas. Después dame un objeto de prueba con dos flechas y pídeme la flecha única. Corrige señalando si me falla la existencia o la unicidad.
```

### Prompt para la IA: Revisa mi demostración de unicidad

```
Te voy a pasar una demostración de que dos objetos con la misma propiedad universal son isomorfos. Comprueba que construyo las dos flechas con las propiedades correctas, que uso la unicidad para identificar cada composición con la identidad y que no supongo lo que quiero probar. Señala el primer error sin escribir la solución.
```

## La idea clave

Una propiedad universal describe un objeto por las flechas que todos los demás tienen hacia él (o desde él): se pide existencia y unicidad, y con eso queda determinado. El producto es el cono terminal, el coproducto su dual, y la misma frase produce el par ordenado, el producto de grupos, la topología producto, el ínfimo, el producto libre y los tipos de un lenguaje. Que exista es otra cosa, y depende de la categoría. **Un objeto definido por una propiedad universal queda determinado salvo un único isomorfismo.**

## Pruébate

### Pruébate

- **¿Qué dos cosas pide la propiedad universal del producto?**
  Respuesta: Para todo $X$ y todo par $f,g$, que exista una flecha $u$ con $\pi_1\circ u=f$ y $\pi_2\circ u=g$, y que sea la única.
- **¿Por qué dos productos son isomorfos?**
  Respuesta: Cada uno da una flecha única al otro; las composiciones respetan las proyecciones, igual que la identidad, así que son la identidad.
- **¿Cuál es el coproducto de $\mathbb Z/2$ y $\mathbb Z/3$ en $\mathbf{Ab}$ y en $\mathbf{Grp}$?**
  Respuesta: $\mathbb Z/6$ en $\mathbf{Ab}$ y el producto libre infinito $\mathbb Z/2*\mathbb Z/3$ en $\mathbf{Grp}$.
- **En un orden parcial, ¿qué son el producto y el coproducto?**
  Respuesta: El ínfimo y el supremo.
- **¿Qué es el producto de una familia vacía?**
  Respuesta: El objeto terminal.
- **¿Por qué la topología de cajas no da el producto infinito?**
  Respuesta: La diagonal tiene componentes continuas y no es continua para ella.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una categoría extensiva y por qué las uniones disjuntas de $\mathbf{Set}$ se comportan mejor que los coproductos de grupos?
   Pista: busca «extensive category coproducts pullback stable».
2. Si los dos lados de una unión de TypeScript comparten valores, como `'a' | 'b'` con `'b' | 'c'`, ¿sigue siendo un coproducto?
   Pista: busca «tagged vs untagged union».
3. ¿Cómo se prueba que un producto de compactos es compacto, y por qué usa el axioma de elección?
   Pista: busca «Tychonoff theorem axiom of choice».
4. ¿Qué es un álgebra libre y en qué se parece al producto libre?
   Pista: busca «free algebra coproduct».
5. ¿Qué son las categorías aditivas?
   Pista: busca «additive category biproducts enriched over abelian groups».

## Para saber más

### Para saber más

- [Product (category theory)](https://en.wikipedia.org/wiki/Product_%28category_theory%29) · definición, ejemplos y el diagrama del producto, en inglés
- [Coproduct](https://en.wikipedia.org/wiki/Coproduct) · el dual en muchas categorías, en inglés
- [Universal property](https://en.wikipedia.org/wiki/Universal_property) · la noción general con flechas universales, en inglés
- [Free product](https://en.wikipedia.org/wiki/Free_product) · palabras reducidas y producto libre de grupos, en inglés
- [Product topology](https://en.wikipedia.org/wiki/Product_topology) · la topología producto y su propiedad universal, en inglés
- [Basic Category Theory, de Tom Leinster](https://arxiv.org/abs/1612.09375) · libro de acceso libre con propiedades universales desde el primer capítulo, en inglés
- [Seven Sketches in Compositionality, de Fong y Spivak](https://arxiv.org/abs/1803.05316) · categorías aplicadas, con órdenes y productos, en inglés
- [Data.Either](https://hackage.haskell.org/package/base/docs/Data-Either.html) · el coproducto en la biblioteca de Haskell, en inglés
- [std::result en Rust](https://doc.rust-lang.org/std/result/) · el tipo suma para errores, en inglés

---

# Límites y colímites

*Los pares de filas que un JOIN devuelve, dos discos cosidos por su borde que forman una esfera, un número de dígitos infinitos hacia la izquierda y los racionales armados con fracciones son dos construcciones repetidas: recortar lo que es compatible y pegar lo que debe coincidir. Este capítulo las define de una vez para cualquier diagrama, demuestra que con productos y ecualizadores se tienen todos los límites, y muestra qué funtores respetan la construcción y cuáles la rompen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [producto](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) se definió con una propiedad universal: un objeto con dos flechas hacia los factores, por el que todo otro objeto así pasa de forma única. La misma frase sirve para mucho más. Si en lugar de dos objetos sueltos se dan objetos **unidos por flechas**, y se pide que las patas hacia ellos respeten esas flechas, aparece el **límite** (*limit*). Si se dan vuelta todas las flechas, aparece el **colímite** (*colimit*). De esa única definición salen todos los ejemplos del capítulo.

> **Imagínalo así.** Armar una mudanza con condiciones es un límite: se piden todas las combinaciones de camión, chofer y horario que **cumplen a la vez** cada restricción, y nada más. Coser una pelota es un colímite: se toman piezas sueltas y se declara qué borde de una es el mismo que qué borde de otra. En el primer caso se recorta, en el segundo se pega.

## Diagramas como funtores y conos sobre un diagrama

Para hablar de «unos objetos unidos por flechas» sin escribirlos uno por uno, se usa una categoría pequeña $\mathcal J$, la **categoría índice** (*index category*), que dibuja la forma, y un funtor que la copia.

**Definición 6.1** (diagrama y cono). Un **diagrama** (*diagram*) de forma $\mathcal J$ en $\mathcal C$ es un funtor $D:\mathcal J\to\mathcal C$ con $\mathcal J$ pequeña. Un **cono** (*cone*) sobre $D$ con vértice $N$ es una familia de flechas $\nu_j:N\to Dj$, una por objeto $j$ de $\mathcal J$, tal que para toda flecha $u:i\to j$

$$
Du\circ\nu_i=\nu_j .\tag{6.1}
$$

Un **cocono** (*cocone*) con vértice $N$ es una familia $\kappa_j:Dj\to N$ con $\kappa_j\circ Du=\kappa_i$.

Las flechas $\nu_j$ son las **patas** (*legs*) del cono. No hace falta comprobar [(6.1)](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#eq:cat06-cono) en todas las flechas: si vale para $u$ y para $v$ componibles, vale para $v\circ u$, porque $D(v\circ u)\circ\nu_i=Dv\circ Du\circ\nu_i=Dv\circ\nu_j=\nu_k$. Basta con las flechas que generan $\mathcal J$, así que un diagrama se puede dibujar como un grafo, con la [categoría libre](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) de sus caminos como $\mathcal J$.

**Definición 6.2** (límite y colímite). Un **límite** de $D$ es un cono $(L,\pi_j)$ tal que para todo cono $(N,\nu_j)$ existe una única flecha $h:N\to L$ con $\pi_j\circ h=\nu_j$ para todo $j$. Un **colímite** es un cocono $(C,\iota_j)$ tal que para todo cocono $(N,\kappa_j)$ existe una única $h:C\to N$ con $h\circ\iota_j=\kappa_j$. Se escriben $\lim D$ y $\operatorname{colim}D$.

*Diagrama: **Un diagrama y sus conos.** Arriba, la forma $\mathcal J$; el funtor $D$ la copia abajo, en $\mathcal C$. Las patas del límite $L$ están en verde; todo otro cono, con vértice $N$, pasa por $L$ mediante la única flecha punteada $N\to L$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-1))

**Proposición 6.3** (el límite es único salvo un único isomorfismo). Si $(L,\pi_j)$ y $(L',\pi'_j)$ son límites de $D$, hay un único isomorfismo $\varphi:L'\to L$ con $\pi_j\circ\varphi=\pi'_j$ para todo $j$. Lo mismo vale para colímites.

**Demostración · [Proposición 6.3](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-unicidad).** Como $(L,\pi_j)$ es límite, hay una única $\varphi:L'\to L$ con $\pi_j\circ\varphi=\pi'_j$. Como $L'$ también lo es, hay una única $\psi:L\to L'$ con $\pi'_j\circ\psi=\pi_j$. Entonces $\varphi\circ\psi:L\to L$ cumple $\pi_j\circ(\varphi\circ\psi)=\pi'_j\circ\psi=\pi_j$, igual que $\operatorname{id}_L$. La unicidad de la flecha del cono $(L,\pi_j)$ a sí mismo da $\varphi\circ\psi=\operatorname{id}_L$, y del mismo modo $\psi\circ\varphi=\operatorname{id}_{L'}$. Para colímites es el enunciado dual, en $\mathcal C^{op}$. $\blacksquare$

∎

Dos flechas $h,h'$ hacia un límite con $\pi_j\circ h=\pi_j\circ h'$ para todo $j$ son iguales, porque son la flecha del mismo cono.

## Ecualizadores y coecualizadores: el núcleo y el cociente

El diagrama más chico que no es un producto tiene dos flechas **paralelas** (*parallel*) $f,g:X\rightrightarrows Y$. Un cono sobre él es una flecha $h:N\to X$ con $f\circ h=g\circ h$ (la pata hacia $Y$ es $f\circ h$).

**Definición 6.4** (ecualizador y coecualizador). El **ecualizador** (*equalizer*) de $f,g:X\to Y$ es una flecha $e:E\to X$ con $f\circ e=g\circ e$ y universal: todo $h:N\to X$ con $f\circ h=g\circ h$ se escribe $h=e\circ\bar h$ con $\bar h$ única. El **coecualizador** (*coequalizer*) es una flecha $q:Y\to Q$ con $q\circ f=q\circ g$ y universal: todo $h:Y\to Z$ con $h\circ f=h\circ g$ se escribe $h=\bar h\circ q$ con $\bar h$ única.

**Proposición 6.5** (ecualizadores son monos, coecualizadores son epis). Todo ecualizador es un [monomorfismo](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) y todo coecualizador es un epimorfismo.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-mono-epi).** Sea $e:E\to X$ el ecualizador de $f,g$ y $a,b:N\to E$ con $e\circ a=e\circ b$. La flecha $h=e\circ a$ cumple $f\circ h=f\circ e\circ a=g\circ e\circ a=g\circ h$, así que se escribe de forma única como $e\circ\bar h$. Tanto $a$ como $b$ sirven de $\bar h$, luego $a=b$. El caso de los coecualizadores es el dual. $\blacksquare$

∎

*Diagrama: **Recortar y pegar.** Arriba, el ecualizador $E$ es la parte de $X$ donde $f$ y $g$ coinciden. Abajo, el coecualizador $Q$ es $Y$ con $f(x)$ y $g(x)$ identificados. En los dos, la flecha punteada es la única que completa el triángulo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-2))

**En conjuntos**, el ecualizador es $E=\{x\in X: f(x)=g(x)\}$ con la inclusión: un $h$ con $f\circ h=g\circ h$ toma sus valores en $E$, y $\bar h$ es el mismo $h$ con codominio recortado. **En grupos**, ese conjunto es un subgrupo y el mismo argumento vale con homomorfismos. **En espacios**, es el subconjunto con la [topología de subespacio](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html), que hace continua a $\bar h$. El caso especial $g=1$, el homomorfismo trivial, es el **núcleo** (*kernel*): $\ker f=\operatorname{eq}(f,1)$.

**El coecualizador pide más trabajo**, porque los pares $(f(x),g(x))$ no forman una relación de equivalencia. En $\mathbf{Set}$ se toma la menor equivalencia $\sim$ de $Y$ que los contiene (cerrarla por reflexividad, simetría y transitividad, ver [relaciones de equivalencia](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html)) y $Q=Y/{\sim}$.

**Proposición 6.6** (el coecualizador en conjuntos, grupos y espacios). En $\mathbf{Set}$, $q:Y\to Y/{\sim}$ es el coecualizador. En $\mathbf{Grp}$, es el cociente $H/N$ por el menor subgrupo normal $N$ de $H=Y$ que contiene todos los $f(x)g(x)^{-1}$. En $\mathbf{Top}$, es $Y/{\sim}$ con la topología cociente.

**Demostración · [Proposición 6.6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-coeq-set).** **Conjuntos.** $q\circ f=q\circ g$ por construcción. Si $h\circ f=h\circ g$, la relación $y\approx y'\iff h(y)=h(y')$ es una equivalencia que contiene los pares $(f(x),g(x))$, luego contiene $\sim$. Así $h$ es constante en cada clase y define $\bar h[y]=h(y)$, la única con $\bar h\circ q=h$ porque $q$ es sobreyectiva.

**Grupos.** $q\circ f=q\circ g$ porque $f(x)g(x)^{-1}\in N=\ker q$. Si $h\circ f=h\circ g$, cada $f(x)g(x)^{-1}$ está en $\ker h$, que es [normal](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html), luego $N\subseteq\ker h$ y $h$ factoriza de forma única por $H/N$.

**Espacios.** Como en conjuntos se obtiene una única $\bar h$; es continua porque, para $U$ abierto de $Z$, $q^{-1}(\bar h^{-1}U)=h^{-1}U$ es abierto, que es la definición de la topología cociente. $\blacksquare$

∎

El **conúcleo** (*cokernel*) $\operatorname{coeq}(f,1)$ de $f:G\to H$ es $H/N$ con $N$ el subgrupo normal generado por la imagen (que por sí sola no tiene por qué ser normal): si $G=\mathbb Z/2$ entra en $S_3$ como una transposición, $N=S_3$.

> **Laboratorio interactivo: El coecualizador: dos funciones paralelas y el cociente que identifica sus imágenes, con las clases coloreadas**
>
> Define $f$ y $g$ de tres a cinco elementos y mira las clases en que se parte $Y$. Toca los puntos de $Y$ para elegir una función $h$ de $Y$ en $\{0,1\}$: la lectura dice si $h\circ f=h\circ g$ y, en ese caso, la única $\bar h$ sobre el cociente. Arranca con $f=(1,2,4)$ y $g=(2,3,5)$, cuyas clases son $\{1,2,3\}$ y $\{4,5\}$.
>
> Cambia f y g con las listas. Toca los puntos de Y para definir una función h: Y → {0, 1} y mira cuándo pasa por Q.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-1

## Productos fibrados y sumas amalgamadas: la intersección, la preimagen y el pegado de espacios

**Definición 6.7** (producto fibrado y suma amalgamada). El **producto fibrado** (*pullback*) de $X\xrightarrow{f}Z\xleftarrow{g}Y$ es el límite de ese diagrama: un objeto $P$ con $p:P\to X$, $q:P\to Y$, $f\circ p=g\circ q$, universal. La **suma amalgamada** o pegado (*pushout*) de $X\xleftarrow{f}C\xrightarrow{g}Y$ es el colímite dual, y se escribe $X\sqcup_CY$.

En $\mathbf{Set}$ el producto fibrado es el conjunto de pares que coinciden en el destino:

$$
\begin{gathered}
X\times_Z Y=\\
\{(x,y): f(x)=g(y)\} .
\end{gathered}\tag{6.2}
$$

**Demostración.** Las proyecciones cumplen $f\circ p=g\circ q$. Un cono $(a:N\to X,\ b:N\to Y)$ con $f\circ a=g\circ b$ da $n\mapsto(a(n),b(n))$, que cae en el conjunto de [(6.2)](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#eq:cat06-fibrado) y es la única flecha que compone con $p$ y $q$ a $a$ y $b$. $\blacksquare$

∎

En $\mathbf{Grp}$ es el mismo conjunto, subgrupo de $X\times Y$; en $\mathbf{Top}$, el subespacio de $X\times Y$. Dos casos tienen nombre propio. Si $g$ es la inclusión de un subconjunto $S\subseteq Z$, el producto fibrado es la **preimagen** (*preimage*) $f^{-1}(S)$. Si $f$ y $g$ son inclusiones de $S$ y $T$, es la **intersección** (*intersection*) $S\cap T$.

**Ejemplo 6.8** (pares que coinciden). Sea $f:\{1,2,3,4\}\to\{0,1\}$ la paridad ($f(1)=f(3)=1$) y $g:\{a,b,c\}\to\{0,1\}$ con $g(a)=0$, $g(b)=g(c)=1$. El producto fibrado son los $6$ pares $(1,b)$, $(1,c)$, $(2,a)$, $(3,b)$, $(3,c)$ y $(4,a)$.

Eso es un `JOIN` por igualdad de **SQL** (*Structured Query Language*, lenguaje de consulta estructurado): la tabla $X$ con su columna $f$, la tabla $Y$ con $g$, y la condición `ON X.f = Y.g`.

*Diagrama: **El producto fibrado como tabla.** Abajo, los doce pares de $X\times Y$; los seis marcados son los que cumplen $f(x)=g(y)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-3))

**Proposición 6.9** (el producto fibrado de un mono es un mono). Si $g:Y\to Z$ es mono y $P$ es el producto fibrado de $f$ y $g$, entonces $p:P\to X$ es mono.

**Demostración · [Proposición 6.9](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-mono-fibrado).** Sean $a,b:N\to P$ con $p\circ a=p\circ b$. Entonces $g\circ q\circ a=f\circ p\circ a=f\circ p\circ b=g\circ q\circ b$, y como $g$ es mono, $q\circ a=q\circ b$. Las dos flechas tienen las mismas componentes $p$ y $q$, así que $a=b$. $\blacksquare$

∎

El lema siguiente permite pegar cuadrados.

**Teorema 6.10** (pegado de productos fibrados). En dos cuadrados conmutativos adyacentes, con arriba $A\xrightarrow{f}B\xrightarrow{g}C$, abajo $D\xrightarrow{h}E\xrightarrow{k}F$ y verticales $a,b,c$, suponga que el derecho es un producto fibrado. Entonces el izquierdo es un producto fibrado si y solo si el rectángulo completo (de lados $g\circ f$, $a$, $c$, $k\circ h$) lo es.

*Diagrama: **El lema de pegado.** Si el cuadrado 2 es fibrado, comprobar el cuadrado 1 es lo mismo que comprobar el rectángulo completo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-4))

**Demostración · [Teorema 6.10](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-pegado).** (⇒) Sean $x:T\to C$ y $y:T\to D$ con $c\circ x=k\circ h\circ y$. Como el derecho es fibrado, el cono $(x,h\circ y)$ da un único $z:T\to B$ con $g\circ z=x$ y $b\circ z=h\circ y$. Como el izquierdo es fibrado, el cono $(z,y)$ (pues $b\circ z=h\circ y$) da un único $w:T\to A$ con $f\circ w=z$ y $a\circ w=y$. Entonces $g\circ f\circ w=x$. Si $w'$ también cumple $g\circ f\circ w'=x$ y $a\circ w'=y$, entonces $g\circ(f\circ w')=x$ y $b\circ(f\circ w')=h\circ a\circ w'=h\circ y$, así que $f\circ w'=z$ por la unicidad en el derecho; luego $w'=w$ por la del izquierdo.

(⇐) Sean $z:T\to B$ y $y:T\to D$ con $b\circ z=h\circ y$. Entonces $c\circ g\circ z=k\circ b\circ z=k\circ h\circ y$, y el rectángulo da un único $w$ con $g\circ f\circ w=g\circ z$ y $a\circ w=y$. Falta $f\circ w=z$: las dos tienen $g\circ(f\circ w)=g\circ z$ y $b\circ(f\circ w)=h\circ a\circ w=h\circ y=b\circ z$, y el derecho, fibrado, dice que hay una sola flecha con esas componentes. Si $w'$ cumple $f\circ w'=z$ y $a\circ w'=y$, entonces $g\circ f\circ w'=g\circ z$, y la unicidad del rectángulo da $w'=w$. $\blacksquare$

∎

**La suma amalgamada** pega. En $\mathbf{Set}$ es $X\sqcup Y$ con $f(c)$ identificado con $g(c)$ para cada $c\in C$: es el coecualizador de las dos flechas $C\rightrightarrows X\sqcup Y$, y por la [Proposición 6.6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-coeq-set) tiene la propiedad universal. En $\mathbf{Top}$ es ese cociente con la topología cociente, y en $\mathbf{Grp}$ es el **producto libre amalgamado** (*amalgamated free product*) $(X*Y)/N$, con $N$ el normal generado por los $f(c)g(c)^{-1}$. Si $C$ es el grupo trivial queda el coproducto.

**Observación 6.11** (La galería). **$\mathbb Z/2*\mathbb Z/3$** (entra en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)): el producto libre de los dos cíclicos, con palabras reducidas en $a$ y $b,b^2$. Es el pegado de $\mathbb Z/2\leftarrow1\to\mathbb Z/3$.

**Teorema 6.12** (la circunferencia es un pegado de dos intervalos). Sean $I_1,I_2$ dos copias de $[0,1]$ y $C=\{0,1\}$ con las dos inclusiones de los extremos. Entonces $I_1\sqcup_CI_2\cong S^1$.

**Demostración · [Teorema 6.12](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-circulo).** Sean $u(t)=(\cos\pi t,\sin\pi t)$ en $I_1$ y $v(t)=(\cos\pi t,-\sin\pi t)$ en $I_2$. Coinciden en $t=0$ y $t=1$, así que por la propiedad universal dan una continua $\varphi:I_1\sqcup_CI_2\to S^1$. Es sobreyectiva (arco superior e inferior) e inyectiva, porque los dos arcos solo comparten sus extremos, que ya están identificados. La suma es [compacta](https://aaramirez.github.io/mate-topologia/08-compacidad.html) (imagen continua de $I_1\sqcup I_2$) y $S^1$ es [de Hausdorff](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html); una biyección continua de un compacto a un Hausdorff es un homeomorfismo. $\blacksquare$

∎

Dos discos pegados por su borde dan una esfera con el mismo argumento, mandando un disco al hemisferio norte y otro al sur. Una advertencia: el pegado no respeta las deformaciones. Si en $D^2\leftarrow S^1\to D^2$ se cambia cada disco, **contraíble** (*contractible*: se puede encoger de forma continua hasta un punto), por un punto, la suma de $\ast\leftarrow S^1\to\ast$ es un solo punto, no una esfera.

*Diagrama: **Dos pegados.** Con $C$ dos puntos, dos intervalos cierran una circunferencia; con $C$ una circunferencia, dos discos cierran una esfera.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-5))

> **Laboratorio interactivo: El pegado de espacios: elige dos espacios y una parte común y mira la suma amalgamada**
>
> Elige qué se pega y arrastra el deslizador de la unión disjunta al espacio pegado. Las líneas punteadas unen los puntos que se vuelven uno. La lectura lleva la **característica de Euler** (*Euler characteristic*: en una figura armada con celdas, vértices menos aristas más caras, y así alternando) $\chi(A)+\chi(B)-\chi(C)$, que para piezas pegadas así, **complejos celulares** (*cell complexes*, espacios armados pegando discos de distintas dimensiones), da la del resultado: $0$ para la circunferencia y $2$ para la esfera.
>
> Las líneas punteadas unen los puntos que la suma amalgamada vuelve uno solo. Mueve el deslizador de 0 (unión disjunta) a 100 (pegado).
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-2

Los dos límites y los dos colímites, en los cuatro mundos:

*Diagrama: **Los cuatro mundos.** En $\mathbf{Tip}$, los tipos con funciones totales del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), el ecualizador pediría un tipo «los $x$ con $f(x)=g(x)$» y los coecualizadores un tipo cociente. Lenguajes con tipos dependientes, como Lean, tienen `Subtype` y `Quot`; en un lenguaje como Haskell no hay una manera general de escribirlos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-6))

## El límite y el colímite en general

Cambiando la forma de $\mathcal J$ se obtienen todas las construcciones anteriores y más.

*Diagrama: **La forma decide el nombre.** El límite y el colímite de cada forma. En la forma «llegan», el colímite es el propio objeto de llegada; en «salen», el límite es el objeto de salida.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-7))

**Proposición 6.13** (cuando la forma tiene un extremo). Si $\mathcal J$ tiene un objeto inicial $i_0$, entonces $\lim D\cong Di_0$. Si tiene un objeto terminal $t$, entonces $\operatorname{colim}D\cong Dt$.

**Demostración · [Proposición 6.13](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-inicial).** Sea $u_j:i_0\to j$ la única flecha. Las $Du_j$ forman un cono con vértice $Di_0$. Todo cono $(N,\nu_j)$ cumple $\nu_j=Du_j\circ\nu_{i_0}$, así que $h=\nu_{i_0}$ es la flecha buscada; y es única porque $\pi_{i_0}=Du_{i_0}=\operatorname{id}$. El segundo enunciado es el dual. $\blacksquare$

∎

**Observación 6.14** (La galería). **$\operatorname{Div}(12)$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)) tiene una flecha $a\to b$ si $a\mid b$. En un orden, los diagramas conmutan solos y un cono es una cota inferior: **el límite es el ínfimo** de los objetos (aquí, el máximo común divisor) y el colímite es el supremo (el mínimo común múltiplo). El producto fibrado de $4\to12\leftarrow 6$ es $2$, igual que el producto $4\times 6$.

**Observación 6.15** (La galería). **El grupo como categoría $\mathbf BG$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)). Un funtor $X:\mathbf BG\to\mathbf{Set}$ es un conjunto con una [acción](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html) de $G$. Un cono con vértice $N$ es una función $\nu:N\to X$ con $g\cdot\nu(n)=\nu(n)$, así que $\lim X$ son los **puntos fijos** (*fixed points*). Un cocono es una función constante en las órbitas, así que $\operatorname{colim}X$ es el **conjunto de órbitas** (*orbits*). Para $S_3$ actuando en $\{1,2,3\}$: ningún punto fijo y una sola órbita.

> **Laboratorio interactivo: El constructor de diagramas: dibuja un diagrama en Set con conjuntos pequeños y mira su límite y su colímite calculados**
>
> Elige la forma, el tamaño de cada conjunto y el valor de cada función; arrastra los objetos. La lectura da las familias compatibles (el límite) y las clases de la unión disjunta (el colímite). Arranca con el producto fibrado de la paridad del ejemplo de arriba.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-3

### Práctica (en la terminal): Límites y colímites de diagramas finitos de conjuntos como familias compatibles y clases

Vas a calcular el límite de un diagrama como el subconjunto del producto de las familias compatibles, y el colímite como la unión disjunta con lo identificado. Usa la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con `catfin.py` y el entorno activado.

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `limites.py` y ejecútalo con `python limites.py`. La forma $\mathcal J$ es una categoría de `catfin.py`; el diagrama son los diccionarios `X` (conjuntos) y `D` (funciones).

```
"""Límites y colímites de diagramas finitos de conjuntos. Usa catfin.py (capítulo 1)."""
import sys
from itertools import product

from catfin import Categoria

sys.stdout.reconfigure(encoding="utf8")

def flechas_propias(J):
    return [u for u in J.flechas if not u.startswith("id_")]

def limite(J, X, D):
    """Familias (x_j) compatibles: D[u](x_i) == x_j para cada flecha u: i → j."""
    res = []
    for fam in product(*(X[j] for j in J.objetos)):
        x = dict(zip(J.objetos, fam))
        if all(D[u][x[J.dom(u)]] == x[J.cod(u)] for u in flechas_propias(J)):
            res.append(x)
    return res

def colimite(J, X, D):
    """Clases de la unión disjunta: se pega (i, x) con (j, D[u](x))."""
    padre = {(j, x): (j, x) for j in J.objetos for x in X[j]}

    def raiz(a):
        while padre[a] != a:
            a = padre[a]
        return a

    for u in flechas_propias(J):
        for x in X[J.dom(u)]:
            padre[raiz((J.dom(u), x))] = raiz((J.cod(u), D[u][x]))
    clases = {}
    for a in padre:
        clases.setdefault(raiz(a), []).append(a)
    return list(clases.values())

# Producto fibrado: el diagrama X → Z ← Y
cospan = Categoria("XYZ", {"f": ("X", "Z"), "g": ("Y", "Z")}, {})
X = {"X": [1, 2, 3, 4], "Y": ["a", "b", "c"], "Z": [0, 1]}
D = {"f": {1: 1, 2: 0, 3: 1, 4: 0}, "g": {"a": 0, "b": 1, "c": 1}}
L = limite(cospan, X, D)
pares = [(x["X"], x["Y"]) for x in L]
print("producto fibrado:", pares)
directo = [(x, y) for x in X["X"] for y in X["Y"] if D["f"][x] == D["g"][y]]
print("es el conjunto de pares con f(x) = g(y):", pares == directo)
print("colímite del mismo diagrama:", len(colimite(cospan, X, D)), "clases (tantas como Z)")

# Ecualizador y coecualizador: dos flechas paralelas
par = Categoria("XY", {"f": ("X", "Y"), "g": ("X", "Y")}, {})
X2 = {"X": [1, 2, 3], "Y": [1, 2, 3, 4, 5]}
D2 = {"f": {1: 1, 2: 2, 3: 4}, "g": {1: 2, 2: 3, 3: 5}}
D3 = {"f": D2["f"], "g": {1: 1, 2: 3, 3: 4}}
print("ecualizador de f y g′ = (1, 3, 4):", [x["X"] for x in limite(par, X2, D3)])
clases = colimite(par, X2, D2)
print("coecualizador:", sorted(sorted(y for o, y in c if o == "Y") for c in clases))

# Límite inverso finito: Z/5 ← Z/25 ← Z/125 con las reducciones
cadena = Categoria([1, 2, 3], {"r21": (2, 1), "r32": (3, 2), "r31": (3, 1)},
                   {("r21", "r32"): "r31"})
Xp = {k: list(range(5 ** k)) for k in (1, 2, 3)}
Dp = {"r21": {a: a % 5 for a in Xp[2]}, "r32": {a: a % 25 for a in Xp[3]},
      "r31": {a: a % 5 for a in Xp[3]}}
hilos = limite(cadena, Xp, Dp)
print("límite de la torre hasta 5^3:", len(hilos), "hilos")
raiz = [(h[1], h[2], h[3]) for h in hilos if (h[3] ** 2 + 1) % 125 == 0]
print("hilos con x² = −1:", raiz)

# Hom(T, -) conserva el límite: contar flechas desde T = {1, 2}
T = [1, 2]
desde_T = list(product(L, repeat=len(T)))
compatibles = [(a, b, c) for a in product(X["X"], repeat=2) for b in product(X["Y"], repeat=2)
               for c in product(X["Z"], repeat=2)
               if all(D["f"][a[t]] == c[t] and D["g"][b[t]] == c[t] for t in range(2))]
print("|Hom(T, lim D)| =", len(desde_T), "; |lim Hom(T, D)| =", len(compatibles))
```

2. La salida en esta máquina:

```
producto fibrado: [(1, 'b'), (1, 'c'), (2, 'a'), (3, 'b'), (3, 'c'), (4, 'a')]
es el conjunto de pares con f(x) = g(y): True
colímite del mismo diagrama: 2 clases (tantas como Z)
ecualizador de f y g′ = (1, 3, 4): [1, 3]
coecualizador: [[1, 2, 3], [4, 5]]
límite de la torre hasta 5^3: 125 hilos
hilos con x² = −1: [(2, 7, 57), (3, 18, 68)]
|Hom(T, lim D)| = 36 ; |lim Hom(T, D)| = 36
```

**Qué observar:** el producto fibrado de dos funciones a un mismo conjunto es exactamente el conjunto de pares que coinciden en el destino; la torre finita tiene tantos hilos como elementos su último nivel ($125$), porque los otros se obtienen reduciendo, y la [Proposición 6.13](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-inicial) lo explica.

## Teorema: con productos y ecualizadores hay todos los límites, con demostración

La idea es siempre la misma: tomar todo el producto y **recortar** con un ecualizador las familias que respetan las flechas.

**Teorema 6.16** (límites a partir de productos y ecualizadores). Sea $\mathcal C$ una categoría con ecualizadores y con productos de familias indexadas por $\operatorname{Ob}\mathcal J$ y por $\operatorname{Mor}\mathcal J$. Entonces todo diagrama $D:\mathcal J\to\mathcal C$ tiene límite.

**Demostración · [Teorema 6.16](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-existencia).** Sean

$$
\begin{gathered}
P=\prod_{j\in\operatorname{Ob}\mathcal J}Dj,\\
Q=\prod_{u:i\to j}Dj ,
\end{gathered}
$$

con proyecciones $\pi_j$ de $P$ y $\rho_u$ de $Q$. Las flechas $s,t:P\rightrightarrows Q$ se definen por sus componentes:

$$
\begin{gathered}
\rho_u\circ s=\pi_j,\\
\rho_u\circ t=Du\circ\pi_i\\
(u:i\to j).
\end{gathered}\tag{6.3}
$$

Sea $e:E\to P$ el ecualizador de $s$ y $t$, y $\lambda_j=\pi_j\circ e$.

**Las $\lambda_j$ forman un cono.** Para $u:i\to j$: $Du\circ\lambda_i=Du\circ\pi_i\circ e=\rho_u\circ t\circ e=\rho_u\circ s\circ e=\pi_j\circ e=\lambda_j$.

**Es universal.** Sea $(N,\nu_j)$ un cono y $n=\langle\nu_j\rangle:N\to P$ la flecha del producto. Para cada $u$, $\rho_u\circ s\circ n=\pi_j\circ n=\nu_j$ y $\rho_u\circ t\circ n=Du\circ\pi_i\circ n=Du\circ\nu_i$; por [(6.1)](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#eq:cat06-cono) son iguales. Como las $\rho_u$ determinan las flechas a $Q$, $s\circ n=t\circ n$, y la propiedad del ecualizador da $h:N\to E$ única con $e\circ h=n$, es decir $\lambda_j\circ h=\nu_j$. Si $h'$ también cumple $\lambda_j\circ h'=\nu_j$, entonces $\pi_j\circ(e\circ h')=\pi_j\circ n$ para todo $j$, luego $e\circ h'=n$ y $h'=h$ porque $e$ es mono ([Proposición 6.5](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-mono-epi)). $\blacksquare$

∎

*Diagrama: **Construir un límite.** Los pasos del teorema, en orden, con la condición que hay que comprobar al principio.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-8))

**Corolario 6.17** (límites finitos). Una categoría tiene todos los límites finitos si tiene objeto terminal, productos binarios y ecualizadores; también si tiene objeto terminal y productos fibrados.

**Demostración · [Corolario 6.17](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-finitos).** Con terminal y productos binarios se forman por inducción todos los productos finitos ($n=0$ es el terminal), y para $\mathcal J$ finita basta el teorema. Con terminal $1$ y productos fibrados, $X\times Y$ es el producto fibrado de $X\to1\leftarrow Y$. El ecualizador de $f,g:X\to Y$ es el producto fibrado de $\langle f,g\rangle:X\to Y\times Y$ y la diagonal $\Delta:Y\to Y\times Y$: un cono es un par $n:N\to X$, $m:N\to Y$ con $\langle f,g\rangle\circ n=\Delta\circ m$, es decir $f\circ n=m=g\circ n$, que es una flecha $n$ que iguala $f$ y $g$. $\blacksquare$

∎

Dicho al revés: $\mathbf{Set}$, $\mathbf{Grp}$ y $\mathbf{Top}$ tienen productos y ecualizadores de cualquier tamaño pequeño, así que tienen **todos los límites pequeños**. Son categorías **completas** (*complete*). El dual del teorema (coproductos y coecualizadores dan colímites) las hace también **cocompletas** (*cocomplete*): uniones disjuntas y cocientes en conjuntos, productos libres y cocientes en grupos, sumas y topología cociente en espacios. En mathlib, la biblioteca de Lean, el teorema es `has_limits_of_hasEqualizers_and_products`.

> **Laboratorio interactivo: El límite con productos y ecualizadores: sigue la demostración sobre un diagrama concreto y mira el subconjunto que se recorta**
>
> Avanza por los cuatro pasos. En el diagrama puedes ver la familia elegida en cada objeto y, desde el paso 3, qué flechas cumple. Arranca con el producto fibrado: $4\cdot3\cdot2=24$ familias de las que quedan $6$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-4

## Límites dirigidos e inversos: los enteros p-ádicos como límite y Q como colímite

Un **conjunto dirigido** (*directed set*) es un conjunto ordenado no vacío en el que dos elementos cualesquiera tienen una cota superior, como los naturales, o los enteros positivos con la divisibilidad. Sobre él se arman dos clases de diagramas, y sus nombres se cruzan:

| Flechas | Nombre del libro clásico | Qué es en categorías |
|---|---|---|
| $X_i\to X_j$ si $i\le j$ | límite directo, inductivo o **dirigido** (*direct limit*) | un **colímite** |
| $X_j\to X_i$ si $i\le j$ | límite **inverso** o proyectivo (*inverse limit*) | un **límite** |

Cuidado: «límite dirigido» suele nombrar un **colímite**, y «límite inverso», un límite.

### Los enteros p-ádicos

Fije un primo $p$. Las reducciones $\mathbb Z/p^{k+1}\to\mathbb Z/p^k$ forman una torre $\dots\to\mathbb Z/p^3\to\mathbb Z/p^2\to\mathbb Z/p$.

**Definición 6.18** (enteros p-ádicos). El anillo de los **enteros $p$-ádicos** (*p-adic integers*) es $\mathbb Z_p=\lim_k\mathbb Z/p^k$. Un elemento es un **hilo** (*thread*) $(x_1,x_2,\dots)$ con $x_k\in\mathbb Z/p^k$ y $x_{k+1}\equiv x_k\pmod{p^k}$.

Por el teorema de existencia, en conjuntos es el conjunto de hilos; las operaciones componente a componente lo hacen un anillo, y con ellas es el límite en $\mathbf{Ring}$, porque la flecha que sale de un cono es un homomorfismo. Los enteros entran: $n\mapsto(n\bmod p^k)_k$ es inyectiva, pues un $n\ne0$ no es divisible por todas las potencias de $p$. El número $-1$ en $\mathbb Z_2$ es $(1,3,7,15,31,63,\dots)$: todos los dígitos binarios en $1$. Cada hilo es una sucesión de dígitos $d_i\in\{0,\dots,p-1\}$ con $x_k=\sum_{i<k}d_ip^i$, así que $\mathbb Z_p$ es **no numerable** (*uncountable*).

*Diagrama: **La torre 2-ádica.** Cada nodo tiene dos hijos, los que se reducen a él. Un entero 2-ádico es un camino infinito que baja; el de $-1$ está resaltado.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-9))

**Proposición 6.19** (quién tiene inverso). Un $a\in\mathbb Z_p$ es invertible si y solo si $a_1\ne0$ en $\mathbb Z/p$.

**Demostración · [Proposición 6.19](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-inverso).** Si $ab=1$, entonces $a_1b_1=1$ y $a_1\ne0$. Al revés, si $a_1\ne0$, cada $a_k$ es primo con $p$ y tiene un inverso $b_k$ en $\mathbb Z/p^k$. Reducir $a_{k+1}b_{k+1}=1$ módulo $p^k$ da un inverso de $a_k$, que es único: $b_{k+1}$ se reduce a $b_k$. El hilo $b$ es el inverso. $\blacksquare$

∎

Con $p=5$, el $3$ es invertible y $1/3$ es un entero $5$-ádico: $(2,17,42,417,1042,10417,\dots)$. También hay raíces de ecuaciones que $\mathbb Q$ no tiene.

**Teorema 6.20** (levantar una raíz cuadrada). Sea $p$ un primo impar, $c\in\mathbb Z$ no divisible por $p$ y $x_1$ con $x_1^2\equiv c\pmod p$. Hay un único $x\in\mathbb Z_p$ con $x^2=c$ y primera componente $x_1$.

**Demostración · [Teorema 6.20](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-hensel).** Supongamos construido $x_k$ con $x_k^2\equiv c\pmod{p^k}$, único entre los que se reducen a $x_1$. Los levantamientos son $x_k+tp^k$ con $t\in\mathbb Z/p$, y

$$
\begin{gathered}
(x_k+tp^k)^2\equiv\\
x_k^2+2x_ktp^k\pmod{p^{k+1}},
\end{gathered}
$$

porque $p^{2k}$ es divisible por $p^{k+1}$. Escribiendo $x_k^2=c+mp^k$, la condición es $m+2x_kt\equiv0\pmod p$. Como $p$ es impar y $x_k\equiv x_1\not\equiv0$, el número $2x_k$ es invertible y hay un $t$ y solo uno. El hilo resultante está en $\mathbb Z_p$ y su cuadrado es $c$. $\blacksquare$

∎

Con $p=5$ y $c=-1$, desde $x_1=2$ salen $2,7,57,182,2057,14557$: hay en $\mathbb Z_5$ un número cuyo cuadrado es $-1$. Con $p=7$ y $c=2$, desde $3$: $3,10,108,2166,4567,38181$. El teorema es el caso más simple del **lema de Hensel** (*Hensel's lemma*).

> **Laboratorio interactivo: Los p-ádicos como límite: elige p y mira la torre Z/p, Z/p², Z/p³ y un entero p-ádico como hilo que la recorre**
>
> Elige el primo y qué número buscar, o toca las casillas para armar un hilo dígito a dígito. Cada fila muestra los $p$ elementos que se reducen al elegido de arriba. Arranca con la raíz de $-1$ en $\mathbb Z_5$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-5

### Q como colímite

Para cada $n\ge1$ sea $\frac1n\mathbb Z=\{a/n:a\in\mathbb Z\}\subset\mathbb Q$. Si $n\mid m$, hay una inclusión $\frac1n\mathbb Z\hookrightarrow\frac1m\mathbb Z$. El índice (los positivos con la divisibilidad) es dirigido: $n$ y $m$ tienen la cota $nm$.

**Proposición 6.21** (los racionales son un colímite). $\mathbb Q=\operatorname{colim}_n\frac1n\mathbb Z$ en la categoría $\mathbf{Ab}$ de grupos abelianos.

**Demostración · [Proposición 6.21](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-q).** Sean $\varphi_n:\frac1n\mathbb Z\to H$ homomorfismos compatibles con las inclusiones. Se define $\varphi(a/n)=\varphi_n(a/n)$. Está bien definida: si $a/n=b/m$, las dos fracciones están en $\frac1{nm}\mathbb Z$ y por compatibilidad $\varphi_n(a/n)=\varphi_{nm}(a/n)=\varphi_{nm}(b/m)=\varphi_m(b/m)$. Es un homomorfismo porque dos racionales están juntos en algún $\frac1N\mathbb Z$ y allí $\varphi=\varphi_N$. Y es la única, porque todo racional está en algún $\frac1n\mathbb Z$. $\blacksquare$

∎

Las mismas piezas con otras flechas dan otra cosa: con las inclusiones $\mathbb Z/p\to\mathbb Z/p^2\to\cdots$ (multiplicar por $p$) el colímite es el **grupo de Prüfer** (*Prüfer group*) $\mathbb Z(p^\infty)$; con las reducciones, el límite es $\mathbb Z_p$. El [cuerpo de fracciones](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html) da otra propiedad universal de $\mathbb Q$.

## Los funtores hom conservan límites; qué funtores conmutan con qué

**Teorema 6.22** (Hom(A, −) conserva límites). Si $(L,\pi_j)$ es un límite de $D:\mathcal J\to\mathcal C$ (localmente pequeña), entonces $\operatorname{Hom}(A,L)$ con las funciones $h\mapsto\pi_j\circ h$ es el límite de $\operatorname{Hom}(A,D-):\mathcal J\to\mathbf{Set}$.

**Demostración · [Teorema 6.22](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-hom).** El límite en conjuntos son las familias compatibles: $(\nu_j\in\operatorname{Hom}(A,Dj))$ con $Du\circ\nu_i=\nu_j$, que son exactamente los conos con vértice $A$. Por la propiedad universal de $L$, cada uno es $(\pi_j\circ h)_j$ para un único $h:A\to L$. $\blacksquare$

∎

Por dualidad, $\operatorname{Hom}(-,B)$ convierte colímites en límites: $\operatorname{Hom}(\operatorname{colim}D,B)\cong\lim\operatorname{Hom}(D-,B)$. En cambio, un funtor hom **no** conserva colímites: $\operatorname{Hom}(2,1+1)$ tiene $4$ elementos y $\operatorname{Hom}(2,1)+\operatorname{Hom}(2,1)$ tiene $2$.

**Observación 6.23** (La galería). **Los grupos pequeños** (entran en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)). Como $V_4=\mathbb Z/2\times\mathbb Z/2$, el teorema dice que $|\operatorname{Hom}(G,V_4)|=|\operatorname{Hom}(G,\mathbb Z/2)|^2$: para $G=\mathbb Z/2,\mathbb Z/3,\mathbb Z/4,\mathbb Z/6,V_4,S_3$, los conteos $2,1,2,2,4,2$ se elevan a $4,1,4,4,16,4$. Y como $\mathbb Z/6\cong\mathbb Z/2\times\mathbb Z/3$, $|\operatorname{Hom}(V_4,\mathbb Z/6)|=4\cdot1=4$.

**Límites con límites.** Se puede calcular un límite de dos variables una variable a la vez.

**Proposición 6.24** (los límites conmutan entre sí). Sea $D:\mathcal I\times\mathcal J\to\mathcal C$ y suponga que existen los límites en cada variable: $\lim_jD(i,j)$ para cada $i$ y $\lim_iD(i,j)$ para cada $j$. Si existe uno de $\lim_i\lim_jD(i,j)$, $\lim_j\lim_iD(i,j)$ o $\lim_{\mathcal I\times\mathcal J}D$, existen los tres y son isomorfos.

**Demostración · [Proposición 6.24](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-fubini).** Sea $L_i=\lim_jD(i,j)$, un funtor de $i$ por la propiedad universal. Un cono sobre $D$ en $\mathcal I\times\mathcal J$ con vértice $N$ es, para cada $i$, un cono sobre $D(i,-)$, o sea una flecha $\nu_i:N\to L_i$, y la compatibilidad en la variable $i$ dice que las $\nu_i$ forman un cono sobre $i\mapsto L_i$. Las dos clases de conos se corresponden una a una, luego sus límites son el mismo objeto. El mismo argumento, con las variables cambiadas y los límites $\lim_iD(i,j)$, da el otro orden. $\blacksquare$

∎

**Colímites con límites.** En general no conmutan: $(A+B)\times(C+D)$ tiene cuatro bloques y $(A\times C)+(B\times D)$ solo dos. Pero los **colímites dirigidos** sí conmutan con los límites finitos en conjuntos.

**Teorema 6.25** (colímites dirigidos y límites finitos en conjuntos). Sea $I$ dirigido y $\mathcal J$ finita. Para diagramas $X_i(j)$ en $\mathbf{Set}$, funtoriales en $i\in I$ y en $j\in\mathcal J$, la flecha natural $\operatorname{colim}_i\lim_{\mathcal J}X_i\to\lim_{\mathcal J}\operatorname{colim}_iX_i$ es biyectiva.

**Demostración · [Teorema 6.25](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-dirigido).** En $\operatorname{colim}_iY_i$, $(i,y)\sim(i',y')$ significa que en algún $k\ge i,i'$ sus imágenes coinciden; la dirección de $I$ da la transitividad. Por el [Corolario 6.17](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-finitos) basta comprobarlo para el terminal, productos binarios y ecualizadores, porque la construcción del teorema de existencia es natural.

**Terminal:** con todos los $Y_i$ de un punto, todos se identifican ($I$ no es vacío) y queda un punto.

**Productos:** $[i,(x,y)]\mapsto([i,x],[i,y])$ es sobreyectiva, porque $[i,x]$ y $[j,y]$ se llevan a un $k$ común. Es inyectiva, porque si $[i,x]=[j,x']$ y $[i,y]=[j,y']$, hay $k_1$ y $k_2$ donde coinciden y una cota de ambos donde coinciden las parejas.

**Ecualizadores:** sea $E_i=\operatorname{eq}(f_i,g_i)\subseteq X_i$. La flecha $\operatorname{colim}E_i\to\operatorname{colim}X_i$ es inyectiva (la igualdad en $X_k$ es igualdad en $E_k$) y su imagen iguala $f$ y $g$. Y si $f[i,x]=g[i,x]$ en el colímite, en algún $k$ las imágenes coinciden, así que la imagen de $x$ en $X_k$ está en $E_k$. $\blacksquare$

∎

El teorema vale igual en grupos y anillos, donde estos colímites y límites se calculan sobre los conjuntos de base. Con límites infinitos falla: si $X_n=\{1,\dots,n\}$, el colímite de los productos numerables $X_n^{\mathbb N}$ son las sucesiones **acotadas** de naturales, mientras que $(\operatorname{colim}X_n)^{\mathbb N}$ son todas. Por otra parte, los [adjuntos derechos](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html), como el olvidadizo $U:\mathbf{Grp}\to\mathbf{Set}$, conservan todos los límites, y $\operatorname{Hom}(A,-)$ es la base del [lema de Yoneda](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html).

*Diagrama: **Qué conmuta con qué.** En verde lo que siempre conmuta; en naranja los contraejemplos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-10))

> **En la práctica.** **Las construcciones que ya se usan.** El `JOIN` por igualdad de una base de datos relacional es un producto fibrado, con dos matices: SQL trabaja con **multiconjuntos** (*multisets*, con filas repetidas) y una clave `NULL` no iguala a ninguna, ni a otra `NULL`. **CQL** (*Categorical Query Language*, lenguaje de consultas categórico) migra e integra datos entre esquemas tratando la base de datos entera (una instancia) como un funtor, en el que cada tabla es la imagen de un objeto del esquema. Catlab.jl, de AlgebraicJulia, calcula productos fibrados y sumas amalgamadas de conjuntos finitos y de grafos, y con ellas reescribe redes. Y el pegado de complejos celulares, que es una suma amalgamada, es como se construyen en [topología algebraica](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html) los espacios cuyos grupos se calculan con van Kampen.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Sean $f:\{1,2,3\}\to\{x,y\}$ con $f(1)=f(2)=x$, $f(3)=y$, y $g:\{x,y\}\to\{x,y\}$ la identidad. Calcula el producto fibrado. ¿Qué es $p$?

**Pista.** Para cada $x\in\{1,2,3\}$, cuenta los $y$ con $g(y)=f(x)$.

**Solución.** Los pares son $(1,x),(2,x),(3,y)$: tres. Como $g$ es la identidad, $p$ es una biyección, con inversa $a\mapsto(a,f(a))$: el producto fibrado de una flecha con una identidad es el dominio.

**Ejercicio 6.2** ★☆☆. En $\operatorname{Div}(12)$, calcula el producto fibrado de $4\to12\leftarrow 6$ y la suma amalgamada de $4\leftarrow 2\to 6$. ¿Qué es el ecualizador de dos flechas paralelas?

**Pista.** En un orden, el límite es un ínfimo y entre dos objetos hay a lo sumo una flecha.

**Solución.** El fibrado es $\operatorname{mcd}(4,6)=2$ y el pegado es $\operatorname{mcm}(4,6)=12$. Dos flechas paralelas en un orden son iguales, así que su ecualizador es la identidad del dominio.

**Ejercicio 6.3** ★★☆. Demuestra que una flecha $m:X\to Y$ es mono si y solo si el cuadrado con $p=q=\operatorname{id}_X$ y los dos lados inferiores iguales a $m$ es un producto fibrado.

**Pista.** Un cono sobre $X\xrightarrow{m}Y\xleftarrow{m}X$ es un par $a,b$ con $m\circ a=m\circ b$.

**Solución.** El cuadrado es fibrado si y solo si todo par $a,b:N\to X$ con $m\circ a=m\circ b$ se escribe $a=\operatorname{id}\circ h$ y $b=\operatorname{id}\circ h$ con un único $h$, es decir $a=b=h$. Eso equivale a que $m\circ a=m\circ b$ implique $a=b$, o sea a que $m$ sea mono.

**Ejercicio 6.4** ★★☆. Un ecualizador que además es epi es un isomorfismo. Demuéstralo.

**Pista.** Si $e$ es epi y $f\circ e=g\circ e$, ¿qué relación hay entre $f$ y $g$?

**Solución.** $e$ es epi y $f\circ e=g\circ e$, luego $f=g$. Entonces $\operatorname{id}_X$ también cumple $f\circ\operatorname{id}=g\circ\operatorname{id}$ y factoriza: $\operatorname{id}_X=e\circ\bar h$. Así $e$ es una retracción y, por ser mono, $e\circ\bar h\circ e=e$ da $\bar h\circ e=\operatorname{id}_E$. Es un isomorfismo.

**Ejercicio 6.5** ★★☆. En $\mathbf{Grp}$, calcula el coecualizador de $f,g:\mathbb Z/3\to S_3$ con $f$ la inclusión de $A_3$ y $g$ el homomorfismo trivial. ¿Y si $f:\mathbb Z/2\to S_3$ manda el generador a una transposición y $g:\mathbb Z/2\to S_3$ es trivial?

**Pista.** El coecualizador con $g$ trivial es el cociente por el normal generado por la imagen de $f$.

**Solución.** $A_3$ es normal en $S_3$, así que el cociente es $S_3/A_3\cong\mathbb Z/2$. Para una transposición, sus conjugadas generan todo $S_3$, así que el normal generado es $S_3$ y el cociente es el grupo trivial.

**Ejercicio 6.6** ★★☆. Calcula a mano los tres primeros términos del hilo de $\sqrt2$ en $\mathbb Z_7$ que empieza en $3$.

**Pista.** Con $x_k^2=2+m\,7^k$, resuelve $m+2x_kt\equiv0\pmod 7$.

**Solución.** $x_1=3$: $9=2+1\cdot7$, $1+6t\equiv0$ da $t=1$ y $x_2=3+7=10$. $100=2+2\cdot49$, $2+20t\equiv0$, o sea $2+6t\equiv0$, da $t=2$ y $x_3=10+2\cdot49=108$.

**Ejercicio 6.7** ★★★. Demuestra que el colímite de un diagrama $D:\mathcal J\to\mathbf{Set}$ es $\bigsqcup_jDj$ cocientado por la menor equivalencia con $(i,x)\sim(j,Du\,x)$.

**Pista.** Es el dual del teorema de existencia: coecualizador de dos flechas entre coproductos.

**Solución.** Un cocono con vértice $N$ es una función $\kappa$ sobre $\bigsqcup Dj$ con $\kappa(j,Du\,x)=\kappa(i,x)$, es decir, constante en las parejas generadoras y por tanto en las clases de la menor equivalencia. Entonces factoriza de forma única por el cociente, que además es él mismo un cocono con $\iota_j(x)=[j,x]$.

**Ejercicio 6.8** ★★★. Sea $X$ un conjunto con acción de $G$. Explica por qué $\operatorname{Hom}(\operatorname{colim}X,B)\cong\lim\operatorname{Hom}(X,B)$ dice que las funciones $X/G\to B$ son las funciones $X\to B$ invariantes.

**Pista.** $\operatorname{Hom}(X,B)$ es un funtor de $\mathbf BG^{op}$: sus puntos fijos son las funciones $h$ con $h(g\cdot x)=h(x)$.

**Solución.** El colímite de $X$ es $X/G$ (conjunto de órbitas). El funtor $\operatorname{Hom}(X,B)$ lleva la acción $h\mapsto h\circ g$, y su límite son sus puntos fijos, las $h$ invariantes. La igualdad del teorema es la biyección entre funciones sobre las órbitas y funciones invariantes.

## Con la IA

### Prompt para la IA: Ponme a prueba con límites

```
Dame un diagrama finito de conjuntos (forma, conjuntos y funciones). Yo calcularé su límite como familias compatibles y su colímite como clases. Corrige cada paso y, cuando me equivoque, dime qué flecha no respeta mi familia sin darme la respuesta completa.
```

### Prompt para la IA: Revisa mi demostración universal

```
Te voy a pasar una demostración de que cierto objeto es un producto fibrado o una suma amalgamada. Comprueba que construí las patas, que conmutan, que la flecha única existe, y que demostré la unicidad. Señala el primer hueco sin completarlo.
```

## La idea clave

Un límite es el cono universal y un colímite es el cocono universal; cambiando la forma se obtienen ecualizadores, productos fibrados, coproductos, hilos $p$-ádicos y $\mathbb Q$. Con productos y ecualizadores están todos los límites, y con sus duales, todos los colímites. **Todo lo que se construye «con lo que es compatible» es un límite y todo lo que se construye «pegando» es un colímite.**

## Pruébate

### Pruébate

- **¿Qué condición cumple un cono sobre un diagrama?**
  Respuesta: Para cada $u:i\to j$, $Du\circ\nu_i=\nu_j$.
- **¿Qué es en conjuntos el producto fibrado de $f:X\to Z$ y $g:Y\to Z$?**
  Respuesta: Los pares $(x,y)$ con $f(x)=g(y)$.
- **¿Qué se necesita para tener todos los límites pequeños?**
  Respuesta: Productos pequeños y ecualizadores.
- **¿Cuál es el colímite de dos flechas que llegan a un mismo objeto $Z$?**
  Respuesta: $Z$, que es terminal en la forma.
- **¿«Límite dirigido» es un límite o un colímite?**
  Respuesta: Suele ser un colímite; el límite es el «inverso».
- **¿Por qué $\operatorname{Hom}(A,-)$ conserva límites?**
  Respuesta: Porque una familia compatible de flechas $A\to Dj$ es un cono con vértice $A$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una categoría filtrante y por qué generaliza a un conjunto dirigido?
   Pista: busca «filtered category definition».
2. ¿Qué es un límite homotópico y por qué repara que el pegado no respete deformaciones?
   Pista: busca «homotopy pushout».
3. ¿Cómo se define el anillo de enteros profinitos $\hat{\mathbb Z}$ y qué relación tiene con los $\mathbb Z_p$?
   Pista: busca «profinite integers product of p-adic».
4. ¿Qué devuelve un `LEFT JOIN` y por qué no es un producto fibrado?
   Pista: busca «outer join relational algebra».
5. ¿Qué es un límite ponderado y para qué hace falta en categorías enriquecidas?
   Pista: busca «weighted limit enriched category».

## Para saber más

### Para saber más

- [Limit (category theory)](https://en.wikipedia.org/wiki/Limit_%28category_theory%29) · conos, límites y colímites con ejemplos, en inglés
- [Pullback](https://en.wikipedia.org/wiki/Pullback_%28category_theory%29) · el producto fibrado y el lema de pegado, en inglés
- [Pushout](https://en.wikipedia.org/wiki/Pushout_%28category_theory%29) · la suma amalgamada en conjuntos, grupos y espacios, en inglés
- [p-adic number](https://en.wikipedia.org/wiki/P-adic_number) · la construcción y las propiedades de los números p-ádicos, en inglés
- [Hensel's lemma](https://en.wikipedia.org/wiki/Hensel%27s_lemma) · levantar raíces de módulo p a módulo p elevado a k, en inglés
- [Commutativity of limits and colimits](https://ncatlab.org/nlab/show/commutativity+of+limits+and+colimits) · cuándo conmutan, en el nLab, en inglés
- [Basic Category Theory, de Tom Leinster](https://arxiv.org/abs/1612.09375) · libro completo de acceso libre; el capítulo 5 trata los límites, en inglés
- [Límites a partir de productos y ecualizadores en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Limits/Constructions/LimitsOfProductsAndEqualizers.html) · el teorema de este capítulo formalizado en Lean, en inglés
- [CQL](https://categoricaldata.net/) · consultas y migración de datos basadas en teoría de categorías, en inglés
- [Catlab.jl](https://algebraicjulia.github.io/Catlab.jl/stable/) · categorías aplicadas en Julia, en inglés

---

# Funtores representables y el lema de Yoneda

*Un objeto se conoce por las flechas que llegan a él. Este capítulo lo vuelve teorema: las transformaciones naturales que salen de un funtor Hom(A, −) hacia un funtor F son exactamente los elementos de F(A). La demostración cabe en media página y sus consecuencias ocupan buena parte de la matemática: la inmersión de Yoneda, el teorema de Cayley, las propiedades universales como representabilidad y las codificaciones con funciones de los lenguajes de programación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) cada objeto $A$ de una categoría dio dos funtores a $\mathbf{Set}$: $\operatorname{Hom}(A,-)$, que mira hacia fuera, y $\operatorname{Hom}(-,A)$, que mira hacia $A$. Este capítulo pregunta qué se pierde y qué se conserva al cambiar un objeto por lo que se ve de él. La respuesta es que no se pierde nada, y lo dice el **lema de Yoneda** (*Yoneda lemma*). En todo el capítulo las categorías son **localmente pequeñas** (*locally small*: entre dos objetos las flechas forman un conjunto; [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)) y las transformaciones naturales son las del [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html).

## Funtores representables y elementos universales

> **Imagínalo así.** Para saber quién es una persona de un barrio puedes pedirle el documento, o puedes preguntar a cada vecino cómo se relaciona con ella: quién la llama, quién le lleva el pan, por dónde se llega a su casa. Si dos «personas» reciben exactamente las mismas respuestas, y las respuestas encajan entre sí del mismo modo, son la misma. Un funtor representable es una colección de respuestas que alguien concreto explica por completo.

**Definición 7.1** (funtor representable). Un funtor $F:\mathcal C\to\mathbf{Set}$ es **representable** (*representable functor*) si hay un objeto $A$ y un isomorfismo natural $F\cong\operatorname{Hom}(A,-)$; se dice que $A$ **representa** a $F$. Un funtor contravariante $G:\mathcal C^{op}\to\mathbf{Set}$ es representable si $G\cong\operatorname{Hom}(-,A)$ para algún $A$.

La definición pide un isomorfismo natural, que son muchas biyecciones a la vez. Hay una forma de decirlo con un solo elemento.

**Definición 7.2** (elemento universal). Sea $F:\mathcal C\to\mathbf{Set}$. Un **elemento universal** (*universal element*) de $F$ es un par $(A,u)$ con $u\in F(A)$ tal que para todo objeto $B$ y todo $y\in F(B)$ existe **una única** flecha $f:A\to B$ con $F(f)(u)=y$. Para $G:\mathcal C^{op}\to\mathbf{Set}$ se pide una única $f:B\to A$ con $G(f)(u)=y$.

**Proposición 7.3** (representar es tener un elemento universal). $F:\mathcal C\to\mathbf{Set}$ es representado por $A$ si y solo si hay un elemento universal $(A,u)$.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-rep-universal).** (⇒) Sea $\tau:\operatorname{Hom}(A,-)\Rightarrow F$ un isomorfismo natural y $u=\tau_A(\operatorname{id}_A)$. Para $f:A\to B$, el cuadrado de naturalidad de $\tau$ en $f$, aplicado a $\operatorname{id}_A$, dice $\tau_B(f\circ\operatorname{id}_A)=F(f)(\tau_A(\operatorname{id}_A))$, es decir, $\tau_B(f)=F(f)(u)$. Como $\tau_B$ es biyección, cada $y\in F(B)$ es $F(f)(u)$ para una sola $f$: $(A,u)$ es universal.

(⇐) Dado $(A,u)$ universal, se define $\alpha_B:\operatorname{Hom}(A,B)\to F(B)$ por $\alpha_B(f)=F(f)(u)$. Cada $\alpha_B$ es biyección, por la universalidad. Es natural: para $m:B\to C$, $\alpha_C(m\circ f)=F(m\circ f)(u)=F(m)(F(f)(u))=F(m)(\alpha_B(f))$. $\blacksquare$

∎

**Proposición 7.4** (el representante es único salvo único isomorfismo). Si $(A,u)$ y $(A',u')$ son elementos universales de $F$, hay un único isomorfismo $\varphi:A\to A'$ con $F(\varphi)(u)=u'$.

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-unico).** Por universalidad de $u$ hay una única $\varphi:A\to A'$ con $F(\varphi)(u)=u'$, y por la de $u'$ una única $\psi:A'\to A$ con $F(\psi)(u')=u$. Entonces $F(\psi\circ\varphi)(u)=F(\psi)(u')=u=F(\operatorname{id}_A)(u)$, y la unicidad de la universalidad da $\psi\circ\varphi=\operatorname{id}_A$. Igual, $\varphi\circ\psi=\operatorname{id}_{A'}$. La unicidad de $\varphi$ ya estaba. $\blacksquare$

∎

*Diagrama: **Elemento universal.** Arriba, el objeto $A$ con su elemento $u\in F(A)$ y un objeto $B$ con $y\in F(B)$; la única flecha $f:A\to B$, con guiones, cumple $F(f)(u)=y$. Abajo, la misma frase como biyección: las flechas $A\to B$ y los elementos de $F(B)$ se emparejan, $f\leftrightarrow F(f)(u)$, y la identidad de $A$ corresponde a $u$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-1))

**Ejemplo 7.5** (un funtor sobre los divisores de 12). En $\operatorname{Div}(12)$ (hay flecha $a\to b$ si $a\mid b$) define $F(d)=\{\bullet\}$ si $4\mid d$ y $F(d)=\varnothing$ si no. Si $a\mid b$ y $4\mid a$, entonces $4\mid b$, así que hay función $F(a)\to F(b)$ y $F$ es funtor. El par $(4,\bullet)$ es universal: $F(d)$ tiene un elemento exactamente cuando hay una (única) flecha $4\to d$. Así $F\cong\operatorname{Hom}(4,-)$. En cambio, con $F'(d)=\{\bullet\}$ si $4\mid d$ o $6\mid d$ no hay representante: tendría que ser un $a$ con $F'(a)\neq\varnothing$ que divida a todos los demás de ese tipo, y $4$ y $6$ no se dividen entre sí.

**Observación 7.6** (La galería). **$\operatorname{Div}(12)$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): los divisores $1,2,3,4,6,12$ con una flecha $a\to b$ cuando $a\mid b$. Un orden es una categoría donde cada $\operatorname{Hom}$ tiene a lo más un elemento.

## El lema de Yoneda: Nat(Hom(A, −), F) ≅ F(A), con demostración completa

La proposición anterior usó solo una mitad de una idea más fuerte: una transformación natural que sale de $\operatorname{Hom}(A,-)$, sea o no un isomorfismo, está decidida por lo que hace con la identidad.

> **Imagínalo así.** Una fotocopiadora de sellos que solo sabe «copiar fielmente» queda decidida por el primer sello que le das: todos los demás son copias. Aquí el primer sello es $\operatorname{id}_A$ y «copiar fielmente» es la naturalidad.

Escribe $\operatorname{Nat}(P,Q)$ para el conjunto de transformaciones naturales $P\Rightarrow Q$.

**Teorema 7.7** (lema de Yoneda). Sean $\mathcal C$ localmente pequeña, $A$ un objeto y $F:\mathcal C\to\mathbf{Set}$ un funtor. La función

$$
\begin{gathered}\Phi:\operatorname{Nat}(\operatorname{Hom}(A,-),F)\\ \to F(A),\\ \Phi(\alpha)=\alpha_A(\operatorname{id}_A),\end{gathered}\tag{7.1}
$$

es una biyección, natural en $A$ y en $F$. Su inversa $\Psi$ envía $x\in F(A)$ a la transformación $\alpha^x$ con

$$
\alpha^x_B(f)=F(f)(x).\tag{7.2}
$$

para cada $f:A\to B$.

La idea: un $\alpha$ natural no tiene libertad. Para calcular $\alpha_B(f)$, escribe $f=f\circ\operatorname{id}_A$ y empuja la identidad a través del cuadrado de naturalidad.

*Diagrama: **El cuadrado que demuestra el lema.** Arriba, $\operatorname{Hom}(A,A)$ y $\operatorname{Hom}(A,B)$ unidos por «componer con $f$»; abajo, $F(A)$ y $F(B)$ unidos por $F(f)$; las verticales son $\alpha_A$ y $\alpha_B$. Persiguiendo $\operatorname{id}_A$ por los dos caminos: por arriba se llega a $f$ y luego a $\alpha_B(f)$; por abajo, a $\alpha_A(\operatorname{id}_A)=x$ y luego a $F(f)(x)$. Como el cuadrado conmuta, $\alpha_B(f)=F(f)(x)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-2))

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-yoneda).** **1. $\Psi(x)=\alpha^x$ es natural.** Para $m:B\to C$ hay que ver que $\alpha^x_C\circ\operatorname{Hom}(A,m)=F(m)\circ\alpha^x_B$. Sea $f\in\operatorname{Hom}(A,B)$. A la izquierda, $\alpha^x_C(m\circ f)=F(m\circ f)(x)$. A la derecha, $F(m)(\alpha^x_B(f))=F(m)(F(f)(x))$. Son iguales porque $F$ conserva la composición.

**2. $\Phi\circ\Psi=\operatorname{id}$.** $\Phi(\alpha^x)=\alpha^x_A(\operatorname{id}_A)=F(\operatorname{id}_A)(x)=x$, porque $F$ conserva identidades.

**3. $\Psi\circ\Phi=\operatorname{id}$.** Sea $\alpha$ natural y $x=\alpha_A(\operatorname{id}_A)$. Para $f:A\to B$, la naturalidad de $\alpha$ en $f$ evaluada en $\operatorname{id}_A$ da

$$
\begin{aligned}&\alpha_B(f)\\&=\alpha_B(f\circ\operatorname{id}_A)\\&=F(f)(\alpha_A(\operatorname{id}_A))\\&=F(f)(x)\\&=\alpha^x_B(f).\end{aligned}\tag{7.3}
$$

Vale para todo $B$ y toda $f$, así que $\alpha=\alpha^x$.

**4. Tamaño.** $\operatorname{Nat}(\operatorname{Hom}(A,-),F)$ se define como familias indexadas por todos los objetos, que en principio podrían no formar un conjunto. Los pasos 1 a 3 lo ponen en biyección con $F(A)$, que sí lo es. $\blacksquare$

∎

*Diagrama: **Cómo se demuestra Yoneda, paso a paso.** Flujo de seis pasos: elegir $x\in F(A)$ y definir $\alpha^x_B(f)=F(f)(x)$; comprobar que es natural; evaluar en la identidad para ver que se recupera $x$; partir de un $\alpha$ cualquiera y usar la naturalidad en $f$ sobre $\operatorname{id}_A$ para ver que $\alpha=\alpha^{x}$; y comprobar la naturalidad de la biyección en $A$ y en $F$. Bajo cada paso, qué propiedad usa.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-3))

«Natural en $A$ y en $F$» quiere decir que la biyección no depende de elecciones: conmuta con cualquier cambio de objeto y de funtor.

**Teorema 7.8** (la biyección es natural). Sean $a:A\to A'$ una flecha y $\theta:F\Rightarrow G$ una transformación natural. Si $a^*:\operatorname{Hom}(A',-)\Rightarrow\operatorname{Hom}(A,-)$ es $k\mapsto k\circ a$, entonces

$$
\begin{aligned}&\Phi_{A'}(\alpha\circ a^*)\\&\quad=F(a)\big(\Phi_A(\alpha)\big),\\&\Phi_G(\theta\circ\alpha)\\&\quad=\theta_A\big(\Phi_F(\alpha)\big).\end{aligned}\tag{7.4}
$$

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-natural).** $a^*$ es natural porque componer por delante y por detrás conmuta: $(m\circ k)\circ a=m\circ(k\circ a)$. **En $A$:** $\Phi_{A'}(\alpha\circ a^*)=\alpha_{A'}(\operatorname{id}_{A'}\circ a)=\alpha_{A'}(a)$, y por [(7.3)](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#eq:cat07-clave) esto es $F(a)(\Phi_A(\alpha))$. **En $F$:** $\Phi_G(\theta\circ\alpha)=(\theta\circ\alpha)_A(\operatorname{id}_A)=\theta_A(\alpha_A(\operatorname{id}_A))=\theta_A(\Phi_F(\alpha))$. Como $\Phi$ es biyección, los dos cuadrados conmutan también para $\Psi$. $\blacksquare$

∎

*Diagrama: **Las dos naturalidades.** Arriba, cambiar de objeto con $a:A\to A'$: arriba van $\operatorname{Nat}(\operatorname{Hom}(A,-),F)$ y $\operatorname{Nat}(\operatorname{Hom}(A',-),F)$, unidos por «precomponer con $a^*$»; abajo, $F(A)$ y $F(A')$ unidos por $F(a)$. Abajo, cambiar de funtor con $\theta:F\Rightarrow G$: arriba, «componer con $\theta$»; abajo, $\theta_A$. En los dos, las verticales son $\Phi$ y los cuadrados conmutan.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-4))

**Observación 7.9** (La galería). **El triángulo $\mathcal T$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): objetos $A,B,C$ con $f:A\to B$, $g:B\to C$ y $h=g\circ f$. **El funtor de prueba** $F:\mathcal T\to\mathbf{Set}$ (entra aquí): $F(A)=\{1,2\}$, $F(B)=\{p,q,r\}$, $F(C)=\{u,v\}$, con $Ff:1\mapsto p,\;2\mapsto q$ y $Fg:p\mapsto u,\;q\mapsto u,\;r\mapsto v$. Por lo tanto $Fh$ manda $1$ y $2$ a $u$.

**Ejemplo 7.10** (contar en el triángulo). En $\mathcal T$, $\operatorname{Hom}(A,A)=\{\operatorname{id}_A\}$, $\operatorname{Hom}(A,B)=\{f\}$ y $\operatorname{Hom}(A,C)=\{h\}$. Con $x=1\in F(A)$ la transformación $\alpha^1$ es $\alpha_A(\operatorname{id}_A)=1$, $\alpha_B(f)=p$, $\alpha_C(h)=u$. Hay $2=\lvert F(A)\rvert$ transformaciones, una por cada $x$. Con $X=B$ hay $3$ y con $X=C$ hay $2$. Las tres cifras salen de probar todas las familias posibles, una a una, sin usar el teorema.

*Diagrama: **Todas las transformaciones del funtor de prueba.** Tres tablas, una por cada objeto de partida $X=A,B,C$. Cada columna es un elemento $x\in F(X)$ y sus filas dan los valores de $\alpha^x$ en cada flecha que sale de $X$: con $X=A$ hay 2 columnas, con $X=B$ hay 3 y con $X=C$ hay 2. La primera fila, la identidad, repite $x$: es la biyección del lema.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-5))

> **Laboratorio interactivo: Yoneda en una categoría finita: elige el funtor y un elemento, y mira la única transformación natural que genera**
>
> Elige el funtor (arranca en el de prueba de la galería), el objeto $X$ y un elemento $x\in F(X)$. La lectura da las componentes forzadas y cuenta, probando todas las familias, cuántas transformaciones $\operatorname{Hom}(X,-)\Rightarrow F$ hay. Cambia a mano cualquier valor de la tabla: la naturalidad se rompe, las flechas que no conmutan se pintan, y el botón «Forzar desde $x$» repara. Prueba a cambiar la fila de la identidad y repara después: estás eligiendo otro elemento.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-1

**Corolario 7.11** (la forma contravariante). Para $G:\mathcal C^{op}\to\mathbf{Set}$ y un objeto $A$ hay una biyección natural $\operatorname{Nat}(\operatorname{Hom}(-,A),G)\cong G(A)$, $\alpha\mapsto\alpha_A(\operatorname{id}_A)$, con inversa $x\mapsto\alpha^x$, donde $\alpha^x_B(f)=G(f)(x)$ para $f:B\to A$.

**Demostración · [Corolario 7.11](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-contra).** En $\mathcal C^{op}$ las flechas $A\to B$ son las flechas $B\to A$ de $\mathcal C$, así que $\operatorname{Hom}_{\mathcal C^{op}}(A,-)=\operatorname{Hom}_{\mathcal C}(-,A)$. Aplica el [Teorema 7.7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-yoneda) a $\mathcal C^{op}$ y al funtor $G$. $\blacksquare$

∎

## La inmersión de Yoneda es plena y fiel

Cada objeto $A$ da un funtor $\operatorname{Hom}(-,A)$, y cada flecha $m:A\to B$ da una transformación natural $m_*:\operatorname{Hom}(-,A)\Rightarrow\operatorname{Hom}(-,B)$, con $m_{*,X}(k)=m\circ k$. Así se forma la **inmersión de Yoneda** (*Yoneda embedding*)

$$
\begin{gathered}y:\mathcal C\to[\mathcal C^{op},\mathbf{Set}],\\ y(A)=\operatorname{Hom}(-,A),\\ y(m)=m_*.\end{gathered}\tag{7.5}
$$

Es covariante: $y(n\circ m)=y(n)\circ y(m)$. Con $\mathcal C$ pequeña, $[\mathcal C^{op},\mathbf{Set}]$ es localmente pequeña; con $\mathcal C$ grande, lo que sigue se lee objeto por objeto. La otra versión, $A\mapsto\operatorname{Hom}(A,-)$, es **contravariante**: $\mathcal C^{op}\to[\mathcal C,\mathbf{Set}]$.

**Teorema 7.12** (plena y fiel). Para todos los objetos $A,B$, la función $m\mapsto y(m)$ de $\operatorname{Hom}(A,B)$ a $\operatorname{Nat}(y(A),y(B))$ es biyectiva: $y$ es **plena** (*full*: toda flecha entre imágenes viene de una de $\mathcal C$) y **fiel** (*faithful*: flechas distintas tienen imágenes distintas), en el sentido del [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html).

**Demostración · [Teorema 7.12](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-plena).** Aplica el [Corolario 7.11](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-contra) con $G=\operatorname{Hom}(-,B)$: $\operatorname{Nat}(y(A),y(B))\cong\operatorname{Hom}(A,B)$. La inversa manda $m\in\operatorname{Hom}(A,B)$ a la transformación con componentes $\alpha_X(k)=G(k)(m)=m\circ k$, que es exactamente $y(m)_X$. Luego $m\mapsto y(m)$ es esa biyección. $\blacksquare$

∎

**Corolario 7.13** (objetos con las mismas vistas son isomorfos). Si $\operatorname{Hom}(-,A)\cong\operatorname{Hom}(-,B)$ como funtores, entonces $A\cong B$. Si además $\tau$ es el isomorfismo, $\tau_A(\operatorname{id}_A):A\to B$ es el isomorfismo.

**Demostración · [Corolario 7.13](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-iso).** Sea $\tau$ con inversa $\sigma$. Por plenitud, $\tau=y(m)$ y $\sigma=y(n)$ con $m:A\to B$ y $n:B\to A$. Entonces $y(n\circ m)=\sigma\circ\tau=y(\operatorname{id}_A)$, y la fidelidad da $n\circ m=\operatorname{id}_A$; igual $m\circ n=\operatorname{id}_B$. Además $m=m\circ\operatorname{id}_A=y(m)_A(\operatorname{id}_A)=\tau_A(\operatorname{id}_A)$. $\blacksquare$

∎

*Diagrama: **La inmersión.** A la izquierda, $\mathcal C$ con dos objetos $A,B$ y una flecha $m$. A la derecha, el mundo de los funtores $\mathcal C^{op}\to\mathbf{Set}$, mucho mayor, donde $y(A)$ y $y(B)$ son dos puntos y $y(m)=m\circ-$ la flecha entre ellos. Los funtores representables forman una copia exacta de $\mathcal C$; los demás objetos de ese mundo (los demás funtores) no vienen de ningún objeto de $\mathcal C$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-6))

## Corolario: el teorema de Cayley de grupos, visto como Yoneda (Cayley está en Álgebra abstracta)

**Observación 7.14** (La galería). **$\mathbf BG$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): un grupo $G$ visto como categoría con un solo objeto $\ast$ y una flecha por elemento, con composición el producto: $\operatorname{Hom}(\ast,\ast)=G$. **Los monoides de 3 elementos** $\{1,a,b\}$ (también del cap. 1) son lo mismo sin inversos: 11 tablas asociativas, 7 salvo isomorfismo.

El [teorema de Cayley](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html) dice que todo grupo es un grupo de permutaciones. Aquí sale como un caso de la inmersión.

**Teorema 7.15** (Cayley, desde Yoneda). Sea $G$ un grupo y $\lambda_g:G\to G$, $\lambda_g(k)=gk$. Entonces $g\mapsto\lambda_g$ es un homomorfismo **inyectivo** de $G$ en el grupo de permutaciones de $G$, y su imagen son exactamente las permutaciones $\sigma$ tales que $\sigma(kh)=\sigma(k)h$ para todos $k,h$.

**Demostración · [Teorema 7.15](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-cayley).** La inmersión $y:\mathbf BG\to[(\mathbf BG)^{op},\mathbf{Set}]$ tiene un solo objeto en el origen. $y(\ast)=\operatorname{Hom}(-,\ast)$ es el conjunto $G$, donde una flecha $h$ actúa por $k\mapsto k\circ h$ (producto **a la derecha**). $y(g)=g\circ-=\lambda_g$. Ser natural es $\lambda_g(kh)=\lambda_g(k)h$: la asociatividad. Como $y$ es funtor, $\lambda_{gg'}=\lambda_g\circ\lambda_{g'}$ y $\lambda_1=\operatorname{id}$; en particular $\lambda_g\circ\lambda_{g^{-1}}=\operatorname{id}$, así que cada $\lambda_g$ es permutación. Por el [Teorema 7.12](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-plena), $g\mapsto\lambda_g$ es biyección de $G$ sobre las transformaciones naturales $y(\ast)\Rightarrow y(\ast)$, es decir, las funciones $\sigma$ con $\sigma(kh)=\sigma(k)h$. $\blacksquare$

∎

**Cuida el lado.** El funtor covariante $\operatorname{Hom}(\ast,-):\mathbf BG\to\mathbf{Set}$ manda $g$ a $k\mapsto g\circ k$: es la **acción regular izquierda** (*left regular action*) de [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html). Sus transformaciones naturales, por [(7.2)](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#eq:cat07-psi), son $\alpha^x(k)=k\circ x$: las traslaciones **por la derecha**, y se componen al revés, $\alpha^x\circ\alpha^y=\alpha^{y\circ x}$. La contravariancia de $A\mapsto\operatorname{Hom}(A,-)$ es eso mismo. Con un monoide $M$ todo vale salvo que las $\lambda_g$ no tienen por qué ser permutaciones: $M$ se incrusta en las funciones $M\to M$.

*Diagrama: **Cayley con $\mathbb Z/3$.** Arriba, la tabla de la operación; debajo, la columna de cada elemento $g$ dibujada como una función $k\mapsto g+k$ con flechas entre tres puntos: la identidad, un giro y el giro contrario. Debajo, la condición de naturalidad $\sigma(k+h)=\sigma(k)+h$: de las 27 funciones de tres puntos en sí mismos la cumplen exactamente 3.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-7))

> **Laboratorio interactivo: Cayley con Yoneda: elige un grupo pequeño y un elemento, y mira la permutación que le toca**
>
> Elige $G$ entre $\mathbb Z/2$, $\mathbb Z/3$, $\mathbb Z/4$, $\mathbb Z/6$, $V_4$ y $S_3$ y toca un elemento $g$: se ve su fila en la tabla y la permutación $k\mapsto g\circ k$. La lectura comprueba la naturalidad $\sigma(k\circ h)=\sigma(k)\circ h$ en todos los pares y cuenta cuántas permutaciones de las posibles la cumplen. Cambia a «producto por la derecha», $k\mapsto k\circ g$, y prueba en $S_3$: ¿para qué $g$ sigue siendo natural?
>
> Fila r y columna c: el producto r∘c.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-2

## Determinar un objeto por sus elementos generalizados

Una flecha $X\to A$ se llama **elemento generalizado** (*generalized element*) de $A$ con etapa $X$ ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)). El funtor $\operatorname{Hom}(-,A)$ es la colección de todos ellos, con lo que les pasa al cambiar de etapa. El corolario anterior dice: **los elementos generalizados, con sus cambios de etapa, determinan $A$**. En $\mathbf{Set}$ basta una sola etapa, el terminal $1$, porque $\operatorname{Hom}(1,A)\cong A$ y la cantidad de elementos decide un conjunto salvo isomorfismo. En otros mundos una sola etapa puede no bastar: en $\mathbf{Grp}$ el terminal es el grupo trivial y solo tiene una flecha hacia cualquier grupo, así que no distingue nada.

**Teorema 7.16** (los elementos generalizados determinan el objeto). Si hay biyecciones $\tau_X:\operatorname{Hom}(X,A)\to\operatorname{Hom}(X,B)$ para todo $X$, **naturales en $X$** (es decir, $\tau_{X'}(k\circ m)=\tau_X(k)\circ m$ para $m:X'\to X$), entonces $A\cong B$.

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-elementos).** Las $\tau_X$ forman un isomorfismo natural $\operatorname{Hom}(-,A)\cong\operatorname{Hom}(-,B)$. Aplica el [Corolario 7.13](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-iso). $\blacksquare$

∎

La palabra «naturales» no se puede quitar, y el laboratorio es la mejor manera de ver por qué.

> **Laboratorio interactivo: La vista desde los demás: reconstruye un objeto oculto solo con los conjuntos Hom(−, A)**
>
> La categoría está dibujada, pero uno de sus objetos está oculto. Para cada objeto $X$ se ven los elementos de $\operatorname{Hom}(X,?)$ con nombres anónimos, y para cada flecha $m:X'\to X$ la función «precomponer con $m$». Busca un objeto $X$ y un elemento de su conjunto que sea universal: que cada elemento de cada otro conjunto salga de él por una sola flecha. Ese $X$ es el objeto oculto. Cambia de categoría y prueba la de los gemelos.
>
> Elige un elemento t del conjunto Hom(X, ?) de algún objeto X: el laboratorio comprueba si es universal.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-3

**Ejemplo 7.17** (gemelos que no son el mismo). Sea la categoría con dos objetos $A,B$ donde cada $\operatorname{Hom}$ tiene **dos** flechas: $\operatorname{id}_A,z_A$ en $\operatorname{Hom}(A,A)$; $\operatorname{id}_B,z_B$ en $\operatorname{Hom}(B,B)$; $u,z_u$ de $A$ a $B$; $v,z_v$ de $B$ a $A$. Todo compuesto de dos flechas distintas de las identidades es la flecha $z$ de sus extremos; así $v\circ u=z_A$ y $u\circ v=z_B$. Es una categoría (la práctica lo comprueba) y $\lvert\operatorname{Hom}(X,A)\rvert=\lvert\operatorname{Hom}(X,B)\rvert=2$ para todo $X$. Pero $A\not\cong B$: ningún par de flechas compone la identidad. Las biyecciones existen; **naturales**, ninguna, porque $\operatorname{id}_A$ es universal en $\operatorname{Hom}(-,A)$ y ningún elemento de $\operatorname{Hom}(A,B)$ lo es en $\operatorname{Hom}(-,B)$.

*Diagrama: **Los gemelos.** Dos tablas, una para lo que se ve de $A$ y otra para lo que se ve de $B$: en cada etapa $X$ hay dos elementos, así que los números coinciden. Las acciones de precomponer no: en la de $A$ la identidad de $A$ llega a todo por una sola flecha; en la de $B$, lo mismo ocurre con la identidad de $B$, en el otro objeto. Contar no basta; hay que mirar cómo se mueven los elementos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-8))

## Propiedades universales como representabilidad

Una **propiedad universal** ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)) es la afirmación de que cierto funtor es representable. Para el producto, sea $G(X)=\operatorname{Hom}(X,A)\times\operatorname{Hom}(X,B)$, un funtor contravariante.

**Proposición 7.18** (el producto es un representante). $P$ con $\pi_1:P\to A$, $\pi_2:P\to B$ es un producto de $A$ y $B$ si y solo si $(P,(\pi_1,\pi_2))$ es un elemento universal de $G$; en ese caso $\operatorname{Hom}(X,P)\cong\operatorname{Hom}(X,A)\times\operatorname{Hom}(X,B)$, natural en $X$.

**Demostración · [Proposición 7.18](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-producto).** Universalidad de $(\pi_1,\pi_2)$ dice: para todo $X$ y todo $(f,g)\in G(X)$ hay una única $h:X\to P$ con $G(h)(\pi_1,\pi_2)=(\pi_1\circ h,\pi_2\circ h)=(f,g)$. Eso es, palabra por palabra, la propiedad del producto. El isomorfismo es la [Proposición 7.3](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-rep-universal) en su versión contravariante. $\blacksquare$

∎

De aquí sale la unicidad del producto sin trabajo: es la [Proposición 7.4](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-unico). El mismo molde sirve para lo demás:

| Construcción | Funtor que representa | Elemento universal |
|---|---|---|
| terminal $1$ | $X\mapsto\{\bullet\}$, contravariante | $\bullet$ |
| producto $A\times B$ | $X\mapsto\operatorname{Hom}(X,A)\times\operatorname{Hom}(X,B)$ | las proyecciones |
| coproducto $A+B$ | $X\mapsto\operatorname{Hom}(A,X)\times\operatorname{Hom}(B,X)$, covariante | las inclusiones |
| ecualizador de $f,g:A\to B$ | $X\mapsto\{k:X\to A\mid f\circ k=g\circ k\}$ | la flecha $e$ |

Los límites y colímites en general ([cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)) son representantes de funtores de conos.

**Observación 7.19** (La galería). **Los funtores a $\mathbf{Set}$** (entran en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): partes $\mathcal P$ (covariante, imagen directa) y $\mathcal P^{op}$ (contravariante, preimagen), el «opcional» $\operatorname{Opc}(X)=1+X$ y la lista. Junto a ellos, el olvidadizo $U:\mathbf{Grp}\to\mathbf{Set}$, que deja el conjunto de elementos.

> **Laboratorio interactivo: Representable o no: elige un funtor, apuesta por un objeto que lo represente y comprueba**
>
> El laboratorio propone funtores (partes, olvidadizos, constantes y otros). Elige un candidato de la lista, o «ninguno», y pulsa «Comprobar»: la lectura compara, objeto de prueba por objeto de prueba, $\lvert\operatorname{Hom}(\text{candidato},X)\rvert$ con $\lvert F(X)\rvert$ (contravariante: al revés). Que los números coincidan no prueba nada por sí solo; si aciertas, la lectura da el elemento universal. Si fallas, muestra dónde se separan.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-4

Para **descartar** la representabilidad conviene una prueba que no tantee objetos: un funtor representable $\operatorname{Hom}(A,-)$ conserva límites ([cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)), en particular manda el terminal a un conjunto de un elemento y los productos a productos. Si $F$ no lo hace, no es representable.

*Diagrama: **Los cuatro mundos.** Tabla con una fila por mundo (Set, Grp, Top y Tip) y tres columnas. Columna «un elemento» (el olvidadizo): lo representan el conjunto de un punto, $\mathbb Z$, el espacio de un punto y el tipo unidad. Columna «dos elementos» ($X\mapsto X\times X$): un conjunto de 2, el grupo libre en dos letras, dos puntos discretos y `Bool`. Columna «subconjuntos que se pueden clasificar» (contravariante): partes, representado por $\{0,1\}$; en Grp no hay, porque la preimagen del neutro es siempre un núcleo; en Top los abiertos, representados por el espacio de Sierpiński; en Tip los predicados, por `Bool`.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-9))

Las cuentas de la tabla salen de la [Proposición 7.3](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-rep-universal): en $\mathbf{Grp}$, elegir un elemento $g\in G$ es elegir el homomorfismo $\mathbb Z\to G$, $n\mapsto g^n$, y el elemento universal es $1\in\mathbb Z$; dos elementos son un homomorfismo del grupo libre $F_2$ (sin relaciones entre las dos letras). En $\mathbf{Top}$, el **espacio de Sierpiński** (*Sierpiński space*) $S=\{0,1\}$ con abiertos $\varnothing,\{1\},S$ cumple que $f:X\to S$ es continua si y solo si $f^{-1}(1)$ es abierto, así que $\operatorname{Hom}(X,S)$ son los abiertos de $X$, y el elemento universal es $\{1\}$. En $\mathbf{Grp}$, si hubiera un clasificador de subgrupos $\Omega$ con punto $1\to\Omega$ (que en $\mathbf{Grp}$ es el homomorfismo trivial), la preimagen de ese punto por $\chi:G\to\Omega$ sería $\ker\chi$, siempre un subgrupo normal, y $S_3$ tiene subgrupos que no lo son. El clasificador en otras categorías es el tema del [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html).

## Yoneda en programación: la codificación de Church y las continuaciones

En $\mathbf{Tip}$ (tipos y funciones totales y puras) el funtor identidad es `id`, y $\operatorname{Hom}(A,-)$ manda $R$ al tipo de funciones $A\to R$. Una transformación natural $\operatorname{Hom}(A,-)\Rightarrow\operatorname{Id}$ es una función genérica $h:\forall R.\,(A\to R)\to R$. Yoneda dice que hay tantas como elementos de $A$.

**Teorema 7.20** (∀R. (A → R) → R es A). Las familias $h_R:\operatorname{Hom}(A,R)\to R$ (en $\mathbf{Set}$, una por cada conjunto $R$) naturales en $R$ son exactamente las $h_R(k)=k(a)$, con $a\in A$; así $\operatorname{Nat}(\operatorname{Hom}(A,-),\operatorname{Id})\cong A$.

**Demostración · [Teorema 7.20](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-church).** Es el [Teorema 7.7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-yoneda) con $F=\operatorname{Id}$: $x\in F(A)=A$ y $\alpha^x_R(k)=F(k)(x)=k(x)$. La naturalidad en $R$ se lee $g(h_R(k))=h_{R'}(g\circ k)$, y la inversa es $h\mapsto h_A(\operatorname{id}_A)$. $\blacksquare$

∎

En los lenguajes reales, «natural» se consigue con **polimorfismo paramétrico** (*parametric polymorphism*, una función genérica que trata el tipo como una caja cerrada; [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html)): para funciones totales y paramétricas, el teorema de parametricidad de Reynolds, popularizado por Wadler en [«Theorems for free!»](https://people.mpi-sws.org/~dreyer/tor/papers/wadler.pdf), da la naturalidad sin demostrarla caso por caso ([cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html)).

Con dos ideas más salen las **codificaciones de Church** (*Church encodings*; las del [cálculo lambda](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html), sin tipos allí): un dato es la función que dice qué hacer con él.

- **Par.** $\operatorname{Hom}(A\times B,R)\cong\operatorname{Hom}(A,\operatorname{Hom}(B,R))$ (currificar, [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html)). Luego $\forall R.\,(A\to B\to R)\to R\cong A\times B$, y el par $(a,b)$ es $\lambda s.\,s\,a\,b$.
- **Booleanos.** $2=\{\text{sí},\text{no}\}$ y $\operatorname{Hom}(2,R)\cong R\times R$. Luego $\forall R.\,R\to R\to R\cong 2$: solo dos funciones genéricas de ese tipo, $\lambda t\,f.\,t$ y $\lambda t\,f.\,f$.

La función $\mathrm{hacia}(a)=\lambda k.\,k(a)$ se lee también como **paso de continuaciones** (*continuation-passing style*, CPS): en vez de devolver $a$, se entrega a la **continuación** (*continuation*) $k$ que dice qué hacer después ([continuaciones](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html)). Y $\mathrm{desde}(h)=h(\operatorname{id})$ saca el valor. En Haskell el tipo $\forall r.\,(a\to r)\to r$ se escribe así (compilado y ejecutado en [play.haskell.org](https://play.haskell.org/); imprime `7`, `"7"` y `[7,7,7]`):

```
{-# LANGUAGE RankNTypes #-}
newtype Cps a = Cps { correr :: forall r. (a -> r) -> r }

hacia :: a -> Cps a
hacia a = Cps (\k -> k a)

desde :: Cps a -> a
desde h = correr h id

main :: IO ()
main = do
  print (desde (hacia 7))
  print (correr (hacia (desde (hacia 7))) show)
  print (correr (hacia 7) (\n -> replicate 3 n))
```

*Diagrama: **Ida y vuelta.** A la izquierda un valor $a\in A$; a la derecha una función genérica $h$. La flecha de arriba es «hacia»: $h=\lambda k.\,k(a)$. La de abajo, «desde»: $h(\operatorname{id})$. Debajo, las dos identidades: $\mathrm{desde}(\mathrm{hacia}(a))=a$ siempre, y $\mathrm{hacia}(\mathrm{desde}(h))=h$ **solo si $h$ es natural** en $R$; en Python nada lo obliga.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-10))

> **Laboratorio interactivo: Church en el navegador: pares, booleanos y por qué ∀R. (A → R) → R equivale a A**
>
> Primero arma un booleano o un par como función y aplícale un selector. Luego elige el tamaño de $A$ y de $R$: el laboratorio cuenta las funciones $(A\to R)\to R$ y cuántas de ellas conmutan con todas las funciones $R\to R$. Antes de mirar, predice si coincide siempre con $\lvert A\rvert$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-5

### Práctica (en la terminal): Yoneda a mano: la categoría finita, los gemelos y el viaje de ida y vuelta

Vas a correr `yoneda.py`, que reutiliza `catfin.py`. Ya tienes la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html); actívala y guarda el programa dentro.

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `yoneda.py` y ejecútalo con `python yoneda.py`.

```
"""Yoneda en una categoría finita y en Python. Uso: python yoneda.py (junto a catfin.py)."""
import random
from itertools import product

from catfin import Categoria, triangulo, verificar

azar = random.Random(2026)

# 1. El funtor de prueba F: T -> Set
T = triangulo()
F_obj = {"A": [1, 2], "B": ["p", "q", "r"], "C": ["u", "v"]}
F_fl = {"f": {1: "p", 2: "q"}, "g": {"p": "u", "q": "u", "r": "v"}}
F_fl["h"] = {x: F_fl["g"][F_fl["f"][x]] for x in F_obj["A"]}
for o in T.objetos:
    F_fl[f"id_{o}"] = {x: x for x in F_obj[o]}

def naturales(X):
    """Todas las transformaciones Hom(X,-) => F, probando cada familia de valores."""
    claves = [(Y, k) for Y in T.objetos for k in T.hom(X, Y)]
    for valores in product(*[F_obj[Y] for Y, _ in claves]):
        a = dict(zip(claves, valores))
        if all(F_fl[m][a[T.dom(m), k]] == a[T.cod(m), T.comp[m, k]]
               for m in T.flechas for k in T.hom(X, T.dom(m))):
            yield a

for X in T.objetos:
    halladas = list(naturales(X))
    imagenes = [a[X, f"id_{X}"] for a in halladas]
    forzadas = all(v == F_fl[k][a[X, f"id_{X}"]] for a in halladas for (Y, k), v in a.items())
    print(f"X={X}: {len(halladas)} naturales, alfa(id) = {imagenes}, |F(X)| = {len(F_obj[X])}, forzadas: {forzadas}")

# 2. Dos objetos que cada sonda cuenta igual y que no son isomorfos
def gemelos():
    fl = {"zA": ("A", "A"), "zB": ("B", "B"), "u": ("A", "B"), "zu": ("A", "B"),
          "v": ("B", "A"), "zv": ("B", "A")}
    base = {"id_A": ("A", "A"), "id_B": ("B", "B"), **fl}
    ceros = {("A", "A"): "zA", ("B", "B"): "zB", ("A", "B"): "zu", ("B", "A"): "zv"}
    comp = {}
    for g, (b, c) in base.items():
        for f, (a, bb) in base.items():
            if bb != b:
                continue
            if g.startswith("id_"):
                comp[g, f] = f
            elif f.startswith("id_"):
                comp[g, f] = g
            else:
                comp[g, f] = ceros[a, c]
    return Categoria("AB", fl, comp)

G = gemelos()
print("gemelos, fallos:", verificar(G))
for X in "AB":
    print(f"  |Hom({X},A)| = {len(G.hom(X, 'A'))}, |Hom({X},B)| = {len(G.hom(X, 'B'))}")
isos = [(f, g) for f in G.hom("A", "B") for g in G.hom("B", "A")
        if G.comp[g, f] == "id_A" and G.comp[f, g] == "id_B"]
print("  isomorfismos entre A y B:", isos)

# 3. Yoneda con el funtor identidad: A <-> (para todo R) (A -> R) -> R
def hacia(a):
    return lambda k: k(a)

def desde(h):
    return h(lambda x: x)

pruebas = [lambda n: n + 1, lambda n: str(n), lambda n: [n] * 3, lambda n: n % 7 == 0]
datos = [azar.randrange(1000) for _ in range(200)]
print("desde(hacia(a)) == a:", all(desde(hacia(a)) == a for a in datos))
print("hacia(desde(hacia(a)))(k) == hacia(a)(k):",
      all(hacia(desde(hacia(a)))(k) == hacia(a)(k) for a in datos for k in pruebas))

# 4. Python no obliga a que h sea paramétrica: estas h rompen la vuelta
tramposas = {
    "ignora k": lambda k: 42,
    "retoca el resultado": lambda k: k(5) + 1 if isinstance(k(5), int) else k(5),
    "mira el tipo": lambda k: k(5) if isinstance(k(5), int) else k(0),
}
for nombre, h in tramposas.items():
    k = str
    print(f"{nombre}: h(str) = {h(k)!r}, hacia(desde(h))(str) = {hacia(desde(h))(k)!r}")
```

2. La salida, en esta máquina:

```
X=A: 2 naturales, alfa(id) = [1, 2], |F(X)| = 2, forzadas: True
X=B: 3 naturales, alfa(id) = ['p', 'q', 'r'], |F(X)| = 3, forzadas: True
X=C: 2 naturales, alfa(id) = ['u', 'v'], |F(X)| = 2, forzadas: True
gemelos, fallos: []
  |Hom(A,A)| = 2, |Hom(A,B)| = 2
  |Hom(B,A)| = 2, |Hom(B,B)| = 2
  isomorfismos entre A y B: []
desde(hacia(a)) == a: True
hacia(desde(hacia(a)))(k) == hacia(a)(k): True
ignora k: h(str) = 42, hacia(desde(h))(str) = '42'
retoca el resultado: h(str) = '5', hacia(desde(h))(str) = '6'
mira el tipo: h(str) = '0', hacia(desde(h))(str) = '5'
```

3. Cambia el valor de $Fg$ en `q` de `u` a `v` y vuelve a correr: sigue habiendo una transformación por cada elemento, con otros valores.

**Qué observar:** las dos primeras comprobaciones de la ida y vuelta son el lema de Yoneda para la identidad. Las tres últimas líneas son el reverso: en Python **nada obliga a que `h` sea paramétrica**. Puede ignorar `k`, retocar lo que `k` devuelve o mirar el tipo del resultado, y entonces `hacia(desde(h))` no es `h`. La vuelta vale solo para las `h` que sí son paramétricas; las que no lo son no son transformaciones naturales, así que el lema no habla de ellas.

> **En la práctica.** **Yoneda en herramientas reales.** En Haskell, el paquete `kan-extensions` trae [`Data.Functor.Yoneda`](https://hackage.haskell.org/package/kan-extensions/docs/Data-Functor-Yoneda.html): guardar un valor de un funtor como `forall b. (a -> b) -> f b` hace que muchos `fmap` seguidos se vuelvan una sola composición de funciones. En Lean, [mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Yoneda.html) tiene `CategoryTheory.yoneda`, `CategoryTheory.yonedaEquiv`, `CategoryTheory.coyonedaEquiv` y `CategoryTheory.Functor.IsRepresentable`. El paso de continuaciones es una representación intermedia clásica en compiladores (Appel, *Compiling with Continuations*), y el patrón «visitante» de la programación orientada a objetos es la codificación de Church de un tipo suma.

## Ejercicios

**Ejercicio 7.1** ★☆☆. En $\operatorname{Div}(12)$, sea $F(d)=\{\bullet\}$ si $6\mid d$ y $\varnothing$ si no. ¿Qué objeto lo representa? Sea $G(d)=\{\bullet\}$ si $d\mid 4$ y $d\mid 6$, contravariante. ¿Y a $G$?

**Pista.** Busca el menor $d$ con $F(d)\ne\varnothing$ y el mayor con $G(d)\ne\varnothing$.

**Solución.** $F$ lo representa $6$: $F(d)$ tiene un punto exactamente cuando $6\mid d$, que es cuando hay flecha $6\to d$. $G(d)$ es no vacío cuando $d\mid\gcd(4,6)=2$, así que $G\cong\operatorname{Hom}(-,2)$. Es el producto de $4$ y $6$ en este orden parcial.

**Ejercicio 7.2** ★☆☆. Con el funtor de prueba, escribe $\alpha^q:\operatorname{Hom}(B,-)\Rightarrow F$ y comprueba la naturalidad en $g$.

**Pista.** $\operatorname{Hom}(B,A)$ es vacío.

**Solución.** $\alpha_B(\operatorname{id}_B)=q$, $\alpha_C(g)=Fg(q)=u$, y $\alpha_A$ es la función vacía. Naturalidad en $g$: por un camino $\alpha_C(g\circ\operatorname{id}_B)=u$; por el otro $Fg(\alpha_B(\operatorname{id}_B))=Fg(q)=u$.

**Ejercicio 7.3** ★★☆. Demuestra que un funtor representable $\operatorname{Hom}(A,-)$ manda el terminal a un conjunto de un elemento, y deduce que ni el funtor constante $2$ ni el de partes covariante $\mathcal P$ en $\mathbf{Set}$ son representables.

**Pista.** ¿Cuántas flechas van de $A$ a $1$? ¿Cuántos subconjuntos tiene un conjunto de un punto?

**Solución.** Por definición de terminal hay una sola flecha $A\to 1$, así que $\lvert\operatorname{Hom}(A,1)\rvert=1$. El constante vale $2$ en $1$, y $\mathcal P(1)$ tiene $2$ elementos ($\varnothing$ y $1$). Como un isomorfismo natural daría biyecciones en cada objeto, ninguno es representable.

**Ejercicio 7.4** ★★☆. Demuestra que $F(X)=X\times X$ en $\mathbf{Set}$ es representado por $2=\{0,1\}$ y da el elemento universal.

**Pista.** Una función $2\to X$ es un par de elementos.

**Solución.** Sea $u=(0,1)\in 2\times2$. Dado $(x,y)\in X\times X$, hay una sola $f:2\to X$ con $(f(0),f(1))=(x,y)$. Entonces $(2,u)$ es universal y $F\cong\operatorname{Hom}(2,-)$ por la [Proposición 7.3](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-rep-universal).

**Ejercicio 7.5** ★★☆. Sea $G$ un grupo y $X$ un conjunto con una acción izquierda (un funtor $\mathbf BG\to\mathbf{Set}$). Describe las transformaciones naturales de la acción regular izquierda en $X$. ¿Cuántas hay si $G=\mathbb Z/3$ gira $3$ puntos? ¿Y si $X$ es un punto?

**Pista.** Es el [Teorema 7.7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-yoneda) con $A=\ast$.

**Solución.** $\operatorname{Nat}(\operatorname{Hom}(\ast,-),X)\cong X$: cada $x\in X$ da $\alpha^x(g)=g\cdot x$, la función «órbita de $x$», y toda función equivariante $G\to X$ es de esa forma. Con $3$ puntos hay $3$; con un punto, $1$.

**Ejercicio 7.6** ★★☆. Demuestra que $m:A\to B$ es mono si y solo si $y(m)_X$ es inyectiva para todo $X$.

**Pista.** Escribe qué hace $y(m)_X$ con una flecha.

**Solución.** $y(m)_X(k)=m\circ k$. Que sea inyectiva para todo $X$ es: $m\circ k=m\circ k'\Rightarrow k=k'$ para todas las $k,k':X\to A$, que es la definición de mono ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)).

**Ejercicio 7.7** ★★★. Rehaz con el lema de Yoneda el [Ejercicio 4.4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-ejr-4) del [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html): la única transformación natural $\operatorname{Id}_{\mathbf{Set}}\Rightarrow\operatorname{Id}_{\mathbf{Set}}$ es la identidad.

**Pista.** $\operatorname{Id}\cong\operatorname{Hom}(1,-)$.

**Solución.** Los elementos de $X$ son las funciones $1\to X$, naturalmente: $\operatorname{Id}\cong\operatorname{Hom}(1,-)$. Por Yoneda, $\operatorname{Nat}(\operatorname{Hom}(1,-),\operatorname{Id})\cong\operatorname{Id}(1)=1$. Como la identidad es natural, es la única. En Tip: la única función genérica `a -> a` total y pura es `id`.

**Ejercicio 7.8** ★★★. ¿Cuántas familias naturales $\forall R.\,R\to R\to R\to R$ hay en $\mathbf{Set}$? Escríbelas.

**Pista.** $\operatorname{Hom}(3,R)\cong R\times R\times R$.

**Solución.** Currificando, son $\operatorname{Nat}(\operatorname{Hom}(3,-),\operatorname{Id})\cong\operatorname{Id}(3)$, así que hay $3$: las tres proyecciones $\lambda a\,b\,c.\,a$, $\lambda a\,b\,c.\,b$ y $\lambda a\,b\,c.\,c$.

## Con la IA

### Prompt para la IA: Ponme a prueba con funtores representables

```
Dame un funtor de una categoría conocida a Set (covariante o contravariante), uno por vez. Yo diré si es representable; si digo que sí, daré el objeto y el elemento universal, y si digo que no, daré la razón (por ejemplo, que no conserva el terminal). Corrige cada paso y no me des la respuesta antes de que conteste.
```

### Prompt para la IA: Revisa mi demostración de Yoneda

```
Te voy a escribir la demostración del lema de Yoneda con mis palabras. Revisa que defina las dos asignaciones, que pruebe que la segunda es natural, que las dos composiciones sean la identidad y que la naturalidad en el objeto y en el funtor esté justificada. Señala el primer hueco sin completarlo por mí.
```

## La idea clave

El lema de Yoneda convierte transformaciones naturales en elementos: $\operatorname{Nat}(\operatorname{Hom}(A,-),F)\cong F(A)$, y la biyección es evaluar en la identidad. De ahí salen la inmersión plena y fiel, el teorema de Cayley, la unicidad de todo lo que se define por una propiedad universal y la equivalencia entre un dato y la función genérica que lo consume. **Un objeto queda determinado por cómo lo ven todos los demás: las flechas hacia él lo describen por completo.**

## Pruébate

### Pruébate

- **¿Qué es un elemento universal de $F$?**
  Respuesta: Un par $(A,u)$ con $u\in F(A)$ tal que todo $y\in F(B)$ es $F(f)(u)$ para una única $f:A\to B$.
- **¿Cuál es la inversa de $\alpha\mapsto\alpha_A(\operatorname{id}_A)$?**
  Respuesta: $x\mapsto\alpha^x$, con $\alpha^x_B(f)=F(f)(x)$.
- **¿La inmersión $A\mapsto\operatorname{Hom}(-,A)$ es covariante o contravariante?**
  Respuesta: Covariante; $A\mapsto\operatorname{Hom}(A,-)$ es contravariante.
- **¿Por qué no basta que $\lvert\operatorname{Hom}(X,A)\rvert=\lvert\operatorname{Hom}(X,B)\rvert$ para todo $X$?**
  Respuesta: Porque las biyecciones tienen que ser naturales en $X$; en los gemelos los números coinciden y los objetos no son isomorfos.
- **¿Cuántas funciones genéricas totales y puras tiene el tipo `∀R. R → R → R`?**
  Respuesta: Dos, como los booleanos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Lovász sobre contar homomorfismos entre grafos finitos?
   Pista: busca «Lovász homomorphism counts isomorphism».
2. ¿Quién fue Nobuo Yoneda y en qué conversación con Mac Lane se hizo famoso el lema?
   Pista: busca «Yoneda Mac Lane Gare du Nord».
3. ¿Qué es la categoría de elementos de un funtor y cómo dice «representable» con ella?
   Pista: busca «category of elements initial object representable».
4. ¿Qué quiere decir que la inmersión de Yoneda es densa, y por qué todo prehaz es un colímite de representables?
   Pista: busca «density theorem presheaf colimit of representables».

## Para saber más

### Para saber más

- [Yoneda lemma en nLab](https://ncatlab.org/nlab/show/Yoneda+lemma) · el enunciado, las variantes enriquecidas y las consecuencias, en inglés
- [Yoneda lemma en Wikipedia](https://en.wikipedia.org/wiki/Yoneda_lemma) · la demostración y Cayley, en inglés
- [Representable functor](https://en.wikipedia.org/wiki/Representable_functor) · elementos universales y ejemplos, en inglés
- [Category Theory in Context](https://emilyriehl.github.io/files/context.pdf) · el libro de Emily Riehl, gratis; el capítulo 2 es Yoneda, en inglés
- [Basic Category Theory](https://arxiv.org/abs/1612.09375) · el libro de Tom Leinster; el capítulo 4 trata representables y Yoneda, en inglés
- [The Yoneda lemma](https://bartoszmilewski.com/2015/09/01/the-yoneda-lemma/) · el lema contado para programadores por Bartosz Milewski, en inglés
- [Church encoding](https://en.wikipedia.org/wiki/Church_encoding) · números, booleanos y pares como funciones, en inglés

---

# Adjunciones

*Convertir una función entre letras en un homomorfismo del grupo libre, pasar de una función de dos argumentos a una función que devuelve funciones, comparar la imagen de un subconjunto con la preimagen de otro: son la misma operación. Dos funtores en sentidos contrarios se corresponden flecha a flecha. Este capítulo define esa correspondencia de tres maneras, demuestra que son equivalentes y saca de ella qué funtores conservan límites.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) aparecieron funtores que van en sentidos contrarios: el que fabrica el grupo libre y el **olvidadizo** (*forgetful*), que olvida la estructura de grupo. No son inversos (olvidar un grupo libre no devuelve las letras), pero están atados: decir un homomorfismo que sale del grupo libre es lo mismo que decir una función que sale de las letras. Esa atadura se llama **adjunción** (*adjunction*) y la definió Daniel Kan en 1958. En todo el capítulo las categorías son localmente pequeñas ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)) y se usan las transformaciones naturales del [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html) y los elementos universales del [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html).

## Libre y olvidadizo: la flecha universal hacia el olvidadizo

> **Imagínalo así.** Una casa de cambio de enchufes vende un adaptador para cada maleta. La maleta trae sus aparatos, sueltos; el hotel tiene tomacorrientes con su norma. El adaptador libre es el que no impone nada propio: cualquier manera de enchufar los aparatos sueltos en el hotel se hace pasando por él, y de una sola manera.

El [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) demostró que, para todo grupo $G$ y toda función $f:X\to UG$, hay un único homomorfismo $\hat f:F(X)\to G$ con $U\hat f\circ\eta_X=f$, donde $\eta_X$ mete cada letra en el grupo libre. Esa frase no habla de palabras ni de grupos. Habla de una flecha desde un objeto hacia un funtor.

**Definición 8.1** (flecha universal). Sean $G:\mathcal D\to\mathcal C$ un funtor y $A$ un objeto de $\mathcal C$. Una **flecha universal** (*universal arrow*) de $A$ a $G$ es un par $(FA,\eta_A)$ con $FA$ en $\mathcal D$ y $\eta_A:A\to G(FA)$ tal que, para todo objeto $B$ de $\mathcal D$ y toda $f:A\to GB$, existe **una única** flecha $g:FA\to B$ con $Gg\circ\eta_A=f$.

Aquí $FA$ es solo el nombre de un objeto; que $F$ sea un funtor se demostrará. La definición dice dos cosas que ya conoces: que $(FA,\eta_A)$ es un objeto inicial de la categoría coma $(A\downarrow G)$ ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)), y que es un elemento universal del funtor $\operatorname{Hom}(A,G-)$, de $\mathcal D$ a $\mathbf{Set}$ ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)). Por eso es única salvo un único isomorfismo.

*Diagrama: **La flecha universal hacia el olvidadizo.** Arriba, en $\mathbf{Set}$: la unidad $\eta_X$ mete las letras en el grupo libre, $f$ las manda a los elementos de $G$ y $U\hat f$ cierra el triángulo. Abajo, en $\mathbf{Grp}$: el homomorfismo $\hat f$ existe y es único.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-1))

**Ejemplo 8.2** (otros libres)

| Se olvida | Libre sobre $A$ | $\eta_A(a)$ |
|---|---|---|
| grupo | grupo libre | la palabra $a$ |
| monoide | listas | $[a]$ |
| espacio vectorial | base $A$ | $\delta_a$ |
| topología | discreta | $a$ |

**Observación 8.3** (La galería). **Los grupos pequeños** $\mathbb Z/2,\mathbb Z/3,\mathbb Z/4,\mathbb Z/6,V_4,S_3$ entraron en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html). Con dos letras, $\operatorname{Hom}(F\{a,b\},S_3)$ tiene $\lvert S_3\rvert^2=36$ elementos: basta elegir, sin restricciones, adónde va cada letra.

> **Laboratorio interactivo: Libre y olvidadizo lado a lado: elige un conjunto y un grupo y mira la biyección entre funciones y homomorfismos**
>
> Elige las letras y el grupo, define $f$ letra por letra y escribe una palabra: la lectura calcula $\hat f$ de la palabra y recupera $f$ leyendo $\hat f$ en las letras. Arranca con $\{a,b\}$ y $S_3$, con 36 homomorfismos. Marca «imponer $a^2=1$» y mira qué funciones dejan de extenderse: eso es lo que significa que el grupo de la izquierda ya no sea libre.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-1

## La definición: Hom(F A, B) ≅ Hom(A, G B) natural en A y B

La flecha universal dice que $g\mapsto Gg\circ\eta_A$ es una biyección de $\operatorname{Hom}_{\mathcal D}(FA,B)$ sobre $\operatorname{Hom}_{\mathcal C}(A,GB)$. Si hay una para cada $A$, y todas encajan entre sí, se tiene la definición más usada.

**Definición 8.4** (adjunción). Una **adjunción** $F\dashv G$ son dos funtores $F:\mathcal C\to\mathcal D$ y $G:\mathcal D\to\mathcal C$ y, para cada $A$ de $\mathcal C$ y $B$ de $\mathcal D$, una biyección

$$
\begin{gathered}\varphi_{A,B}:\operatorname{Hom}_{\mathcal D}(FA,B)\\ \cong\operatorname{Hom}_{\mathcal C}(A,GB),\end{gathered}\tag{8.1}
$$

**natural en $A$ y en $B$**: para $a:A'\to A$, $b:B\to B'$ y $g:FA\to B$,

$$
\begin{aligned}&\varphi_{A',B'}(b\circ g\circ Fa)\\&\quad=Gb\circ\varphi_{A,B}(g)\circ a.\end{aligned}\tag{8.2}
$$

$F$ es el **adjunto izquierdo** (*left adjoint*) de $G$, y $G$ el **adjunto derecho** (*right adjoint*) de $F$. Las flechas $g$ y $\varphi(g)$ son **traspuestas** (*transposes*) una de otra; la inversa de $\varphi$ se escribe $\psi$.

El nombre viene de los operadores adjuntos, $\langle Tx,y\rangle=\langle x,T^*y\rangle$: aquí $\operatorname{Hom}$ hace de producto interno. Para no perderse con los lados: el **izquierdo** es el que aparece a la izquierda dentro del $\operatorname{Hom}$, $\operatorname{Hom}(FA,B)$, y lo que sale de $FA$ es fácil de describir. El derecho aparece en el segundo lugar, $\operatorname{Hom}(A,GB)$, y lo que llega a $GB$ es fácil de describir.

*Diagrama: **Qué quiere decir «natural».** La biyección $\varphi$ une las flechas de $\mathcal D$ con las de $\mathcal C$. Cambiar de objetos con $a:A'\to A$ y $b:B\to B'$ antes de trasponer o después de hacerlo da el mismo resultado: eso es la ecuación [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural).* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-2))

Las dos categorías pueden ser muy distintas. En el ejemplo del grupo libre, $\mathcal C=\mathbf{Set}$ y $\mathcal D=\mathbf{Grp}$; en el de currificar, más abajo, son la misma.

## Unidad, counidad y las identidades triangulares, y la equivalencia de las tres definiciones

Hay dos flechas que la biyección da gratis. Si en [(8.1)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-phi) se toma $B=FA$, la identidad de $FA$ tiene una traspuesta $\eta_A=\varphi(\operatorname{id}_{FA}):A\to GFA$, la **unidad** (*unit*). Si se toma $A=GB$, la identidad de $GB$ tiene una traspuesta $\varepsilon_B=\psi(\operatorname{id}_{GB}):FGB\to B$, la **counidad** (*counit*).

**Definición 8.5** (unidad, counidad e identidades triangulares). Dados $F:\mathcal C\to\mathcal D$ y $G:\mathcal D\to\mathcal C$, un par de transformaciones naturales $\eta:\operatorname{id}_{\mathcal C}\Rightarrow GF$ y $\varepsilon:FG\Rightarrow\operatorname{id}_{\mathcal D}$ cumple las **identidades triangulares** (*triangle identities*) si para todos $A$ y $B$

$$
\begin{gathered}\varepsilon_{FA}\circ F\eta_A=\operatorname{id}_{FA},\\ G\varepsilon_B\circ\eta_{GB}=\operatorname{id}_{GB}.\end{gathered}\tag{8.3}
$$

*Diagrama: **Los dos triángulos.** Primero, en $\mathcal D$: ir de $FA$ a $FGFA$ y volver deja todo como estaba. Segundo, en $\mathcal C$: lo mismo con $GB$. La unidad mete un envoltorio y la counidad lo quita.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-4))

Tenemos tres formas de describir la misma cosa. El teorema dice que no solo son equivalentes como afirmaciones de existencia: los datos de una determinan los de las otras.

**Teorema 8.6** (las tres definiciones de adjunción). Sea $G:\mathcal D\to\mathcal C$ un funtor. Se corresponden biyectivamente:

1. un funtor $F:\mathcal C\to\mathcal D$ con biyecciones $\varphi$ naturales en $A$ y $B$;
2. para cada objeto $A$ de $\mathcal C$, una flecha universal $(FA,\eta_A)$ de $A$ a $G$;
3. un funtor $F$ con $\eta:\operatorname{id}_{\mathcal C}\Rightarrow GF$ y $\varepsilon:FG\Rightarrow\operatorname{id}_{\mathcal D}$ naturales que cumplen las identidades triangulares.

(En 2, los objetos y las flechas $\eta_A$ son el dato; $F$ en flechas se deduce.)

*Diagrama: **El plan de la demostración.** De la biyección salen las flechas universales evaluando en la identidad; de las universales salen el funtor $F$ y la counidad; de la unidad y la counidad vuelve a salir la biyección.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-3))

**Demostración · [Teorema 8.6](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-equivalencia).** **(1) ⇒ (2).** Sea $\eta_A=\varphi(\operatorname{id}_{FA})$. Para $g:FA\to B$, la naturalidad [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural) con $a=\operatorname{id}_A$ y $b=g$ da

$$
\begin{aligned}\varphi(g)&=\varphi(g\circ\operatorname{id}_{FA})\\&=Gg\circ\varphi(\operatorname{id}_{FA})\\&=Gg\circ\eta_A.\end{aligned}\tag{8.4}
$$

Como $\varphi$ es biyección, para cada $f:A\to GB$ hay exactamente un $g$ con $Gg\circ\eta_A=f$: $(FA,\eta_A)$ es universal. Además $\eta$ es natural: para $a:A'\to A$, por [(8.4)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-clave), $GFa\circ\eta_{A'}=\varphi(Fa)$, y por [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural) con $g=\operatorname{id}_{FA}$, $\varphi(Fa)=\eta_A\circ a$.

**(2) ⇒ (3).** *El funtor.* Para $a:A'\to A$ se define $Fa:FA'\to FA$ como la única flecha con

$$
GFa\circ\eta_{A'}=\eta_A\circ a.\tag{8.5}
$$

La identidad de $FA$ cumple [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha) para $a=\operatorname{id}_A$, así que $F\operatorname{id}_A=\operatorname{id}_{FA}$. Y si $a':A''\to A'$, entonces

$$
\begin{aligned}&G(Fa\circ Fa')\circ\eta_{A''}\\&\quad=GFa\circ GFa'\circ\eta_{A''}\\&\quad=GFa\circ\eta_{A'}\circ a'\\&\quad=\eta_A\circ a\circ a';\end{aligned}
$$

por unicidad, $F(a\circ a')=Fa\circ Fa'$. La ecuación [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha) dice que $\eta$ es natural, y es la única forma de definir $F$ que lo consigue.

*La counidad.* $\varepsilon_B:FGB\to B$ es la única flecha con $G\varepsilon_B\circ\eta_{GB}=\operatorname{id}_{GB}$. Con esto ya vale el segundo triángulo.

*$\varepsilon$ es natural.* Sea $b:B\to B'$. Las flechas $b\circ\varepsilon_B$ y $\varepsilon_{B'}\circ FGb$ van de $FGB$ a $B'$. Basta ver que $G(-)\circ\eta_{GB}$ les da lo mismo. La primera da $Gb\circ G\varepsilon_B\circ\eta_{GB}=Gb$. La segunda, usando [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha) con $a=Gb$, da

$$
\begin{aligned}&G\varepsilon_{B'}\circ GFGb\circ\eta_{GB}\\&\quad=G\varepsilon_{B'}\circ\eta_{GB'}\circ Gb=Gb.\end{aligned}
$$

Por la universalidad, son iguales.

*Primer triángulo.* Se tiene

$$
\begin{aligned}&G(\varepsilon_{FA}\circ F\eta_A)\circ\eta_A\\&\quad=G\varepsilon_{FA}\circ GF\eta_A\circ\eta_A\\&\quad=G\varepsilon_{FA}\circ\eta_{GFA}\circ\eta_A=\eta_A,\end{aligned}
$$

por la naturalidad de $\eta$ en la flecha $\eta_A$ y luego el segundo triángulo con $B=FA$. Como también $G(\operatorname{id}_{FA})\circ\eta_A=\eta_A$, la unicidad da $\varepsilon_{FA}\circ F\eta_A=\operatorname{id}_{FA}$.

**(3) ⇒ (1).** Se definen $\varphi(g)=Gg\circ\eta_A$ y $\psi(f)=\varepsilon_B\circ Ff$. Son inversas:

$$
\begin{aligned}\psi(\varphi g)&=\varepsilon_B\circ FGg\circ F\eta_A\\&=g\circ\varepsilon_{FA}\circ F\eta_A\\&=g,\end{aligned}\tag{8.6}
$$

$$
\begin{aligned}\varphi(\psi f)&=G\varepsilon_B\circ GFf\circ\eta_A\\&=G\varepsilon_B\circ\eta_{GB}\circ f\\&=f.\end{aligned}\tag{8.7}
$$

En [(8.6)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-ida) se usó la naturalidad de $\varepsilon$ y el primer triángulo; en [(8.7)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-vuelta), la naturalidad de $\eta$ y el segundo. La naturalidad de $\varphi$: $\varphi(b\circ g\circ Fa)=Gb\circ Gg\circ GFa\circ\eta_{A'}=Gb\circ Gg\circ\eta_A\circ a=Gb\circ\varphi(g)\circ a$.

**Las vueltas devuelven los mismos datos.** De (1), el $F$ original cumple [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha) (ya visto), así que es el que construye (2); la $\varepsilon_B$ de (2) es $\psi(\operatorname{id}_{GB})$ por [(8.4)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-clave); y la $\varphi$ que sale de (3) es la original, otra vez por [(8.4)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-clave). De (3) a (1) y de vuelta: $\varphi(\operatorname{id}_{FA})=\eta_A$ y $\psi(\operatorname{id}_{GB})=\varepsilon_B\circ F\operatorname{id}=\varepsilon_B$. $\blacksquare$

∎

Todo tiene un dual ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)): $F\dashv G$ equivale a $G^{op}\dashv F^{op}$. Por tanto, también se describe una adjunción dando $F$ y, para cada $B$, una flecha universal **desde** $F$, que es $\varepsilon_B$.

**Observación 8.7** (equivalencia adjunta). Una **equivalencia adjunta** (*adjoint equivalence*) es una adjunción cuya unidad y cuya counidad son isomorfismos. Toda equivalencia $F$, con casi inverso $G$ ([cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)), se puede mejorar a una: se conserva uno de los dos isomorfismos y se cambia el otro hasta que valgan las identidades triangulares ([nLab](https://ncatlab.org/nlab/show/adjoint+equivalence)).

**Teorema 8.8** (el adjunto es único salvo un único isomorfismo). Si $(F,\eta)$ y $(F',\eta')$ son adjuntos izquierdos de $G$, hay un único isomorfismo natural $\theta:F\Rightarrow F'$ con $G\theta_A\circ\eta_A=\eta'_A$. Lo mismo vale para adjuntos derechos.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-unico).** $(FA,\eta_A)$ y $(F'A,\eta'_A)$ son universales de $A$ a $G$, así que hay un único isomorfismo $\theta_A:FA\to F'A$ con $G\theta_A\circ\eta_A=\eta'_A$ ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html), unicidad del representante). Para la naturalidad en $a:A'\to A$, se aplica $G(-)\circ\eta_{A'}$ a las dos flechas $FA'\to F'A$: $G(\theta_A\circ Fa)\circ\eta_{A'}=G\theta_A\circ\eta_A\circ a=\eta'_A\circ a$ y $G(F'a\circ\theta_{A'})\circ\eta_{A'}=GF'a\circ\eta'_{A'}=\eta'_A\circ a$. Son iguales, luego $\theta_A\circ Fa=F'a\circ\theta_{A'}$. El caso derecho es el dual. $\blacksquare$

∎

**Observación 8.9** (La galería). **$\operatorname{Div}(12)$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): los divisores de 12 con $a\to b$ si $a\mid b$. El producto es el mcd y el coproducto el mcm ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)). El laboratorio que sigue usa en él la pareja formada por $\operatorname{mcd}(-,4)$ y su adjunto derecho.

> **Laboratorio interactivo: Las identidades triangulares: sigue el camino F → FGF → F en un ejemplo y mira cómo se anula**
>
> Elige la adjunción, la identidad y un elemento, y avanza paso a paso. Con las listas, $F\eta$ encierra cada letra en su propia lista y $\varepsilon$ concatena. Cambia a «una unidad equivocada» y busca un elemento donde el camino largo no vuelva al punto de partida: una unidad natural no basta. En la segunda identidad de las listas, el monoide $M$ es $\mathbb Z/4$ con la suma.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-2

## Ejemplos: el producto y la exponencial, la abelianización, Stone-Čech, la imagen y la preimagen

### Currificar

**Observación 8.10** (La galería). **Los conjuntos pequeños** $A=\{1,2,3\}$ y $B=\{x,y\}$ entraron en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html). Con ellos $\lvert B^A\rvert=8$ y $\lvert A^B\rvert=9$.

Una función de dos variables es lo mismo que una función de una variable que devuelve funciones. **Currificar** (*currying*) es esa conversión, por Haskell Curry, aunque Schönfinkel la usó antes.

**Teorema 8.11** (el producto y la exponencial en Set). Sea $B$ un conjunto. El funtor $-\times B:\mathbf{Set}\to\mathbf{Set}$ es adjunto izquierdo de $(-)^B$:

$$
\begin{gathered}\operatorname{Hom}(A\times B,C)\\\cong\operatorname{Hom}(A,C^B),\\\varphi(g)(a)(b)=g(a,b).\end{gathered}\tag{8.8}
$$

La unidad es $\eta_A(a)=(b\mapsto(a,b))$ y la counidad es la **evaluación** (*evaluation*) $\operatorname{ev}(h,b)=h(b)$.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-curry).** $\psi(f)(a,b)=f(a)(b)$ deshace $\varphi$ y $\varphi$ deshace $\psi$, porque dos funciones son iguales si coinciden en todo argumento. Naturalidad: para $a:A'\to A$ y $c:C\to C'$, los dos lados de [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural) mandan $x\in A'$ a la función $b\mapsto c(g(a(x),b))$. Las fórmulas de $\eta$ y $\varepsilon$ son $\varphi(\operatorname{id}_{A\times B})$ y $\psi(\operatorname{id}_{C^B})$. $\blacksquare$

∎

Con $\lvert A\rvert=2$, $\lvert B\rvert=3$ y $\lvert C\rvert=2$, los dos lados tienen $64$ funciones: $2^{2\cdot3}=64=(2^3)^2$. Los exponenciales en otras categorías son el [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html).

*Diagrama: **Unidad y counidad de currificar.** La unidad convierte $a$ en la función que espera un $b$ y devuelve el par; la evaluación aplica una función a un argumento. Seguidas, sobre un par, devuelven el par: el primer triángulo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-5))

> **Laboratorio interactivo: Currificar: arrastra una función de dos variables y mira su versión de una variable que devuelve funciones**
>
> Arrastra la ficha $B$ de la izquierda de la flecha a la derecha (o usa el botón). La tabla de dos entradas se parte en una función $B\to C$ por cada $a$. Cambia casillas en cualquiera de las dos vistas. La lectura cuenta las funciones de cada lado: en el caso inicial, $64$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-3

### Práctica (en la terminal): `curry` y `uncurry`, inversas comprobadas

En la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `curry.py`, junto a `catfin.py`, y ejecútalo con `python curry.py`.

```
"""Currificar como adjunción y una conexión de Galois. Uso: python curry.py (junto a catfin.py)."""
import random
from itertools import product
from math import gcd

from catfin import divisores

azar = random.Random(2026)

def curry(g):
    return lambda a: lambda b: g(a, b)

def uncurry(h):
    return lambda a, b: h(a)(b)

# 1. Ida y vuelta sobre funciones de enteros
funciones = [lambda a, b: a + b, lambda a, b: a * b - 7, lambda a, b: a ** 2 % (abs(b) + 1)]
pares = [(azar.randrange(-50, 50), azar.randrange(-50, 50)) for _ in range(1000)]
print("uncurry(curry(g)) = g:", all(uncurry(curry(g))(a, b) == g(a, b) for g in funciones for a, b in pares))
h = lambda a: lambda b: 10 * a + b
print("curry(uncurry(h)) = h:", all(curry(uncurry(h))(a)(b) == h(a)(b) for a, b in pares))

# 2. La biyección completa sobre conjuntos finitos: una función es un diccionario
A, B, C = [1, 2], ["x", "y", "z"], [0, 1]

def todas(dom, cod):
    return [dict(zip(dom, v)) for v in product(cod, repeat=len(dom))]

izq = todas(list(product(A, B)), C)                      # A x B -> C
exponencial = [tuple(f.items()) for f in todas(B, C)]    # C^B, cada función congelada
der = todas(A, exponencial)                              # A -> C^B

def phi(g):
    return {a: tuple((b, g[a, b]) for b in B) for a in A}

imagenes = {tuple(sorted(phi(g).items())) for g in izq}
print(f"|Hom(A x B, C)| = {len(izq)}, |Hom(A, C^B)| = {len(der)}, imágenes distintas de phi: {len(imagenes)}")

# 3. Naturalidad en A: trasponer y precomponer dan lo mismo
a_ = {"p": 2, "q": 1, "r": 2}                            # a: A' -> A

def natural_en(g):
    pre = {(x, b): g[a_[x], b] for x in a_ for b in B}   # g ∘ (a x id)
    return {x: tuple((b, pre[x, b]) for b in B) for x in a_} == {x: phi(g)[a_[x]] for x in a_}

natural = all(natural_en(g) for g in izq)
print("naturalidad de phi en A:", natural)

# 4. Unidad, counidad y las identidades triangulares
def eta(a):
    return lambda b: (a, b)

def ev(par):
    f, b = par
    return f(b)

print("primer triángulo:", all(ev((eta(a), b)) == (a, b) for a in A for b in B))
segundo = all(ev(eta(dict(f).get)(b)) == dict(f)[b] for f in exponencial for b in B)
print("segundo triángulo:", segundo)

# 5. La conexión de Galois mcd(-, 4) en Div(12), con las categorías del capítulo 1
D = divisores(12)
f = {a: gcd(a, 4) for a in D.objetos}
g = {c: max(a for a in D.objetos if D.hom(f[a], c)) for c in D.objetos}
print("adjunción:", all(bool(D.hom(f[a], c)) == bool(D.hom(a, g[c])) for a in D.objetos for c in D.objetos))
cerrados = [a for a in D.objetos if g[f[a]] == a]
abiertos = [c for c in D.objetos if f[g[c]] == c]
print("cerrados:", cerrados, " abiertos:", abiertos)
print("f(cerrados):", [f[a] for a in cerrados])
```

2. La salida, en esta máquina:

```
uncurry(curry(g)) = g: True
curry(uncurry(h)) = h: True
|Hom(A x B, C)| = 64, |Hom(A, C^B)| = 64, imágenes distintas de phi: 64
naturalidad de phi en A: True
primer triángulo: True
segundo triángulo: True
adjunción: True
cerrados: [3, 6, 12]  abiertos: [1, 2, 4]
f(cerrados): [1, 2, 4]
```

3. Cambia `C` por `[0, 1, 2]` y predice antes de ejecutar cuántas funciones hay a cada lado.

**Qué observar:** `curry` y `uncurry` son la biyección $\varphi$ y su inversa $\psi$ de la adjunción entre $-\times B$ y las funciones desde $B$. En el caso finito se ve completa: 64 funciones a cada lado y 64 imágenes distintas. La última parte es una adjunción entre órdenes, la de la sección que sigue.

### La abelianización

Sea $i:\mathbf{Ab}\to\mathbf{Grp}$ la inclusión y $G^{ab}=G/[G,G]$ la **abelianización** (*abelianization*), con su proyección $\eta_G$ ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)).

**Proposición 8.12** (abelianizar es adjunto izquierdo de incluir). $(-)^{ab}\dashv i$, con unidad $\eta_G:G\to G^{ab}$.

**Demostración · [Proposición 8.12](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-ab).** Por el [Teorema 8.6](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-equivalencia) basta ver que $\eta_G$ es universal. Sea $A$ abeliano y $f:G\to A$. Como $f(xyx^{-1}y^{-1})=e$, $f$ se anula en $[G,G]$ y factoriza como $f=\bar f\circ\eta_G$; $\bar f$ es única porque $\eta_G$ es sobreyectiva. $\blacksquare$

∎

La counidad $\varepsilon_A:A^{ab}\to A$ es un isomorfismo, porque $[A,A]$ es trivial. Aquí, además, el adjunto derecho es la inclusión de una subcategoría plena. Una subcategoría plena cuya inclusión tiene adjunto izquierdo se llama **reflexiva** (*reflective*): cada objeto de la categoría grande tiene en ella una mejor aproximación. Con la galería: como $S_3^{ab}\cong\mathbb Z/2$, hay $\operatorname{Hom}(S_3,\mathbb Z/6)\cong\operatorname{Hom}(\mathbb Z/2,\mathbb Z/6)$, de $2$ elementos.

### Stone-Čech

**Teorema 8.13** (compactificación de Stone-Čech (Stone y Čech, 1937)). La inclusión de la categoría de los espacios compactos de Hausdorff en $\mathbf{Top}$ tiene un adjunto izquierdo $\beta$: hay $\eta_X:X\to\beta X$ continua tal que toda $f:X\to K$ continua, con $K$ compacto Hausdorff, es $\bar f\circ\eta_X$ para una única $\bar f:\beta X\to K$. [Wikipedia](https://en.wikipedia.org/wiki/Stone%E2%80%93%C4%8Cech_compactification) da la construcción, que usa [Tijonov](https://aaramirez.github.io/mate-topologia/08-compacidad.html).

La existencia se enuncia con referencia; lo que sí se calcula a mano es un caso. Sea $S=\{0,1\}$ el espacio de Sierpiński del [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html), con abiertos $\varnothing,\{1\},S$. Una $f:S\to K$ continua con $K$ de Hausdorff es constante: si $V$ es abierto y contiene a $f(0)$, entonces $f^{-1}(V)$ es un abierto que contiene a $0$, así que es $S$, y $f(1)\in V$. En un espacio de Hausdorff eso fuerza $f(1)=f(0)$. Luego $\beta S$ es un punto: la mejor aproximación compacta de Hausdorff de $S$ olvida que tenía dos puntos. En el otro extremo, $\beta\mathbb N$ es enorme, de cardinal $2^{2^{\aleph_0}}$.

### Imagen y preimagen

Sea $f:X\to Y$. Los subconjuntos, ordenados por inclusión, forman categorías $\mathcal P(X)$ y $\mathcal P(Y)$, y la preimagen $f^{-1}:\mathcal P(Y)\to\mathcal P(X)$ es monótona. Para $S\subseteq X$ y $T\subseteq Y$,

$$
\begin{gathered}f_*S\subseteq T\iff S\subseteq f^{-1}T,\\ f^{-1}T\subseteq S\iff T\subseteq\forall_fS,\end{gathered}\tag{8.9}
$$

donde $f_*S$ es la imagen y $\forall_fS=\{y\mid f^{-1}(y)\subseteq S\}$. Es decir, $f_*\dashv f^{-1}\dashv\forall_f$. La primera equivalencia es la definición de imagen. La segunda: si $f^{-1}T\subseteq S$ y $y\in T$, toda la fibra de $y$ está en $f^{-1}T$, luego en $S$; al revés, si $x\in f^{-1}T$ entonces $f(x)\in T\subseteq\forall_fS$ y por tanto $x\in S$. Lawvere vio aquí los cuantificadores: $f_*$ es «existe» y $\forall_f$ es «para todo».

*Diagrama: **Una función y sus tres funtores.** Con $S=\{1,3\}$: la imagen es $\{u,v\}$; su preimagen contiene a $S$ (la unidad) y es mayor; y el «para todo» de $S$ solo contiene a $w$, cuya fibra vacía cabe en cualquier conjunto.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-6))

### Los cuatro mundos

En cada mundo del curso vive una pareja de adjuntos, y también un producto que falla.

*Diagrama: **Las adjunciones del capítulo, mundo por mundo.** En $\mathbf{Set}$, currificar. En $\mathbf{Grp}$, libre y olvidadizo, pero el producto con un grupo no tiene adjunto derecho. En $\mathbf{Top}$, la topología discreta y la indiscreta. En $\mathbf{Tip}$, las listas y `curry`.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-7))

**Proposición 8.14** (en Grp no se puede currificar). Si $H$ es un grupo no trivial, $-\times H:\mathbf{Grp}\to\mathbf{Grp}$ no tiene adjunto derecho.

**Demostración · [Proposición 8.14](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-grp).** Un adjunto izquierdo conserva los **colímites** (*colimits*), como demuestra más abajo el [Teorema 8.19](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-limites); en particular conserva el objeto inicial. El inicial de $\mathbf{Grp}$ es el grupo trivial $1$, pero $1\times H\cong H\ne1$. $\blacksquare$

∎

En $\mathbf{Top}$, $-\times Y$ tiene adjunto derecho para algunos espacios (por ejemplo, localmente compactos de Hausdorff, con la topología compacto-abierta) y no en general: $\mathbf{Top}$ no es cartesiana cerrada. En $\mathbf{Tip}$, `curry` y `uncurry` son totales y puras, así que $(-,b)\dashv(b\to-)$.

## Conexiones de Galois: adjunciones entre órdenes, y la correspondencia de Galois (en Álgebra abstracta)

Entre órdenes, cada $\operatorname{Hom}$ tiene a lo más un elemento. La naturalidad es automática y la adjunción es una sola equivalencia.

**Definición 8.15** (conexión de Galois). Sean $P$ y $Q$ órdenes parciales ([órdenes](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)) y $f:P\to Q$, $g:Q\to P$ monótonas. Forman una **conexión de Galois** (*Galois connection*) $f\dashv g$ si

$$
f(p)\le q\iff p\le g(q).\tag{8.10}
$$

**Teorema 8.16** (toda conexión de Galois da clausuras). Si $f\dashv g$, entonces:

1. $p\le gfp$ (unidad) y $fgq\le q$ (counidad);
2. $fgfp=fp$ y $gfgq=gq$ (identidades triangulares);
3. $c=g\circ f$ es un **operador de clausura** (*closure operator*): es monótona, $p\le cp$ y $ccp=cp$; y $f\circ g$ es un operador de interior;
4. $g$ y $f$ son inversas entre los **cerrados** $\{p\mid cp=p\}$ y los **abiertos** $\{q\mid fgq=q\}$.

**Demostración · [Teorema 8.16](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-clausura)**

1. Aplica [(8.10)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-galois) a $fp\le fp$ y a $gq\le gq$. 2. De $p\le gfp$ y $f$ monótona, $fp\le fgfp$; de la counidad en $q=fp$, $fgfp\le fp$. Por antisimetría son iguales, y lo mismo con $g$. 3. Es monótona por ser composición, $p\le cp$ es la unidad, y $ccp=g(fgfp)=gfp=cp$ por 2. Los de $f\circ g$ son duales. 4. Si $cp=p$ entonces $fg(fp)=fp$, así que $fp$ es abierto y $g(fp)=p$. Si $fgq=q$ entonces $gq$ es cerrado y $f(gq)=q$. $\blacksquare$

∎

**Ejemplo 8.17** (currificar en Div(12)). Sea $f(a)=\operatorname{mcd}(a,4)$. Su adjunto derecho $g(c)$ es el mayor $a$ con $\operatorname{mcd}(a,4)\mid c$: la «exponencial» $4\Rightarrow c$. Se calcula $g(1)=3$, $g(2)=6$, $g(3)=3$, $g(4)=12$, $g(6)=6$, $g(12)=12$. Los cerrados son $\{3,6,12\}$, los abiertos $\{1,2,4\}$, y se emparejan $3\leftrightarrow1$, $6\leftrightarrow2$, $12\leftrightarrow4$. La clausura de $1$ es $3$.

*Diagrama: **La conexión en los diagramas de Hasse.** A la izquierda, en color, los cerrados; a la derecha, los abiertos. La conexión es una biyección entre ellos, aunque $f$ y $g$ no sean inversas en todo $\operatorname{Div}(12)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-8))

### Conexiones que invierten el orden

Muchas conexiones famosas invierten el orden: son adjunciones entre $P$ y $Q^{op}$. Todas nacen de una relación.

**Teorema 8.18** (una relación da una conexión). Sea $R\subseteq X\times Y$. Para $Z\subseteq X$ sea $I(Z)=\{y\mid\forall z\in Z,\ z\mathrel Ry\}$, y para $S\subseteq Y$ sea $V(S)=\{x\mid\forall s\in S,\ x\mathrel Rs\}$. Entonces

$$
\begin{gathered}S\subseteq I(Z)\\\iff Z\subseteq V(S).\end{gathered}\tag{8.11}
$$

**Demostración · [Teorema 8.18](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-relacion).** Los dos lados dicen lo mismo: «para todo $z\in Z$ y todo $s\in S$, $z\mathrel Rs$». $\blacksquare$

∎

Con $z\mathrel Rp$ = «el polinomio $p$ se anula en el punto $z$», $V(S)$ son los ceros comunes e $I(Z)$ los polinomios que se anulan en $Z$: el diccionario entre [variedades y polinomios](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html). La **correspondencia de Galois** ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html)) sale igual, con $R$ = «el automorfismo $\sigma$ deja fijo el elemento $x$»: subgrupos y cuerpos intermedios. El teorema fundamental dice que, en una extensión de Galois finita, **todos** los subgrupos y todos los cuerpos intermedios son cerrados, de modo que la conexión es una biyección. En $\mathbb Q(\sqrt2,\sqrt3)$ sobre $\mathbb Q$ son $5$ y $5$.

> **Laboratorio interactivo: Una conexión de Galois: entre subconjuntos de un plano y polinomios que se anulan, mira cómo Z se cierra en V(I(Z))**
>
> Toca puntos para formar $Z$ y elige polinomios para $S$. La lectura muestra los dos lados de la equivalencia, $I(Z)$ y la clausura $V(I(Z))$, que se marca con anillos. El universo es finito (25 puntos y 11 polinomios), así que la clausura es la de ese catálogo, no la de Zariski. Con dos puntos de la diagonal, la clausura es la diagonal entera.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-4

## Los adjuntos derechos conservan límites, con demostración

Los límites y colímites son los del [cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html). Un adjunto derecho no puede romperlos.

**Teorema 8.19** (los adjuntos derechos conservan límites). Sea $F\dashv G$ y $D:\mathcal J\to\mathcal D$ un diagrama con límite $(L,\pi_j)$. Entonces $(GL,G\pi_j)$ es límite de $G\circ D$. Dualmente, **los adjuntos izquierdos conservan colímites**.

*Diagrama: **Trasponer un cono.** Un cono sobre $G\circ D$ en $\mathcal C$ se convierte, traspuesto, en un cono sobre $D$ en $\mathcal D$; el límite da una sola flecha, que se traspone de vuelta.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-9))

**Demostración · [Teorema 8.19](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-limites).** Como $G$ es funtor, $(GL,G\pi_j)$ es un cono sobre $G\circ D$. Sea $(N,\nu_j)$ otro cono, con $\nu_j:N\to GDj$. Las traspuestas $\psi(\nu_j):FN\to Dj$ forman un cono sobre $D$: para $u:j\to k$, la naturalidad en $B$ da $Du\circ\psi(\nu_j)=\psi(GDu\circ\nu_j)=\psi(\nu_k)$. Entonces hay una única $h:FN\to L$ con $\pi_j\circ h=\psi(\nu_j)$. Sea $k=\varphi(h):N\to GL$. Por [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural), $G\pi_j\circ k=\varphi(\pi_j\circ h)=\varphi(\psi\nu_j)=\nu_j$. Unicidad: si $G\pi_j\circ k'=\nu_j$, entonces $\pi_j\circ\psi(k')=\psi(G\pi_j\circ k')=\psi(\nu_j)$, así que $\psi(k')=h$ y $k'=\varphi(h)=k$. La afirmación sobre colímites es este teorema en las opuestas. $\blacksquare$

∎

La regla (en inglés se abrevia RAPL, *right adjoints preserve limits*): **derecho, límites; izquierdo, colímites**. Lo que se obtiene:

- $U:\mathbf{Grp}\to\mathbf{Set}$ es derecho: el conjunto de un producto de grupos es el producto de los conjuntos, y lo mismo con ecualizadores y **productos fibrados** (*pullbacks*). No conserva coproductos: el de $\mathbb Z/2$ y $\mathbb Z/3$ es un grupo infinito ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)).
- El libre $F$ es izquierdo: $F(X\sqcup Y)\cong F(X)*F(Y)$. No conserva productos: $F(1\times1)=\mathbb Z$, pero $F(1)\times F(1)=\mathbb Z^2$.
- $(-)^B$ es derecho: $(C\times D)^B\cong C^B\times D^B$. $-\times B$ es izquierdo: $(A\sqcup A')\times B\cong A\times B\sqcup A'\times B$, la distributividad.
- $f^{-1}$ tiene adjuntos a los dos lados: conserva uniones e intersecciones. $f_*$ conserva uniones, no intersecciones.

Un adjunto derecho conserva además los monomorfismos, porque $m$ es mono exactamente cuando el cuadrado de dos identidades y dos $m$ es un producto fibrado. La abelianización, que es izquierda, no: manda el mono $\mathbb Z/3\hookrightarrow S_3$ a la flecha trivial $\mathbb Z/3\to\mathbb Z/2$. Ojo con el sentido del contraejemplo: un adjunto izquierdo **puede** conservar algunos límites ($-\times B$ conserva los fibrados); lo que no está garantizado es que los conserve.

> **Laboratorio interactivo: Adjunto derecho conserva límites: aplica un adjunto derecho a un producto fibrado y mira que sigue siéndolo; prueba con un adjunto izquierdo y mira que falla**
>
> Parte del producto fibrado del [cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html): $f$ es la paridad y $g(a)=0$, $g(b)=g(c)=1$, con 6 pares. Elige el funtor: la lectura calcula $GP$, aparte el límite $Q$ de las imágenes, y la comparación $\kappa:GP\to Q$. Compara $(-)^2$ con el espacio vectorial libre, y luego cambia a «producto» y prueba $-\times2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-5

Con el espacio libre sobre $\mathbb F_2$ (el cuerpo de dos elementos), $\lvert FP\rvert=64$ y $\lvert Q\rvert=32$: la combinación $\delta_{1b}+\delta_{1c}+\delta_{3b}+\delta_{3c}$ no es cero y tiene proyecciones cero.

## El teorema del funtor adjunto, enunciado y un uso

Si un funtor tiene adjunto izquierdo, conserva límites. ¿Vale la vuelta? Casi: falta una condición de tamaño.

**Teorema 8.20** (teorema general del funtor adjunto (Freyd)). Sean $\mathcal D$ localmente pequeña y **completa** (tiene todos los límites pequeños), $\mathcal C$ localmente pequeña y $G:\mathcal D\to\mathcal C$. Entonces $G$ tiene adjunto izquierdo si y solo si conserva los límites pequeños y cumple la **condición del conjunto solución** (*solution set condition*): para cada $A$ hay un **conjunto** de flechas $f_i:A\to GB_i$ tal que toda $f:A\to GB$ es $Gh\circ f_i$ para algún $i$ y alguna $h:B_i\to B$.

La necesidad es inmediata: el conjunto de una sola flecha, $\{\eta_A\}$, sirve, y la conservación es el [Teorema 8.19](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-limites). La suficiencia se enuncia con referencia ([nLab](https://ncatlab.org/nlab/show/adjoint+functor+theorem)): se construye $FA$ como un límite de los $B_i$. La condición no sobra. El olvidadizo de las **álgebras de Boole completas** (*complete Boolean algebras*), con los homomorfismos que conservan supremos e ínfimos arbitrarios, a $\mathbf{Set}$ conserva límites y no tiene adjunto izquierdo: no hay álgebra de Boole completa libre sobre una cantidad numerable de generadores (teorema de Gaifman y Hales; [nLab](https://ncatlab.org/nlab/show/complete+Boolean+algebra)).

En órdenes completos no hace falta la condición, y la demostración cabe en dos líneas.

**Proposición 8.21** (el caso de los órdenes). Si $P$ es un **retículo completo** (*complete lattice*) y $g:P\to Q$ conserva todos los ínfimos, entonces $g$ tiene adjunto izquierdo $f(q)=\bigwedge\{p\mid q\le gp\}$.

**Demostración · [Proposición 8.21](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-freyd-orden).** Como $g$ conserva ínfimos, $g(fq)=\bigwedge\{gp\mid q\le gp\}\ge q$. Si $fq\le p$, entonces $q\le gfq\le gp$. Si $q\le gp$, entonces $p$ está en el conjunto y $fq\le p$. $\blacksquare$

∎

**Un uso: el grupo libre sin escribir palabras.** Para $U:\mathbf{Grp}\to\mathbf{Set}$: $\mathbf{Grp}$ es completa y $U$ conserva límites. Toda $f:X\to UG$ pasa por el subgrupo generado por $f(X)$, cuyo cardinal es a lo más $\max(\aleph_0,\lvert X\rvert)$. Salvo isomorfismo hay un conjunto de grupos de ese tamaño, y de funciones desde $X$ hacia ellos: es un conjunto solución. Luego el grupo libre existe. La demostración no dice cómo es; las palabras reducidas del [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) sí.

*Diagrama: **Cómo reconocer una adjunción.** Si $G$ no conserva límites, no hay nada que buscar. Si los conserva, se intenta construir la flecha universal; si no se sabe, se miran las hipótesis del teorema de Freyd. Sin conjunto solución no hay adjunto; con $\mathcal D$ no completa, el teorema no decide.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-10))

> **En la práctica.** **Adjunciones en herramientas.** Haskell trae `curry` y `uncurry` en el Prelude, y el paquete [`adjunctions`](https://hackage.haskell.org/package/adjunctions/docs/Data-Functor-Adjunction.html) declara la clase `Adjunction` con `unit`, `counit`, `leftAdjunct` y `rightAdjunct`: dos de las tres definiciones de este capítulo, la biyección y el par de unidad y counidad. En Python, [`functools.partial`](https://docs.python.org/3/library/functools.html) fija un argumento, el primer paso de currificar. En Lean, [mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Adjunction/Basic.html) define `CategoryTheory.Adjunction`, con los constructores `mkOfHomEquiv` y `mkOfUnitCounit`, y demuestra [`rightAdjoint_preservesLimits`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Adjunction/Limits.html). Cada adjunción produce además una mónada $GF$, el tema del [cap. 10](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html).

## Ejercicios

**Ejercicio 8.1** ★☆☆. En $\operatorname{Div}(12)$, para $f(a)=\operatorname{mcd}(a,6)$ calcula su adjunto derecho $g$ en $c=1,2,3,6$ y los cerrados de $g\circ f$.

**Pista.** $g(c)$ es el mayor $a$ con $\operatorname{mcd}(a,6)\mid c$.

**Solución.** $\operatorname{mcd}(a,6)$ vale $1,2,3,2,6,6$ para $a=1,2,3,4,6,12$. Entonces $g(1)=1$, $g(2)=4$, $g(3)=3$, $g(6)=12$. Como $f(\operatorname{Div}(12))=\{1,2,3,6\}$, los cerrados son los valores de $g$ en esa imagen: $\{1,3,4,12\}$.

**Ejercicio 8.2** ★☆☆. ¿Cuántos homomorfismos hay de $F\{a,b\}$ en $V_4$? ¿Y de $S_3$ en $\mathbb Z/4$?

**Pista.** Libre: cualquier función. Para $S_3$, pasa por la abelianización.

**Solución.** $4^2=16$. Y $\operatorname{Hom}(S_3,\mathbb Z/4)\cong\operatorname{Hom}(\mathbb Z/2,\mathbb Z/4)$: los elementos de orden 1 o 2 de $\mathbb Z/4$ son $0$ y $2$, así que hay $2$.

**Ejercicio 8.3** ★★☆. Sea $U:\mathbf{Top}\to\mathbf{Set}$, $D$ la topología discreta e $I$ la indiscreta. Demuestra $D\dashv U\dashv I$. ¿Qué conserva $U$?

**Pista.** ¿Qué funciones son continuas desde un discreto o hacia un indiscreto?

**Solución.** Toda función desde $DX$ es continua, así que $\operatorname{Hom}(DX,Y)=\operatorname{Hom}(X,UY)$. Toda función hacia $IX$ es continua, así que $\operatorname{Hom}(UY,X)=\operatorname{Hom}(Y,IX)$. La naturalidad es inmediata porque las biyecciones no cambian las funciones. Por el [Teorema 8.19](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-limites), $U$ conserva límites (por ser adjunto derecho de $D$) y colímites (por ser izquierdo de $I$).

**Ejercicio 8.4** ★★☆. Si $F\dashv G$ (entre $\mathcal C$ y $\mathcal D$) y $H\dashv K$ (entre $\mathcal D$ y $\mathcal E$), demuestra $HF\dashv GK$ y escribe la unidad.

**Pista.** Compón las dos biyecciones.

**Solución.** $\operatorname{Hom}_{\mathcal E}(HFA,E)\cong\operatorname{Hom}_{\mathcal D}(FA,KE)\cong\operatorname{Hom}_{\mathcal C}(A,GKE)$, cada una natural, así que la composición lo es. La unidad es la traspuesta de $\operatorname{id}_{HFA}$: $G\eta'_{FA}\circ\eta_A$, con $\eta'$ la de $H\dashv K$.

**Ejercicio 8.5** ★★☆. Da un ejemplo en que $f_*(S\cap T)\ne f_*S\cap f_*T$, y demuestra que $f^{-1}$ conserva uniones e intersecciones sin mirar elementos.

**Pista.** Dos puntos con la misma imagen. Para lo segundo, usa [(8.9)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-imagen).

**Solución.** Con $f:\{1,2\}\to\{u\}$, $S=\{1\}$, $T=\{2\}$: $f_*(S\cap T)=\varnothing$ y $f_*S\cap f_*T=\{u\}$. La preimagen es adjunto derecho de $f_*$, así que conserva ínfimos (intersecciones), y adjunto izquierdo de $\forall_f$, así que conserva supremos (uniones).

**Ejercicio 8.6** ★★☆. Demuestra que $U:\mathbf{Grp}\to\mathbf{Set}$ no tiene adjunto derecho.

**Pista.** ¿Qué colímite no conserva $U$?

**Solución.** El objeto inicial de $\mathbf{Grp}$ es $1$, con un elemento, pero el de $\mathbf{Set}$ es $\varnothing$. Un adjunto izquierdo conserva el inicial, así que $U$ no es adjunto izquierdo.

**Ejercicio 8.7** ★★★. Sea $F\dashv G$. Demuestra que $F$ es fiel y pleno si y solo si cada $\eta_A$ es un isomorfismo.

**Pista.** Compón $a\mapsto Fa$ con $\varphi$.

**Solución.** Por [(8.4)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-clave) y [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha), $\varphi(Fa)=GFa\circ\eta_{A'}=\eta_A\circ a$. Como $\varphi$ es biyección, $F$ es fiel en $\operatorname{Hom}(A',A)$ si y solo si $a\mapsto\eta_A\circ a$ es inyectiva, y pleno si y solo si es sobreyectiva. La fidelidad para todo $A'$ dice que $\eta_A$ es mono. La plenitud con $A'=GFA$ da $s$ con $\eta_A\circ s=\operatorname{id}$: $\eta_A$ se parte. Un mono con sección es iso ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)). Al revés, si $\eta_A$ es iso, componer con ella es biyección.

**Ejercicio 8.8** ★★★. Demuestra que el olvidadizo de los grupos finitos, $U:\mathbf{FinGrp}\to\mathbf{Set}$, no tiene adjunto izquierdo.

**Pista.** Supón que $F1$ existe y es finito de orden $n$. Manda el generador a $1\in\mathbb Z/(n+1)$.

**Solución.** La función $1\to\mathbb Z/(n+1)$ que elige $1$ se extendería a $h:F1\to\mathbb Z/(n+1)$ con $h(\eta(\ast))=1$. La imagen de $h$ contiene a $1$, así que es todo $\mathbb Z/(n+1)$, de orden $n+1$. Pero la imagen de un grupo de orden $n$ tiene a lo más $n$ elementos. Contradicción. $\mathbf{FinGrp}$ no es completa (no tiene productos infinitos), y el grupo libre se sale de ella.

## Con la IA

### Prompt para la IA: Ponme a prueba con adjunciones

```
Dame un funtor conocido, uno por vez. Yo diré si creo que tiene adjunto izquierdo, derecho, ambos o ninguno, y con qué límite o colímite lo pruebo cuando digo que no. Corrige mi respuesta y pide que escriba la unidad cuando diga que sí; no me des la solución antes.
```

### Prompt para la IA: Revisa mis identidades triangulares

```
Te voy a escribir una adjunción con su unidad y su counidad. Comprueba los dominios y codominios de cada componente, la naturalidad de las dos y las dos identidades triangulares. Señala el primer error sin corregirlo por mí.
```

## La idea clave

Una adjunción es una traducción exacta entre flechas, $\operatorname{Hom}(FA,B)\cong\operatorname{Hom}(A,GB)$. Se puede dar como biyección, como una flecha universal por objeto o como unidad y counidad con dos triángulos, y las tres son lo mismo. De ahí que el adjunto sea único y que el derecho conserve límites y el izquierdo colímites. **Las adjunciones están en todas partes: cada construcción «libre» es un adjunto izquierdo de un olvido.**

## Pruébate

### Pruébate

- **¿Cuál es el adjunto izquierdo y cuál el derecho en $\operatorname{Hom}(FA,B)\cong\operatorname{Hom}(A,GB)$?**
  Respuesta: $F$ es el izquierdo y $G$ el derecho.
- **¿Qué es la unidad en términos de la biyección?**
  Respuesta: $\eta_A=\varphi(\operatorname{id}_{FA}):A\to GFA$.
- **¿Cuál es la fórmula de $\varphi$ a partir de la unidad?**
  Respuesta: $\varphi(g)=Gg\circ\eta_A$.
- **¿Qué conserva un adjunto derecho?**
  Respuesta: Los límites; el izquierdo, los colímites.
- **¿Por qué $-\times H$ no tiene adjunto derecho en $\mathbf{Grp}$ si $H\ne1$?**
  Respuesta: No manda el inicial al inicial: $1\times H\cong H$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los adjuntos de los funtores diagonales y cómo dan productos, coproductos y límites como adjunciones?
   Pista: busca «limits as adjoints diagonal functor».
2. ¿Qué dice el teorema especial del funtor adjunto y qué pide en vez del conjunto solución?
   Pista: busca «special adjoint functor theorem cogenerator».
3. ¿Qué es una adjunción relativa y en qué se diferencia de una corriente?
   Pista: busca «relative adjunction».
4. ¿Qué es la condición de Beck-Chevalley y qué dice sobre cuantificar y después sustituir?
   Pista: busca «Beck-Chevalley condition».

## Para saber más

### Para saber más

- [Adjoint functors en Wikipedia](https://en.wikipedia.org/wiki/Adjoint_functors) · las definiciones equivalentes y muchos ejemplos, en inglés
- [Adjoint functor en nLab](https://ncatlab.org/nlab/show/adjoint+functor) · la teoría general, en inglés
- [Galois connection](https://en.wikipedia.org/wiki/Galois_connection) · las conexiones entre órdenes y sus usos, en inglés
- [Category Theory in Context](https://emilyriehl.github.io/files/context.pdf) · el libro de Emily Riehl, gratis; el capítulo 4 es adjunciones, en inglés
- [Basic Category Theory](https://arxiv.org/abs/1612.09375) · el libro de Tom Leinster; los capítulos 2 y 6 tratan adjunciones y límites, en inglés

---

# Categorías cartesianas cerradas y topos

*En conjuntos, las funciones de A a B forman a su vez un conjunto. Este capítulo convierte esa frase en una propiedad universal (el exponencial) y sigue sus consecuencias: las categorías que la tienen hablan el cálculo lambda tipado, sus versiones delgadas y con sumas son las álgebras de la lógica intuicionista y, si además tienen un objeto de valores de verdad, son topos, universos donde se puede hacer matemática y donde «p o no p» no siempre vale.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una función de dos variables $g(c,a)$ se puede leer como una máquina que, al recibir $c$, devuelve **otra función**, la que espera $a$. Los programadores lo llaman currificar; en [adjunciones](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html) es una correspondencia entre flechas. Este capítulo la toma como definición de «la categoría tiene sus propias funciones como objetos». El capítulo se apoya en cuatro ejemplos concretos: los conjuntos, los abiertos de un espacio de tres puntos, los grafos y los conjuntos que cambian en etapas. Se usan productos ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)), límites ([cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)), Yoneda ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)) y adjunciones ([cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)).

## Objetos exponenciales y la evaluación

> **Imagínalo así.** Una fábrica de sellos recibe un encargo de dos datos: el diseño y el papel. En vez de imprimir de una vez, puede fabricar primero un sello con el diseño y guardarlo en el almacén; después, cualquiera estampa el sello sobre el papel. El almacén de sellos es el exponencial y el acto de estampar es la evaluación.

Empieza en $\mathbf{Set}$. Para conjuntos $A$ y $B$, las funciones $A\to B$ forman un conjunto $B^A$, y hay una función que las usa: la **evaluación** (*evaluation*) $\operatorname{ev}:B^A\times A\to B$, $\operatorname{ev}(f,a)=f(a)$. Lo que hace especial a $B^A$ no es que sus elementos sean funciones, sino esto: toda función $g:C\times A\to B$ se escribe de una sola manera como $g(c,a)=\operatorname{ev}(\lambda g(c),a)$, con $\lambda g:C\to B^A$.

**Observación 9.1** (La galería). **Los conjuntos pequeños** (entran en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)) son $A=\{1,2,3\}$ y $B=\{x,y\}$: $\lvert B^A\rvert=8$ y $\lvert A^B\rvert=9$.

> **Laboratorio interactivo: La evaluación: elige conjuntos A y B, arma el exponencial Bᴬ y mira la flecha de evaluación por casos**
>
> Cada botón es una función del exponencial, escrita por sus valores. Elige una función y un punto, y la tabla de ev marca la casilla. Abajo defines a tu gusto una función $g$ de dos variables, con $C=\{★,◇\}$, y el laboratorio te dice qué función del exponencial es $\lambda g(★)$ y cuál $\lambda g(◇)$.
>
> Elige una función del exponencial y un punto: la evaluación ev devuelve el valor.
>
> Ahora al revés: define g(c, a) con C = {★, ◇}. La tabla de abajo da la única λg : C → exponencial.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-1

Ahora la definición con flechas. Fija una categoría $\mathcal C$ con **productos finitos** (*finite products*: un objeto terminal $1$ y productos binarios). Para flechas $f:X\to Y$ y $g:X'\to Y'$ escribe $f\times g=\langle f\circ\pi_1,g\circ\pi_2\rangle:X\times X'\to Y\times Y'$.

**Definición 9.2** (objeto exponencial). Un **exponencial** (*exponential object*) de $B$ con $A$ es un objeto $B^A$ con una flecha $\operatorname{ev}:B^A\times A\to B$, la **evaluación**, tal que para todo objeto $C$ y toda flecha $g:C\times A\to B$ hay **una única** flecha $\lambda g:C\to B^A$ (la **transpuesta** o currificada, *curry*) con

$$
\operatorname{ev}\circ(\lambda g\times\operatorname{id}_A)=g.\tag{9.1}
$$

*Diagrama: **La propiedad universal del exponencial.** Para cada $g:C\times A\to B$ existe una sola $\lambda g:C\to B^A$ (con guiones) que hace conmutar el triángulo formado por $g$, $\lambda g\times\operatorname{id}_A$ y $\operatorname{ev}$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-1))

**Proposición 9.3** (el exponencial es único salvo único isomorfismo). Si $(E,\operatorname{ev})$ y $(E',\operatorname{ev}')$ son exponenciales de $B$ con $A$, hay un único isomorfismo $\varphi:E\to E'$ con $\operatorname{ev}'\circ(\varphi\times\operatorname{id}_A)=\operatorname{ev}$.

**Demostración · [Proposición 9.3](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-unico).** La universalidad de $E'$ da la única $\varphi$ con esa ecuación, y la de $E$, la única $\psi:E'\to E$ con $\operatorname{ev}\circ(\psi\times\operatorname{id})=\operatorname{ev}'$. Entonces $\operatorname{ev}\circ((\psi\circ\varphi)\times\operatorname{id})=\operatorname{ev}\circ(\psi\times\operatorname{id})\circ(\varphi\times\operatorname{id})=\operatorname{ev}'\circ(\varphi\times\operatorname{id})=\operatorname{ev}$. Como $\operatorname{id}_E$ también lo cumple, la unicidad da $\psi\circ\varphi=\operatorname{id}_E$. Igual, $\varphi\circ\psi=\operatorname{id}_{E'}$. $\blacksquare$

∎

**Teorema 9.4** (el exponencial es adjunto del producto). Si $B^A$ existe, $g\mapsto\lambda g$ es una biyección

$$
\begin{gathered}\operatorname{Hom}(C\times A,B)\\ \cong\operatorname{Hom}(C,B^A),\end{gathered}\tag{9.2}
$$

natural en $C$ y, entre los $B$ que tienen exponencial con $A$, en $B$. Si $B^A$ existe para todo $B$, entonces $(-)^A$ es un funtor y $(-\times A)\dashv(-)^A$, con la evaluación como counidad.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-adjunta).** La inversa de $g\mapsto\lambda g$ es $h\mapsto\operatorname{ev}\circ(h\times\operatorname{id}_A)$: una vuelta es [(9.1)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-ev) y la otra es la unicidad, porque $h$ es la única flecha que cumple [(9.1)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-ev) para $g=\operatorname{ev}\circ(h\times\operatorname{id})$.

**Natural en $C$.** Sea $u:C'\to C$. Como $(\lambda g\circ u)\times\operatorname{id}=(\lambda g\times\operatorname{id})\circ(u\times\operatorname{id})$, al aplicar $\operatorname{ev}$ sale $g\circ(u\times\operatorname{id})$. Por unicidad, $\lambda(g\circ(u\times\operatorname{id}))=\lambda g\circ u$.

**Natural en $B$.** Para $b:B\to B'$, si también existe $B'^A$, define $b^A=\lambda(b\circ\operatorname{ev}):B^A\to B'^A$. Entonces $\operatorname{ev}'\circ((b^A\circ\lambda g)\times\operatorname{id})=\operatorname{ev}'\circ(b^A\times\operatorname{id})\circ(\lambda g\times\operatorname{id})=b\circ\operatorname{ev}\circ(\lambda g\times\operatorname{id})=b\circ g$, así que $\lambda(b\circ g)=b^A\circ\lambda g$. Con $g=b'\circ\operatorname{ev}$ esto da $(b\circ b')^A=b^A\circ b'^A$, y con $b=\operatorname{id}$, $\lambda(\operatorname{ev})=\operatorname{id}$: $(-)^A$ es funtor. La biyección natural es la definición de adjunción ([cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)), y la flecha que corresponde a $\operatorname{id}_{B^A}$ es $\operatorname{ev}$. $\blacksquare$

∎

Poniendo $C=1$ y usando $1\times A\cong A$ salen $\operatorname{Hom}(1,B^A)\cong\operatorname{Hom}(A,B)$: los **puntos** del exponencial son las flechas $A\to B$. Una flecha se ha vuelto un elemento de un objeto.

*Diagrama: **Los cuatro mundos del exponencial.** En $\mathbf{Set}$ y en $\mathbf{Tip}$ existe siempre; en $\mathbf{Top}$ solo para algunos $A$; en $\mathbf{Grp}$ prácticamente nunca. Las pruebas están en la sección siguiente.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-2))

| Mundo | ¿Qué es $B^A$? |
|---|---|
| $\mathbf{Set}$ | el conjunto de funciones $A\to B$; $\operatorname{ev}(f,a)=f(a)$ |
| $\mathbf{Grp}$ | no existe salvo en casos triviales (ver abajo) |
| $\mathbf{Top}$ | no siempre; existe, por ejemplo, con la topología compacto-abierta (*compact-open*) si $A$ es localmente compacto y Hausdorff |
| $\mathbf{Tip}$ | el tipo función `a -> b`; $\lambda$ es `curry` y $\operatorname{ev}$ es `\(f, x) -> f x` |

## Categorías cartesianas cerradas: Set, Cat y los conjuntos parcialmente ordenados con implicación

**Definición 9.5** (categoría cartesiana cerrada). Una categoría es **cartesiana cerrada** (*cartesian closed*, se abrevia CCC) si tiene objeto terminal, productos binarios y un exponencial $B^A$ para cada par de objetos.

**Proposición 9.6** (Set es cartesiana cerrada). $\mathbf{Set}$ es cartesiana cerrada.

**Demostración · [Proposición 9.6](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-set).** El terminal es un punto y el producto es el cartesiano. Sea $B^A$ el conjunto de funciones y $\operatorname{ev}(f,a)=f(a)$. Dada $g:C\times A\to B$, la ecuación [(9.1)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-ev) dice $\lambda g(c)(a)=g(c,a)$ para todo $c$ y $a$: esa fórmula define una $\lambda g$ y obliga a que sea la única. $\blacksquare$

∎

La cuenta $\lvert B^A\rvert=\lvert B\rvert^{\lvert A\rvert}$ vale también con conjuntos vacíos: $\lvert B^{\varnothing}\rvert=1$ (hay una sola función vacía) y $\lvert\varnothing^A\rvert=0$ si $A\ne\varnothing$.

### Un conjunto ordenado con implicación

Los órdenes son categorías **delgadas** (*thin*: a lo más una flecha entre dos objetos; [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)). Ahí el producto es el ínfimo $a\wedge b$, el terminal es el máximo $\top$, y todo diagrama conmuta.

**Proposición 9.7** (órdenes cartesianos cerrados). Un orden con máximo e ínfimos binarios es cartesiano cerrado si y solo si para todo $a,b$ hay un elemento $a\to b$ tal que, para todo $x$,

$$
\begin{gathered}x\wedge a\le b\\ \iff x\le a\to b.\end{gathered}\tag{9.3}
$$

**Demostración · [Proposición 9.7](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-poset).** El exponencial $b^a$ es un objeto con flecha $\operatorname{ev}$, es decir con $b^a\wedge a\le b$, tal que de cada $x$ con $x\wedge a\le b$ sale una flecha $x\to b^a$, es decir $x\le b^a$. Si $b^a$ existe, la vuelta de [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp) sale de que $x\le b^a$ implica $x\wedge a\le b^a\wedge a\le b$. Si existe $a\to b$ con [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp), al poner $x=a\to b$ sale la evaluación, y la flecha única es automática porque el orden es delgado. $\blacksquare$

∎

La flecha $\operatorname{ev}$ es el **modus ponens**: $(a\to b)\wedge a\le b$. Tres ejemplos. En una cadena con máximo, $a\to b$ es $\top$ si $a\le b$ y $b$ si no. En el conjunto de partes $\mathcal P(S)$, $a\to b=(S\setminus a)\cup b$. Y en $\operatorname{Div}(12)$ el ínfimo es el máximo común divisor y $a\to b$ es el mayor $x$ con $\operatorname{mcd}(x,a)\mid b$. Como el máximo es 12 y la negación se define como $\neg a=a\to1$, donde 1 es el mínimo, sale $\neg2=3$, $\neg3=4$ y $\neg\neg2=4\ne2$.

**Observación 9.8** (La galería). **$\operatorname{Div}(12)$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)) es el orden de divisibilidad de 1, 2, 3, 4, 6, 12, con producto $\operatorname{mcd}$ y coproducto $\operatorname{mcm}$ ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)).

*Diagrama: **$\operatorname{Div}(12)$ como cartesiana cerrada.** El diagrama de Hasse, la regla de la implicación y algunas negaciones. $2\vee\neg2=\operatorname{mcm}(2,3)=6$, que no es el máximo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-3))

### Cat

**Teorema 9.9** (Cat es cartesiana cerrada). En $\mathbf{Cat}$, las categorías pequeñas y los funtores, el exponencial $\mathcal D^{\mathcal C}$ es la categoría de funtores $[\mathcal C,\mathcal D]$ ([cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)).

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-cat).** El terminal es la categoría con un objeto y su identidad, y el producto es $\mathcal E\times\mathcal C$. Define $\operatorname{ev}:[\mathcal C,\mathcal D]\times\mathcal C\to\mathcal D$ por $\operatorname{ev}(F,c)=Fc$ y, para $(\alpha,f):(F,c)\to(F',c')$, $\operatorname{ev}(\alpha,f)=F'f\circ\alpha_c$; es un funtor por la naturalidad de $\alpha$. Sea $H:\mathcal E\times\mathcal C\to\mathcal D$. Para cada $e$, $\lambda H(e)=H(e,-)$ es un funtor $\mathcal C\to\mathcal D$. Para $u:e\to e'$, las flechas $H(u,\operatorname{id}_c)$ forman una transformación natural $\lambda H(u)$, porque $H(\operatorname{id},f)\circ H(u,\operatorname{id})=H(u,f)=H(u,\operatorname{id})\circ H(\operatorname{id},f)$. La funtorialidad de $H$ hace que $\lambda H$ sea funtor, y $\operatorname{ev}\circ(\lambda H\times\operatorname{id})$ da $H(\operatorname{id}_{e'},f)\circ H(u,\operatorname{id}_c)=H(u,f)$. Si $K:\mathcal E\to[\mathcal C,\mathcal D]$ cumple $\operatorname{ev}\circ(K\times\operatorname{id})=H$, entonces $K(e)(c)=H(e,c)$, $K(e)(f)=H(\operatorname{id}_e,f)$ (evaluando en $(\operatorname{id},f)$) y $K(u)_c=H(u,\operatorname{id}_c)$ (evaluando en $(u,\operatorname{id})$): $K=\lambda H$. $\blacksquare$

∎

### Dos consecuencias y dos que no lo son

En una CCC valen las leyes de los exponentes de la escuela. Por ejemplo, $(B\times C)^A\cong B^A\times C^A$: para todo $X$,

$$
\begin{gathered}
\operatorname{Hom}(X,(B\times C)^A)\\
\cong\operatorname{Hom}(X\times A,B\times C)\\
\cong\operatorname{Hom}(X\times A,B)\\
\times\operatorname{Hom}(X\times A,C),
\end{gathered}
$$

y el último término es $\operatorname{Hom}(X,B^A\times C^A)$; todas las biyecciones son naturales en $X$, así que Yoneda ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)) da el isomorfismo. Si además hay objeto inicial $0$, entonces $0\times A\cong0$, porque $\operatorname{Hom}(0\times A,B)\cong\operatorname{Hom}(0,B^A)$ tiene exactamente un elemento para todo $B$.

**Proposición 9.10** (Grp no es cartesiana cerrada). $\mathbf{Grp}$ no es cartesiana cerrada.

**Demostración · [Proposición 9.10](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-grp).** El grupo trivial $1$ es a la vez terminal e inicial. Si $\mathbf{Grp}$ fuera CCC, por lo anterior $1\times A\cong1$ para todo $A$. Pero $1\times A\cong A$. Luego todo grupo sería trivial, y $\mathbb Z/2$ no lo es. $\blacksquare$

∎

El mismo argumento sirve en cualquier categoría con **objeto cero** (*zero object*, inicial y terminal a la vez) y algún objeto no isomorfo a él, como $\mathbf{Ab}$ o $\mathbf{Vect}_K$. Tienen otra estructura de «funciones», la de las flechas lineales, pero es adjunta del producto **tensorial**, no del cartesiano ([cap. 13](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html)).

**$\mathbf{Top}$ tampoco es cartesiana cerrada** (se enuncia con referencia): con $S$ el espacio de Sierpiński y $\mathbb Q$ los racionales, no existe el exponencial $S^{\mathbb Q}$; la demostración está en la página sobre [categorías cómodas de espacios](https://ncatlab.org/nlab/show/convenient+category+of+topological+spaces). Por eso en topología algebraica se trabaja con subcategorías, como los espacios compactamente generados, que sí son cerradas. Los cocientes están en [Topología](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html).

## El cálculo lambda tipado como lenguaje de una cartesiana cerrada (el cálculo lambda está en Lenguajes de programación)

El [cálculo lambda](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html) con tipos describe funciones sin nombre. Sus **tipos** (*types*) son unos tipos base, $1$, $A\times B$ y $A\to B$; sus **términos** (*terms*) son variables $x$, el par vacío $\langle\rangle$, pares $\langle s,t\rangle$, proyecciones $\pi_1t,\pi_2t$, abstracciones $\lambda x{:}A.\,t$, aplicaciones $s\,t$ y constantes $f\,t$ para funciones dadas $f:A\to B$. Un **contexto** $\Gamma=x_1{:}A_1,\dots,x_n{:}A_n$ lista las variables libres con su tipo, y $\Gamma\vdash t:B$ dice que $t$ tiene tipo $B$ en ese contexto.

La idea: **un término es una flecha** del producto de los tipos de su contexto a su tipo. En una CCC $\mathcal C$, donde cada tipo base y cada constante tienen un objeto y una flecha asignados, se define $\llbracket t\rrbracket:\llbracket\Gamma\rrbracket\to\llbracket B\rrbracket$, con $\llbracket A\to B\rrbracket=\llbracket B\rrbracket^{\llbracket A\rrbracket}$ y el producto de los tipos del contexto, asociado así: $\llbracket\varnothing\rrbracket=1$ y $\llbracket\Gamma,x{:}A\rrbracket=\llbracket\Gamma\rrbracket\times\llbracket A\rrbracket$:

| Término | Flecha |
|---|---|
| $x_i$ | $\pi_i$ |
| $\langle\rangle$ | la única flecha a $1$ |
| $\langle s,t\rangle$, $\pi_it$ | $\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle$, $\pi_i\circ\llbracket t\rrbracket$ |
| $f\,t$ | $f\circ\llbracket t\rrbracket$ |
| $s\,t$ | $\operatorname{ev}\circ\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle$ |
| $\lambda x{:}A.\,t$ | $\lambda\llbracket t\rrbracket$, con $t$ en el contexto $\Gamma,x{:}A$ |

*Diagrama: **Interpretar un término como flecha.** Según la forma del término se elige la operación categórica y se interpretan antes sus partes.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-4))

> **Laboratorio interactivo: Diagrama a lambda término: combina flechas en una cartesiana cerrada y mira el término del cálculo lambda que les corresponde**
>
> La bandeja trae las flechas de una CCC de conjuntos finitos. Elige $u$ y $v$ y combínalas: componer, emparejar, currificar o aplicar. Cada flecha nueva sale dibujada (los objetos se arrastran con el dedo) con su término, antes y después de reducir, y el laboratorio comprueba entrada por entrada que la flecha y el término calculan lo mismo. Arranca currificando $k:A\times B\to C$.
>
> Toca una flecha de la bandeja para ponerla en u, y otra para v. Luego elige cómo combinarlas. Los tipos son A = {1, 2, 3}, B = {x, y} y C = {0, 1}. Y⇒Z es el exponencial de Z con Y, el objeto de las funciones de Y a Z.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-2

Que la traducción sea buena es un teorema: los términos que el cálculo considera iguales dan la misma flecha. Las igualdades son la **β-reducción** (*β-reduction*) $(\lambda x.\,t)\,s=t[s/x]$, la **η** (*η-conversion*) $\lambda x.\,f\,x=f$ (con $x$ no libre en $f$), las de pares y la η del tipo $1$: todo término $t:1$ es igual a $\langle\rangle$. La pieza clave es que sustituir es componer.

**Lema 9.11** (sustitución). Si $\Gamma=x_1{:}A_1,\dots$ y $t$ está en el contexto $\Gamma$, y $\sigma_i$ son términos de tipo $A_i$ en el contexto $\Delta$, entonces $\llbracket t[\sigma]\rrbracket=\llbracket t\rrbracket\circ\langle\llbracket\sigma_1\rrbracket,\dots,\llbracket\sigma_n\rrbracket\rangle$.

**Demostración · [Lema 9.11](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-sustitucion).** Escribe $s=\langle\llbracket\sigma_1\rrbracket,\dots\rangle$. Primero para sustituciones de variables por variables (renombres), por inducción en $t$. Variable: $\pi_i\circ s=\llbracket\sigma_i\rrbracket$. Par, proyección, constante y aplicación salen de la hipótesis de inducción y de $\langle a,b\rangle\circ s=\langle a\circ s,b\circ s\rangle$. Abstracción: dentro de $\lambda x$ el renombre se extiende con $x\mapsto x$, cuya flecha es $s\times\operatorname{id}$; la inducción da $\llbracket t\rrbracket\circ(s\times\operatorname{id})$, y $\lambda(\llbracket t\rrbracket\circ(s\times\operatorname{id}))=\lambda\llbracket t\rrbracket\circ s$ por la naturalidad en $C$ de [Teorema 9.4](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-adjunta). Esto incluye el **debilitamiento** (*weakening*): ver $t$ en $\Delta,y$ es componer con la proyección $\pi_1$. Ya con él, la misma inducción vale para sustituciones generales: en el caso $\lambda x$ la sustitución extendida es $(\sigma_i \text{ debilitada}, x)$, cuya flecha es $\langle s\circ\pi_1,\pi_2\rangle=s\times\operatorname{id}$. $\blacksquare$

∎

**Teorema 9.12** (corrección). En toda CCC, los términos iguales por β, η y las leyes de pares tienen la misma interpretación.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-correccion).** **β.** Sea $h=\llbracket t\rrbracket:\llbracket\Gamma\rrbracket\times A\to B$ y $a=\llbracket s\rrbracket$. Entonces $\llbracket(\lambda x.t)s\rrbracket=\operatorname{ev}\circ\langle\lambda h,a\rangle=\operatorname{ev}\circ(\lambda h\times\operatorname{id})\circ\langle\operatorname{id},a\rangle=h\circ\langle\operatorname{id},a\rangle$, que es $\llbracket t[s/x]\rrbracket$ por [Lema 9.11](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-sustitucion). **η.** Si $\llbracket f\rrbracket=m$, el cuerpo $f\,x$ es $\operatorname{ev}\circ(m\times\operatorname{id})$ (debilitamiento), cuya transpuesta es $m$ por unicidad. **Pares.** $\pi_1\circ\langle a,b\rangle=a$, $\pi_2\circ\langle a,b\rangle=b$ y $\langle\pi_1\circ m,\pi_2\circ m\rangle=m$; para el tipo $1$, todas las flechas a $1$ son iguales. Las igualdades se conservan dentro de un término más grande porque la interpretación se define por partes. $\blacksquare$

∎

Hay también la vuelta, que se enuncia sin demostración: los tipos y los términos, módulo estas igualdades, forman una CCC (la **categoría sintáctica**, *syntactic category*), y dos términos iguales en todas las CCC son iguales en el cálculo. Es el teorema de Lambek y Scott ([cartesianas cerradas](https://ncatlab.org/nlab/show/cartesian+closed+category)). El [cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) sigue con $\mathbf{Tip}$. La idea tiene usos en compiladores: la máquina abstracta categórica (*categorical abstract machine*) evalúa combinadores de CCC y dio nombre a Caml, y Conal Elliott propuso [compilar a categorías](http://conal.net/papers/compiling-to-categories/): reinterpretar un programa en otra CCC, como circuitos o derivadas.

## La lógica intuicionista y las álgebras de Heyting (Curry-Howard está en Lógica simbólica)

El ejemplo concreto es el **espacio de tres puntos**: $X=\{1,2,3\}$ con abiertos $\varnothing$, $\{1\}$, $\{2\}$, $\{1,2\}$ y $X$.

**Observación 9.13** (La galería). **El espacio de tres puntos** (entra aquí) es ese $X$. Los conjuntos abiertos, ordenados por inclusión, son una categoría delgada; los espacios están en [Topología](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html).

Imagina cada abierto como una afirmación que se puede comprobar con observaciones finitas: «el punto está en $U$». El «y» es la intersección y el «o», la unión. ¿Qué es la implicación? Por [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp), $U\to V$ debe ser el mayor abierto $W$ con $W\cap U\subseteq V$. La negación es $\neg U=U\to\varnothing$.

> **Laboratorio interactivo: El álgebra de Heyting de los abiertos: en un espacio pequeño, calcula la negación de un abierto y mira que su doble negación no lo devuelve**
>
> Elige una topología de partida o marca tú mismo qué subconjuntos de $\{1,2,3\}$ son abiertos (el laboratorio comprueba que sea una topología). Después elige $U$, $V$ y la operación: el resultado se resalta en el **retículo** (*lattice*: aquí, los abiertos ordenados por inclusión, con su ínfimo y su supremo) y, en la implicación y la negación, se listan los abiertos que la definen. La tabla de abajo resume cada abierto.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-3

*Diagrama: **El espacio y sus abiertos.** A la izquierda, los tres puntos con los abiertos como óvalos; a la derecha, el retículo, donde la negación de $\{1\}$ es $\{2\}$. El punto 3 no está en ningún abierto pequeño, y por eso $\{1\}\cup\neg\{1\}$ no llega a $X$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-5))

*Diagrama: **Calcular una implicación.** Se recorren los abiertos, se guardan los que cumplen $W\cap U\subseteq V$ y se unen.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-6))

**Definición 9.14** (álgebra de Heyting). Un **álgebra de Heyting** (*Heyting algebra*) es un orden con mínimo $0$, máximo $1$, ínfimos $a\wedge b$, supremos $a\vee b$ y una implicación $a\to b$ que cumple [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp). Es una CCC delgada con coproductos finitos. La **negación** es $\neg a=a\to0$, y es un **álgebra de Boole** si además $a\vee\neg a=1$ para todo $a$ ([órdenes](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)).

**Proposición 9.15** (los abiertos son Heyting). Los abiertos de un espacio $X$ forman un álgebra de Heyting con $U\to V$ igual a la unión de todos los abiertos $W$ con $W\cap U\subseteq V$.

**Demostración · [Proposición 9.15](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-abiertos).** Las uniones e intersecciones finitas de abiertos son abiertas, así que hay $\varnothing$, $X$, $\wedge$ y $\vee$. Sea $W^*$ la unión de los $W$ con $W\cap U\subseteq V$. Es abierto, y $W^*\cap U=\bigcup(W\cap U)\subseteq V$. Luego si $Y\subseteq W^*$, $Y\cap U\subseteq V$; y si $Y\cap U\subseteq V$, $Y$ es uno de los $W$ y $Y\subseteq W^*$. $\blacksquare$

∎

Por tanto $\neg U$ es el **interior** del complemento. En el espacio de tres puntos: $\neg\{1\}=\{2\}$ y $\{1\}\cup\neg\{1\}=\{1,2\}\ne X$. Además $\neg\{1,2\}=\varnothing$ y $\neg\neg\{1,2\}=X\ne\{1,2\}$.

**Teorema 9.16** (la doble negación). En un álgebra de Heyting, para todo $u$: $u\le\neg\neg u$ y $\neg\neg\neg u=\neg u$.

**Demostración · [Teorema 9.16](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-doble).** Por [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp), $u\wedge\neg u\le0$, o sea $\neg u\wedge u\le0$, o sea $u\le\neg u\to0=\neg\neg u$. La negación invierte el orden: si $u\le v$, entonces $\neg v\wedge u\le\neg v\wedge v\le0$, así que $\neg v\le\neg u$. Aplicada a $u\le\neg\neg u$ da $\neg\neg\neg u\le\neg u$; y la primera parte aplicada a $\neg u$ da $\neg u\le\neg\neg\neg u$. $\blacksquare$

∎

**Proposición 9.17** (distributividad y De Morgan). En un álgebra de Heyting, $a\wedge(b\vee c)=(a\wedge b)\vee(a\wedge c)$ y $\neg(a\vee b)=\neg a\wedge\neg b$.

**Demostración · [Proposición 9.17](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-distributiva).** «$\ge$» es claro. Sea $d=(a\wedge b)\vee(a\wedge c)$. Como $b\wedge a\le d$, sale $b\le a\to d$, y lo mismo $c$; luego $b\vee c\le a\to d$, es decir $(b\vee c)\wedge a\le d$. (Es «$-\wedge a$ es adjunto izquierdo y conserva supremos».) Para De Morgan: $x\le\neg(a\vee b)$ equivale a $x\wedge(a\vee b)=0$, que por distributividad equivale a $x\wedge a=0$ y $x\wedge b=0$, es decir, a $x\le\neg a\wedge\neg b$. $\blacksquare$

∎

**Proposición 9.18** (cuándo es de Boole). Un álgebra de Heyting es de Boole si y solo si $\neg\neg u=u$ para todo $u$.

**Demostración · [Proposición 9.18](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-boole).** (⇒) $\neg\neg u=\neg\neg u\wedge(u\vee\neg u)=(\neg\neg u\wedge u)\vee(\neg\neg u\wedge\neg u)=u\vee0=u$, usando $u\le\neg\neg u$. (⇐) Por De Morgan $\neg(u\vee\neg u)=\neg u\wedge\neg\neg u=0$, así que $\neg\neg(u\vee\neg u)=1$, y por hipótesis $u\vee\neg u=1$. $\blacksquare$

∎

Ahora la lógica. La **lógica intuicionista** (*intuitionistic logic*) es la de las pruebas que construyen: «$p\vee q$» exige dar una prueba de una de las dos. Sus reglas de [deducción natural](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html) (*natural deduction*), los tipos son proposiciones y los términos, pruebas: el cálculo de la sección anterior, con sumas, es el lenguaje de las pruebas, y un álgebra de Heyting es lo que queda cuando solo importa **si** hay prueba.

### Práctica (en la terminal): Heyting en Python: los abiertos sin tercero excluido

Entra en la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), que ya tiene `catfin.py`, y activa su entorno.

```
# Windows
cd $HOME\categorias
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `heyting.py`.

```
"""Operaciones de Heyting sobre los abiertos de una topología finita."""
import sys
from itertools import combinations

from catfin import orden, verificar

sys.stdout.reconfigure(encoding="utf-8")

def conjunto(u):
    return "{" + ",".join(str(p) for p in sorted(u)) + "}" if u else "∅"

def es_topologia(puntos, abiertos):
    return (frozenset() in abiertos and frozenset(puntos) in abiertos
            and all(u & v in abiertos and u | v in abiertos for u, v in combinations(abiertos, 2)))

def implica(abiertos, u, v):
    """U → V: la unión de todos los abiertos W con W ∩ U ⊆ V."""
    return frozenset().union(*[w for w in abiertos if w & u <= v])

def analizar(titulo, puntos, abiertos):
    ab = [frozenset(u) for u in abiertos]
    assert es_topologia(puntos, ab), "no es una topología"
    x, vacio = frozenset(puntos), frozenset()
    nombre = {conjunto(u): u for u in ab}
    cat = orden(nombre, lambda a, b: nombre[a] <= nombre[b])
    assert verificar(cat) == []
    # La propiedad universal de la exponencial: W ∩ U ⊆ V  si y solo si  W ⊆ (U → V).
    ternas = [(w, u, v) for w in ab for u in ab for v in ab]
    assert all((w & u <= v) == (w <= implica(ab, u, v)) for w, u, v in ternas)
    print(f"\n{titulo}: {len(ab)} abiertos, {len(cat.flechas)} flechas, "
          f"{len(ternas)} ternas cumplen la adjunción")
    print(f"{'U':<8}{'¬U':<8}{'¬¬U':<8}{'U∨¬U':<8}")
    malos = []
    for u in ab:
        no_u = implica(ab, u, vacio)
        doble = implica(ab, no_u, vacio)
        print(f"{conjunto(u):<8}{conjunto(no_u):<8}{conjunto(doble):<8}{conjunto(u | no_u):<8}")
        assert u <= doble and implica(ab, doble, vacio) == no_u
        if u | no_u != x:
            malos.append(conjunto(u))
    print("U ∨ ¬U no es todo el espacio para:", ", ".join(malos) or "ninguno (es booleana)")
    print(f"{'U':<8}{'V':<8}{'U∧V':<8}{'U∨V':<8}{'U→V':<8}")
    for u, v in ((ab[1], ab[min(2, len(ab) - 1)]), (ab[-2], ab[1])):
        fila = (u, v, u & v, u | v, implica(ab, u, v))
        print("".join(f"{conjunto(w):<8}" for w in fila))

if __name__ == "__main__":
    analizar("Tres puntos", {1, 2, 3}, [(), (1,), (2,), (1, 2), (1, 2, 3)])
    analizar("Sierpiński", {1, 2}, [(), (1,), (1, 2)])
    analizar("Discreto de dos puntos", {1, 2}, [(), (1,), (2,), (1, 2)])
```

El programa construye con `orden` la categoría de abiertos, comprueba sobre todas las ternas la adjunción [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp) calcula la tabla de negaciones y, para dos pares de abiertos, $U\wedge V$, $U\vee V$ y $U\to V$. Ejecútalo:

```
python heyting.py
```

2. La salida, en esta máquina:

```
Tres puntos: 5 abiertos, 14 flechas, 125 ternas cumplen la adjunción
U       ¬U      ¬¬U     U∨¬U
∅       {1,2,3} ∅       {1,2,3}
{1}     {2}     {1}     {1,2}
{2}     {1}     {2}     {1,2}
{1,2}   ∅       {1,2,3} {1,2}
{1,2,3} ∅       {1,2,3} {1,2,3}
U ∨ ¬U no es todo el espacio para: {1}, {2}, {1,2}
U       V       U∧V     U∨V     U→V
{1}     {2}     ∅       {1,2}   {2}
{1,2}   {1}     {1}     {1,2}   {1}

Sierpiński: 3 abiertos, 6 flechas, 27 ternas cumplen la adjunción
U       ¬U      ¬¬U     U∨¬U
∅       {1,2}   ∅       {1,2}
{1}     ∅       {1,2}   {1}
{1,2}   ∅       {1,2}   {1,2}
U ∨ ¬U no es todo el espacio para: {1}
U       V       U∧V     U∨V     U→V
{1}     {1,2}   {1}     {1,2}   {1,2}
{1}     {1}     {1}     {1}     {1,2}

Discreto de dos puntos: 4 abiertos, 9 flechas, 64 ternas cumplen la adjunción
U       ¬U      ¬¬U     U∨¬U
∅       {1,2}   ∅       {1,2}
{1}     {2}     {1}     {1,2}
{2}     {1}     {2}     {1,2}
{1,2}   ∅       {1,2}   {1,2}
U ∨ ¬U no es todo el espacio para: ninguno (es booleana)
U       V       U∧V     U∨V     U→V
{1}     {2}     ∅       {1,2}   {2}
{2}     {1}     ∅       {1,2}   {1}
```

3. Añade al final una topología tuya, por ejemplo `analizar("Mía", {1, 2, 3}, [(), (1,), (1, 2), (1, 3), (1, 2, 3)])`, y vuelve a ejecutar. Si le quitas un abierto necesario, el programa avisa que no es una topología.

La segunda tabla de cada bloque muestra las otras operaciones: en los tres puntos, $\{1\}\to\{2\}$ es $\{2\}$ y $\{1,2\}\to\{1\}$ es $\{1\}$.

**Qué observar:** los abiertos $U$ para los que $U\vee\neg U$ no es todo el espacio. En los tres puntos son $\{1\}$, $\{2\}$ y $\{1,2\}$; en la topología discreta, ninguno, porque cada abierto tiene su complemento abierto.

## El clasificador de subobjetos y los topos elementales

En $\mathbf{Set}$, un subconjunto $S\subseteq X$ se describe igual de bien con una función $X\to\{0,1\}$ que dice quién está dentro. Para generalizarlo, un **subobjeto** (*subobject*) de $X$ es una clase de monomorfismos $m:S\to X$ ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)), donde $m$ y $m'$ son el mismo si $m=m'\circ k$ con $k$ un isomorfismo; $\operatorname{Sub}(X)$ es su conjunto, ordenado por inclusión.

**Definición 9.19** (clasificador de subobjetos). Sea $\mathcal C$ con terminal y límites finitos. Un **clasificador de subobjetos** (*subobject classifier*) es un objeto $\Omega$ con una flecha $\mathrm{true}:1\to\Omega$ tal que para cada mono $m:S\to X$ hay una **única** $\chi_m:X\to\Omega$ que hace de $S$ el producto fibrado ([cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)) de $\mathrm{true}$ a lo largo de $\chi_m$:

$$
\begin{CD}
S @>{!}>> 1\\
@VmVV @VV{\mathrm{true}}V\\
X @>>{\chi_m}> \Omega
\end{CD}
$$

*Diagrama: **El cuadrado del clasificador.** La flecha característica $\chi_m$ (con guiones) es la única que vuelve $S$ el producto fibrado. Dar un subobjeto es dar una flecha a $\Omega$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-7))

Con $\chi$ se escribe $\operatorname{Sub}(X)\cong\operatorname{Hom}(X,\Omega)$: el funtor $\operatorname{Sub}$ es representable ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)).

**Proposición 9.20** (en Set, Ω = {0, 1}). $\Omega=\{0,1\}$ y $\mathrm{true}=1$ clasifican en $\mathbf{Set}$.

**Demostración · [Proposición 9.20](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-omega-set).** Para $S\subseteq X$, pon $\chi(x)=1$ si $x\in S$ y $0$ si no. El producto fibrado de $\mathrm{true}$ es $\{x:\chi(x)=1\}=S$. Unicidad: cualquier $\chi'$ con ese producto fibrado cumple $\chi'^{-1}(1)=S$, y una función a $\{0,1\}$ queda determinada por la preimagen de $1$. $\blacksquare$

∎

**Definición 9.21** (topos elemental). Un **topos elemental** (*elementary topos*) es una categoría con límites finitos, exponenciales para todo par de objetos (es cartesiana cerrada) y clasificador de subobjetos.

De esos axiomas se deduce que también hay colímites finitos (es un teorema de Paré, que no demostramos). La noción la aislaron Lawvere y Tierney hacia 1970; antes, Grothendieck había usado los topos de haces en geometría algebraica ([topos](https://ncatlab.org/nlab/show/topos)). $\mathbf{Set}$ es el topos modelo. $\mathbf{Grp}$ y $\mathbf{Top}$ no lo son (no son CCC).

> **Laboratorio interactivo: El clasificador de subobjetos: en Set es {0, 1}; en la categoría de grafos mira los cinco valores de verdad que aparecen**
>
> Elige $S$ dentro de $X$ tocando sus elementos (vértices y aristas, o puntos). El laboratorio pinta la flecha $\chi:X\to\Omega$: qué valor recibe cada elemento. Cambia a «En Set» para comparar.
>
> Toca para poner o quitar del subobjeto S (en color). Una arista arrastra consigo sus extremos; quitar un vértice quita sus aristas.
>
> El objeto X:
>
> El clasificador Ω, con los valores que usa χ en color:
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-4

Un **grafo dirigido** (*directed graph*) con lazos y flechas múltiples es un conjunto de vértices $V$, uno de aristas $E$ y dos funciones $s,t:E\to V$; un morfismo manda vértices a vértices y aristas a aristas respetando $s$ y $t$. Un subgrafo es un par de subconjuntos cerrado por extremos.

**Observación 9.22** (La galería). **El grafo $Q$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)), con vértices 1, 2, 3 y aristas $a:1\to2$, $b:2\to3$, $c:1\to3$, es un objeto de esta categoría; allí generaba caminos, aquí tiene subgrafos.

*Diagrama: **El clasificador de grafos.** $\Omega$ tiene dos vértices, «fuera» y «dentro», y cinco flechas; $\mathrm{true}$ elige «dentro» con su lazo marcado.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-8))

**Proposición 9.23** (el clasificador de grafos). El grafo $\Omega$ con vértices $\{\text{fuera},\text{dentro}\}$ y cinco aristas, descritas por las tres preguntas «¿está el inicio en $S$?, ¿el final?, ¿la arista?» (nada; solo el final; solo el inicio; los dos extremos sin la arista; la arista), y con $\mathrm{true}$ eligiendo «dentro» y la arista «arista dentro», clasifica los subgrafos.

**Demostración · [Proposición 9.23](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-omega-grafos).** Las cinco combinaciones son las posibles, porque una arista en $S$ tiene sus extremos en $S$. Dado $S\subseteq G$, define $\chi$ en los vértices con «dentro» si está en $S$ y en cada arista con la combinación de sus tres respuestas; respeta $s$ y $t$ por construcción, y la preimagen de $\mathrm{true}$ es $S$. Unicidad: sea $\chi'$ con preimagen de $\mathrm{true}$ igual a $S$. En vértices queda fijada. En una arista $e$, $\chi'(e)$ es una arista de $\Omega$ entre $\chi'(se)$ y $\chi'(te)$. Si no son ambos «dentro», hay una sola. Si lo son, hay dos, y la de $\mathrm{true}$ corresponde a $e\in S$. $\blacksquare$

∎

Así, las aristas tienen cinco valores de verdad y los vértices dos. El terminal de los grafos es el lazo (un vértice, una arista), y sus subgrafos son tres: nada, el vértice y el lazo entero. Esos son los **valores de verdad globales**, las flechas $1\to\Omega$: hay uno intermedio, «existe pero no está conectado consigo mismo».

## Ejemplos: los haces sobre un espacio y los conjuntos que varían en el tiempo

### Haces

Piensa en las funciones continuas reales: a cada abierto $U$ le corresponde el conjunto $F(U)$ de funciones continuas $U\to\mathbb R$; si $V\subseteq U$, se restringen; y funciones definidas en los trozos de un cubrimiento, que coinciden en los solapes, se pegan en una sola.

**Definición 9.24** (haz). Un **prehaz** (*presheaf*) sobre $X$ es un funtor contravariante $F$ de los abiertos a $\mathbf{Set}$. Es un **haz** (*sheaf*) si para todo abierto $U$, todo cubrimiento $U=\bigcup U_i$ y toda familia $s_i\in F(U_i)$ que coincide en cada $U_i\cap U_j$, hay un **único** $s\in F(U)$ que restringe a cada $s_i$.

El prehaz de las funciones **acotadas** no es un haz en $\mathbb R$: $f(x)=x$ es acotada en cada intervalo $(-n,n)$ pero no en la unión. Los morfismos de haces son las transformaciones naturales y forman la categoría $\mathbf{Sh}(X)$.

**Proposición 9.25** (haces sobre tres puntos). Un haz sobre el espacio de tres puntos es lo mismo que un diagrama $Q\xleftarrow{\rho_1}P\xrightarrow{\rho_2}R$ de conjuntos: $P=F(X)$, $Q=F(\{1\})$, $R=F(\{2\})$.

**Demostración · [Proposición 9.25](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-sh-tres).** El vacío se cubre con la familia vacía, así que $F(\varnothing)$ es un punto. $\{1,2\}$ se cubre con $\{1\}$ y $\{2\}$, que no se cortan: el pegado dice $F(\{1,2\})\cong Q\times R$. Todo cubrimiento de $X$ contiene a $X$ (es el único abierto con el punto 3), así que no impone nada sobre $F(X)$; y los cubrimientos que contienen a $U$ mismo se cumplen solos. Luego un haz queda dado por $P$, $Q$, $R$ y la restricción $P\to Q\times R$, que es un par de funciones; y cada tal diagrama define un haz con esas reglas. Un morfismo es una terna de funciones que conmuta con $\rho_1$ y $\rho_2$. $\blacksquare$

∎

*Diagrama: **El haz como diagrama.** $F(\{1,2\})$ está forzado y $F(\varnothing)$ es un punto; queda un diagrama con dos flechas que salen de $F(X)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-9))

Para un espacio cualquiera, $\mathbf{Sh}(X)$ es un topos y su clasificador es $\Omega(U)=\{\text{abiertos }W\subseteq U\}$ (con referencia: [haces](https://ncatlab.org/nlab/show/sheaf)). En el de tres puntos da $2$ valores en $\{1\}$, $2$ en $\{2\}$, $4=2\times2$ en $\{1,2\}$ y $5$ en $X$. Los valores de verdad globales $1\to\Omega$ son **los cinco abiertos**: el álgebra de Heyting del laboratorio 3 es la lógica de este universo.

### Conjuntos que varían en el tiempo

Un **conjunto en etapas** (o que varía en el tiempo) es $X_0\to X_1\to X_2$: conjuntos y funciones que dicen en qué se convierte cada elemento. Puede haber fusiones (dos elementos distintos que se vuelven uno) y elementos que aparecen. Un subobjeto es una parte $S_n\subseteq X_n$ **cerrada**: lo que entra, se queda. Es como el saber en el tiempo: una vez establecido, no se olvida.

> **Laboratorio interactivo: Conjuntos en el tiempo: arma un conjunto que cambia en tres etapas y mira por qué «p o no p» no vale en la etapa inicial**
>
> Cada columna es una etapa y las flechas dicen en qué se convierte cada elemento. Toca un elemento para marcar que cumple $p$ (desde ahí en adelante) y cambia las flechas con los selectores. La tabla da, para cada elemento, el valor de $p$, $\neg p$, $p\vee\neg p$ y $\neg\neg p$.
>
> Un elemento que cumple p la sigue cumpliendo en las etapas siguientes.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-5

**Teorema 9.26** (el clasificador en etapas). En conjuntos en tres etapas, $\Omega_n=\{\text{desde }k: n\le k\le2\}\cup\{\text{nunca}\}$, con las transiciones que mandan «desde $k$» a «desde $\max(k,n+1)$» y «nunca» a «nunca», clasifica los subobjetos con $\mathrm{true}_n$ = «desde $n$».

**Demostración · [Teorema 9.26](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-etapas).** Sea $S\subseteq X$ cerrada. Para $x\in X_n$, sea $\chi_n(x)$ «desde la primera etapa $m\ge n$ en que la imagen de $x$ está en $S$», o «nunca». Conmuta con las transiciones: la primera etapa para la imagen $x'$ de $x$ es la de $x$ si era mayor que $n$, y $n+1$ si $x$ ya estaba en $S$ (por cierre), que es la fórmula. La preimagen de $\mathrm{true}$ es $\{x:\chi_n(x)=\text{desde }n\}=S_n$. Unicidad: si $\chi'$ natural tiene esa preimagen, $\chi'_n(x)=\text{desde }k$ si y solo si la imagen de $x$ en la etapa $k$ está en $S$ y en ninguna anterior, porque $\chi'$ conmuta con las transiciones y «desde $k$» llega a $\mathrm{true}$ exactamente en la etapa $k$. $\blacksquare$

∎

Hay 4 valores en la etapa 0, 3 en la 1 y 2 en la 2. Las operaciones son las de un álgebra de Heyting de «conjuntos de etapas cerrados hacia el futuro». Si $p$ se vuelve cierta en la etapa 2, entonces $\neg p$ (que dice «no lo será nunca») es **nunca** y $p\vee\neg p$ es «desde la 2», no «desde la 0».

*Diagrama: **Los valores de verdad en el tiempo.** En cada etapa, los valores posibles; las flechas llevan «desde 0» a «desde 1» y «desde 1» a «desde 2». Lo cierto ahora sigue cierto después.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-10))

Los tres ejemplos (grafos, haces de tres puntos y etapas) son categorías de funtores a $\mathbf{Set}$ desde una categoría pequeña: dos flechas paralelas, un diagrama con dos flechas que salen de un punto y la cadena $0\to1\to2$. **Toda** categoría de funtores de ese tipo es un topos (con referencia: [clasificador](https://ncatlab.org/nlab/show/subobject+classifier)); el exponencial se calcula con Yoneda, $B^A(c)=\operatorname{Nat}(\operatorname{Hom}(c,-)\times A,B)$, y no punto a punto.

## Un topos donde el tercero excluido falla

Un topos es **booleano** (*boolean*) si cada $\operatorname{Sub}(X)$ es un álgebra de Boole. $\mathbf{Set}$ lo es: $S\cup(X\setminus S)=X$.

**Teorema 9.27** (tres topos que no son booleanos). Ni los haces sobre el espacio de tres puntos, ni los grafos, ni los conjuntos en tres etapas son booleanos.

**Demostración · [Teorema 9.27](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-no-boole).** En los tres basta un subobjeto $S$ con $S\vee\neg S\ne X$, donde $\neg S$ es el mayor subobjeto disjunto de $S$.

**Haces.** Los subobjetos del haz terminal $1$ (un punto en cada abierto) son los abiertos; el subhaz $\{1\}$ tiene $\neg\{1\}=\{2\}$ y $\{1\}\vee\{2\}=\{1,2\}\ne X$.

**Grafos.** En el grafo de una arista $e:u\to v$, sea $S=\{u\}$. Un subgrafo disjunto de $S$ no puede tener $u$, ni $e$; el mayor es $\{v\}$. Entonces $S\vee\neg S=\{u,v\}$, sin la arista.

**Etapas.** Con $X_n$ un punto en cada etapa y $S$ el que entra en la etapa 2: $\neg S=\varnothing$, porque un subobjeto cerrado disjunto de $S$ que tuviera un elemento en la etapa 0 lo tendría también en la 2. Luego $S\vee\neg S=S$, que no tiene nada en las etapas 0 y 1. $\blacksquare$

∎

¿Qué se aprende? Que en un topos se puede razonar con objetos, subobjetos y flechas como en conjuntos, **con la condición** de que las pruebas sean intuicionistas: lo que se demuestra intuicionistamente, sin elección (y sin suponer los números naturales, salvo que el topos los tenga), vale en todos los topos a la vez, y lo que usa el tercero excluido puede fallar en algunos (con referencia: Mac Lane y Moerdijk, [topos](https://en.wikipedia.org/wiki/Topos)). Hay más: el **axioma de elección** implica el tercero excluido en cualquier topos (**teorema de Diaconescu**, con [referencia](https://ncatlab.org/nlab/show/Diaconescu-Goodman-Myhill+theorem)), así que en estos tres tampoco vale la elección. Y $\mathbf{Sh}(X)$ es booleano exactamente cuando todo abierto es también cerrado: la necesidad se ve arriba (un abierto cuyo complemento no es abierto da $U\vee\neg U\ne X$), y la suficiencia se cita.

> **En la práctica.** El asistente de demostración Lean tiene en mathlib las dos piezas del capítulo: las cartesianas cerradas son categorías con `CartesianMonoidalCategory` y `MonoidalClosed` (la antigua clase `CartesianClosed` está marcada como obsoleta), y el clasificador está en `CategoryTheory.Subobject.Classifier`. En Haskell, `curry` y `uncurry` son la biyección [(9.2)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-curry) y vienen en la biblioteca estándar. Lean permite además razonar de forma clásica: el tercero excluido entra como consecuencia de un axioma de elección, igual que en el teorema de Diaconescu.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Con $A=\{1,2,3\}$ y $B=\{x,y\}$: ¿cuántos elementos tienen $B^A$, $A^B$, $(B^A)^B$ y $B^{A\times B}$?

**Pista.** Usa $\lvert Y^X\rvert=\lvert Y\rvert^{\lvert X\rvert}$ y la ley $(C^B)^A\cong C^{A\times B}$.

**Solución.** $\lvert B^A\rvert=2^3=8$, $\lvert A^B\rvert=3^2=9$, $\lvert(B^A)^B\rvert=8^2=64$ y $\lvert B^{A\times B}\rvert=2^6=64$: coinciden, como debe.

**Ejercicio 9.2** ★☆☆. En $\operatorname{Div}(12)$ calcula $6\to4$, $\neg6$ y di cuáles $a$ cumplen $a\vee\neg a=12$.

**Pista.** $6\to4$ es el mayor $x$ con $\operatorname{mcd}(x,6)\mid4$. Recuerda que $\neg a=a\to1$.

**Solución.** $6\to4$: los $x$ con $\operatorname{mcd}(x,6)\in\{1,2\}$ son $1,2,4$, así que vale $4$. $\neg6=1$. $a\vee\neg a$ es $12,6,12,12,6,12$ para $a=1,2,3,4,6,12$: cumplen $1,3,4,12$.

**Ejercicio 9.3** ★★☆. Demuestra que en una CCC $A^1\cong A$ y $1^A\cong1$.

**Pista.** Calcula $\operatorname{Hom}(X,A^1)$ y $\operatorname{Hom}(X,1^A)$ y usa Yoneda.

**Solución.** $\operatorname{Hom}(X,A^1)\cong\operatorname{Hom}(X\times1,A)\cong\operatorname{Hom}(X,A)$, natural en $X$, así que $A^1\cong A$. $\operatorname{Hom}(X,1^A)\cong\operatorname{Hom}(X\times A,1)$, que tiene un solo elemento para todo $X$: $1^A$ es terminal.

**Ejercicio 9.4** ★★☆. Escribe el término $\lambda p.\,\langle\pi_2p,\pi_1p\rangle$ como flecha de una CCC, y explica por qué la flecha correspondiente $A\times B\to B\times A$ es un isomorfismo.

**Pista.** Interpreta primero el cuerpo en el contexto $p:A\times B$.

**Solución.** El cuerpo es $\sigma=\langle\pi_2,\pi_1\rangle$, y el término cerrado es su currificación $\lambda(\sigma\circ\pi_2):1\to(B\times A)^{A\times B}$. $\sigma$ tiene inversa $\sigma'=\langle\pi_2,\pi_1\rangle:B\times A\to A\times B$, porque $\pi_1\circ\sigma'\circ\sigma=\pi_2\circ\sigma=\pi_1$ y $\pi_2\circ\sigma'\circ\sigma=\pi_2$. Luego $\sigma'\circ\sigma=\operatorname{id}$, y lo mismo al revés.

**Ejercicio 9.5** ★★☆. En el espacio de Sierpiński (abiertos $\varnothing,\{1\},\{1,2\}$) calcula $\neg\{1\}$ y $\neg\neg\{1\}$, y demuestra que $\neg\neg(p\vee\neg p)$ vale en toda álgebra de Heyting.

**Pista.** Para la segunda, usa De Morgan para calcular $\neg(p\vee\neg p)$.

**Solución.** $\neg\{1\}=\varnothing$ (el complemento $\{2\}$ no contiene abiertos no vacíos) y $\neg\neg\{1\}=\{1,2\}$. Por De Morgan, $\neg(p\vee\neg p)=\neg p\wedge\neg\neg p=0$, así que $\neg\neg(p\vee\neg p)=\neg0=1$. Intuicionistamente no puede **negarse** el tercero excluido; solo no se puede afirmar.

**Ejercicio 9.6** ★★☆. ¿Cuántos morfismos hay del grafo de una arista $u\to v$ a $\Omega$? ¿Y del grafo $Q$?

**Pista.** Cada morfismo a $\Omega$ es un subgrafo.

**Solución.** Del grafo de una arista, tantos como sus subgrafos: $\varnothing$, $\{u\}$, $\{v\}$, $\{u,v\}$, todo: 5. En $Q$ cuenta los subgrafos: para cada conjunto $W$ de vértices, $2^{k}$ donde $k$ es el número de aristas con ambos extremos en $W$. $W=\varnothing$ y los tres de un vértice dan $1$ cada uno (4); $\{1,2\},\{2,3\},\{1,3\}$ dan $2$ cada uno (6); $\{1,2,3\}$ da $2^3=8$. Total $18$.

**Ejercicio 9.7** ★★★. Demuestra que si $\mathcal C$ es una CCC con inicial $0$, toda flecha $A\to0$ es un isomorfismo.

**Pista.** Usa $A\times0\cong0$ y la flecha $\langle\operatorname{id},f\rangle:A\to A\times0$.

**Solución.** Sea $f:A\to0$. Se sabe $A\times0\cong0\times A\cong0$, así que $A\times0$ es inicial. La flecha $\langle\operatorname{id}_A,f\rangle:A\to A\times0$ seguida de $\pi_1$ es $\operatorname{id}_A$. Y $\langle\operatorname{id},f\rangle\circ\pi_1:A\times0\to A\times0$ es la identidad, porque de un inicial sale una sola flecha. Luego $A\cong A\times0\cong0$, y $f$, la única flecha de ese inicial a $0$, es un isomorfismo.

**Ejercicio 9.8** ★★★. En conjuntos en etapas $X_0\to X_1$, con $X_0=\{a,a'\}$, $X_1=\{b\}$, describe $\Omega$ y calcula el número de subobjetos de $X$.

**Pista.** Un subobjeto es un par cerrado: si $a\in S_0$ entonces $b\in S_1$.

**Solución.** $\Omega_0=\{\text{desde }0,\text{desde }1,\text{nunca}\}$ y $\Omega_1=\{\text{desde }1,\text{nunca}\}$. Los subobjetos: si $b\notin S_1$, $S_0=\varnothing$ (1); si $b\in S_1$, $S_0$ es cualquier subconjunto de $\{a,a'\}$ (4). En total 5, que es el número de morfismos $X\to\Omega$.

## Con la IA

### Prompt para la IA: Pregúntame si es cartesiana cerrada

```
Dame una categoría (un orden finito, una categoría pequeña o una de estructuras) y pregúntame si es cartesiana cerrada. Yo responderé con el exponencial o con un argumento de que no puede existir. Corrige mi respuesta sin darme la solución y sube la dificultad cuando acierte.
```

### Prompt para la IA: Traduce mi prueba a términos lambda

```
Te voy a escribir una demostración en deducción natural intuicionista. Tradúcela a un término del cálculo lambda tipado, di qué flecha de una CCC representa y señala si en algún paso usé el tercero excluido.
```

## La idea clave

Cuando entre dos objetos hay un tercer objeto que representa las flechas de uno al otro, la categoría tiene variables, abstracción y aplicación: es un lenguaje. Delgada y con coproductos finitos, es la lógica intuicionista; con un objeto de valores de verdad, es un topos, un universo de conjuntos con su propia lógica. **Si las funciones entre objetos son a su vez objetos, la categoría ya habla el idioma del cálculo lambda.**

## Pruébate

### Pruébate

- **¿Qué dice la propiedad universal de $B^A$?**
  Respuesta: Que cada $g:C\times A\to B$ es $\operatorname{ev}\circ(\lambda g\times\operatorname{id})$ para una sola $\lambda g:C\to B^A$.
- **¿Por qué $\mathbf{Grp}$ no es cartesiana cerrada?**
  Respuesta: Porque tiene objeto cero, y en una CCC con inicial $0\times A\cong0$, lo que haría triviales todos los grupos.
- **¿A qué flecha corresponde una aplicación $s\,t$?**
  Respuesta: A $\operatorname{ev}\circ\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle$.
- **En el espacio de tres puntos, ¿cuánto es $\neg\neg\{1,2\}$?**
  Respuesta: $X$, que no es $\{1,2\}$.
- **¿Cuántas flechas tiene el $\Omega$ de los grafos?**
  Respuesta: Cinco, sobre dos vértices.
- **¿Es booleano el topos de conjuntos en tres etapas?**
  Respuesta: No: con $p$ cierta desde la 2, $p\vee\neg p$ no vale antes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un álgebra de Heyting **completa** o marco (*frame*), y cómo se habla de espacios sin puntos?
   Pista: busca «pointless topology locale».
2. ¿Qué hace que la teoría de modelos de Kripke sea un caso de prehaces sobre un orden?
   Pista: busca «Kripke semantics intuitionistic logic presheaf».
3. ¿Qué es el método de forzado de Cohen visto con haces, y qué prueba sobre la hipótesis del continuo?
   Pista: busca «forcing sheaf topos Lawvere Tierney».
4. ¿Qué es el topos efectivo, donde toda función total $\mathbb N\to\mathbb N$ es computable?
   Pista: busca «effective topos».
5. ¿Qué es una topología de Grothendieck y en qué se parece a un cubrimiento de abiertos?
   Pista: busca «Grothendieck topology sieve».

## Para saber más

### Para saber más

- [Cartesian closed category](https://en.wikipedia.org/wiki/Cartesian_closed_category) · definición, ejemplos y relación con el cálculo lambda, en inglés
- [Heyting algebra](https://en.wikipedia.org/wiki/Heyting_algebra) · las álgebras de la lógica intuicionista, en inglés
- [Intuitionistic Logic, Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/logic-intuitionistic/) · la lógica y sus semánticas, en inglés
- [Topos en el nLab](https://ncatlab.org/nlab/show/topos) · el concepto y sus variantes, en inglés
- [Subobject classifier en el nLab](https://ncatlab.org/nlab/show/subobject+classifier) · el clasificador con ejemplos de prehaces, en inglés
- [An informal introduction to topos theory, de John Baez](https://math.ucr.edu/home/baez/topos.html) · una vista panorámica y corta, en inglés
- [Categorical abstract machine](https://en.wikipedia.org/wiki/Categorical_abstract_machine) · la máquina que dio nombre a Caml, en inglés
- [Cartesian closed categories en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monoidal/Closed/Cartesian.html) · cómo están definidas en Lean, en inglés
- [Subobject classifier en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Subobject/Classifier/Defs.html) · la definición formal, en inglés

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

---

# Categorías y programación funcional: funtores, álgebras iniciales y recursión

*Cuando escribes un bucle que recorre un árbol y va acumulando un resultado, casi todo el código es siempre igual: visita los hijos, combina lo que devuelven, sube. Solo cambia cómo se combina. La teoría de categorías explica por qué: un tipo recursivo es un objeto inicial, y recorrerlo es la única flecha que sale de él. De ahí salen leyes que el compilador no ve y tú puedes usar, como fundir dos recorridos en uno, y se entiende por qué un tipo que nunca termina, un flujo, es el caso opuesto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Los capítulos anteriores mencionaron a los tipos como uno de los cuatro mundos. Aquí son el protagonista: qué categoría forman, qué funtores viven en ella, qué leyes salen gratis de la firma de una función y, sobre todo, qué es un **tipo recursivo**. La respuesta, el **álgebra inicial** (*initial algebra*), convierte el patrón «recorrer y combinar» en un teorema.

## La categoría de los tipos y las funciones de un lenguaje funcional

> **Imagínalo así.** Una cadena de montaje: cada estación toma una pieza de cierto tipo y devuelve otra de otro. Dos estaciones se pueden poner seguidas cuando la salida de una es la entrada de la otra, y la cinta que no toca nada es una estación más. Si además cada estación siempre termina y no tiene efectos secundarios, solo importa qué entra y qué sale.

La categoría $\mathbf{Tip}$ se definió en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html): los objetos son tipos, las flechas son funciones **totales y puras** (*total*, *pure*: terminan para toda entrada y solo devuelven un valor), y dos flechas son iguales si devuelven lo mismo en cada entrada. La composición es `(.)` y la identidad es `id`. Lo que sigue usa lo que $\mathbf{Tip}$ comparte con $\mathbf{Set}$:

| En Haskell | En categorías | Dónde se define |
|---|---|---|
| `()` | objeto terminal $1$ | [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) |
| `Void` | objeto inicial $0$ | [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) |
| `(a, b)` | producto $A\times B$ | [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) |
| `Either a b` | coproducto $A+B$ | [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) |
| `a -> b` | exponencial $B^A$ | [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html) |

Con esta tabla, un **tipo algebraico** (*algebraic data type*) se escribe como una expresión con $+$ y $\times$. `Maybe a` es $1+A$; `data Arbol a = Hoja | Nodo (Arbol a) a (Arbol a)` mezcla los dos y además se menciona a sí mismo. Esa mención es el tema del capítulo. (Los tipos algebraicos están en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html).)

### El elefante en la sala: los programas que no terminan

Haskell real tiene un valor más en cada tipo: $\bot$, «no termina» (o lanza `undefined`). Con $\bot$ y la función `seq`, que fuerza la evaluación de su primer argumento, la ley de identidad deja de valer: $f\circ\operatorname{id}$ es una función lambda, y una lambda ya está evaluada aunque $f$ no lo esté.

```
f :: Int -> Int
f = undefined

main :: IO ()
main = do
  print (seq (f . id) "f . id está definida")
  print (seq f "esto no se imprime")
```

Ejecutado en [play.haskell.org](https://play.haskell.org/) (con el compilador GHC, *Glasgow Haskell Compiler*, 9.4.8), imprime la primera línea y falla en la segunda con `Prelude.undefined`. Es decir, `f . id` y `f` se distinguen: no son la misma flecha, y con $\bot$ los tipos de Haskell no forman una categoría con la igualdad usual. La salida del curso es la del capítulo 1: trabajar en el fragmento **total**, donde $\bot$ no existe. Un resultado que solo valga ahí se dice.

## Los funtores de la biblioteca: lista, opcional, árbol; y las mónadas como herramienta (en Lenguajes de programación)

Un **funtor** (*functor*, [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) manda objetos a objetos y flechas a flechas, respetando identidad y composición. En Haskell es un constructor de tipos con `fmap :: (a -> b) -> f a -> f b`.

**Observación 11.1** (La galería). **Los funtores a $\mathbf{Set}$** (entraron en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): $\operatorname{List}$, que aplica $f$ a cada elemento, y $\operatorname{Opc}(X)=1+X$, el opcional (*Maybe*), que aplica $f$ si hay elemento. Se les suma el funtor árbol.

El árbol binario con datos en los nodos es $\operatorname{Arb}(A)$: o una hoja vacía, o un nodo con un subárbol izquierdo, un dato y un subárbol derecho. Su `fmap` cambia cada dato y deja la forma.

**Observación 11.2** (La galería). **El árbol de ejemplo** (entra aquí): la raíz es $5$; su hijo izquierdo, $3$; el derecho, $4$, que tiene un hijo izquierdo $1$. Hoja quiere decir árbol vacío: hay 4 nodos y 5 hojas.

*Diagrama: **Tres fmap con la misma función.** La lista conserva su longitud, el opcional conserva su caso y el árbol conserva su forma: solo cambian los valores. Esa es la intuición de «funtor contenedor».* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-2))

**Proposición 11.3** (el árbol es un funtor). El `fmap` de árboles cumple $\operatorname{Arb}(\operatorname{id})=\operatorname{id}$ y $\operatorname{Arb}(g\circ f)=\operatorname{Arb}(g)\circ\operatorname{Arb}(f)$.

**Demostración · [Proposición 11.3](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-arbol-funtor).** Inducción sobre el árbol $t$, que es finito. Si $t$ es la hoja, ambos lados de las dos igualdades dan la hoja. Si $t=\text{nodo}(i,v,d)$, por definición $\operatorname{Arb}(f)(t)=\text{nodo}(\operatorname{Arb}f(i),f(v),\operatorname{Arb}f(d))$. Con $f=\operatorname{id}$, por hipótesis de inducción $\operatorname{Arb}f(i)=i$, $\operatorname{Arb}f(d)=d$ y $f(v)=v$, así que sale $t$. Para la composición, $\operatorname{Arb}g(\operatorname{Arb}f(t))=\text{nodo}(\operatorname{Arb}g(\operatorname{Arb}f(i)),g(f(v)),\operatorname{Arb}g(\operatorname{Arb}f(d)))$ y por hipótesis esto es $\operatorname{Arb}(g\circ f)(t)$. $\blacksquare$

∎

Más abajo esta demostración desaparece: las leyes salen de la unicidad del catamorfismo sin escribir inducciones.

Las **mónadas** (*monads*) son funtores con dos operaciones más, para componer funciones que devuelven «algo más» (un fallo, un estado, una lista de resultados). La teoría está en el [cap. 10](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html), y su uso como herramienta de programa, en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html). Aquí basta con que toda mónada es, antes que nada, un funtor.

## La naturalidad como parametricidad: teoremas gratis de Wadler

Una función como `reverse` no sabe de qué tipo son los elementos de la lista: su firma es $\forall a.\,[a]\to[a]$. No puede mirarlos, ni inventar un valor de tipo `a`. Solo puede reordenar, copiar o tirar. Entonces da igual cambiar los elementos antes o después: $\operatorname{reverse}\circ\operatorname{map}f=\operatorname{map}f\circ\operatorname{reverse}$. Eso es exactamente la condición de **naturalidad** (*naturality*, [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)) para una transformación $\operatorname{List}\Rightarrow\operatorname{List}$.

*Diagrama: **El cuadrado de naturalidad de reverse.** Cambiar cada número por «par» o «impar» y luego dar vuelta, o primero dar vuelta y luego cambiar, da lo mismo. La función no puede distinguir los dos caminos porque no sabe qué son los elementos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-3))

La idea general se llama **parametricidad** (*parametricity*): una función **polimórfica** (*polymorphic*: sirve para cualquier tipo) trata sus parámetros de tipo de manera uniforme. John Reynolds la formuló en 1983, y Philip Wadler la convirtió en 1989 en una receta, *Theorems for free!*: del tipo de una función, sin mirar su cuerpo, sale una ley que cumple.

**Teorema 11.4** (parametricidad, caso de funtores (Reynolds, Wadler)). Sean $F$ y $G$ funtores covariantes definibles en un cálculo con polimorfismo puro y total (System F), y $t:\forall a.\,Fa\to Ga$ un término. Entonces, para toda $f:A\to B$,

$$
Gf\circ t_A=t_B\circ Ff,\tag{11.1}
$$

es decir, $t$ es una transformación natural $F\Rightarrow G$.

No se demuestra aquí: es un corolario del **teorema de abstracción** de Reynolds (el enlace está en «Para saber más»). Lo que sí se demuestra completo es su versión en $\mathbf{Set}$ para las listas, donde la naturalidad sola dice qué funciones hay.

**Proposición 11.5** (las transformaciones naturales de lista a lista). Una familia $r_X:\operatorname{List}X\to\operatorname{List}X$ es natural si y solo si hay, para cada $n\ge0$, una lista $\varphi(n)$ de posiciones en $\{0,\dots,n-1\}$ tal que, si $xs$ tiene largo $n$,

$$
\begin{gathered}r_X(xs)=\\ \operatorname{map}(xs\,!!)\;\varphi(n),\end{gathered}\tag{11.2}
$$

donde $xs\,!!\,i$ es el elemento en la posición $i$.

**Demostración · [Proposición 11.5](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-listas-naturales).** ($\Rightarrow$) Sea $n$ y $N=\{0,\dots,n-1\}$. Define $\varphi(n)=r_N([0,\dots,n-1])$, una lista de elementos de $N$. Para $xs$ de largo $n$, sea $g:N\to X$ con $g(i)=xs\,!!\,i$. Entonces $xs=\operatorname{map}g\,[0,\dots,n-1]$, y por naturalidad

$$
r_X(xs)=r_X(\operatorname{map}g\,[0..n-1])=\operatorname{map}g\,(r_N[0..n-1])=\operatorname{map}g\;\varphi(n).
$$

($\Leftarrow$) Sea $f:X\to Y$. Como $\operatorname{map}f$ conserva el largo y $(\operatorname{map}f\,xs)\,!!\,i=f(xs\,!!\,i)$, resulta $r_Y(\operatorname{map}f\,xs)=\operatorname{map}(f\circ(xs\,!!))\,\varphi(n)=\operatorname{map}f\,(r_X\,xs)$. $\blacksquare$

∎

Así, `reverse` es $\varphi(n)=[n-1,\dots,0]$; duplicar es $[0..n-1]$ dos veces; quitar el primero es $[1..n-1]$. Una función natural de listas **no es más que una regla sobre posiciones**, según el largo. El tipo $\forall a.\,a\to a$ es aún más estrecho.

**Corolario 11.6** (solo hay una función de a en a). La única transformación natural $\eta:\operatorname{id}\Rightarrow\operatorname{id}$ en $\mathbf{Set}$ es la identidad.

**Demostración · [Corolario 11.6](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-solo-id).** Sea $a\in X$ y $g:1\to X$ con $g(\ast)=a$. La naturalidad da $\eta_X(g(\ast))=g(\eta_1(\ast))$, y $\eta_1(\ast)=\ast$ porque $1$ tiene un elemento. Luego $\eta_X(a)=a$. $\blacksquare$

∎

Antes de seguir leyendo, prueba cada función en el laboratorio.

> **Laboratorio interactivo: Teoremas gratis: elige una función polimórfica y el laboratorio genera la ley que cumple sin mirar su código**
>
> El laboratorio deduce la ley solo del tipo escrito arriba y la prueba con una lista al azar (semilla 2026). Cambia $f$ y la semilla, y busca qué funciones dejan un cuadrado que no conmuta: el dibujo se pinta de otro color.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-1

Hay dos límites. Si la firma tiene una restricción como `Ord a`, la función puede comparar elementos: `ordenar` no conmuta con cualquier $f$, solo con las que conservan el orden. Y `misteriosa` mira el signo de los números: en un lenguaje donde se puede preguntar qué es un valor en tiempo de ejecución, una función puede tener la firma $\forall a$ y no cumplir la ley. Ninguna contradice el teorema: una tiene una hipótesis extra y la otra no es un término puro de System F.

## F-álgebras, el álgebra inicial y el lema de Lambek, con demostración

Un tipo recursivo como `data Nat = Z | S Nat` dice dos cosas: cómo se **construye** un natural (con `Z` o aplicando `S`) y cómo se **usa** (dando un valor para `Z` y una función para `S`). Las dos se capturan con el funtor $F(X)=1+X$, que describe «una capa» de la construcción.

**Definición 11.7** (F-álgebra). Sea $F:\mathcal C\to\mathcal C$ un endofuntor. Una **F-álgebra** (*F-algebra*) es un par $(A,a)$ con $a:FA\to A$; $A$ es el **portador** (*carrier*). Un **morfismo** $h:(A,a)\to(B,b)$ es una flecha $h:A\to B$ con

$$
h\circ a=b\circ Fh.\tag{11.3}
$$

Las F-álgebras y sus morfismos forman una categoría, $\mathbf{Alg}(F)$: $\operatorname{id}_A$ es un morfismo porque $F\operatorname{id}=\operatorname{id}$, y si $h,k$ son morfismos, $k\circ h\circ a=k\circ b\circ Fh=c\circ Fk\circ Fh=c\circ F(k\circ h)$; la asociatividad y las identidades son las de $\mathcal C$.

**Definición 11.8** (álgebra inicial). Un **álgebra inicial** (*initial algebra*) es un objeto inicial de $\mathbf{Alg}(F)$, que se escribe $(\mu F,\text{in})$: para toda álgebra $(A,a)$ existe **un único** morfismo $(\mu F,\text{in})\to(A,a)$.

Como todo inicial ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)), si existe es único salvo un único isomorfismo.

*Diagrama: **Morfismos de álgebras e inicialidad.** Arriba, el cuadrado que hace de $h$ un morfismo. Abajo, el álgebra inicial: hacia cualquier otra hay exactamente una flecha, dibujada con guiones y marcada «∃!».* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-4))

Lambek descubrió en 1968 que la estructura del álgebra inicial no puede ser cualquiera: es un isomorfismo.

**Teorema 11.9** (lema de Lambek). Si $(\mu F,\text{in})$ es un álgebra inicial, entonces $\text{in}:F(\mu F)\to\mu F$ es un isomorfismo.

La idea: $F\mu F$ también es un álgebra, con estructura $F(\text{in})$, así que hay una flecha desde la inicial hacia ella, candidata a inversa.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-lambek).** El par $(F\mu F,\,F\,\text{in})$ es una álgebra, porque $F\,\text{in}:FF\mu F\to F\mu F$. Por inicialidad hay un único $h:\mu F\to F\mu F$ con

$$
h\circ\text{in}=F\,\text{in}\circ Fh.\tag{11.4}
$$

Además $\text{in}$ es un morfismo $(F\mu F,F\,\text{in})\to(\mu F,\text{in})$, porque la condición [(11.3)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-morfismo) dice $\text{in}\circ F\,\text{in}=\text{in}\circ F(\text{in})$. Entonces $\text{in}\circ h$ es un morfismo de $(\mu F,\text{in})$ en sí misma, y la identidad también lo es; por unicidad, $\text{in}\circ h=\operatorname{id}_{\mu F}$. Sustituyendo en [(11.4)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-lambek-h) y usando que $F$ es un funtor,

$$
h\circ\text{in}=F\,\text{in}\circ Fh=F(\text{in}\circ h)=F(\operatorname{id}_{\mu F})=\operatorname{id}_{F\mu F}.
$$

Así $h$ es la inversa de $\text{in}$. $\blacksquare$

∎

*Diagrama: **La demostración en un dibujo.** El cuadrado de la izquierda dice que $h$ es un morfismo; el de la derecha, que $\text{in}$ lo es. Al pegarlos, $\text{in}\circ h$ va de la inicial a sí misma y por eso es la identidad.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-5))

Lambek dice que $\mu F$ es un **punto fijo** de $F$: $F(\mu F)\cong\mu F$. Para $1+X$, el tipo de los naturales es «o cero, o el sucesor de otro natural», y nada más. También sirve para descartar:

**Corolario 11.10** (el conjunto de partes no tiene álgebra inicial). En $\mathbf{Set}$, el funtor $\mathcal P$ (imagen directa) no tiene álgebra inicial.

**Demostración · [Corolario 11.10](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-sin-partes).** Si la tuviera, por [Teorema 11.9](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-lambek) sería $\mathcal P(\mu)\cong\mu$, contra el teorema de Cantor: ningún conjunto es biyectivo con su conjunto de partes. $\blacksquare$

∎

### ¿Cuándo existe? Los funtores polinomiales

Un **funtor polinomial** (*polynomial functor*) en $\mathbf{Set}$ es $F(X)=\sum_{s\in S}X^{n_s}$: un sumando por cada constructor $s$, con $n_s$ huecos (finitos). $1+X$ tiene dos constructores, con 0 y 1 huecos; $1+X^2$, con 0 y 2.

**Teorema 11.11** (los polinomiales tienen álgebra inicial). Sea $F$ polinomial y $\mu=\bigcup_{n\ge0}F^n\varnothing$. Entonces $F\mu=\mu$ y $(\mu,\operatorname{id})$ es un álgebra inicial.

**Demostración · [Teorema 11.11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-polinomial).** Un elemento de $FX$ es una etiqueta $s$ con una tupla $(x_1,\dots,x_{n_s})$ de elementos de $X$; si $X\subseteq Y$, entonces $FX\subseteq FY$. **Cadena.** $\varnothing\subseteq F\varnothing$, y si $F^n\varnothing\subseteq F^{n+1}\varnothing$, aplicando $F$ sale $F^{n+1}\varnothing\subseteq F^{n+2}\varnothing$. **Punto fijo.** Un elemento de $F\mu$ tiene finitas entradas, cada una en algún $F^m\varnothing$; por ser una cadena, todas están en un mismo $F^M\varnothing$, así que el elemento está en $F^{M+1}\varnothing\subseteq\mu$. Al revés, cada $F^{n+1}\varnothing$ está en $F\mu$. Luego $F\mu=\mu$. **Inicialidad.** Dada $a:FA\to A$, define $h_0:\varnothing\to A$ (la función vacía) y $h_{n+1}=a\circ Fh_n:F^{n+1}\varnothing\to A$. Por inducción, $h_{n+1}$ extiende a $h_n$: para $n=0$ no hay nada que comprobar, y si $h_{n+1}$ extiende a $h_n$, entonces $Fh_{n+1}$ extiende a $Fh_n$ y por tanto $h_{n+2}$ extiende a $h_{n+1}$. La unión $h:\mu\to A$ cumple $h=a\circ Fh$, que es [(11.3)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-morfismo). **Unicidad.** Si $k$ cumple lo mismo, $k$ coincide con $h_0$ en $\varnothing$; si coincide con $h_n$ en $F^n\varnothing$, en $x\in F^{n+1}\varnothing$ es $k(x)=a(Fk(x))=a(Fh_n(x))=h_{n+1}(x)$. $\blacksquare$

∎

El mismo argumento, con colímites, funciona en toda categoría con objeto inicial y colímites de $\omega$-cadenas (cadenas indexadas por $\mathbb N$) cuando $F$ conserva el colímite de $0\to F0\to F^20\to\cdots$ (teorema de Adámek, 1974). La cadena se puede ver.

*Diagrama: **La cadena de niveles de $1+X^2$.** Cada nivel contiene al anterior y su tamaño es $1$ más el cuadrado del anterior: $0,1,2,5,26,677,458\,330$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-6))

> **Laboratorio interactivo: Un tipo recursivo como punto fijo: elige un funtor polinomial y mira desplegarse los valores del tipo inicial nivel por nivel**
>
> Cada fila es un nivel $F^n\varnothing$: se muestran los términos nuevos, y puedes tocar uno para ver en qué nivel apareció. Arranca en los naturales ($1+X$); prueba los árboles ($1+X^2$) y el funtor sin constante $X^2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-2

## Los naturales, las listas y los árboles como álgebras iniciales

Cada tipo recursivo de todos los días es un caso del teorema.

*Diagrama: **Los cuatro mundos.** El álgebra inicial de $X\mapsto1+X$ en conjuntos, grupos, espacios y tipos. En grupos el resultado sorprende: el terminal y el inicial coinciden y $1+X$ no añade nada.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-1))

**Los naturales.** $F(X)=1+X$. Un álgebra es un par $(z,s)$ con $z\in A$ y $s:A\to A$. El álgebra inicial es $(\mathbb N,0,\text{suc})$.

**Proposición 11.12** (los naturales son iniciales). Para todo $A$, $z\in A$ y $s:A\to A$ existe una única $h:\mathbb N\to A$ con $h(0)=z$ y $h(n+1)=s(h(n))$.

**Demostración · [Proposición 11.12](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-nat).** Existencia y unicidad son el teorema de recursión: se define $h(n)=s^n(z)$, que cumple las dos ecuaciones; y si $k$ las cumple, por inducción $k(n)=h(n)$ porque coinciden en $0$ y $k(n+1)=s(k(n))=s(h(n))=h(n+1)$. Las dos ecuaciones son justamente [(11.3)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-morfismo) para $F=1+X$. $\blacksquare$

∎

Los cuatro mundos de este resultado:

- En $\mathbf{Set}$, $\mu F=\mathbb N$.
- En $\mathbf{Top}$, $\mathbb N$ con la topología discreta: toda función que sale de un espacio discreto es continua, así que la $h$ de arriba lo es.
- En $\mathbf{Grp}$, el coproducto es el producto libre ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)) y $1$, el grupo trivial, es su neutro: $1+X\cong X$. Un álgebra es un grupo $A$ con un endomorfismo $s$, y la inicial es el grupo trivial: la única flecha que sale de él conmuta con cualquier $s$. Si se usa $\mathbb Z+X$ en su lugar, el álgebra lleva además un elemento $z=$ imagen de $1\in\mathbb Z$, y la inicial es el **grupo libre** ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) en $x_0,x_1,x_2,\dots$, con $x_0$ como $z$ y $x_n\mapsto x_{n+1}$: el morfismo $x_n\mapsto s^n(z)$ es el único.
- En $\mathbf{Tip}$, `data Nat = Z | S Nat`, y el morfismo se llama `foldNat z s`.

**Las listas** de elementos de $A$ son el álgebra inicial de $F(X)=1+A\times X$: un álgebra es un valor $e$ y una operación $\otimes:A\times B\to B$, y el morfismo es `foldr`. **Los árboles** con datos de $A$ son el álgebra inicial de $F(X)=1+X\times A\times X$. Los dos casos son polinomiales: en $1+A\times X$ hay un constructor `nil` y uno `a ∷` por cada $a\in A$, con un hueco.

En código genérico, un punto fijo de cualquier funtor es `newtype Fix f = In (f (Fix f))`: `In` es $\text{in}$, y el lema de Lambek es la existencia de `out`.

## Catamorfismos (*fold*) y anamorfismos (*unfold*), y la fusión

**Definición 11.13** (catamorfismo). Dada $a:FA\to A$, el único morfismo $(\mu F,\text{in})\to(A,a)$ se llama **catamorfismo** (*catamorphism*, *fold*) de $a$ y se escribe $\operatorname{cata}(a)$.

**Proposición 11.14** (unicidad del catamorfismo). Para $h:\mu F\to A$: $h=\operatorname{cata}(a)$ si y solo si $h\circ\text{in}=a\circ Fh$. En particular $\operatorname{cata}(\text{in})=\operatorname{id}_{\mu F}$.

**Demostración · [Proposición 11.14](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-cata-unico).** Si $h=\operatorname{cata}(a)$, es un morfismo, y eso es la igualdad. Al revés, la igualdad dice que $h$ es un morfismo $(\mu F,\text{in})\to(A,a)$, y por inicialidad hay uno solo, que es $\operatorname{cata}(a)$. Para el final: $\operatorname{id}\circ\text{in}=\text{in}\circ F\operatorname{id}$. $\blacksquare$

∎

Como $\text{in}$ es iso, la igualdad se reescribe como el programa `cata a = a . fmap (cata a) . out`: desarmar una capa, recorrer los hijos, combinar. Un solo programa sirve para todos los tipos recursivos. Lo único que escribes es $a$, el **álgebra**.

*Diagrama: **Cómo escribir un catamorfismo.** El punto delicado es el rombo: si el resultado de un nodo depende de algo más que los resultados de sus hijos, hay que devolver una pareja.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-7))

*Diagrama: **El fold de la suma sobre el árbol de ejemplo.** Las hojas valen 0; cada nodo suma lo que traen sus hijos y su dato. La raíz vale 13.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-8))

> **Laboratorio interactivo: El catamorfismo: define un álgebra (suma, longitud, altura) y mira el fold recorrer un árbol que dibujas**
>
> Elige el álgebra, avanza paso a paso (siempre los hijos antes que el padre) y cambia el árbol tocando nodos y hojas. Al cargar está el árbol de ejemplo: suma 13, altura 3, 4 nodos y 5 hojas.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-3

La primera práctica es la versión en código: un solo `cata` y cuatro álgebras.

### Práctica (en la terminal): Un cata, cuatro álgebras: suma, altura, hojas y nodos en Python

Trabaja en la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado.

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Antes de ejecutar, dibuja el árbol `OTRO` del programa (raíz 7; a la izquierda 2, con hijo izquierdo 8; a la derecha 6, con hijo derecho 9, que tiene hijo izquierdo 4) y calcula a mano su suma, su altura y su número de hojas.
2. Guarda el programa como `cata.py` y ejecútalo con `python cata.py`.

```
"""Un solo cata para árboles binarios. Uso: python cata.py"""
import sys

sys.stdout.reconfigure(encoding="utf-8")

def fmap(g, capa):
    """El funtor F(X) = 1 + X × A × X en las flechas: None es la hoja; un nodo es (izq, valor, der)."""
    if capa is None:
        return None
    izq, valor, der = capa
    return (g(izq), valor, g(der))

def cata(phi):
    """El único morfismo del álgebra inicial (los árboles) al álgebra phi."""
    def recorrer(arbol):
        return phi(fmap(recorrer, arbol))
    return recorrer

def suma(capa):
    return 0 if capa is None else capa[0] + capa[1] + capa[2]

def altura(capa):
    return 0 if capa is None else 1 + max(capa[0], capa[2])

def hojas(capa):
    return 1 if capa is None else capa[0] + capa[2]

def nodos(capa):
    return 0 if capa is None else capa[0] + 1 + capa[2]

def hoja_o_nodo(izq=None, valor=None, der=None):
    return None if valor is None else (izq, valor, der)

# El árbol de la galería: raíz 5; a la izquierda 3; a la derecha 4, con hijo izquierdo 1.
ARBOL = hoja_o_nodo(hoja_o_nodo(valor=3), 5, hoja_o_nodo(hoja_o_nodo(valor=1), 4))
# Otro árbol, para predecir antes de ejecutar: raíz 7; a la izquierda 2, con hijo izquierdo 8;
# a la derecha 6, con hijo derecho 9, que tiene hijo izquierdo 4.
OTRO = hoja_o_nodo(hoja_o_nodo(hoja_o_nodo(valor=8), 2), 7,
                   hoja_o_nodo(None, 6, hoja_o_nodo(hoja_o_nodo(valor=4), 9)))

if __name__ == "__main__":
    for nombre, phi in [("suma", suma), ("altura", altura), ("hojas", hojas), ("nodos", nodos)]:
        print(f"{nombre}: {cata(phi)(ARBOL)}")
    print("otro árbol:", ", ".join(f"{n} {cata(phi)(OTRO)}" for n, phi in [("suma", suma), ("altura", altura), ("hojas", hojas)]))

    # Reconstruir: el álgebra que vuelve a poner cada nodo es la identidad.
    print("cata(estructura) es la identidad:", cata(lambda capa: capa)(ARBOL) == ARBOL)

    # map es un cata, y fold después de map es un solo fold (fusión).
    def mapa(f):
        return cata(lambda c: None if c is None else (c[0], f(c[1]), c[2]))

    def cuadrado(x):
        return x * x

    dos_pasadas = cata(suma)(mapa(cuadrado)(ARBOL))
    una_pasada = cata(lambda c: 0 if c is None else c[0] + cuadrado(c[1]) + c[2])(ARBOL)
    print(f"suma de cuadrados: dos pasadas {dos_pasadas}, una pasada {una_pasada}")

    # Fusión con h después del fold: solo vale si h es un morfismo de álgebras.
    def doble(x):
        return 2 * x

    def suma_doble(capa):
        return 0 if capa is None else capa[0] + 2 * capa[1] + capa[2]

    print(f"doble(suma) = {doble(cata(suma)(ARBOL))}, cata(suma_doble) = {cata(suma_doble)(ARBOL)}")

    def mas_uno(x):
        return x + 1

    def intento(capa):
        return 1 if capa is None else capa[0] + capa[1] + capa[2]

    print(f"suma(árbol) + 1 = {mas_uno(cata(suma)(ARBOL))}, cata(intento) = {cata(intento)(ARBOL)}")

    def correcto(capa):
        return 1 if capa is None else capa[0] + capa[1] + capa[2] - 1

    print(f"con el álgebra corregida: cata(correcto) = {cata(correcto)(ARBOL)}")
```

El árbol es una tupla `(izq, valor, der)` o `None`: es literalmente un elemento de $F(\mu F)$, así que `out` no hace nada. `fmap` recorre los dos huecos y `cata` es `phi ∘ fmap(cata phi)`. La salida:

```
suma: 13
altura: 3
hojas: 5
nodos: 4
otro árbol: suma 36, altura 4, hojas 7
cata(estructura) es la identidad: True
suma de cuadrados: dos pasadas 51, una pasada 51
doble(suma) = 26, cata(suma_doble) = 26
suma(árbol) + 1 = 14, cata(intento) = 18
con el álgebra corregida: cata(correcto) = 14
```

**Qué observar:** las cuatro funciones solo difieren en el álgebra; `cata` hace toda la recursión. La línea de `doble` es la fusión, que se demuestra abajo. Las dos últimas muestran su condición. `intento` suma 1 en la hoja y repite el nodo de la suma: cuenta un 1 por cada una de las 5 hojas (18), y `mas_uno` no es un morfismo hacia esa álgebra. Sí lo es hacia `correcto`, que además resta 1 en cada nodo: $(i+1)+v+(d+1)-1=(i+v+d)+1$.

### La fusión

**Teorema 11.15** (ley de fusión). Si $h:(A,a)\to(B,b)$ es un morfismo de álgebras, es decir $h\circ a=b\circ Fh$, entonces

$$
h\circ\operatorname{cata}(a)=\operatorname{cata}(b).\tag{11.5}
$$

**Demostración · [Teorema 11.15](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fusion).** La composición $h\circ\operatorname{cata}(a)$ es un morfismo $(\mu F,\text{in})\to(B,b)$, porque los morfismos de álgebras se componen: $h\circ\operatorname{cata}(a)\circ\text{in}=h\circ a\circ F\operatorname{cata}(a)=b\circ Fh\circ F\operatorname{cata}(a)=b\circ F(h\circ\operatorname{cata}(a))$. Por [Proposición 11.14](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-cata-unico) es $\operatorname{cata}(b)$. $\blacksquare$

∎

*Diagrama: **La fusión.** Dos cuadrados que conmutan, pegados. La composición de abajo es entonces un morfismo desde la inicial, y solo hay uno.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-9))

Lo que se gana es eficiencia: un recorrido en vez de dos, y sin construir la estructura intermedia. El caso más usado es `fold` después de `map`. Con $F(A,X)=1+A\times X$, el mapa de $f:A\to B$ es un catamorfismo, $\operatorname{map}f=\operatorname{cata}(\text{in}_B\circ F(f,\operatorname{id}))$. En general, sea $F$ un **bifuntor** (*bifunctor*: un funtor de dos argumentos) tal que cada $F(A,-)$ tiene álgebra inicial, como $1+A\times X$ o el de los árboles, $1+X\times A\times X$.

**Corolario 11.16** (fold después de map). Para $\varphi:F(B,C)\to C$, $\operatorname{cata}(\varphi)\circ\operatorname{map}f=\operatorname{cata}(\varphi\circ F(f,\operatorname{id}_C))$. Además $\operatorname{map}$ es un funtor.

**Demostración · [Corolario 11.16](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fold-map).** Sea $h=\operatorname{cata}(\varphi)$, que cumple $h\circ\text{in}_B=\varphi\circ F(\operatorname{id},h)$. Como $F$ es un bifuntor, $F(\operatorname{id},h)\circ F(f,\operatorname{id})=F(f,\operatorname{id})\circ F(\operatorname{id},h)$, así que

$$
h\circ\big(\text{in}_B\circ F(f,\operatorname{id})\big)=\big(\varphi\circ F(f,\operatorname{id})\big)\circ F(\operatorname{id},h).
$$

Eso es la condición de [Teorema 11.15](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fusion) con $b=\varphi\circ F(f,\operatorname{id})$: sale la igualdad. Funtorialidad: $\operatorname{map}\operatorname{id}=\operatorname{cata}(\text{in})=\operatorname{id}$, y con $\varphi=\text{in}_C\circ F(g,\operatorname{id})$,

$$
\operatorname{map}g\circ\operatorname{map}f=\operatorname{cata}(\text{in}_C\circ F(g,\operatorname{id})\circ F(f,\operatorname{id}))=\operatorname{cata}(\text{in}_C\circ F(g\circ f,\operatorname{id}))=\operatorname{map}(g\circ f).
$$

$\blacksquare$

∎

Es la demostración prometida para el árbol, ahora sin una sola inducción: toda la inducción está metida en la inicialidad.

> **Laboratorio interactivo: La fusión: compara fold después de map con un solo fold, paso a paso, sobre la misma lista**
>
> Arriba, dos pasadas con una lista intermedia; abajo, un solo recorrido que aplica $f$ mientras combina. Avanza y mira que los acumuladores coinciden casilla por casilla. Con la lista inicial $[3,1,4,1,5]$, $f$ el doble y la suma, ambos dan 28.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-4

### Anamorfismos

Invierte todas las flechas. Una **F-coálgebra** (*coalgebra*) es $c:S\to FS$: desde un estado $S$, dice qué capa se observa y en qué estados quedan los huecos. La **coálgebra final** (*final coalgebra*) $(\nu F,\text{out})$ es el objeto final de las coálgebras, y el morfismo único $S\to\nu F$ es el **anamorfismo** (*anamorphism*, *unfold*) de $c$. Por dualidad ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)), $\text{out}$ es un isomorfismo (ejercicio 8). Cuando $\mu F$ y $\nu F$ coinciden, como en Haskell (y entonces puede no terminar), o cuando la coálgebra siempre termina (una **coálgebra recursiva**, *recursive coalgebra*), se puede encadenar `ana` y luego `cata`: es un **hilomorfismo** (*hylomorphism*), que despliega y pliega sin guardar la estructura, como el factorial (generar $n,n-1,\dots,1$ y multiplicar).

En $\mathbf{Set}$, $\mu F$ y $\nu F$ suelen ser distintos: para $1+A\times X$, $\mu F$ son las listas finitas y $\nu F$, las finitas e infinitas. En Haskell son **el mismo** tipo `Fix (ListF a)`: como se evalúa solo lo que se pide, un valor infinito es legítimo. La razón de fondo es que los tipos de Haskell no se modelan con conjuntos, sino con dominios con $\bot$. El precio: `cata` sobre una lista infinita puede no terminar, así que en $\mathbf{Tip}$ (total) hay que separar los datos **inductivos** (*inductive*: finitos, se construyen) de los **coinductivos** (*coinductive*: pueden no acabar, se observan), como hacen Agda y Rocq.

*Diagrama: **El mismo funtor, dos extremos.** El álgebra inicial se construye y se consume con `cata`; la coálgebra final se observa y se llena con `ana`. En Haskell comparten tipo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-10))

### Práctica (en el navegador): ListF, Fix y cata en Haskell

Abre [play.haskell.org](https://play.haskell.org/) (sin registro), pega el programa y pulsa **Run**.

1. Antes de ejecutar, decide qué imprime la tercera línea, `(suma (mapa (* 2) ys), ...)`, que usa otra lista, `ys`.
2. Pégalo y ejecútalo.

```
-- Listas como punto fijo, con cata y ana.
data ListF a r = Nil | Cons a r

instance Functor (ListF a) where
  fmap _ Nil        = Nil
  fmap g (Cons a r) = Cons a (g r)

newtype Fix f = In { out :: f (Fix f) }

cata :: Functor f => (f b -> b) -> Fix f -> b
cata phi = phi . fmap (cata phi) . out

ana :: Functor f => (s -> f s) -> s -> Fix f
ana psi = In . fmap (ana psi) . psi

desde :: [a] -> Fix (ListF a)
desde = ana (\xs -> case xs of [] -> Nil; y : ys -> Cons y ys)

largo :: Fix (ListF a) -> Int
largo = cata (\l -> case l of Nil -> 0; Cons _ n -> n + 1)

suma :: Fix (ListF Int) -> Int
suma = cata (\l -> case l of Nil -> 0; Cons a s -> a + s)

mapa :: (a -> b) -> Fix (ListF a) -> Fix (ListF b)
mapa f = cata (\l -> case l of Nil -> In Nil; Cons a r -> In (Cons (f a) r))

aLista :: Fix (ListF a) -> [a]
aLista = cata (\l -> case l of Nil -> []; Cons a r -> a : r)

-- Una coálgebra que nunca dice Nil: el estado es un par de Fibonacci.
fibonacci :: Fix (ListF Integer)
fibonacci = ana (\(a, b) -> Cons a (b, a + b)) (0, 1)

tomar :: Int -> Fix (ListF a) -> [a]
tomar 0 _ = []
tomar n (In l) = case l of Nil -> []; Cons a r -> a : tomar (n - 1) r

primero :: Fix (ListF a) -> Maybe a
primero = cata (\l -> case l of Nil -> Nothing; Cons a _ -> Just a)

main :: IO ()
main = do
  let xs = desde [3, 1, 4, 1, 5]
      ys = desde [6, 2, 9, 5]
  print (largo xs, suma xs)
  print (aLista (mapa (* 2) xs))
  print (suma (mapa (* 2) ys), cata (\l -> case l of Nil -> 0; Cons a s -> 2 * a + s) ys)
  print (tomar 10 fibonacci)
  print (primero fibonacci)
```

3. La salida, probada con GHC 9.4.8:

```
(5,14)
[6,2,8,2,10]
(44,44)
[0,1,1,2,3,5,8,13,21,34]
Just 0
```

4. Cambia la última línea a `print (largo fibonacci)` y ejecuta: el recorrido no acaba nunca, así que el sitio corta el programa a los pocos segundos con un error, quizá sin mostrar siquiera las líneas anteriores.

**Qué observar:** `largo` y `suma` caben en una línea cada uno, porque solo escriben el álgebra. La pareja `(44,44)` es la fusión. `tomar 10 fibonacci` termina aunque `fibonacci` sea infinita, y `primero fibonacci` también, porque su álgebra no mira la cola: la pereza deja que un `cata` termine sobre un flujo cuando no lo recorre entero. `largo`, que sí lo necesita entero, no termina.

## Coálgebras, flujos infinitos y comónadas en una sección

Una coálgebra es una **máquina de estados** vista desde fuera: cada vez que se le pregunta, entrega algo y pasa a otro estado. Los flujos (*streams*) son el caso más puro.

**Teorema 11.17** (los flujos son la coálgebra final). En $\mathbf{Set}$, para $F(X)=A\times X$: el álgebra inicial es $\varnothing$, y la coálgebra final son las sucesiones $A^{\mathbb N}$ con $\text{out}(s)=(s_0,\;n\mapsto s_{n+1})$.

**Demostración · [Teorema 11.17](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-flujos).** **Inicial.** Un álgebra es $a:A\times X\to X$, y $\varnothing$ con la función vacía $A\times\varnothing\to\varnothing$ es una. La única función $\varnothing\to X$ es un morfismo (la condición se comprueba sobre el conjunto vacío), así que es inicial. **Final.** Una coálgebra es $c=\langle o,n\rangle:S\to A\times S$. Un morfismo $h:S\to A^{\mathbb N}$ cumple $\text{out}\circ h=(\operatorname{id}\times h)\circ c$, es decir $h(x)_0=o(x)$ y $h(x)_{k+1}=h(n(x))_k$. Existencia: $h(x)_k=o(n^k(x))$ cumple las dos. Unicidad: por inducción en $k$, $h(x)_0=o(x)$ queda fijado, y $h(x)_{k+1}=h(n(x))_k=o(n^k(n(x)))=o(n^{k+1}(x))$. $\blacksquare$

∎

Fibonacci es la coálgebra $S=\mathbb N^2$, $(a,b)\mapsto(a,(b,a+b))$; su anamorfismo desde $(0,1)$ es la sucesión $0,1,1,2,3,5,\dots$. Los primos son otra: el estado guarda el candidato y los primos hallados.

> **Laboratorio interactivo: Un flujo infinito: arma una coálgebra (Fibonacci, los primos) y mira el unfold producir términos bajo pedido**
>
> Cada botón llama a la coálgebra una vez más: calcula un término y guarda el estado. Elige otra regla y sus semillas; «bits» muestra una rama de $1+A\times X$ que termina. Marca «extend» para ver la comónada de abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-5

Las mónadas envuelven resultados; las **comónadas** (*comonads*) envuelven **contextos**. Son el dual: se puede extraer un valor y repetir el contexto.

**Definición 11.18** (comónada). Una **comónada** $(W,\varepsilon,\delta)$ en $\mathcal C$ es un endofuntor $W$ con $\varepsilon:W\Rightarrow\operatorname{id}$ (extraer) y $\delta:W\Rightarrow WW$ (duplicar) tales que, para cada $A$,

$$
\begin{gathered}\varepsilon_{WA}\circ\delta_A=\operatorname{id},\\ W\varepsilon_A\circ\delta_A=\operatorname{id},\\ \delta_{WA}\circ\delta_A=W\delta_A\circ\delta_A.\end{gathered}\tag{11.6}
$$

**Proposición 11.19** (los flujos son una comónada). Con $WA=A^{\mathbb N}$, $Wf(s)=f\circ s$, $\varepsilon(s)=s_0$ y $\delta(s)_n=(k\mapsto s_{n+k})$, $(W,\varepsilon,\delta)$ es una comónada.

**Demostración · [Proposición 11.19](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-str).** $W$ es un funtor porque componer funciones es asociativo. $\varepsilon$ y $\delta$ son naturales porque $f$ se aplica término a término: $f(s_0)$ y $f(s_{n+k})$ son lo mismo antes o después. $\varepsilon\delta(s)=\delta(s)_0=(k\mapsto s_k)=s$, y $W\varepsilon\,\delta(s)$ tiene término $n$ igual a $\delta(s)_{n,0}=s_n$. Coasociatividad: $\delta_{WA}(\delta s)_{m,n,k}=\delta(s)_{m+n,k}=s_{m+n+k}$ y $(W\delta)(\delta s)_{m,n,k}=\delta(\delta(s)_m)_{n,k}=\delta(s)_{m,n+k}=s_{m+n+k}$. $\blacksquare$

∎

La operación útil es **extender** (*extend*): dada $g:WA\to B$, una regla local que mira el futuro del flujo, $\operatorname{extend}(g)=Wg\circ\delta:WA\to WB$ la aplica en cada posición. Con $g(s)=s_0+s_1$, el flujo de Fibonacci se vuelve $1,2,3,5,8,\dots$: el mismo, corrido dos lugares. Las medias móviles, los autómatas celulares y los filtros de imágenes (con un foco en una cuadrícula) son `extend`. Uustalu y Vene usaron comónadas para dar semántica al cálculo dependiente del contexto.

> **En la práctica.** **Dónde vive esto.** En Haskell, el paquete [`recursion-schemes`](https://hackage.haskell.org/package/recursion-schemes) trae `cata`, `ana` e `hylo` sobre una clase de funtores base, y [`comonad`](https://hackage.haskell.org/package/comonad) la clase `Comonad` con `extract`, `duplicate` y `extend`. Fuera de Haskell, el mismo patrón aparece como [`Iterator::fold`](https://doc.rust-lang.org/std/iter/trait.Iterator.html) en Rust, [`functools.reduce`](https://docs.python.org/3/library/functools.html) en Python, [`Array.prototype.reduce`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce) en JavaScript y [`Aggregate`](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.aggregate) en LINQ (*Language Integrated Query*, las consultas integradas de C#), y el `unfold` perezoso como los generadores. En Lean, mathlib define las álgebras de un endofuntor y prueba el lema de Lambek como [`CategoryTheory.Endofunctor.Algebra.Initial.str_isIso`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Endofunctor/Algebra.html).

## Ejercicios

**Ejercicio 11.1** ★☆☆. Para $F(X)=2+X^2$, calcula $\lvert F^n\varnothing\rvert$ con $n=0,\dots,4$.

**Pista.** El tamaño de $F(X)$ es $2+\lvert X\rvert^2$.

**Solución.** $0$, $2+0=2$, $2+4=6$, $2+36=38$, $2+1444=1446$.

**Ejercicio 11.2** ★☆☆. Escribe el álgebra que da el producto de los datos de un árbol y calcula el resultado en el árbol de ejemplo.

**Pista.** El neutro del producto es el valor de la hoja.

**Solución.** $\varphi(\text{hoja})=1$, $\varphi(i,v,d)=i\cdot v\cdot d$. Desde abajo: el nodo 1 vale 1, el nodo 4 vale $1\cdot4\cdot1=4$, el nodo 3 vale 3 y la raíz $3\cdot5\cdot4=60$.

**Ejercicio 11.3** ★★☆. Demuestra que las transformaciones naturales $\eta_X:X\times X\to X$ en $\mathbf{Set}$ son solo las dos proyecciones.

**Pista.** Usa el conjunto $2=\{1,2\}$ y $g:2\to X$ con $g(1)=x$ y $g(2)=y$.

**Solución.** Por naturalidad, $\eta_X(x,y)=\eta_X(g1,g2)=g(\eta_2(1,2))$. El valor $\eta_2(1,2)$ es $1$ o $2$ y no depende de $X$, $x$ ni $y$. Si es $1$, $\eta_X(x,y)=x$ para todo $X$; si es $2$, $\eta_X(x,y)=y$. Ambas son naturales.

**Ejercicio 11.4** ★★☆. Halla el álgebra inicial y la coálgebra final del funtor constante $F(X)=B$ y del funtor identidad en $\mathbf{Set}$.

**Pista.** Para el constante, un álgebra es una función $B\to X$; para la identidad, una función $X\to X$.

**Solución.** Constante: la inicial es $(B,\operatorname{id})$, pues un morfismo a $(X,a)$ debe ser $h=a$; dualmente la final es $(B,\operatorname{id})$. Identidad: la inicial es $\varnothing$ con la función vacía (hay una sola función desde $\varnothing$ y conmuta). La final es $1$ con la identidad: la única función $X\to1$ conmuta.

**Ejercicio 11.5** ★★☆. Con la fusión, demuestra que para todo árbol $t$ de enteros, el doble de la suma de $t$ es la suma del árbol con cada dato duplicado.

**Pista.** Toma $h(x)=2x$, $a$ el álgebra de la suma, y $b(i,v,d)=i+2v+d$.

**Solución.** $h(a(i,v,d))=2i+2v+2d$ y $b(Fh(i,v,d))=b(2i,v,2d)=2i+2v+2d$; en la hoja, $2\cdot0=0$. Luego $h$ es un morfismo y $h\circ\operatorname{cata}a=\operatorname{cata}b$. Por [Corolario 11.16](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fold-map), $\operatorname{cata}b$ es la suma después de duplicar cada dato.

**Ejercicio 11.6** ★★★. Demuestra que $\langle\operatorname{cata}a,\operatorname{cata}b\rangle=\operatorname{cata}\langle a\circ F\pi_1,\;b\circ F\pi_2\rangle$ y úsalo para calcular en un recorrido el promedio de $[3,1,4,1,5]$.

**Pista.** Comprueba que la pareja es un morfismo, componente a componente, y usa [Proposición 11.14](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-cata-unico).

**Solución.** Sea $h=\langle\operatorname{cata}a,\operatorname{cata}b\rangle$. Entonces $\pi_1h\,\text{in}=a\,F(\operatorname{cata}a)=a\,F\pi_1\,Fh$ y $\pi_2h\,\text{in}=b\,F\pi_2\,Fh$. Por la unicidad del producto, $h\,\text{in}=\langle a\,F\pi_1,b\,F\pi_2\rangle\,Fh$, y por la unicidad del cata, $h$ es ese catamorfismo. Con la suma y la longitud, la pareja en $[3,1,4,1,5]$ es $(14,5)$: promedio $2{,}8$.

**Ejercicio 11.7** ★★★. El espejo de un árbol es $\operatorname{cata}(\text{in}\circ\sigma)$, con $\sigma(i,v,d)=(d,v,i)$ y la hoja fija. Demuestra que el espejo del espejo es la identidad.

**Pista.** Comprueba que el espejo es un morfismo de $(\mu F,\text{in}\circ\sigma)$ en $(\mu F,\text{in})$ y usa la fusión.

**Solución.** Sea $e$ el espejo: $e\,\text{in}=\text{in}\,\sigma\,Fe$. Como $\sigma$ es natural, $\sigma\,Fe=Fe\,\sigma$, y $\sigma\circ\sigma=\operatorname{id}$. Entonces $e\,\text{in}\,\sigma=\text{in}\,\sigma\,Fe\,\sigma=\text{in}\,\sigma\sigma\,Fe=\text{in}\,Fe$: es un morfismo de $(\mu F,\text{in}\,\sigma)$ a $(\mu F,\text{in})$. Por [Teorema 11.15](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fusion), $e\circ e=e\circ\operatorname{cata}(\text{in}\,\sigma)=\operatorname{cata}(\text{in})=\operatorname{id}$.

**Ejercicio 11.8** ★★★. Demuestra que en una coálgebra final $(\nu F,\text{out})$, la flecha $\text{out}$ es un isomorfismo.

**Pista.** Dualiza la demostración de Lambek: $(F\nu F,F\,\text{out})$ es una coálgebra.

**Solución.** Hay un único $h:F\nu F\to\nu F$ con $\text{out}\circ h=Fh\circ F\,\text{out}$. $\text{out}$ es un morfismo de $(\nu F,\text{out})$ en $(F\nu F,F\text{out})$, así que $h\circ\text{out}$ es un morfismo de la final en sí misma y por tanto es $\operatorname{id}$. Entonces $\text{out}\circ h=Fh\circ F\text{out}=F(h\circ\text{out})=\operatorname{id}$.

**Ejercicio 11.9** ★★☆. Comprueba que $WX=E\times X$, con $\varepsilon(e,x)=x$ y $\delta(e,x)=(e,(e,x))$, es una comónada.

**Pista.** Escribe las tres igualdades de [(11.6)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-comonada) sobre un elemento $(e,x)$.

**Solución.** $\varepsilon_{W}\delta(e,x)=\varepsilon(e,(e,x))=(e,x)$. $W\varepsilon\,\delta(e,x)=(e,\varepsilon(e,x))=(e,x)$. $\delta_W\delta(e,x)=(e,(e,(e,x)))=W\delta\,\delta(e,x)$. Es la comónada del **entorno**: un valor junto a una configuración que se puede leer en cualquier momento.

## Con la IA

### Prompt para la IA: Ayúdame a escribir álgebras

```
Dame un problema sobre un árbol o una lista (por ejemplo, «está ordenado» o «la mayor profundidad de un dato dado») y pregúntame cuál es el portador y el álgebra. Si el resultado de un nodo no se puede calcular de los resultados de sus hijos, no me des la solución: pregúntame qué dato extra debe devolver cada hijo.
```

### Prompt para la IA: Revisa mi teorema gratis

```
Te paso una firma polimórfica y la ley que creo que se deduce de ella. Comprueba cuál es el funtor de la entrada y el de la salida, si hay parámetros contravariantes o restricciones, y dame un contraejemplo si la ley es falsa.
```

## La idea clave

Un tipo recursivo no es una construcción ingeniosa del lenguaje: es la solución más pequeña de $X\cong FX$, y la «más pequeña» tiene una propiedad precisa, de la que sale todo. Recorrer es la única flecha; las leyes de fusión son la unicidad; y lo que no termina es el dual, la coálgebra final. **Un tipo recursivo es un álgebra inicial, y toda función definida por recursión estructural es su único morfismo a otra álgebra.**

## Pruébate

### Pruébate

- **¿Qué dice el lema de Lambek?**
  Respuesta: La estructura $\text{in}$ de un álgebra inicial es un isomorfismo.
- **¿Por qué $\mathcal P$ no tiene álgebra inicial?**
  Respuesta: Lambek daría $\mathcal P(\mu)\cong\mu$, contra Cantor.
- **¿Qué se necesita para escribir $h\circ\operatorname{cata}(a)=\operatorname{cata}(b)$?**
  Respuesta: Que $h$ sea un morfismo de álgebras: $h\circ a=b\circ Fh$.
- **¿Cuántas funciones naturales $a\to a$ hay en $\mathbf{Set}$?**
  Respuesta: Una, la identidad.
- **¿Qué son $\mu F$ y $\nu F$ para $A\times X$?**
  Respuesta: El vacío y los flujos $A^{\mathbb N}$.
- **¿Por qué `sort` no es natural para toda función?**
  Respuesta: Porque mira el orden; conmuta solo con las que lo conservan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un esquema de recursión más fuerte que `cata`, como el paramorfismo, y cuándo hace falta?
   Pista: busca «paramorphism recursion schemes».
2. ¿Cómo garantiza un comprobador de totalidad que una definición recursiva termina, y en qué se diferencia de la productividad?
   Pista: busca «productivity corecursion guarded».
3. ¿Qué dice el teorema de coincidencia de límites y colímites de Smyth y Plotkin sobre los tipos recursivos?
   Pista: busca «limit colimit coincidence domain theory».
4. ¿Qué es la bisimulación (*bisimulation*) y cómo se usa para probar que dos flujos son iguales?
   Pista: busca «coinduction bisimulation streams».
5. ¿Cómo cambian los teoremas gratis cuando el lenguaje tiene `seq`?
   Pista: busca «free theorems in the presence of seq».

## Para saber más

### Para saber más

- [Theorems for free! (Wadler)](https://homepages.inf.ed.ac.uk/wadler/topics/parametricity.html) · la página del autor sobre parametricidad, con el artículo de 1989, en inglés
- [Initial algebra of an endofunctor, nLab](https://ncatlab.org/nlab/show/initial+algebra+of+an+endofunctor) · definición, Lambek y el teorema de Adámek, en inglés
- [F-coalgebra](https://en.wikipedia.org/wiki/F-coalgebra) · coálgebras y coálgebra final, en inglés
- [Functional Programming with Bananas, Lenses, Envelopes and Barbed Wire](https://maartenfokkinga.github.io/utwente/mmf91m.pdf) · Meijer, Fokkinga y Paterson, donde se nombran cata y ana, en inglés
- [Hask, en la wiki de Haskell](https://wiki.haskell.org/Hask) · por qué los tipos de Haskell no son del todo una categoría, en inglés
- [Comonad, nLab](https://ncatlab.org/nlab/show/comonad) · definición y ejemplos, en inglés
- [Data.Functor.Foldable](https://hackage.haskell.org/package/recursion-schemes/docs/Data-Functor-Foldable.html) · la documentación de recursion-schemes, en inglés

---

# Categorías en topología algebraica

*¿Se puede alisar un disco de goma entero sobre su borde sin romperlo y sin mover el borde? La respuesta es no, y la razón cabe en una línea de álgebra: la identidad de los enteros no puede pasar por el grupo de un solo elemento. Para llegar a esa línea hace falta un funtor que convierta espacios en grupos y funciones continuas en homomorfismos. Este capítulo lo construye, calcula el grupo del círculo con todos los detalles, pega grupos como se pegan espacios y termina con la homología.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html.

El material de Matemática está en proceso de curado: puede tener errores.

La teoría de categorías nació aquí, para decir con precisión que ciertas construcciones de grupos a partir de espacios son **naturales** ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)). La topología algebraica es el mejor ejemplo de lo que puede hacer un [funtor](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html).

## La idea: convertir espacios en grupos y funciones continuas en homomorfismos

> **Imagínalo así.** A simple vista, dos piezas que se pueden estirar y doblar engañan. Para saber que no son la misma, conviene medir algo que no cambie al estirar ni doblar, por ejemplo cuántos agujeros atraviesan cada una. Si las medidas difieren, las piezas son distintas. Un invariante topológico es esa medida, y aquí la medida no es un número sino un grupo, con la ventaja de que también mide **las funciones** entre las piezas.

Un **invariante** (*invariant*), como el número de componentes, asigna un dato a cada espacio. Un funtor pide más: a cada función continua $f:X\to Y$ le asigna un homomorfismo $Ff:FX\to FY$, respetando composiciones e identidades. De eso se sigue la herramienta de todo el capítulo:

$$
\begin{gathered}r\circ i=\operatorname{id}_A\quad\text{(espacios)}\\ \Longrightarrow\quad Fr\circ Fi=\operatorname{id}_{FA}\quad\text{(grupos)}\end{gathered}\tag{12.1}
$$

Un diagrama que existe entre espacios tiene que existir entre grupos. Si entre grupos es imposible, entre espacios también lo es. Los funtores conservan isomorfismos, secciones y retracciones ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)), así que dos espacios homeomorfos dan grupos isomorfos y, si los grupos no son isomorfos, los espacios no son homeomorfos.

*Diagrama: **El puente entre los dos mundos.** Arriba, espacios con un punto marcado y funciones continuas; abajo, grupos y homomorfismos. El funtor $\pi_1$ lleva cada espacio a un grupo y cada función a un homomorfismo, de modo que un triángulo conmutativo de espacios se vuelve un triángulo conmutativo de grupos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-1))

Un **espacio con punto base** (*pointed space*) $(X,x_0)$ es un [espacio topológico](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) con un punto elegido; una flecha $f:(X,x_0)\to(Y,y_0)$ es una función continua con $f(x_0)=y_0$. Con la composición habitual forman la categoría $\mathbf{Top}_*$.

## Homotopía de caminos y el grupoide fundamental (los espacios y los cocientes están en Topología)

Un **camino** (*path*) en $X$ de $x$ a $y$ es una función continua $\alpha:[0,1]\to X$ con $\alpha(0)=x$ y $\alpha(1)=y$. Un **lazo** (*loop*) es un camino con $x=y$. La existencia de caminos es la [conexidad por caminos](https://aaramirez.github.io/mate-topologia/07-conexidad.html). Aquí interesa cuándo dos caminos con los mismos extremos se pueden deformar uno en otro sin soltar los extremos.

**Definición 12.1** (homotopía de caminos). Sean $\alpha_0,\alpha_1$ caminos de $x$ a $y$. Una **homotopía de caminos** (*path homotopy*) entre ellos es una función continua $H:[0,1]^2\to X$, escrita $H(s,t)$, con $H(s,0)=\alpha_0(s)$, $H(s,1)=\alpha_1(s)$, $H(0,t)=x$ y $H(1,t)=y$. Se escribe $\alpha_0\simeq\alpha_1$. La variable $s$ recorre el camino y $t$ es el tiempo de la deformación.

*Diagrama: **Una deformación es un cuadrado.** A la izquierda, el cuadrado $[0,1]^2$: el lado de abajo es el camino inicial, el de arriba el final, y los lados verticales van enteros a los extremos $x$ e $y$. A la derecha, la imagen en el espacio: una familia de caminos que se desliza de $\alpha_0$ a $\alpha_1$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-2))

Se usa sin comentario el **lema del pegado**: si $A$ y $B$ son cerrados con $A\cup B$ todo el dominio y $f$ es continua en $A$ y en $B$, es continua en todo el dominio.

**Proposición 12.2** (es una relación de equivalencia). La homotopía de caminos de $x$ a $y$ es reflexiva, simétrica y transitiva. La clase de $\alpha$ se escribe $[\alpha]$.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-equivalencia).** Reflexiva: $H(s,t)=\alpha(s)$. Simétrica: si $H$ va de $\alpha_0$ a $\alpha_1$, $H(s,1-t)$ va de $\alpha_1$ a $\alpha_0$. Transitiva: si $H$ va de $\alpha_0$ a $\alpha_1$ y $K$ de $\alpha_1$ a $\alpha_2$, pon $L(s,t)=H(s,2t)$ para $t\le\tfrac12$ y $L(s,t)=K(s,2t-1)$ para $t\ge\tfrac12$. En $t=\tfrac12$ las dos valen $\alpha_1(s)$, así que $L$ es continua por el pegado, y deja fijos los extremos. $\blacksquare$

∎

Dos caminos se recorren seguidos. Si $\alpha$ va de $x$ a $y$ y $\beta$ de $y$ a $z$, la **concatenación** (*concatenation*) $\alpha\cdot\beta$ va de $x$ a $z$: es $\alpha(2s)$ para $s\le\tfrac12$ y $\beta(2s-1)$ para $s\ge\tfrac12$.

**Observación 12.3** (el orden de la concatenación). En este curso $\alpha\cdot\beta$ recorre **primero $\alpha$ y después $\beta$**, como en casi toda la topología, mientras que $g\circ f$ aplica primero $f$. En el grupoide que viene, la clase de un camino de $x$ a $y$ es una flecha $x\to y$ y la composición se define por

$$
[\beta]\circ[\alpha]=[\alpha\cdot\beta].\tag{12.2}
$$

Es la misma regla $g\circ f$: primero la flecha de la derecha.

La concatenación no es asociativa como función, porque $(\alpha\cdot\beta)\cdot\gamma$ gasta la mitad del tiempo en $\gamma$ y $\alpha\cdot(\beta\cdot\gamma)$ solo un cuarto. Lo es salvo homotopía, y un solo lema lo explica.

**Lema 12.4** (cambiar la velocidad no cambia la clase). Si $\varphi:[0,1]\to[0,1]$ es continua con $\varphi(0)=0$ y $\varphi(1)=1$, entonces $\alpha\circ\varphi\simeq\alpha$.

**Demostración · [Lema 12.4](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-reparam).** $H(s,t)=\alpha\big((1-t)\varphi(s)+ts\big)$. El argumento está en $[0,1]$ porque es un promedio de dos puntos de $[0,1]$. Para $t=0$ es $\alpha\circ\varphi$, para $t=1$ es $\alpha$, y en $s=0$ y $s=1$ el argumento es $0$ y $1$. $\blacksquare$

∎

**Teorema 12.5** (el grupoide fundamental). Para todo espacio $X$ hay una categoría $\Pi_1(X)$ cuyos objetos son los puntos de $X$ y cuyas flechas $x\to y$ son las clases de homotopía de caminos de $x$ a $y$, con la composición [(12.2)](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#eq:cat12-orden). Todas sus flechas son isomorfismos.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-grupoide).** **La composición está bien definida.** Si $H$ es una homotopía de $\alpha$ a $\alpha'$ y $K$ de $\beta$ a $\beta'$, la función que vale $H(2s,t)$ para $s\le\tfrac12$ y $K(2s-1,t)$ para $s\ge\tfrac12$ es continua (en $s=\tfrac12$ ambas valen $y$) y deforma $\alpha\cdot\beta$ en $\alpha'\cdot\beta'$.

**Asociatividad.** $(\alpha\cdot\beta)\cdot\gamma=(\alpha\cdot(\beta\cdot\gamma))\circ\varphi$, donde $\varphi$ es lineal a trozos con $\varphi(0)=0$, $\varphi(\tfrac14)=\tfrac12$, $\varphi(\tfrac12)=\tfrac34$ y $\varphi(1)=1$. Se comprueba en cada tramo: $[0,\tfrac14]$ recorre $\alpha$, $[\tfrac14,\tfrac12]$ recorre $\beta$ y $[\tfrac12,1]$ recorre $\gamma$ a ambos lados. El lema [Lema 12.4](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-reparam) da la homotopía.

**Identidades.** Sea $c_x$ el camino constante. $c_x\cdot\alpha=\alpha\circ\varphi$ con $\varphi(s)=\max(0,2s-1)$, y $\alpha\cdot c_y=\alpha\circ\psi$ con $\psi(s)=\min(2s,1)$.

**Inversas.** Sea $\bar\alpha(s)=\alpha(1-s)$. La función $H(s,t)=\alpha\big(2s(1-t)\big)$ para $s\le\tfrac12$ y $\alpha\big((2-2s)(1-t)\big)$ para $s\ge\tfrac12$ deforma $\alpha\cdot\bar\alpha$ en $c_x$: en $t=0$ es $\alpha\cdot\bar\alpha$, en $t=1$ es constante igual a $x$, en $s=\tfrac12$ las dos fórmulas dan $\alpha(1-t)$, y los extremos quedan en $x$. Cambiando $\alpha$ por $\bar\alpha$ se obtiene $\bar\alpha\cdot\alpha\simeq c_y$. Así $[\bar\alpha]$ es inversa de $[\alpha]$. $\blacksquare$

∎

Una categoría en la que todas las flechas son isomorfismos se llama **grupoide** (*groupoid*). Un grupo es un grupoide con un solo objeto; $\Pi_1(X)$ tiene tantos objetos como puntos.

**Definición 12.6** (grupo fundamental). El **grupo fundamental** (*fundamental group*) de $(X,x_0)$ es el grupo de automorfismos de $x_0$ en $\Pi_1(X)$:

$$
\pi_1(X,x_0)=\operatorname{Aut}_{\Pi_1(X)}(x_0).
$$

Sus elementos son las clases de lazos en $x_0$, con $[\beta]\circ[\alpha]=[\alpha\cdot\beta]$ y neutro $[c_{x_0}]$.

Muchos libros usan el producto $[\alpha][\beta]=[\alpha\cdot\beta]$: es el grupo **opuesto** al nuestro, isomorfo a él por $g\mapsto g^{-1}$, así que las presentaciones y los cálculos no cambian. En las palabras de lazos de más abajo se escribe el orden en que se recorren.

*Diagrama: **Dos órdenes, la misma cosa.** Arriba, dos caminos $\alpha:x\to y$ y $\beta:y\to z$ y su concatenación $\alpha\cdot\beta$, que recorre primero $\alpha$. Abajo, las mismas clases como flechas del grupoide, donde la composición se escribe $[\beta]\circ[\alpha]$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-3))

En $\mathbb R^n$, o en cualquier conjunto **convexo** (*convex*), dos caminos con los mismos extremos son homótopos por la línea recta $H(s,t)=(1-t)\alpha_0(s)+t\,\alpha_1(s)$. Por eso $\Pi_1$ tiene una sola flecha entre cada par de puntos y $\pi_1$ es trivial.

> **Laboratorio interactivo: Caminos que se deforman: arrastra un lazo en el plano con agujeros y mira cuándo se puede contraer y cuándo no**
>
> Arrastra los puntos del lazo (o enfoca uno y usa las flechas del teclado). El cuadrado es el punto base y no se mueve. La lectura traduce el lazo a una palabra, recorriéndolo desde el punto base: cada vez que cruza hacia la izquierda la línea punteada de un agujero se anota su letra, $a$ o $b$ (ese es el sentido positivo, contrario a las agujas del reloj); si la cruza hacia la derecha, la letra con exponente $-1$. Luego se cancelan los pares $xx^{-1}$. Si mueves un punto y un lado pasa sobre un agujero, se avisa: ese movimiento no es una deformación. El deslizador «encoger» prueba a contraer el lazo hacia el punto base. Prueba los cuatro lazos de ejemplo, en particular el último.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-1

El laboratorio calcula con una afirmación que se justifica después, con van Kampen: el plano menos $k$ puntos tiene por grupo fundamental el [grupo libre](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) en $k$ letras. El cuarto ejemplo muestra algo que el número de vueltas no ve: se enreda alrededor de dos agujeros con vuelta total **cero** alrededor de cada uno, y sin embargo su palabra $a\,b\,a^{-1}b^{-1}$ no es trivial. El grupo recuerda el orden de los giros; los números solo recuerdan cuántos hubo.

## El grupo fundamental como funtor; el del círculo es Z, con demostración por levantamiento

**Proposición 12.7** (funtorialidad). Una función continua $f:X\to Y$ induce un funtor $\Pi_1f:\Pi_1X\to\Pi_1Y$, con $x\mapsto f(x)$ y $[\alpha]\mapsto[f\circ\alpha]$, y por tanto un homomorfismo $f_*:\pi_1(X,x_0)\to\pi_1(Y,f(x_0))$. Además $(\operatorname{id})_*=\operatorname{id}$ y $(g\circ f)_*=g_*\circ f_*$. Así, $\pi_1:\mathbf{Top}_*\to\mathbf{Grp}$ y $\Pi_1:\mathbf{Top}\to\mathbf{Grpd}$ (grupoides y funtores) son funtores.

**Demostración · [Proposición 12.7](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-funtor).** Si $H$ es una homotopía de $\alpha$ a $\alpha'$, $f\circ H$ lo es de $f\circ\alpha$ a $f\circ\alpha'$: está bien definido. Como $f\circ(\alpha\cdot\beta)=(f\circ\alpha)\cdot(f\circ\beta)$ y $f\circ c_x=c_{f(x)}$, respeta composición e identidades. Las igualdades $(g\circ f)\circ\alpha=g\circ(f\circ\alpha)$ e $\operatorname{id}\circ\alpha=\alpha$ dan la funtorialidad en $f$. $\blacksquare$

∎

El punto base importa, pero solo por componentes. Si $\gamma$ va de $x$ a $y$, la flecha $[\gamma]$ es un isomorfismo de $\Pi_1X$, y $g\mapsto[\gamma]\circ g\circ[\gamma]^{-1}$ es un isomorfismo $\pi_1(X,x)\cong\pi_1(X,y)$. En un espacio conexo por caminos se puede escribir $\pi_1(X)$, con la advertencia de que el isomorfismo depende de $\gamma$: dos elecciones difieren en una conjugación.

Sea $S^1=\{z\in\mathbb C:|z|=1\}$ y

$$
\begin{gathered}p:\mathbb R\to S^1,\qquad p(t)=e^{2\pi it},\\ p(t)=(\cos 2\pi t,\ \operatorname{sen}2\pi t).\end{gathered}\tag{12.3}
$$

Se tiene $p(t)=p(t')$ exactamente cuando $t-t'\in\mathbb Z$, y $p(t+n)=p(t)$. La idea es deshacer un lazo del círculo sobre la recta, donde no hay agujeros.

*Diagrama: **La recta enrollada sobre el círculo.** Arriba, la recta dibujada como una hélice; abajo, el círculo. La función $p$ baja en vertical. Sobre un arco abierto $U$ del círculo hay una pila de copias disjuntas, una por cada entero, y cada copia va a $U$ de forma biyectiva.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-4))

**Lema 12.8** (sobre cada arco hay hojas). Sea $z_0=p(t_0)$ y $U=S^1\setminus\{-z_0\}$. Entonces $p^{-1}(U)$ es la unión disjunta de los intervalos abiertos $V_n=(t_0+n-\tfrac12,\ t_0+n+\tfrac12)$, $n\in\mathbb Z$, y cada $p:V_n\to U$ es un homeomorfismo.

**Demostración · [Lema 12.8](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-hojas).** $p(t)=-z_0$ justo cuando $t-t_0-\tfrac12\in\mathbb Z$, de donde sale la primera afirmación. En $S^1\setminus\{-1\}$ la función $\operatorname{Arg}(x+iy)=2\arctan\dfrac{y}{1+x}$ es continua, toma valores en $(-\pi,\pi)$ y cumple $e^{i\operatorname{Arg}w}=w$, porque si $w=\cos\theta+i\,\operatorname{sen}\theta$ con $|\theta|<\pi$ entonces $y/(1+x)=\tan(\theta/2)$. Así, la inversa de $p|_{V_n}$ es $z\mapsto t_0+n+\operatorname{Arg}(z/z_0)/2\pi$, continua. $\blacksquare$

∎

Un **levantamiento** (*lift*) de $F:Y\to S^1$ es $\tilde F:Y\to\mathbb R$ continua con $p\circ\tilde F=F$.

**Lema 12.9** (unicidad de los levantamientos). Si $Y$ es [conexo](https://aaramirez.github.io/mate-topologia/07-conexidad.html) y $\tilde F,\hat F$ son levantamientos de $F$ que coinciden en un punto, son iguales.

**Demostración · [Lema 12.9](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-unico).** Como $p\tilde F=p\hat F$, la función $h=\tilde F-\hat F$ toma valores enteros. Es continua en un conexo, así que es constante, y vale $0$ en el punto de coincidencia. $\blacksquare$

∎

Para la existencia hay que partir el dominio en trozos pequeños que caigan en un arco con hojas. La [compacidad](https://aaramirez.github.io/mate-topologia/08-compacidad.html) garantiza el tamaño.

**Lema 12.10** (número de Lebesgue). Sea $K$ un espacio métrico compacto y $\{W_1,W_2\}$ un cubrimiento por abiertos. Existe $\delta>0$ (**número de Lebesgue**, *Lebesgue number*) tal que todo subconjunto de diámetro menor que $\delta$ está contenido en $W_1$ o en $W_2$.

**Demostración · [Lema 12.10](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-lebesgue).** Si no, para cada $n\ge1$ hay un conjunto $S_n$ de diámetro menor que $1/n$ que no cabe en ninguno; toma $x_n\in S_n$. Por compacidad secuencial, una subsucesión $x_{n_k}$ converge a $x$. Ese $x$ está en algún $W_j$, que contiene una bola de centro $x$ y radio $r$. Para $k$ grande, $d(x_{n_k},x)<r/2$ y $1/n_k<r/2$, así que todo $S_{n_k}$ está a menos de $r$ de $x$, dentro de $W_j$: contradicción. $\blacksquare$

∎

El cubrimiento será siempre el mismo: $U_+=S^1\setminus\{-1\}$ y $U_-=S^1\setminus\{1\}$, que juntos cubren el círculo y a los que se aplica [Lema 12.8](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-hojas).

**Teorema 12.11** (levantamiento de caminos). Sea $\gamma:[0,1]\to S^1$ un camino y $t_0\in\mathbb R$ con $p(t_0)=\gamma(0)$. Hay un único levantamiento $\tilde\gamma$ con $\tilde\gamma(0)=t_0$.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-caminos).** La unicidad es [Lema 12.9](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-unico), porque $[0,1]$ es conexo. Existencia: sea $\delta$ un número de Lebesgue de $\{\gamma^{-1}U_+,\gamma^{-1}U_-\}$ y $0=s_0<s_1<\dots<s_N=1$ con $s_k-s_{k-1}<\delta$. Se define $\tilde\gamma$ tramo a tramo. Supón $\tilde\gamma$ definido en $[0,s_{k-1}]$. El tramo $I_k=[s_{k-1},s_k]$ cumple $\gamma(I_k)\subseteq U$, con $U$ uno de los dos arcos. El punto $\tilde\gamma(s_{k-1})$ está en $p^{-1}U$, o sea en exactamente una hoja $V$. Pon $\tilde\gamma=(p|_V)^{-1}\circ\gamma$ en $I_k$. Coincide en $s_{k-1}$ con lo ya definido, así que por el pegado $\tilde\gamma$ es continuo en $[0,s_k]$. $\blacksquare$

∎

**Teorema 12.12** (levantamiento de homotopías). Sea $H:[0,1]^2\to S^1$ continua y $t_0$ con $p(t_0)=H(0,0)$. Hay un único levantamiento $\tilde H$ con $\tilde H(0,0)=t_0$.

**Demostración · [Teorema 12.12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-homotopias).** La unicidad es otra vez [Lema 12.9](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-unico). Existencia: toma $\delta$ para $\{H^{-1}U_+,H^{-1}U_-\}$ y divide el cuadrado en $N\times N$ cuadritos de diámetro menor que $\delta$. Recórrelos fila por fila desde abajo y de izquierda a derecha, $R_1,R_2,\dots$. En $R_1$ se define como en los caminos, con la hoja que contiene a $t_0$. Para $R_{k+1}$, la parte $A$ que ya está definida es su lado izquierdo, su lado inferior o la unión de ambos: es **conexa**. Elige un punto $a\in A$ (una esquina), el arco $U$ que contiene a $H(R_{k+1})$ y la hoja $V$ que contiene a $\tilde H(a)$, y sea $G=(p|_V)^{-1}\circ H$ en $R_{k+1}$. En $A$, tanto $G$ como $\tilde H$ son levantamientos de $H$ que coinciden en $a$; por [Lema 12.9](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-unico) coinciden en todo $A$. El pegado extiende $\tilde H$ a $R_1\cup\dots\cup R_{k+1}$. $\blacksquare$

∎

*Diagrama: **La demostración en una cuadrícula.** El cuadrado partido en cuadritos con diámetro menor que el número de Lebesgue, numerados en el orden en que se levantan. Al llegar a uno nuevo, lo ya levantado lo toca en una L conexa, y por eso basta elegir la hoja en una sola esquina.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-5))

Cada lazo $\gamma$ en $1$ tiene un entero: se levanta empezando en $0$ y, como $p(\tilde\gamma(1))=1$, el final $\tilde\gamma(1)$ es un entero, el **grado** (*degree*) o **número de vueltas** (*winding number*) $\deg\gamma$.

> **Laboratorio interactivo: El número de vueltas: dibuja un lazo alrededor del origen y mira el levantamiento a la recta y su entero**
>
> Elige un lazo de ejemplo o dibuja uno con el dedo o el ratón (se cierra solo). La curva de abajo es el levantamiento $\tilde\gamma$, medido en vueltas. Mueve el deslizador $s$: el punto rojo recorre el lazo y la curva a la vez. «Otra semilla» genera lazos al azar.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-2

**Teorema 12.13** (el grupo fundamental del círculo). $\deg:\pi_1(S^1,1)\to\mathbb Z$ está bien definido y es un isomorfismo de grupos.

**Demostración · [Teorema 12.13](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-circulo).** **Bien definido.** Sea $H$ una homotopía de lazos de $\gamma_0$ a $\gamma_1$ en $1$, y $\tilde H$ su levantamiento con $\tilde H(0,0)=0$. Como $H(0,t)=1$, la función $t\mapsto\tilde H(0,t)$ es continua y entera, luego constante igual a $0$. Igual, $H(1,t)=1$ hace que $\tilde H(1,t)$ sea una constante $n$. Entonces $\tilde H(\cdot,0)$ y $\tilde H(\cdot,1)$ son levantamientos de $\gamma_0$ y $\gamma_1$ que empiezan en $0$: por unicidad son $\tilde\gamma_0$ y $\tilde\gamma_1$, y ambos terminan en $n$.

**Homomorfismo.** Sean $\alpha,\beta$ lazos y $m=\tilde\alpha(1)$. El camino $\tilde\alpha\cdot(m+\tilde\beta)$ es continuo, porque $m+\tilde\beta(0)=m$; levanta $\alpha\cdot\beta$, porque $p(m+t)=p(t)$; y empieza en $0$. Por unicidad es el levantamiento de $\alpha\cdot\beta$ y termina en $m+\deg\beta$. Así $\deg([\beta]\circ[\alpha])=\deg[\alpha\cdot\beta]=\deg\alpha+\deg\beta$, y como $\mathbb Z$ es conmutativo, el orden no afecta.

**Sobreyectivo.** $\omega_n(s)=p(ns)$ tiene levantamiento $ns$ y grado $n$.

**Inyectivo.** Si $\deg\gamma=0$, $\tilde\gamma$ es un lazo en $0$ en la recta. $\tilde H(s,t)=(1-t)\tilde\gamma(s)$ lo deforma al constante dejando fijos los extremos, y $p\circ\tilde H$ deforma $\gamma$ en $c_1$. Entonces $[\gamma]=1$. $\blacksquare$

∎

La integral $\frac1{2\pi i}\oint dz/z$ calcula el mismo entero para lazos suaves ([variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html)).

### Práctica (en la terminal): ¿Cuántas vueltas da un lazo y cuándo cambia ese número?

Vas a calcular el número de vueltas de polígonos sumando ángulos, a trasladar un círculo hasta que cruce el origen y a deformarlo al azar, una vez evitando el punto y otra cruzándolo. Trabaja en la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado (NumPy se instaló allí).

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Antes de ejecutar, decide: ¿para qué valor del centro, entre $0$ y $3$, cambia el entero del círculo de radio $1$ trasladado?
2. Guarda el programa como `vueltas.py` y ejecútalo con `python vueltas.py`.

```
"""Número de vueltas de un lazo poligonal alrededor de un punto. Uso: python vueltas.py"""
import random
import sys

import numpy as np

sys.stdout.reconfigure(encoding="utf-8")
ORIGEN = np.array([0.0, 0.0])

def cruz(u, v):
    """Componente z del producto vectorial de dos vectores del plano."""
    return u[..., 0] * v[..., 1] - u[..., 1] * v[..., 0]

def vueltas(lazo, p=ORIGEN):
    """Suma los ángulos, entre -180° y 180°, con que se ve cada lado desde p."""
    u = lazo - p
    v = np.roll(u, -1, axis=0)
    angulos = np.arctan2(cruz(u, v), (u * v).sum(axis=1))
    return angulos.sum() / (2 * np.pi)

def circulo(k=1, centro=(0, 0), n=24):
    """Polígono de n lados sobre una circunferencia recorrida k veces."""
    t = 2 * np.pi * k * np.arange(n) / n
    return np.c_[np.cos(t), np.sin(t)] + centro

def en_triangulo(p, a, b, c):
    s = [cruz(b - a, p - a), cruz(c - b, p - b), cruz(a - c, p - c)]
    return min(s) >= 0 or max(s) <= 0

def deformar(lazo, pasos, respetar):
    """Mueve vértices al azar. Con respetar=True rechaza los movimientos que barren el origen."""
    azar = random.Random(2026)
    lazo = lazo.copy()
    vistos, rechazados = set(), 0
    for _ in range(pasos):
        i = azar.randrange(len(lazo))
        nuevo = lazo[i] + [azar.uniform(-0.6, 0.6), azar.uniform(-0.6, 0.6)]
        antes, despues = lazo[i - 1], lazo[(i + 1) % len(lazo)]
        cruza = (en_triangulo(ORIGEN, antes, lazo[i], nuevo)
                 or en_triangulo(ORIGEN, despues, lazo[i], nuevo))
        if respetar and cruza:
            rechazados += 1
            continue
        lazo[i] = nuevo
        vistos.add(int(round(vueltas(lazo))))
    lejos = np.abs(lazo).max()
    return sorted(vistos), rechazados, lejos

if __name__ == "__main__":
    casos = [("círculo", circulo()), ("dos veces", circulo(2)),
             ("al revés", circulo(-1)), ("centrado en (3, 0)", circulo(centro=(3, 0)))]
    for nombre, lazo in casos:
        w = vueltas(lazo)
        print(f"{nombre:20s} suma/2π = {w:+.6f}   vueltas = {int(round(w))}")

    print("\nTrasladar el círculo hacia la derecha:")
    for c in [0, 0.5, 0.9, 0.98, 1.02, 1.5, 3]:
        print(f"  centro ({c}, 0): vueltas = {int(round(vueltas(circulo(centro=(c, 0)))))}")

    for respetar in (True, False):
        vistos, rechazados, lejos = deformar(circulo(), 4000, respetar)
        print(f"\n4000 movimientos, {'sin cruzar' if respetar else 'cruzando'} el origen:")
        print(f"  enteros vistos {vistos}, rechazados {rechazados}, coordenada máxima {lejos:.1f}")
```

La salida (en esta máquina) es:

```
círculo              suma/2π = +1.000000   vueltas = 1
dos veces            suma/2π = +2.000000   vueltas = 2
al revés             suma/2π = -1.000000   vueltas = -1
centrado en (3, 0)   suma/2π = +0.000000   vueltas = 0

Trasladar el círculo hacia la derecha:
  centro (0, 0): vueltas = 1
  centro (0.5, 0): vueltas = 1
  centro (0.9, 0): vueltas = 1
  centro (0.98, 0): vueltas = 1
  centro (1.02, 0): vueltas = 0
  centro (1.5, 0): vueltas = 0
  centro (3, 0): vueltas = 0

4000 movimientos, sin cruzar el origen:
  enteros vistos [1], rechazados 56, coordenada máxima 11.8

4000 movimientos, cruzando el origen:
  enteros vistos [-3, -2, -1, 0, 1, 2], rechazados 0, coordenada máxima 11.8
```

**Qué observar:** el entero cambia solo cuando un lado del polígono pasa por el origen, entre el centro $0{,}98$ y el $1{,}02$. Con $4000$ movimientos al azar que evitan el punto se rechazaron $56$ y el número de vueltas fue siempre $1$, aunque el polígono creció hasta coordenadas de casi $12$. Con los mismos movimientos sin la restricción se vieron los enteros de $-3$ a $2$. Ese invariante es el dato que el funtor conserva.

## Funtorialidad en acción: el teorema del punto fijo de Brouwer en el disco

Sea $D^2=\{x\in\mathbb R^2:|x|\le1\}$ y $S^1$ su borde. Una **retracción** (*retraction*) de $D^2$ sobre el borde sería una continua $r:D^2\to S^1$ con $r\circ i=\operatorname{id}_{S^1}$, donde $i$ es la inclusión. Antes de leer el teorema, intenta construir una.

> **Laboratorio interactivo: Brouwer por funtores: intenta retraer el disco sobre su borde y mira el diagrama de grupos que lo prohíbe**
>
> Tu candidata es proyectar desde un punto $c$: cada $x$ va adonde la semirrecta de $c$ a $x$ toca el borde. Arrastra $c$. Un círculo de centro $q$ y radio $\rho$ dentro del disco se manda por $r$ a un lazo en el borde; cambia $\rho$ y $q$ y sigue el número de vueltas de la imagen. Abajo, el triángulo de grupos con los homomorfismos que tendría una retracción.
>
> El triángulo de abajo es lo que π₁ haría con una retracción r: la composición de i∗ y r∗ tendría que ser la identidad de ℤ.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-3

**Teorema 12.14** (el disco no se retrae sobre su borde). No existe una retracción continua $r:D^2\to S^1$.

**Demostración · [Teorema 12.14](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-noretrae).** Si existiera, $r\circ i=\operatorname{id}_{S^1}$, y por la funtorialidad de $\pi_1$ (con punto base $1$, que $r$ fija) $r_*\circ i_*=\operatorname{id}_{\pi_1S^1}$. Pero $\pi_1(S^1)\cong\mathbb Z$ y $\pi_1(D^2)$ es trivial porque el disco es convexo. La identidad de $\mathbb Z$ se factorizaría por el grupo trivial, es decir, sería constante. Imposible. $\blacksquare$

∎

*Diagrama: **De una función sin puntos fijos a una retracción.** Arriba, la semirrecta que sale de $f(x)$, pasa por $x$ y corta el borde en $r(x)$. Abajo, los dos triángulos: el de espacios, que se vuelve en grupos $\mathbb Z\to0\to\mathbb Z$, donde la composición no puede ser la identidad.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-6))

**Teorema 12.15** (punto fijo de Brouwer). Toda función continua $f:D^2\to D^2$ tiene un punto $x$ con $f(x)=x$.

**Demostración · [Teorema 12.15](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-brouwer).** Supón $f(x)\ne x$ siempre y sea $v=x-f(x)\ne0$. La semirrecta $x+\lambda v$, $\lambda\ge0$, corta el borde donde $|x+\lambda v|^2=1$, una cuadrática $|v|^2\lambda^2+2(x\cdot v)\lambda+|x|^2-1=0$. Como $|x|\le1$, su término independiente es $\le0$ y la raíz no negativa es

$$
\lambda(x)=\frac{-x\cdot v+\sqrt{(x\cdot v)^2+|v|^2(1-|x|^2)}}{|v|^2},
$$

continua en $x$. Define $r(x)=x+\lambda(x)v$, continua y con $|r(x)|=1$. Si $|x|=1$, por Cauchy-Schwarz $x\cdot v=1-x\cdot f(x)\ge0$, con igualdad solo si $f(x)=x$, excluido; entonces la raíz vale $|x\cdot v|=x\cdot v$ y $\lambda=0$, o sea $r(x)=x$. Así $r$ es una retracción, contra [Teorema 12.14](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-noretrae). $\blacksquare$

∎

El mismo argumento en dimensión $1$ usa el funtor «componentes conexas»: no hay retracción de $[0,1]$ sobre sus dos extremos porque no se factoriza la identidad de un conjunto de dos elementos por uno de uno (ejercicio 3). En dimensión $n$ se usa la homología, al final del capítulo.

## Seifert-van Kampen como suma amalgamada de grupos

Si un espacio se arma pegando dos piezas, su grupo fundamental se arma pegando los de las piezas. «Pegar» es la [suma amalgamada](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html) (*pushout*), el colímite de $B\leftarrow C\to A$.

**Teorema 12.16** (Seifert-van Kampen). Sea $X=U\cup V$ con $U$, $V$ abiertos, y $x_0\in U\cap V$. Si $U$, $V$ y $U\cap V$ son conexos por caminos, el cuadrado de homomorfismos inducidos por las inclusiones es una suma amalgamada en $\mathbf{Grp}$:

$$
\pi_1(X)\cong\pi_1(U)\ast_{\pi_1(U\cap V)}\pi_1(V).
$$

No se demuestra aquí; la demostración completa está en el [libro de Hatcher](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html), teorema 1.20. La parte fácil es ver que las imágenes de $\pi_1U$ y $\pi_1V$ generan: se parte un lazo de $X$ con el número de Lebesgue en trozos que caen en $U$ o en $V$. La difícil es que no haya más relaciones que las que impone $U\cap V$. Recuerda que el pegado de grupos es el producto libre (*free product*) $\pi_1U*\pi_1V$ módulo el subgrupo normal generado por $j_*(c)\,k_*(c)^{-1}$ ($j,k$ las inclusiones de $U\cap V$).

*Diagrama: **Cómo calcular un grupo fundamental con van Kampen.** Elegir dos abiertos, comprobar que ellos y su intersección sean conexos por caminos, calcular los tres grupos, escribir las dos imágenes de cada generador de la intersección y poner una relación por generador. Si la intersección no es conexa, se cambia de abiertos o se pasa al grupoide.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-7))

**La figura ocho** (dos círculos unidos en un punto). $U$ es un círculo más un trozo del otro cerca del punto, $V$ al revés. Cada uno se contrae a un círculo ($\pi_1=\mathbb Z$) y la intersección, una cruz, es contraíble (*contractible*: se encoge hasta un punto). Sin relaciones queda el grupo libre $F(a,b)=\mathbb Z*\mathbb Z$, con las palabras reducidas $1,4,12,36,108$ por longitud ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)).

**La esfera** $S^2$. $U$ y $V$ son dos casquetes un poco más grandes que los hemisferios. Son discos, con grupo trivial, y la intersección es un anillo, conexo. El pegado de dos grupos triviales es trivial.

**El toro** $T$, el cuadrado con lados opuestos identificados ([cocientes](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)). Toma $U=T$ menos un punto del centro y $V$ un disco abierto alrededor. $U$ se deforma sobre los lados del cuadrado, que forman una figura ocho: $\pi_1U=F(a,b)$. $V$ es contraíble y $U\cap V$ es un disco sin centro, con $\pi_1=\mathbb Z$. El generador, al deformarse sobre el borde, recorre $a$, luego $b$, luego $a$ al revés, luego $b$ al revés. Queda

$$
\begin{gathered}\pi_1(T)=\langle a,b\mid aba^{-1}b^{-1}\rangle\\ \cong\mathbb Z^2 .\end{gathered}\tag{12.4}
$$

La suma amalgamada con un grupo trivial a un lado es el cociente por el normal que genera la imagen: es el [coecualizador](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html) (*coequalizer*) de grupos. El $\mathbb Z^2$ del toro coincide con el del ejercicio 4. Si se identifican los puntos opuestos del borde de un disco se obtiene el **plano proyectivo** $\mathbb{RP}^2$, y el mismo método da un generador $a$ y la relación $a^2$: $\pi_1=\mathbb Z/2$. Pegando un disco a un círculo dando tres vueltas se obtiene $\mathbb Z/3$.

*Diagrama: **Dos pegados.** Izquierda, la figura ocho, con los dos abiertos coloreados (cada uno es un círculo más un trozo del otro) y la intersección en forma de cruz. Derecha, el cuadrado del toro con sus lados marcados $a$ y $b$, el disco central $V$ y la curva de la intersección que se empuja al borde.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-8))

**Observación 12.17** (La galería). **$\mathbb Z/2*\mathbb Z/3$** (entró en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)): palabras reducidas en $a$ (con $a^2=1$) y en $b,b^2$ (con $b^3=1$). Es el grupo fundamental de la unión en un punto del plano proyectivo y del disco pegado con tres vueltas, por van Kampen con intersección contraíble. Por longitud, de $0$ a $8$ hay $1,3,4,6,8,12,16,24,32$ palabras, y es isomorfo a $\operatorname{PSL}_2(\mathbb Z)$.

> **Laboratorio interactivo: Van Kampen: pega dos espacios por una parte común y mira cómo se pegan sus grupos fundamentales (la figura ocho, el toro)**
>
> Elige el espacio. Se ve el cuadrado de grupos que van Kampen declara suma amalgamada, con las relaciones que salen de la intersección. Escribe una palabra con los botones: se reduce a su forma normal en el grupo resultante. La lectura cuenta las palabras distintas por longitud. La última opción usa un par de abiertos con intersección desconectada.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-4

**¿Y el círculo?** Si $U$ y $V$ son dos arcos abiertos que cubren $S^1$, $U\cap V$ tiene **dos** componentes: la hipótesis falla. De aplicar la fórmula con descuido saldría el grupo trivial, porque $\pi_1U$ y $\pi_1V$ lo son. La versión con grupoides sí funciona: se toman varios puntos base $A$, uno en cada componente de la intersección, y el grupoide $\Pi_1(X,A)$ de caminos entre puntos de $A$. Si $U$, $V$ y $U\cap V$ tienen un punto de $A$ en cada componente, el cuadrado de grupoides es una suma amalgamada (R. Brown; [nLab](https://ncatlab.org/nlab/show/van+Kampen+theorem), en inglés). En el círculo, con $A=\{p,q\}$, $\Pi_1(U,A)$ tiene un isomorfismo $u:p\to q$ (y su inverso), $\Pi_1(V,A)$ otro, $v:p\to q$, y la intersección solo identidades. La suma es el grupoide libre sobre dos flechas paralelas, y $\operatorname{Aut}(p)$ está formado por las potencias de $v^{-1}\circ u$: es $\mathbb Z$, como tenía que ser.

*Diagrama: **El círculo con dos puntos base.** El círculo cubierto por dos arcos que se solapan en dos zonas, con un punto en cada una. Al lado, el grupoide resultante: dos objetos y dos flechas paralelas $u$ y $v$, cuyo lazo $v^{-1}\circ u$ genera $\mathbb Z$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-9))

## La categoría de homotopía y las equivalencias homotópicas

La deformación de caminos se extiende a funciones. $f,g:X\to Y$ son **homótopas** (*homotopic*), $f\simeq g$, si hay $H:X\times[0,1]\to Y$ continua con $H(x,0)=f(x)$ y $H(x,1)=g(x)$. Es de equivalencia, con la misma demostración de [Proposición 12.2](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-equivalencia) sin extremos fijos.

**Proposición 12.18** (la categoría de homotopía). Si $f\simeq f'$ (de $X$ a $Y$) y $g\simeq g'$ (de $Y$ a $Z$), entonces $g\circ f\simeq g'\circ f'$. Por tanto hay una categoría $\mathbf{hTop}$ con los espacios como objetos y las clases de homotopía de funciones como flechas.

**Demostración · [Proposición 12.18](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-htop).** Si $H$ va de $f$ a $f'$ y $K$ de $g$ a $g'$, entonces $(x,t)\mapsto K(H(x,t),t)$ es continua y va de $g\circ f$ a $g'\circ f'$. Las leyes de categoría se heredan de $\mathbf{Top}$. $\blacksquare$

∎

Un isomorfismo en $\mathbf{hTop}$ es una **equivalencia homotópica** (*homotopy equivalence*): $f:X\to Y$ con $g$ tal que $g\circ f\simeq\operatorname{id}_X$ y $f\circ g\simeq\operatorname{id}_Y$. El disco es equivalente a un punto, el anillo y el plano menos un punto al círculo, y el plano menos dos puntos a la figura ocho. No son homeomorfos, pero en $\mathbf{hTop}$ son isomorfos. Que $\Pi_1$ respete esa relación se prueba con [naturalidad](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html).

**Teorema 12.19** (una homotopía es un isomorfismo natural). Si $H$ es una homotopía de $f$ a $g$, los caminos $\eta_x(t)=H(x,t)$ dan un isomorfismo natural $[\eta]:\Pi_1f\Rightarrow\Pi_1g$.

**Demostración · [Teorema 12.19](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-natural).** Cada $\eta_x$ va de $f(x)$ a $g(x)$ y su clase es un isomorfismo del grupoide. Naturalidad en $[\gamma]:x\to y$ significa $[\eta_y]\circ[f\circ\gamma]=[g\circ\gamma]\circ[\eta_x]$, es decir $(f\circ\gamma)\cdot\eta_y\simeq\eta_x\cdot(g\circ\gamma)$. Sea $K(s,t)=H(\gamma(s),t)$ en el cuadrado. El primer camino es la imagen por $K$ del camino «lado de abajo y luego lado derecho» del cuadrado, y el segundo, de «lado izquierdo y luego lado de arriba». Los dos van de $(0,0)$ a $(1,1)$ en un convexo, así que son homótopos, y $K$ transporta esa homotopía. $\blacksquare$

∎

**Corolario 12.20** (invariancia homotópica). Si $f:X\to Y$ es una equivalencia homotópica, $\Pi_1f$ es una equivalencia de categorías y $f_*:\pi_1(X,x)\to\pi_1(Y,f(x))$ es un isomorfismo para todo $x$. Si $f\simeq g$ son de $(X,x_0)$ a $(Y,y_0)$ con $H(x_0,t)=y_0$, entonces $f_*=g_*$.

**Demostración · [Corolario 12.20](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-invariante).** Con $g$ inversa homotópica, [Teorema 12.19](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-natural) da $\Pi_1g\circ\Pi_1f\cong\operatorname{id}$ y $\Pi_1f\circ\Pi_1g\cong\operatorname{id}$: $\Pi_1f$ es una equivalencia, luego fiel y pleno ([cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)), y por eso $f_*$, que es la función entre $\operatorname{Aut}(x)$ y $\operatorname{Aut}(fx)$, es biyectiva. En el caso con punto base fijo, $\eta_{x_0}$ es constante y la naturalidad en un lazo dice $f_*=g_*$. $\blacksquare$

∎

Por eso $\pi_1(S^1)=\mathbb Z$ vale también para el anillo y para el plano sin un punto, y el grupo libre del primer laboratorio es el de la figura ocho (con dos agujeros) y, en general, de un ramo (*wedge*) de $k$ círculos.

## Complejos de cadenas y la homología como funtor, en una mirada

$\pi_1$ solo ve lazos. La esfera tiene un hueco que ningún lazo detecta. La **homología** (*homology*) cuenta huecos de cada dimensión con álgebra lineal. Un **complejo simplicial** (*simplicial complex*) finito es un conjunto de vértices ordenados con una familia de subconjuntos no vacíos, los **símplices** (*simplices*), cerrada bajo subconjuntos no vacíos y con cada $\{v\}$: vértices, aristas, triángulos, tetraedros. Sea $C_n$ el grupo abeliano libre sobre los símplices de dimensión $n$, escritos $[v_0\dots v_n]$ en orden creciente, y el **borde** (*boundary*), con $C_{-1}=0$ y $\partial_0=0$,

$$
\begin{gathered}\partial_n[v_0\dots v_n]\\ =\sum_{i=0}^{n}(-1)^i\,[v_0\dots\widehat{v_i}\dots v_n],\end{gathered}\tag{12.5}
$$

donde el sombrero quita ese vértice. Para una arista, $\partial[v_0v_1]=v_1-v_0$; para un triángulo, $\partial[v_0v_1v_2]=[v_1v_2]-[v_0v_2]+[v_0v_1]$.

**Teorema 12.21** (el borde de un borde es cero). $\partial_{n}\circ\partial_{n+1}=0$.

**Demostración · [Teorema 12.21](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-dd).** En $\partial\partial[v_0\dots v_{n+1}]$ cada cara que quita $v_i$ y $v_j$, con $i<j$, aparece dos veces. Quitando primero $v_j$ (signo $(-1)^j$) y después $v_i$, cuya posición sigue siendo $i$ (signo $(-1)^i$), da $(-1)^{i+j}$. Quitando primero $v_i$ (signo $(-1)^i$) y después $v_j$, que ahora está en la posición $j-1$, da $(-1)^{i+j-1}$. Se cancelan. $\blacksquare$

∎

Un **complejo de cadenas** (*chain complex*) es una sucesión de grupos abelianos $C_n$ y homomorfismos $\partial_n:C_n\to C_{n-1}$ con $\partial\partial=0$. Una **aplicación de cadenas** (*chain map*) $\varphi:C\to C'$ es una familia $\varphi_n$ con $\partial'\varphi_n=\varphi_{n-1}\partial$. Forman una categoría $\mathbf{Ch}$. Los **ciclos** (*cycles*) $Z_n=\ker\partial_n$ contienen a los **bordes** $B_n=\operatorname{im}\partial_{n+1}$, por [Teorema 12.21](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-dd), y la homología es el cociente $H_n=Z_n/B_n$: ciclos que no encierran nada relleno.

**Proposición 12.22** (la homología es un funtor). Para cada $n$, $H_n:\mathbf{Ch}\to\mathbf{Ab}$ es un funtor.

**Demostración · [Proposición 12.22](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-hn).** Sea $\varphi$ una aplicación de cadenas. Si $\partial z=0$, $\partial'\varphi z=\varphi\partial z=0$: ciclos a ciclos. Si $z=\partial c$, $\varphi z=\partial'\varphi c$: bordes a bordes. Entonces $H_n\varphi[z]=[\varphi z]$ está bien definido y es un homomorfismo. Claramente $H_n\operatorname{id}=\operatorname{id}$ y $H_n(\psi\varphi)[z]=[\psi\varphi z]=H_n\psi(H_n\varphi[z])$. $\blacksquare$

∎

Las funciones entre complejos que importan son las **simpliciales** (*simplicial*): mandan vértices a vértices y cada símplice a un símplice. Si además respetan el orden de los vértices, definen $\varphi_\#[v_0\dots v_n]=[f(v_0)\dots f(v_n)]$ si no hay repetidos y $0$ si los hay.

**Proposición 12.23** (inducen aplicaciones de cadenas). $\partial\varphi_\#=\varphi_\#\partial$.

**Demostración · [Proposición 12.23](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-simplicial).** Si $f$ es inyectiva en el símplice, los dos lados son la misma suma término a término. Si no, como $f$ respeta el orden, los repetidos son vecinos, y $\varphi_\#\sigma=0$. Si $f(v_i)=f(v_{i+1})$ es la única coincidencia, en $\varphi_\#\partial\sigma$ sobreviven solo la cara que omite $v_i$ y la que omite $v_{i+1}$, que van al mismo símplice con signos $(-1)^i$ y $(-1)^{i+1}$: suman $0$. Con dos o más coincidencias, toda cara conserva alguna y todo término es $0$. $\blacksquare$

∎

El rango de $H_n$ es el **número de Betti** (*Betti number*) $b_n$. Con coeficientes racionales es pura álgebra lineal: $b_n=\dim C_n-\operatorname{rg}\partial_n-\operatorname{rg}\partial_{n+1}$. Dos triángulos huecos que comparten un lado tienen $4$ vértices y $5$ aristas, $\operatorname{rg}\partial_1=3$ y ningún triángulo, así que $b_0=1$ y $b_1=2$. Al llenar uno de ellos, $\operatorname{rg}\partial_2=1$ y $b_1=1$.

*Diagrama: **Números de Betti de complejos pequeños.** Seis dibujos con $(b_0,b_1,b_2)$: triángulo hueco $(1,1,0)$, lleno $(1,0,0)$, dos huecos con un lado común $(1,2,0)$, uno lleno $(1,1,0)$, tetraedro hueco $(1,0,1)$ y toro de $7$ vértices $(1,2,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-10))

> **Laboratorio interactivo: La homología de un complejo pequeño: elige triángulos y aristas y mira los ciclos que no son bordes**
>
> Elige una plantilla y toca aristas o triángulos para quitarlos o ponerlos (poner un triángulo pone sus lados). La lectura calcula las matrices $\partial_1,\partial_2$, comprueba que su producto es cero y da $b_0,b_1,b_2$. El selector muestra, uno a uno, ciclos que generan $H_1$, resaltados en el dibujo.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-5

Con coeficientes enteros aparece la **torsión** (*torsion*): en $\mathbb{RP}^2$, $H_1=\mathbb Z/2$, que desaparece sobre $\mathbb Q$. Hay un puente con lo anterior (teorema de Hurewicz en grado $1$): para un espacio conexo por caminos, $H_1$ es la [abelianización](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) (*abelianization*) de $\pi_1$. Por eso el toro tiene $b_1=2$ y el plano proyectivo $b_1=0$. Para un espacio cualquiera se usa la homología singular, con símplices $\Delta^n\to X$, que se demuestra invariante por homotopía y coincide con la simplicial en los complejos ([Hatcher](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html), capítulo 2). Con ella, $H_{n-1}(S^{n-1})=\mathbb Z$ para $n\ge2$ y $H_{n-1}(D^n)=0$, y el argumento de Brouwer vale en toda dimensión. En dimensión 2 o menos, la característica de Euler (*Euler characteristic*) $\chi=V-E+F$ es $b_0-b_1+b_2$.

> **En la práctica.** **Análisis topológico de datos.** Dada una nube de puntos, se conectan los que están a distancia menor que $\varepsilon$, se rellena cada símplice cuyos vértices estén todos conectados (**complejo de Vietoris-Rips**, *Vietoris–Rips complex*) y se calcula la homología al variar $\varepsilon$: los huecos que persisten mucho tiempo son señal y los fugaces, ruido (**homología persistente**, *persistent homology*). Las inclusiones entre complejos inducen aplicaciones de cadenas, así que persistencia es, literalmente, funtorialidad. GUDHI (*Geometry Understanding in Higher Dimensions*, [sitio](https://gudhi.inria.fr/)) la implementa en C++ y Python, y [Ripser](https://github.com/Ripser/ripser) la calcula para nubes de puntos. En los asistentes de demostración, [mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/AlgebraicTopology/FundamentalGroupoid/Basic.html) define `FundamentalGroupoid` y el levantamiento de caminos ([`IsCoveringMap.liftPath`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Homotopy/Lifting.html)).

## Ejercicios

**Ejercicio 12.1** ★☆☆. Demuestra que si $X\subseteq\mathbb R^n$ es **estrellado** (*star-shaped*) respecto de $c$ (todo segmento de $c$ a un punto de $X$ está en $X$), entonces $\pi_1(X,c)$ es trivial.

**Pista.** Deforma cada lazo hacia $c$ por segmentos.

**Solución.** Para un lazo $\alpha$ en $c$, $H(s,t)=(1-t)\alpha(s)+tc$ está en $X$ porque es un punto del segmento de $c$ a $\alpha(s)$. Vale $\alpha$ en $t=0$, $c$ en $t=1$ y $c$ en $s=0,1$. Luego $[\alpha]=[c_c]$.

**Ejercicio 12.2** ★☆☆. Calcula $(b_0,b_1,b_2)$ para un cuadrado con sus cuatro lados y una diagonal (a) sin triángulos y (b) con un triángulo lleno.

**Pista.** Cuenta $V$, $E$ y los rangos; $\operatorname{rg}\partial_1=V-b_0$.

**Solución.** $V=4$, $E=5$, conexo, $\operatorname{rg}\partial_1=3$. Sin triángulos, $b_1=5-3=2$: $(1,2,0)$. Con uno, $\operatorname{rg}\partial_2=1$ y $b_1=1$: $(1,1,0)$.

**Ejercicio 12.3** ★★☆. Con el funtor $\pi_0:\mathbf{Top}\to\mathbf{Set}$ (componentes conexas por caminos), demuestra que no hay retracción de $[0,1]$ sobre $\{0,1\}$ y deduce el teorema del punto fijo en $[0,1]$.

**Pista.** Si $f(x)\ne x$ siempre, define $r(x)=0$ o $1$ según el signo de $x-f(x)$.

**Solución.** Una retracción daría $\pi_0r\circ\pi_0i=\operatorname{id}$ en un conjunto de dos elementos que pasa por $\pi_0[0,1]$, de un elemento: imposible. Si $f$ no tiene punto fijo, $r(x)=1$ si $x>f(x)$ y $0$ si $x<f(x)$ es continua (el signo de una continua sin ceros es localmente constante), $r(0)=0$ porque $f(0)>0$ y $r(1)=1$ porque $f(1)<1$: sería una retracción.

**Ejercicio 12.4** ★★☆. Demuestra que $\pi_1(X\times Y,(x_0,y_0))\cong\pi_1(X,x_0)\times\pi_1(Y,y_0)$, y deduce $\pi_1(S^1\times S^1)\cong\mathbb Z^2$.

**Pista.** Una función hacia un producto es continua si y solo si lo son sus componentes. Usa las proyecciones.

**Solución.** Toma $\Phi=\langle(\mathrm{pr}_1)_*,(\mathrm{pr}_2)_*\rangle$, que es homomorfismo por ser la flecha al producto de grupos. Sobreyectiva: dados lazos $\alpha,\beta$, $s\mapsto(\alpha(s),\beta(s))$ es un lazo. Inyectiva: si $H_1,H_2$ contraen las dos componentes, $(H_1,H_2)$ contrae el lazo. Con $X=Y=S^1$, [Teorema 12.13](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-circulo) da $\mathbb Z^2$.

**Ejercicio 12.5** ★★☆. Sea $f_n(z)=z^n$ en $S^1$. Calcula $(f_n)_*$ en $\pi_1(S^1,1)\cong\mathbb Z$ y deduce que $f_2$ no es homótopa a $\operatorname{id}$.

**Pista.** Levanta $f_n\circ\omega_1$.

**Solución.** $f_n\circ\omega_1(s)=p(ns)$, de grado $n$; así $(f_n)_*$ multiplica por $n$. Las funciones $f_2$ e $\operatorname{id}$ fijan $1$. Si $H$ fuera una homotopía de una a otra, los puntos $H(1,t)$ forman un lazo $\mu$, y la naturalidad de [Teorema 12.19](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-natural) dice que $(f_2)_*$ y $\operatorname{id}$ difieren por conjugación con $[\mu]$. Como $\mathbb Z$ es abeliano, $(f_2)_*=\operatorname{id}$, pero $2\ne1$.

**Ejercicio 12.6** ★★☆. El plano proyectivo tiene $\pi_1=\mathbb Z/2$. ¿Existe una retracción de $\mathbb{RP}^2$ sobre el círculo que es la imagen del borde del disco?

**Pista.** ¿Cuántos homomorfismos hay de $\mathbb Z/2$ a $\mathbb Z$?

**Solución.** No: $\operatorname{id}_{\mathbb Z}=r_*i_*$ pasaría por $\mathbb Z/2$, y el único homomorfismo $\mathbb Z/2\to\mathbb Z$ es cero, así que la composición sería cero.

**Ejercicio 12.7** ★★★. Demuestra que todo polinomio $P(z)=z^n+a_{n-1}z^{n-1}+\dots+a_0$ con $n\ge1$ tiene una raíz compleja.

**Pista.** Si no la tuviera, considera los lazos $s\mapsto P(Re^{2\pi is})/|P(Re^{2\pi is})|$ y compara $R=0$ con $R$ enorme.

**Solución.** Sin raíces, $\gamma_R(s)=P(Rp(s))/|P(Rp(s))|$ es continua en $(s,R)$, así que al levantar esa función de $(s,R)$ con [Teorema 12.12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-homotopias) (reescalando el cuadrado) el número $\tilde\gamma_R(1)-\tilde\gamma_R(0)$ es continuo y entero en $R$, luego constante. Para $R=0$ es constante: grado $0$. Para $R>1+\sum|a_k|$, $P_t(z)=z^n+t(a_{n-1}z^{n-1}+\dots+a_0)$ no se anula en $|z|=R$ para $t\in[0,1]$, porque $|z^n|=R^n>\sum|a_k|R^{n-1}\ge t\,|\sum a_kz^k|$. Deformando $t$ de $1$ a $0$, el grado es el de $z^n$, que es $n$. Luego $n=0$: contradicción.

**Ejercicio 12.8** ★★★. Usa van Kampen para calcular $\pi_1$ de un disco con su borde pegado a un círculo dando $m$ vueltas, y verifica que $H_1=\mathbb Z/m$ sobre $\mathbb Z$.

**Pista.** $U$ es el espacio menos el centro del disco; $V$, un disco interior.

**Solución.** $U$ se deforma al círculo ($\pi_1=\mathbb Z=\langle a\rangle$), $V$ es contraíble y $U\cap V$ es un anillo con generador que va a $a^m$ en $U$ y a $1$ en $V$. Por [Teorema 12.16](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-vk), $\pi_1=\langle a\mid a^m\rangle=\mathbb Z/m$. Como ya es abeliano, su abelianización es $\mathbb Z/m=H_1$.

## Con la IA

### Prompt para la IA: Sé mi contraejemplo de van Kampen

```
Voy a proponer una descomposición de un espacio en dos abiertos. Comprueba conmigo, una por una, las hipótesis de Seifert-van Kampen (abiertos, conexos por caminos, intersección conexa por caminos) y, si alguna falla, muéstrame con un grupo concreto qué resultado falso saldría.
```

### Prompt para la IA: Revisa mi cálculo de homología

```
Te daré un complejo simplicial pequeño con sus vértices ordenados. Yo escribiré las matrices de borde y los rangos; corrige signos y rangos, y pídeme que encuentre un ciclo que no sea borde antes de decirme cuál es.
```

## La idea clave

Un funtor de espacios a grupos convierte un problema de topología en uno de álgebra, y lo que el álgebra prohíbe, la topología también. La retracción del disco muere porque $\mathbb Z\to0\to\mathbb Z$ no puede ser la identidad. **Para demostrar que algo no existe entre espacios, basta un funtor y un diagrama que no pueda existir entre grupos.**

## Pruébate

### Pruébate

- **¿En qué orden se recorren los caminos de $\alpha\cdot\beta$?**
  Respuesta: Primero $\alpha$ y después $\beta$; en el grupoide se escribe $[\beta]\circ[\alpha]$.
- **¿Qué hace que $\pi_1(S^1)$ sea $\mathbb Z$ y no solo un invariante vago?**
  Respuesta: Levantar a la recta: el extremo del levantamiento es un entero que no cambia al deformar.
- **¿Qué parte de la demostración usa el número de Lebesgue?**
  Respuesta: Partir el intervalo o el cuadrado en trozos que caigan en un arco con hojas.
- **¿Por qué un disco no se retrae sobre su borde?**
  Respuesta: Porque $\operatorname{id}_{\mathbb Z}$ pasaría por el grupo trivial.
- **¿Qué pide van Kampen de la intersección?**
  Respuesta: Que sea conexa por caminos (o usar grupoides con un punto base por componente).
- **¿Qué es $H_n$?**
  Respuesta: Ciclos de dimensión $n$ módulo bordes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un espacio de cubrimiento en general y cómo generaliza la recta sobre el círculo?
   Pista: busca «covering space fundamental group classification».
2. ¿Qué son los grupos de homotopía superiores $\pi_n$ y por qué cuesta tanto calcularlos para las esferas?
   Pista: busca «homotopy groups of spheres».
3. ¿Cómo se demuestra la parte difícil de van Kampen?
   Pista: busca «Seifert van Kampen proof subdivision of the square».
4. ¿Qué es un complejo CW (*closure-finite, weak topology*: un espacio armado pegando celdas) y por qué calcula grupos fundamentales?
   Pista: busca «CW complex presentation complex».
5. ¿Qué es un código de barras y por qué cambia poco cuando los datos cambian poco?
   Pista: busca «persistence barcode stability».

## Para saber más

### Para saber más

- [Algebraic Topology, de Allen Hatcher](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) · libro completo de acceso libre; el capítulo 1 es el grupo fundamental y el 2 la homología, en inglés
- [Fundamental group](https://en.wikipedia.org/wiki/Fundamental_group) · definición, ejemplos y el círculo, en inglés
- [Seifert-van Kampen theorem](https://en.wikipedia.org/wiki/Seifert%E2%80%93Van_Kampen_theorem) · el enunciado con grupos y con grupoides, en inglés
- [Fundamental groupoid](https://ncatlab.org/nlab/show/fundamental+groupoid) · en el nLab, en inglés
- [Winding number](https://en.wikipedia.org/wiki/Winding_number) · definiciones por levantamiento, integral y algoritmos, en inglés
- [Brouwer fixed-point theorem](https://en.wikipedia.org/wiki/Brouwer_fixed-point_theorem) · pruebas y consecuencias, en inglés
- [Chain complex](https://en.wikipedia.org/wiki/Chain_complex) · complejos de cadenas y aplicaciones, en inglés
- [GUDHI](https://gudhi.inria.fr/) · biblioteca de análisis topológico de datos, en inglés
- [Ripser](https://github.com/Ripser/ripser) · homología persistente de nubes de puntos, en inglés

---

# Categorías monoidales y diagramas de cuerdas

*Componer es poner una cosa después de otra. Los circuitos, los espacios de estados de dos partículas y los experimentos con dos monedas piden además poner una cosa al lado de otra. Una categoría monoidal tiene las dos operaciones, y sus ecuaciones se pueden demostrar deformando dibujos: cuerdas, cajas, cruces y lazos. Este es el último capítulo del curso, y termina mirando hacia atrás y hacia adelante.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html.

El material de Matemática está en proceso de curado: puede tener errores.

En los doce capítulos anteriores la forma principal de juntar flechas fue la composición $g\circ f$. El [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) agregó el producto, que permite hablar de dos cosas a la vez, pero con proyecciones: siempre se puede recuperar cada parte y copiar un dato. Hay situaciones donde «dos cosas a la vez» no permite ni una ni otra. Este capítulo aísla la operación «poner al lado», le pide lo mínimo y descubre que sus ecuaciones se pueden leer en un dibujo.

**Convención de todo el capítulo:** los diagramas de cuerdas se leen **de abajo hacia arriba**; lo que está en paralelo, de izquierda a derecha.

## El producto tensorial abstracto: asociador, unidades y los diagramas de coherencia

> **Imagínalo así.** En una cocina hay recetas en serie (picar y después freír) y en paralelo (mientras hierve el agua, se pela la verdura). «En paralelo» no significa que se mezclen: cada tarea tiene sus ingredientes y su resultado. Y si hay tres tareas, da lo mismo pensar «(las dos primeras) y la tercera» que «la primera y (las otras dos)»: son la misma cocina, descrita con distintos paréntesis. Una categoría monoidal formaliza ese «al lado de» y exige que los cambios de paréntesis no den problemas.

La palabra clave es que $(A\otimes B)\otimes C$ y $A\otimes(B\otimes C)$ casi nunca son **iguales**: son **isomorfos**, por un isomorfismo que hay que dar y que debe ser natural.

**Definición 13.1** (categoría monoidal). Una **categoría monoidal** (*monoidal category*) es una categoría $\mathcal C$ con un funtor $\otimes:\mathcal C\times\mathcal C\to\mathcal C$, el **producto tensorial** (*tensor product*), un objeto $I$, la **unidad** (*unit object*), e isomorfismos naturales

$$
\begin{aligned}\alpha_{A,B,C}&:(A\otimes B)\otimes C\to A\otimes(B\otimes C),\\ \lambda_A&:I\otimes A\to A,\\ \rho_A&:A\otimes I\to A,\end{aligned}\tag{13.1}
$$

el **asociador** (*associator*) y las unidades izquierda y derecha, tales que conmutan el **pentágono**

$$
\begin{aligned}&\alpha_{A,B,C\otimes D}\circ\alpha_{A\otimes B,C,D}\\ &=(\operatorname{id}_A\otimes\alpha_{B,C,D})\\ &\quad\circ\alpha_{A,B\otimes C,D}\\ &\quad\circ(\alpha_{A,B,C}\otimes\operatorname{id}_D)\end{aligned}\tag{13.2}
$$

y el **triángulo**

$$
\begin{gathered}(\operatorname{id}_A\otimes\lambda_B)\circ\alpha_{A,I,B}\\ =\rho_A\otimes\operatorname{id}_B.\end{gathered}\tag{13.3}
$$

Es **estricta** (*strict*) si $\alpha$, $\lambda$ y $\rho$ son identidades.

Que $\otimes$ sea un funtor ya dice mucho. Actúa en objetos y en flechas, y respeta la composición, que en $\mathcal C\times\mathcal C$ se hace componente a componente. De ahí sale la **ley de intercambio** (*interchange law*).

**Teorema 13.2** (ley de intercambio). Para flechas componibles $h:A\to B$, $f:B\to C$, $k:A'\to B'$ y $g:B'\to C'$,

$$
\begin{gathered}(f\otimes g)\circ(h\otimes k)\\ =(f\circ h)\otimes(g\circ k),\end{gathered}\tag{13.4}
$$

y $\operatorname{id}_A\otimes\operatorname{id}_B=\operatorname{id}_{A\otimes B}$.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-intercambio).** En $\mathcal C\times\mathcal C$ es $(f,g)\circ(h,k)=(f\circ h,g\circ k)$. Aplicar el funtor $\otimes$ a los dos lados y usar que respeta la composición da [(13.4)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-intercambio). La identidad de $(A,B)$ es $(\operatorname{id}_A,\operatorname{id}_B)$, y un funtor manda identidades a identidades. $\blacksquare$

∎

**Corolario 13.3** (deslizar). Para $f:A\to B$ y $g:C\to D$,

$$
\begin{aligned}f\otimes g&\\ =(f&\otimes\operatorname{id}_D)\circ(\operatorname{id}_A\otimes g)\\ =(\operatorname{id}_B&\otimes g)\circ(f\otimes\operatorname{id}_C).\end{aligned}\tag{13.5}
$$

**Demostración · [Corolario 13.3](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-deslizar).** En cada igualdad se aplica [(13.4)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-intercambio) y se simplifican las identidades: $(f\circ\operatorname{id}_A)\otimes(\operatorname{id}_D\circ g)=f\otimes g$, y del mismo modo la segunda. $\blacksquare$

∎

Ejemplos de categorías monoidales, todos conocidos:

| $\mathcal C$ | $\otimes$ | $I$ | $\alpha$ |
|---|---|---|---|
| $\mathbf{Set}$ | $\times$ | $\{\ast\}$ | reagrupa |
| $\mathbf{Set}$ | $\sqcup$ | $\varnothing$ | reetiqueta |
| $\mathbf{Vect}_K$ | $\otimes_K$ | $K$ | reagrupa |
| $\mathbf{Mat}_K$ | Kronecker | $1$ | identidad |
| $\mathbf{Rel}$ | $\times$ | $\{\ast\}$ | reagrupa |
| $[\mathcal C,\mathcal C]$ | $\circ$ | $\operatorname{Id}$ | identidad |

En $\mathbf{Mat}_K$ el tensor de objetos es $m\cdot n$; $[\mathcal C,\mathcal C]$ son los endofuntores de $\mathcal C$, con la composición; $\mathbf{Mat}_K$ y $[\mathcal C,\mathcal C]$ son estrictas.

El último conecta con el [cap. 10](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html). Un **monoide** (*monoid object*) en una categoría monoidal es un objeto $M$ con $\mu:M\otimes M\to M$ y $\eta:I\to M$, asociativos y unitarios. En $(\mathbf{Set},\times)$ es un monoide corriente; en los endofuntores con la composición es exactamente una mónada. De ahí la frase «una mónada es un monoide en la categoría de endofuntores».

**Observación 13.4** (La galería). **$\operatorname{Div}(12)$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): los divisores de 12 con una flecha $a\to b$ si $a\mid b$. Es monoidal con $a\otimes b=\operatorname{mcm}(a,b)$ e $I=1$: si $a\mid c$ y $b\mid d$, entonces $\operatorname{mcm}(a,b)\mid\operatorname{mcm}(c,d)$, así que $\otimes$ actúa en flechas. Como hay a lo sumo una flecha entre dos objetos, todo diagrama conmuta: el pentágono y el triángulo salen solos.

En los **cuatro mundos** del curso el producto categórico da una estructura monoidal; el asociador es el reagrupamiento de pares y el pentágono se comprueba mirando elementos. Hazlo en $\mathbf{Set}$: partiendo de $(((a,b),c),d)$, los dos lados de [(13.2)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-pentagono) terminan en $(a,(b,(c,d)))$. El triángulo también: $((a,\ast),b)$ va a $(a,b)$ por los dos caminos.

*Diagrama: **Los cuatro mundos.** En conjuntos, grupos, espacios y tipos, el producto categórico es un tensor. Hay además otro tensor, la suma; en grupos, esa suma es el producto libre del [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html).* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-1))

*Diagrama: **El pentágono.** Las cinco maneras de poner paréntesis a cuatro objetos y los asociadores que las unen. El camino de arriba usa dos pasos y el de abajo, tres: el axioma dice que dan la misma flecha.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-2))

*Diagrama: **Verificar una estructura monoidal.** Cuatro comprobaciones, en orden. El primer «no» es un contraejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-3))

## El teorema de coherencia de Mac Lane: todos los diagramas razonables conmutan

Con cuatro objetos hay cinco paréntesis; con cinco hay 14, unidos por 21 asociadores. ¿Hace falta pedir un axioma nuevo para cada tamaño? No: el pentágono y el triángulo bastan. Es el teorema de **coherencia** (*coherence theorem*).

**Teorema 13.5** (coherencia de Mac Lane). En una categoría monoidal, sean $v$ y $w$ dos expresiones formales hechas de variables, $\otimes$ e $I$. Dos flechas $v\to w$ construidas **formalmente** con $\alpha$, $\lambda$, $\rho$, sus inversas, identidades, $\circ$ y $\otimes$ son iguales al sustituir las variables por objetos cualesquiera.

La demostración (Mac Lane, 1963, con más axiomas sobre la unidad, que Kelly redujo en 1964; también en el capítulo VII de *Categories for the Working Mathematician*) reduce cada expresión a una forma normal con los paréntesis a un lado y muestra, por inducción, que todos los caminos hacia ella coinciden. No la repetimos: [nLab la desarrolla](https://ncatlab.org/nlab/show/coherence+theorem+for+monoidal+categories).

La frase del temario, «todos los diagramas razonables conmutan», hay que leerla con cuidado. «Razonable» quiere decir **formal**: las flechas se construyen a partir de expresiones con variables, no de objetos concretos que por casualidad coinciden.

**Ejemplo 13.6** (una coincidencia que no cuenta). En una categoría puede ocurrir que $(A\otimes A)\otimes A$ y $A\otimes(A\otimes A)$ sean **el mismo objeto** $X$. Entonces $\alpha_{A,A,A}$ y $\operatorname{id}_X$ son dos flechas $X\to X$, y la coherencia no dice que sean iguales, porque $\operatorname{id}_X$ no sale de ninguna expresión formal que vaya de $(a\otimes b)\otimes c$ a $a\otimes(b\otimes c)$. Un argumento de Isbell muestra que en un esqueleto de $\mathbf{Set}$, donde un conjunto infinito numerable $D$ cumple $D\times D=D$, no se puede tomar $\alpha=\operatorname{id}$: forzaría a que funciones arbitrarias $D\to D$ fueran iguales.

Para ver que los axiomas mandan algo, conviene un asociador que no sea el obvio. El ejercicio 3 construye uno con signos: con un asociador que vale $-1$ en una sola terna el pentágono se cumple, y con $-1$ constante falla.

Consecuencia práctica: toda categoría monoidal es equivalente, por un funtor que respeta $\otimes$, a una **estricta** (teorema de estrictificación, *strictification*). Por eso desde ahora escribimos $A\otimes B\otimes C$ sin paréntesis y $I\otimes A=A$, y por eso se pueden dibujar cuerdas, que no saben de paréntesis. Las demostraciones que siguen se hacen en el caso estricto.

**Proposición 13.7** (los escalares conmutan). Las flechas $I\to I$ de una categoría monoidal, los **escalares** (*scalars*), conmutan entre sí.

La idea: en el dibujo, un escalar es una caja sin cuerdas, que puede moverse libremente y pasar por el costado de otra.

**Demostración · [Proposición 13.7](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-escalares).** Sean $s,t:I\to I$. En el caso estricto $s\otimes\operatorname{id}_I=s$ e $\operatorname{id}_I\otimes t=t$. Por [(13.5)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-deslizar), $s\otimes t=(s\otimes\operatorname{id}_I)\circ(\operatorname{id}_I\otimes t)=s\circ t$, y también $s\otimes t=(\operatorname{id}_I\otimes t)\circ(s\otimes\operatorname{id}_I)=t\circ s$. $\blacksquare$

∎

En $\mathbf{Vect}_K$ los escalares $K\to K$ son los números de $K$, y la proposición dice que se multiplican en cualquier orden.

## Categorías monoidales simétricas y trenzadas

> **Imagínalo así.** Dos cintas transportadoras que se cruzan. En una fábrica plana el cruce es un intercambio: si se cruzan dos veces, todo vuelve a como estaba. Con cintas en el espacio, una pasa **por encima** de la otra, y dos cruces seguidos en el mismo sentido dejan las cintas enredadas: no se deshacen sin cortar.

**Definición 13.8** (categoría trenzada y simétrica). Una **trenza** (*braiding*) en una categoría monoidal es un isomorfismo natural $\sigma_{A,B}:A\otimes B\to B\otimes A$ que cumple dos **hexágonos**. El primero mueve $A$ más allá de $B\otimes C$ y el segundo, $A\otimes B$ más allá de $C$:

$$
\begin{aligned}&\alpha_{B,C,A}\circ\sigma_{A,B\otimes C}\circ\alpha_{A,B,C}\\ &\ =(\operatorname{id}_B\otimes\sigma_{A,C})\circ\alpha_{B,A,C}\circ(\sigma_{A,B}\otimes\operatorname{id}_C),\\ &\alpha^{-1}_{C,A,B}\circ\sigma_{A\otimes B,C}\circ\alpha^{-1}_{A,B,C}\\ &\ =(\sigma_{A,C}\otimes\operatorname{id}_B)\circ\alpha^{-1}_{A,C,B}\circ(\operatorname{id}_A\otimes\sigma_{B,C}).\end{aligned}
$$

En el caso estricto los asociadores desaparecen y quedan

$$
\begin{aligned}&\sigma_{A,B\otimes C}\\ &\ =(\operatorname{id}_B\otimes\sigma_{A,C})\circ(\sigma_{A,B}\otimes\operatorname{id}_C),\\ &\sigma_{A\otimes B,C}\\ &\ =(\sigma_{A,C}\otimes\operatorname{id}_B)\circ(\operatorname{id}_A\otimes\sigma_{B,C}).\end{aligned}\tag{13.6}
$$

La categoría es **trenzada** (*braided*). Es **simétrica** (*symmetric*) si además $\sigma_{B,A}\circ\sigma_{A,B}=\operatorname{id}_{A\otimes B}$.

$\mathbf{Set}$, $\mathbf{Vect}_K$ (con $\otimes_K$), $\mathbf{Rel}$ y todos los ejemplos con producto categórico son simétricos, con $\sigma(a,b)=(b,a)$ o $\sigma(u\otimes v)=v\otimes u$. El caso trenzado sin simetría aparece en los grupos cuánticos (*quantum groups*) y en la teoría de nudos. Sale de matrices como la siguiente, sobre $V=K^2$ con la base $e_1\otimes e_1, e_1\otimes e_2, e_2\otimes e_1, e_2\otimes e_2$:

$$
R=\begin{pmatrix}q&0&0&0\\0&0&1&0\\0&1&q-q^{-1}&0\\0&0&0&q\end{pmatrix}.\tag{13.7}
$$

Para $q=1$ es el intercambio. Para $q=2$ cumple $R^2=1{,}5\,R+\operatorname{id}$, que no es la identidad.

La propiedad más famosa de una trenza no es un axioma: se **deduce**.

**Teorema 13.9** (Yang-Baxter). En una categoría trenzada estricta, para todos $A,B,C$,

$$
\begin{aligned}&(\sigma_{B,C}\otimes\operatorname{id}_A)\circ(\operatorname{id}_B\otimes\sigma_{A,C})\\ &\quad\circ(\sigma_{A,B}\otimes\operatorname{id}_C)\\ &=(\operatorname{id}_C\otimes\sigma_{A,B})\circ(\sigma_{A,C}\otimes\operatorname{id}_B)\\ &\quad\circ(\operatorname{id}_A\otimes\sigma_{B,C}).\end{aligned}\tag{13.8}
$$

La idea: el hexágono agrupa dos cruces en uno solo de $A$ con el bloque $B\otimes C$, y la naturalidad deja deslizar $\sigma_{B,C}$ a través de ese cruce.

**Demostración · [Teorema 13.9](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-yb).** Por el primer hexágono, el lado izquierdo es $(\sigma_{B,C}\otimes\operatorname{id}_A)\circ\sigma_{A,B\otimes C}$. La trenza es natural en su segundo argumento, aplicada a $\sigma_{B,C}:B\otimes C\to C\otimes B$:

$$
\begin{gathered}(\sigma_{B,C}\otimes\operatorname{id}_A)\circ\sigma_{A,B\otimes C}\\ =\sigma_{A,C\otimes B}\circ(\operatorname{id}_A\otimes\sigma_{B,C}).\end{gathered}
$$

El primer hexágono, con $B$ y $C$ cambiados, da $\sigma_{A,C\otimes B}=(\operatorname{id}_C\otimes\sigma_{A,B})\circ(\sigma_{A,C}\otimes\operatorname{id}_B)$. Sustituyendo queda el lado derecho. $\blacksquare$

∎

Con un solo objeto $V$ y una matriz $R$ que cumple [(13.8)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-yb), cada palabra en los generadores $\sigma_i$ (cruzar las posiciones $i$ e $i+1$) da una matriz en $V^{\otimes n}$: una representación del **grupo de trenzas** (*braid group*) $B_n$. Las relaciones son $\sigma_1\sigma_2\sigma_1=\sigma_2\sigma_1\sigma_2$ y la conmutación de cruces separados. En una categoría simétrica se agrega $\sigma_i^2=1$ y queda el grupo de permutaciones.

*Diagrama: **Yang-Baxter como dibujo.** Las dos trenzas se deforman una en la otra sin cortar cuerdas; cada cuerda conserva su color y su número. La matriz $R$ comprueba la misma igualdad con números.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-4))

> **Laboratorio interactivo: Trenzas: cruza cuerdas en un diagrama trenzado y compáralo con el caso simétrico, donde cruzar dos veces es no cruzar**
>
> Agrega cruces σ₁ y σ₂ y sus inversos; el primer cruce que agregas queda abajo. La lectura dice si la matriz de la trenza, con $R$ y $V=K^2$, es la identidad, y también si lo es la permutación de las cuerdas, que es todo lo que ve el caso simétrico. Cambia $q$ y observa qué pasa cuando vale 1. Matrices distintas prueban que las trenzas son distintas; matrices iguales no prueban que lo sean.
>
> Las cuerdas se leen de abajo hacia arriba: el primer cruce que agregas queda abajo. σ₁ cruza las posiciones 1 y 2; σ₂, las posiciones 2 y 3. La cuerda que pasa por encima se dibuja entera. Máximo 8 cruces.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-1

## Diagramas de cuerdas: componer en serie y en paralelo dibujando

En un **diagrama de cuerdas** (*string diagram*) los papeles del dibujo de flechas se invierten: los objetos son **cuerdas** y las flechas son **cajas**. Componer es apilar, tensorizar es poner al lado, $\operatorname{id}_A$ es una cuerda sin cajas y $I$ es no dibujar nada.

*Diagrama: **El vocabulario.** Serie, paralelo, identidad y un estado $I\to A$ (una caja sin cuerda debajo).* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-5))

Lo que antes había que demostrar, ahora se ve. La ley de intercambio [(13.4)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-intercambio) deja de ser una ecuación: es un solo dibujo agrupado de dos maneras. Y [(13.5)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-deslizar) dice que una caja se mueve por su cuerda sin cambiar el valor, mientras no atraviese otra caja de la misma cuerda.

**Teorema 13.10** (Joyal y Street). Dos expresiones construidas con $\circ$, $\otimes$, identidades y variables son iguales en toda categoría monoidal si y solo si sus diagramas se pueden deformar uno en el otro dentro de un rectángulo del plano, con las cuerdas sujetas a sus bordes, sin cruzarlas ni romper conexiones, sin girar las cajas y manteniendo todas las cuerdas de abajo hacia arriba (deformaciones **progresivas**, *progressive*). En el caso simétrico basta que los diagramas tengan la misma manera de conectar las cajas.

El enunciado preciso y las variantes (trenzado, con duales) están en la [guía de Selinger](https://arxiv.org/abs/0908.3347); el artículo original es de Joyal y Street (1991). Es un teorema de **completitud**: demostrar deformando dibujos no solo es intuitivo, es correcto.

**Ejemplo 13.11** (las matrices del capítulo). En $\mathbf{Mat}_{\mathbb R}$ el objeto $A$ es el número $2$, y tomamos

$$
\begin{gathered}f=\begin{pmatrix}1&2\\0&1\end{pmatrix},\ g=\begin{pmatrix}0&1\\1&0\end{pmatrix},\\ h=\begin{pmatrix}1&0\\1&1\end{pmatrix},\ k=\begin{pmatrix}2&0\\0&1\end{pmatrix}.\end{gathered}
$$

Componer es multiplicar y $\otimes$ es el **producto de Kronecker** (*Kronecker product*). Calculando,

$$
\begin{gathered}(f\otimes g)\circ(h\otimes k)\\ =(f\circ h)\otimes(g\circ k)\\ =\begin{pmatrix}0&3&0&2\\6&0&4&0\\0&1&0&1\\2&0&2&0\end{pmatrix}.\end{gathered}
$$

> **Laboratorio interactivo: El editor de diagramas de cuerdas: conecta cajas en serie y en paralelo y mira la expresión algebraica que corresponde**
>
> Arranca con las matrices del capítulo, $(f\otimes g)\circ(h\otimes k)$: la capa de abajo es $h\otimes k$. Elige cada caja de cada capa; prueba σ, Δ y μ. La lectura escribe la expresión (la capa de arriba va a la izquierda), su tipo y su matriz.
>
> La capa 1 es la de abajo y se aplica primero. En paralelo, de izquierda a derecha. Cajas: f, g, h, k son las matrices 2 × 2 del texto; σ cruza dos cuerdas; Δ abre una en dos (eᵢ ↦ eᵢ ⊗ eᵢ); μ junta dos en una (eᵢ ⊗ eⱼ ↦ eᵢ si i = j, y 0 si no). Máximo 3 cuerdas y 4 capas.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-2

*Diagrama: **El intercambio es agrupar distinto.** Las cajas punteadas son los paréntesis; el dibujo no cambia.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-6))

> **Laboratorio interactivo: La ley de intercambio dibujada: desliza una caja hacia arriba por su cuerda y mira que el diagrama es el mismo**
>
> Cuatro cajas en dos cuerdas. Desliza $f$, $g$, $h$ y $k$ con los controles o con el dedo: la expresión cambia de forma, la matriz se mantiene. Con el botón se fuerza a que $f$ y $h$ cambien de orden en su cuerda, lo que ningún deslizamiento permite.
>
> Desliza las cajas con los controles o arrastrándolas. Una caja sube y baja por su cuerda, pero no puede atravesar a la otra caja de la misma cuerda: para eso está el botón.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-3

### Práctica (en la terminal): Comprueba con NumPy que los dibujos son álgebra de matrices

En la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado y NumPy instalado:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

Guarda el programa como `cuerdas.py` y ejecútalo con `python cuerdas.py`. `serie` compone de abajo hacia arriba y `par` es `np.kron`. Los apartados 2 y 4 del programa adelantan lo que viene (el zigzag, la traza y el copiado) y el 3 repasa la trenza $R$.

```
"""Diagramas de cuerdas como matrices. Cap. 13 de «Teoría de categorías». Uso: python cuerdas.py"""
import random
import sys

import numpy as np

sys.stdout.reconfigure(encoding="utf-8")

def serie(*cajas):
    """Composición de abajo hacia arriba: serie(a, b) es b ∘ a."""
    total = cajas[0]
    for caja in cajas[1:]:
        total = caja @ total
    return total

def par(*cajas):
    """Poner en paralelo, de izquierda a derecha: el producto de Kronecker."""
    total = np.eye(1, dtype=int)
    for caja in cajas:
        total = np.kron(total, caja)
    return total

I = np.eye(2, dtype=int)
f, g = np.array([[1, 2], [0, 1]]), np.array([[0, 1], [1, 0]])
h, k = np.array([[1, 0], [1, 1]]), np.array([[2, 0], [0, 1]])

# 1. intercambio: con las matrices del texto y con 1000 cuartetos al azar
izq = serie(par(h, k), par(f, g))
print("(f⊗g)∘(h⊗k) =", izq.tolist())
print("igual a (f∘h)⊗(g∘k):", np.array_equal(izq, par(f @ h, g @ k)))
azar = random.Random(2026)

def al_azar():
    return np.array([[azar.randint(-3, 3) for _ in range(2)] for _ in range(2)])

buenos = 0
for _ in range(1000):
    a, b, c, d = al_azar(), al_azar(), al_azar(), al_azar()
    buenos += np.array_equal(serie(par(c, d), par(a, b)), par(a @ c, b @ d))
print("intercambio en 1000 cuartetos al azar:", buenos)
print("en otro orden, (f∘h) = (h∘f):", np.array_equal(f @ h, h @ f))

# 2. zigzag y traza
copa = np.array([[1], [0], [0], [1]])        # η : K → V*⊗V
tapa = copa.T                                # ε : V⊗V* → K
sigma = np.eye(4, dtype=int)[[0, 2, 1, 3]]   # σ : intercambia dos cuerdas
print("zigzag:", serie(par(I, copa), par(tapa, I)).tolist())

def traza(m):
    return int(serie(copa, sigma, par(m, I), tapa)[0, 0])

print("traza de f por cuerdas:", traza(f), " np.trace:", np.trace(f))
print("Tr(f∘h), Tr(h∘f):", traza(f @ h), traza(h @ f))
print("Tr(f⊗k) = Tr f · Tr k:", np.trace(par(f, k)), "=", traza(f) * traza(k))

# 3. trenzas: la matriz R con q = 2 frente al intercambio
q = 2
R = np.array([[q, 0, 0, 0], [0, 0, 1, 0], [0, 1, q - 1 / q, 0], [0, 0, 0, q]])
R1, R2 = par(R, I), par(I, R)
print("σ² = id:", np.array_equal(sigma @ sigma, np.eye(4)), "  R² = id:", np.allclose(R @ R, np.eye(4)))
print("R² = 1,5·R + id:", np.allclose(R @ R, (q - 1 / q) * R + np.eye(4)))
print("Yang-Baxter:", np.allclose(R1 @ R2 @ R1, R2 @ R1 @ R2))

# 4. copiar: la aplicación lineal e_i ↦ e_i⊗e_i no es natural
delta = np.array([[1, 0], [0, 0], [0, 0], [0, 1]])
print("copiar después de f:", (delta @ f).tolist())
print("f en cada copia:    ", (par(f, f) @ delta).tolist())
```

La salida es:

```
(f⊗g)∘(h⊗k) = [[0, 3, 0, 2], [6, 0, 4, 0], [0, 1, 0, 1], [2, 0, 2, 0]]
igual a (f∘h)⊗(g∘k): True
intercambio en 1000 cuartetos al azar: 1000
en otro orden, (f∘h) = (h∘f): False
zigzag: [[1, 0], [0, 1]]
traza de f por cuerdas: 2  np.trace: 2
Tr(f∘h), Tr(h∘f): 4 4
Tr(f⊗k) = Tr f · Tr k: 6 = 6
σ² = id: True   R² = id: False
R² = 1,5·R + id: True
Yang-Baxter: True
copiar después de f: [[1, 2], [0, 0], [0, 0], [0, 1]]
f en cada copia:     [[1, 4], [0, 2], [0, 2], [0, 1]]
```

**Qué observar:** el intercambio se cumple en las mil pruebas porque `np.kron` es un funtor; las cajas se pueden mover en paralelo, pero en serie el orden importa (`f∘h` no es `h∘f`, aunque sus trazas coinciden). Los diagramas de cuerdas son un dibujo de esta álgebra de matrices.

## Dualidad compacta: dobleces de cuerda y la traza

Hasta ahora las cuerdas solo suben. ¿Qué pasa si las dejamos doblar?

**Definición 13.12** (dual y categoría compacta). En una categoría monoidal estricta, un **dual** (*dual*) de $A$ es un objeto $A^*$ con dos flechas, la **copa** (*unit*, *cup*) $\eta:I\to A^*\otimes A$ y la **tapa** (*counit*, *cap*) $\varepsilon:A\otimes A^*\to I$, que cumplen las **identidades zigzag**:

$$
\begin{gathered}(\varepsilon\otimes\operatorname{id}_A)\circ(\operatorname{id}_A\otimes\eta)\\ =\operatorname{id}_A,\\ (\operatorname{id}_{A^*}\otimes\varepsilon)\circ(\eta\otimes\operatorname{id}_{A^*})\\ =\operatorname{id}_{A^*}.\end{gathered}\tag{13.9}
$$

Una categoría simétrica en la que todo objeto tiene dual es **compacta cerrada** (*compact closed*).

Dibujada de abajo hacia arriba, $\eta$ tiene forma de $\cup$ (nacen dos cuerdas) y $\varepsilon$ de $\cap$ (mueren dos).

**Teorema 13.13** (los espacios de dimensión finita son compactos). En $\mathbf{Vect}_K$, si $V$ tiene base $e_1,\dots,e_n$ con base dual $e^1,\dots,e^n$, entonces $V^*$ es dual de $V$ con $\eta(1)=\sum_ie^i\otimes e_i$ y $\varepsilon(v\otimes\varphi)=\varphi(v)$.

**Demostración · [Teorema 13.13](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-vect-zigzag).** Para $v=\sum_jv_je_j$: $(\operatorname{id}\otimes\eta)(v)=\sum_iv\otimes e^i\otimes e_i$, y aplicar $\varepsilon$ a los dos primeros da $\sum_ie^i(v)\,e_i=\sum_iv_ie_i=v$. Para $\varphi\in V^*$: $(\eta\otimes\operatorname{id})(\varphi)=\sum_ie^i\otimes e_i\otimes\varphi$, y $\varepsilon$ en los dos últimos da $\sum_i\varphi(e_i)e^i=\varphi$. $\blacksquare$

∎

La dimensión finita es necesaria.

**Teorema 13.14** (un espacio con dual tiene dimensión finita). Si $V\in\mathbf{Vect}_K$ tiene un dual, $\dim V<\infty$.

**Demostración · [Teorema 13.14](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-infinito).** El elemento $\eta(1)\in W\otimes V$ es una suma **finita** $\sum_{i=1}^nw_i\otimes v_i$. La primera zigzag dice que para todo $x\in V$, $x=(\varepsilon\otimes\operatorname{id})(x\otimes\eta(1))=\sum_{i=1}^n\varepsilon(x\otimes w_i)\,v_i$. Luego $v_1,\dots,v_n$ generan $V$. $\blacksquare$

∎

En cambio, en $\mathbf{Set}$ con $\times$ casi nada tiene dual, y lo mismo pasa en cualquier categoría con producto cartesiano.

**Teorema 13.15** (lo cartesiano no es compacto). Si $\otimes$ es el producto categórico, $I=1$ el terminal y $A$ tiene un dual, entonces $\operatorname{id}_A$ factoriza por $1$: entre dos flechas $X\to A$ no hay diferencia.

**Demostración · [Teorema 13.15](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-cartesiana).** La primera zigzag es $(\varepsilon\times\operatorname{id}_A)\circ(\operatorname{id}_A\times\eta)=\operatorname{id}_A$, sin escribir los isomorfismos de unidad. Como $\varepsilon:A\times A^*\to1$ es la única flecha, la composición solo conserva la última componente de $\eta$: es $a_0\circ!_A$, con $a_0=\pi_2\circ\eta:1\to A$ y $!_A:A\to1$. Por tanto $\operatorname{id}_A=a_0\circ!_A$, y para $f,g:X\to A$: $f=a_0\circ!_A\circ f=a_0\circ!_X=g$. $\blacksquare$

∎

En $\mathbf{Set}$ solo un conjunto de un elemento tiene dual. La «cuerda doblada» de un bit es imposible en un circuito clásico: un circuito que copia bits vive en una categoría cartesiana, y el zigzag vive en otra.

### La traza

Cerrando una caja en un lazo se obtiene un escalar.

**Definición 13.16** (traza). En una categoría compacta cerrada, la **traza** (*trace*) de $f:A\to A$ es

$$
\begin{gathered}\operatorname{Tr}(f):I\to I,\\ \operatorname{Tr}(f)=\varepsilon\circ(f\otimes\operatorname{id}_{A^*})\circ\sigma_{A^*,A}\circ\eta.\end{gathered}\tag{13.10}
$$

En $\mathbf{Vect}_K$, $\eta(1)=\sum e^i\otimes e_i$ pasa por $\sigma$ a $\sum e_i\otimes e^i$, luego a $\sum fe_i\otimes e^i$ y por fin a $\sum_ie^i(fe_i)$: la **traza de matriz** de siempre, la suma de la diagonal. Para $f$ es $1+1=2$.

**Teorema 13.17** (la traza es cíclica). Para $f:A\to B$ y $g:B\to A$, $\operatorname{Tr}(g\circ f)=\operatorname{Tr}(f\circ g)$.

La idea: se empuja la caja $g$ alrededor del lazo. Para doblarla se necesita su **transpuesta** $g^*=(\operatorname{id}_{B^*}\otimes\varepsilon_A)\circ(\operatorname{id}_{B^*}\otimes g\otimes\operatorname{id}_{A^*})\circ(\eta_B\otimes\operatorname{id}_{A^*})$, una flecha $A^*\to B^*$.

**Demostración · [Teorema 13.17](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-ciclica).** De las zigzag [(13.9)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-zigzag) y del intercambio salen dos reglas para pasar $g:B\to A$ por un doblez:

$$
\begin{aligned}(g^*\otimes\operatorname{id}_A)\circ\eta_A&=(\operatorname{id}_{B^*}\otimes g)\circ\eta_B,\\ \varepsilon_A\circ(g\otimes\operatorname{id}_{A^*})&=\varepsilon_B\circ(\operatorname{id}_B\otimes g^*).\end{aligned}
$$

La primera: al sustituir $g^*$, la tapa $\varepsilon_A$ y la copa $\eta_A$ quedan sobre el mismo hilo formando un zigzag, que se reemplaza por una identidad, y solo sobrevive $g$ sobre $\eta_B$. La segunda es igual con la copa $\eta_B$ y la tapa $\varepsilon_B$. Ahora, escribiendo $g\circ f$ en la traza y usando la segunda regla:

$$
\operatorname{Tr}(g\circ f)=\varepsilon_B\circ(f\otimes g^*)\circ\sigma_{A^*,A}\circ\eta_A.
$$

Por intercambio $f\otimes g^*=(f\otimes\operatorname{id}_{B^*})\circ(\operatorname{id}_A\otimes g^*)$, y la naturalidad de $\sigma$ da $(\operatorname{id}_A\otimes g^*)\circ\sigma_{A^*,A}=\sigma_{B^*,A}\circ(g^*\otimes\operatorname{id}_A)$. La primera regla convierte $(g^*\otimes\operatorname{id}_A)\circ\eta_A$ en $(\operatorname{id}_{B^*}\otimes g)\circ\eta_B$. Por naturalidad otra vez, $\sigma_{B^*,A}\circ(\operatorname{id}_{B^*}\otimes g)=(g\otimes\operatorname{id}_{B^*})\circ\sigma_{B^*,B}$. Queda $\varepsilon_B\circ(f\circ g\otimes\operatorname{id}_{B^*})\circ\sigma_{B^*,B}\circ\eta_B=\operatorname{Tr}(f\circ g)$. $\blacksquare$

∎

Con las matrices del capítulo, $f\circ h$ y $h\circ f$ son distintas y ambas tienen traza 4.

*Diagrama: **Zigzag y traza.** A la izquierda, el serpenteo se endereza; a la derecha, una caja cerrada en un lazo es un número.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-7))

> **Laboratorio interactivo: El serpenteo: dobla una cuerda en una categoría compacta y mira cómo se endereza (la identidad zigzag)**
>
> Elige una copa $\eta$ y una tapa $\varepsilon$ sobre $K^2$: la lectura calcula el valor del serpenteo y solo si es la identidad deja estirar la cuerda. Con la copa y la tapa canónicas, que es el valor inicial, sale $I$. Abajo, cierra en un lazo una matriz y lee su traza.
>
> Aquí A = K² y el dual A* se identifica con K² por la base canónica. La copa es η(1) = Σ Mᵢⱼ eᵢ ⊗ eⱼ y la tapa ε(eᵢ ⊗ eⱼ) = Nᵢⱼ. El lazo usa la copa y la tapa canónicas (M = N = I).
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-4

## Usos: circuitos, redes de procesos, probabilidad categórica y el cálculo ZX de la computación cuántica

El mismo lenguaje sirve para cosas muy distintas según qué sea la categoría.

### Circuitos clásicos

Un circuito booleano es un diagrama en $(\mathbf{Set},\times)$: las cuerdas son bits, $\{0,1\}$, y las cajas son compuertas. Como el tensor es el producto categórico, hay dos cajas gratis: **copiar** $\Delta_X:X\to X\times X$, $x\mapsto(x,x)$, y **borrar** $!:X\to1$.

**Proposición 13.18** (copiar es natural en lo cartesiano). Para toda $f:X\to Y$, $\Delta_Y\circ f=(f\times f)\circ\Delta_X$.

**Demostración · [Proposición 13.18](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-copiar).** Los dos lados mandan $x$ a $(f(x),f(x))$. En general, los dos tienen proyecciones $f$ y $f$, y son iguales por la unicidad del producto ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)). $\blacksquare$

∎

Es decir, «calcular y luego copiar» es lo mismo que «copiar y calcular dos veces». Eso permite que un circuito reparta una señal. En $\mathbf{Vect}_K$ con $K=\mathbb R$ no hay un copiado así:

**Proposición 13.19** (no hay copiado lineal natural). Sobre $K=\mathbb R$, si $\Delta_V:V\to V\otimes V$ es lineal y natural en $V$, entonces $\Delta=0$.

**Demostración · [Proposición 13.19](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-nocopia).** La naturalidad con la flecha $2\operatorname{id}_V$ dice $\Delta_V\circ(2\operatorname{id})=(2\operatorname{id}\otimes2\operatorname{id})\circ\Delta_V$, o sea $2\Delta_V=4\Delta_V$, así que $\Delta_V=0$. $\blacksquare$

∎

Es la versión algebraica del [teorema de no clonación](https://en.wikipedia.org/wiki/No-cloning_theorem). La aplicación $e_i\mapsto e_i\otimes e_i$ existe (es la Δ del editor), pero copia una base elegida, no cualquier vector.

> **Laboratorio interactivo: Un circuito como diagrama: arma compuertas con cuerdas y compara la evaluación del diagrama con la tabla de verdad**
>
> Las entradas $x$ e $y$ se copian (Δ), los hilos del medio se cruzan (σ) y alimentan dos compuertas, $P$ y $Q$, cuyas salidas entran en una compuerta final $S$. Elige las tres y una función buscada: la tabla compara, fila por fila, el diagrama con la función.
>
> Se lee de abajo hacia arriba. Los puntos copian un bit; el cruce del centro reordena los hilos. Un hilo grueso de color lleva un 1 y uno gris lleva un 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-5

### Probabilidad y redes de procesos

Las matrices estocásticas (columnas no negativas de suma 1) con $\otimes$ de Kronecker forman la categoría de los procesos al azar finitos: es la categoría de Kleisli de la mónada de distribuciones del [cap. 10](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html). Componer es encadenar, y $\otimes$ es lanzar de forma independiente. Tiene copiar y borrar, pero copiar no es natural:

**Proposición 13.20** (copiar detecta el azar). Un proceso $p:X\to Y$ cumple $\Delta_Y\circ p=(p\otimes p)\circ\Delta_X$ si y solo si es determinista: cada $p(y\mid x)$ es $0$ o $1$.

**Demostración · [Proposición 13.20](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-determinista).** El lado izquierdo da a $(y,y')$, con entrada $x$, el valor $p(y\mid x)$ si $y=y'$ y $0$ si no; el derecho da $p(y\mid x)\,p(y'\mid x)$. Con $y=y'$ exige $p=p^2$, así que $p\in\{0,1\}$. Recíprocamente, si cada columna tiene un único 1, las dos fórmulas coinciden. $\blacksquare$

∎

Fritz llama **categorías de Markov** (*Markov categories*) a las simétricas donde cada objeto tiene copiar y borrar (un **comonoide** conmutativo, *comonoid*, compatible con $\otimes$) y se exige que borrar sea natural, pero no copiar: allí se escriben condicionales, independencia y estadísticos suficientes con dibujos ([Fritz, 2020](https://arxiv.org/abs/1908.07021)).

*Diagrama: **Copiar no es inocente.** Copiar una moneda ya lanzada da dos caras iguales; lanzar dos monedas, no.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-8))

Las **redes de procesos** (*process networks*) siguen la misma idea: redes de Petri (*Petri nets*), diagramas de flujo de señales y tuberías de datos se componen en serie y en paralelo.

### El cálculo ZX

En computación cuántica las cuerdas son **qubits** y el tensor es el [producto tensorial](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html). El **cálculo ZX** (*ZX-calculus*, de Coecke y Duncan) usa solo dos tipos de cajas, las **arañas** (*spiders*) verdes Z y rojas X. La araña Z con fase $\alpha$, de $m$ entradas a $n$ salidas, es

$$
\begin{aligned}Z_\alpha={}&|0^n\rangle\langle0^m|\\ &+e^{i\alpha}\,|1^n\rangle\langle1^m|,\end{aligned}\tag{13.11}
$$

y la X es la misma con la base $|+\rangle,|-\rangle$.

**Proposición 13.21** (fusión de arañas). Dos arañas del mismo color unidas por una cuerda se funden sumando fases.

**Demostración · [Proposición 13.21](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-fusion).** Con $Z_\alpha:m\to1$ y $Z_\beta:1\to n$, $Z_\beta\circ Z_\alpha$ es $\big(|0^n\rangle\langle0|+e^{i\beta}|1^n\rangle\langle1|\big)\big(|0\rangle\langle0^m|+e^{i\alpha}|1\rangle\langle1^m|\big)$. Los productos cruzados se anulan porque $\langle0|1\rangle=0$, y queda $|0^n\rangle\langle0^m|+e^{i(\alpha+\beta)}|1^n\rangle\langle1^m|$. Para la araña X es la misma cuenta en otra base. Con más patas en cualquiera de las dos, se llega a este caso doblando cuerdas. $\blacksquare$

∎

Una araña Z copia el control, y una araña X (sin fase, de dos a una) lo combina con el blanco: el resultado es la puerta **CNOT** salvo el factor $1/\sqrt2$ (ejercicio 7). Con copas y tapas, las cuerdas se doblan sin problema, porque los espacios de dimensión finita son compactos. La [teleportación cuántica](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html) es, dibujada, una zigzag ([Abramsky y Coecke](https://arxiv.org/abs/quant-ph/0402130)): el par entrelazado es la copa, la medición es la tapa, y la corrección que hace Beto, con los dos bits que le envía Alicia, arregla los otros resultados.

*Diagrama: **Dos reglas ZX.** La fusión de arañas y la CNOT como diagrama.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-9))

> **En la práctica.** [PyZX](https://pyzx.readthedocs.io/en/latest/) reescribe circuitos cuánticos con reglas ZX para reducir puertas. [DisCoPy](https://github.com/discopy/discopy) crea y evalúa diagramas de cuerdas en Python. [AlgebraicJulia](https://www.algebraicjulia.org/) (con la biblioteca Catlab.jl) usa categorías monoidales para componer modelos. En Lean, mathlib define [`MonoidalCategory`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monoidal/Category.html) con su `pentagon`, [`BraidedCategory` y `SymmetricCategory`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monoidal/Braided/Basic.html) con `yang_baxter`, y los duales como [`ExactPairing` y `RigidCategory`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monoidal/Rigid/Basic.html).

## Hacia dónde sigue la teoría: categorías superiores y teoría de tipos homotópica, en una mirada

Una categoría monoidal es, vista de otro modo, una **bicategoría** (*bicategory*) con un solo objeto: sus objetos son las flechas de la bicategoría, $\otimes$ es componerlas, y sus flechas son flechas **entre flechas**. En el [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html) ya apareció un caso: categorías, funtores y transformaciones naturales, con composición vertical y horizontal y la misma ley de intercambio.

Subiendo niveles aparecen las **categorías superiores** (*higher categories*). En las $\infty$-categorías hay flechas entre flechas entre flechas, y la composición solo está definida salvo una flecha del nivel siguiente. El ejemplo que se ve venir es el [grupoide fundamental](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html): puntos, caminos, homotopías, homotopías entre homotopías. Aquella estrictificación que aquí salió gratis en una dimensión deja de salir gratis en las superiores.

La **teoría de tipos homotópica** (*homotopy type theory*, HoTT) lee un tipo como un espacio y una prueba de igualdad $x=y$ como un camino. Su **axioma de univalencia** (*univalence*, de Voevodsky) dice que los tipos equivalentes son iguales, que es la manera precisa de no distinguir lo isomorfo, algo que este curso hizo desde el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html). El [libro de HoTT](https://homotopytypetheory.org/book/) es de acceso libre, y los asistentes de demostración están en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html).

### Lo que recorrió el curso

Empezaste con [flechas que se componen](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) y propiedades dichas solo con ellas: [mono, epi y dualidad](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html). Las flechas entre categorías ([funtores](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) y entre funtores ([naturalidad](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)) dieron sentido preciso a «sin elegir». Las construcciones universales reunieron [productos](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) y [límites](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html). [Yoneda](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html) dijo que un objeto es lo que ven de él los demás, y las [adjunciones](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html) explicaron los libres, las [exponenciales](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html) y las [mónadas](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html). Las [álgebras iniciales](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) explicaron la recursión y la [topología algebraica](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html) volvió al lugar donde todo empezó. Hoy, cuando dos construcciones de áreas distintas se parezcan, tienes una pregunta útil: ¿qué flechas tienen y qué propiedad universal cumplen?

*Diagrama: **El mapa del curso.** Cinco partes; cada una se apoya en las anteriores.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-10))

## Ejercicios

**Ejercicio 13.1** ★☆☆. Con las matrices del capítulo, calcula $g\otimes k$ y comprueba que $\operatorname{Tr}(g\otimes k)=\operatorname{Tr}(g)\operatorname{Tr}(k)$.

**Pista.** $g\otimes k$ tiene un bloque $g_{ij}k$ en la posición $(i,j)$.

**Solución.** Los bloques de la diagonal de $g\otimes k$ son $g_{11}k=0$ y $g_{22}k=0$; los de fuera, $k$. Así $g\otimes k$ tiene filas $(0,0,2,0)$, $(0,0,0,1)$, $(2,0,0,0)$, $(0,1,0,0)$, con traza $0$, y $\operatorname{Tr}g\cdot\operatorname{Tr}k=0\cdot3=0$.

**Ejercicio 13.2** ★☆☆. En $\operatorname{Div}(12)$ con $a\otimes b=\operatorname{mcm}(a,b)$, calcula $4\otimes6$, halla la unidad y decide si $\otimes=\operatorname{mcd}$ también da una estructura monoidal.

**Pista.** ¿Qué elemento $e$ cumple $\operatorname{mcd}(a,e)=a$ para todo divisor $a$?

**Solución.** $4\otimes6=12$ y la unidad del mcm es $1$. El mcd es monótono, asociativo y tiene unidad $12$, porque $\operatorname{mcd}(a,12)=a$. Sí: es la estructura del producto categórico ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)).

**Ejercicio 13.3** ★★★. Sea $\mathcal C$ con objetos $0,1$, sin flechas entre objetos distintos y con $\operatorname{Hom}(a,a)=\{1,-1\}$. El tensor suma objetos módulo 2 y multiplica flechas, y $\lambda=\rho=1$. Toma $\alpha_{a,b,c}=(-1)^{abc}$. Demuestra el pentágono y el triángulo, y comprueba que con $\alpha\equiv-1$ el pentágono falla.

**Pista.** Todo es multiplicar signos: compara exponentes módulo 2.

**Solución.** La naturalidad es automática porque las flechas conmutan. El exponente del lado izquierdo de [(13.2)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-pentagono) es $ab(c+d)+(a+b)cd$; el del derecho, $bcd+a(b+c)d+abc$. Ambos valen $abc+abd+acd+bcd$ módulo 2. El triángulo pide $(-1)^{a\cdot0\cdot b}=1$. Con $\alpha\equiv-1$, un lado tiene $(-1)^2=1$ y el otro $(-1)^3=-1$.

**Ejercicio 13.4** ★★☆. En $\mathbf{Rel}$ todo conjunto $X$ es su propio dual, con $\eta=\{(\ast,(x,x))\}$ y $\varepsilon=\{((x,x),\ast)\}$. Comprueba la zigzag.

**Pista.** Compón las relaciones: $a$ se relaciona con $b$ si hay un intermedio.

**Solución.** $\operatorname{id}\times\eta$ relaciona $a$ con las ternas $(a,x,x)$. Luego $\varepsilon\times\operatorname{id}$ relaciona $(a,x,y)$ con $y$ solo si $a=x$. La composición relaciona $a$ con $y$ si existe $x$ con $a=x=y$: es la identidad. La otra zigzag es simétrica.

**Ejercicio 13.5** ★★☆. Demuestra que en una categoría monoidal estricta el dual de $A$ es único salvo isomorfismo.

**Pista.** Con dos duales $(A^*,\eta,\varepsilon)$ y $(A',\eta',\varepsilon')$, construye $u:A^*\to A'$ con una copa del segundo y una tapa del primero.

**Solución.** Sean $u=(\operatorname{id}_{A'}\otimes\varepsilon)\circ(\eta'\otimes\operatorname{id}_{A^*})$ y $v=(\operatorname{id}_{A^*}\otimes\varepsilon')\circ(\eta\otimes\operatorname{id}_{A'})$. En $v\circ u$, por intercambio se puede juntar $\eta'$ con $\varepsilon'$: forman la zigzag $(\varepsilon'\otimes\operatorname{id}_A)\circ(\operatorname{id}_A\otimes\eta')=\operatorname{id}_A$ y queda $(\operatorname{id}_{A^*}\otimes\varepsilon)\circ(\eta\otimes\operatorname{id}_{A^*})=\operatorname{id}_{A^*}$. Simétricamente $u\circ v=\operatorname{id}_{A'}$.

**Ejercicio 13.6** ★★★. Demuestra que si $A$ tiene dual, $\operatorname{Hom}(A\otimes C,B)\cong\operatorname{Hom}(C,A^*\otimes B)$. ¿Qué relación tiene con el [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html)?

**Pista.** En una dirección usa $\eta$; en la otra, $\varepsilon$.

**Solución.** Sean $\Phi(u)=(\operatorname{id}_{A^*}\otimes u)\circ(\eta\otimes\operatorname{id}_C)$ y $\Psi(v)=(\varepsilon\otimes\operatorname{id}_B)\circ(\operatorname{id}_A\otimes v)$. Entonces $\Psi(\Phi(u))=(\varepsilon\otimes\operatorname{id}_B)\circ(\operatorname{id}_{A\otimes A^*}\otimes u)\circ(\operatorname{id}_A\otimes\eta\otimes\operatorname{id}_C)$; por intercambio $\varepsilon$ baja, forma la zigzag con $\eta$ y queda $u$. El otro sentido usa la segunda zigzag. Así $A^*\otimes B$ es un **hom interno** (*internal hom*): una compacta cerrada es cerrada, aunque no necesariamente cartesiana.

**Ejercicio 13.7** ★★☆. Comprueba que $(\operatorname{id}\otimes X)\circ(Z\otimes\operatorname{id})$, con $Z:|c\rangle\mapsto|cc\rangle$ y $X:|ct\rangle\mapsto\tfrac{1}{\sqrt2}|c\oplus t\rangle$, es la CNOT salvo un factor.

**Pista.** Aplica la composición a $|c\,t\rangle$.

**Solución.** $Z\otimes\operatorname{id}$ manda $|ct\rangle$ a $|cct\rangle$; $\operatorname{id}\otimes X$ aplica $X$ a los dos últimos y da $\tfrac1{\sqrt2}|c,\,c\oplus t\rangle$. Es la CNOT por $1/\sqrt2$.

**Ejercicio 13.8** ★★☆. Usando $R^2=(q-q^{-1})R+\operatorname{id}$, halla $R^{-1}$ y comprueba que $R^2=\operatorname{id}$ solo si $q=\pm1$.

**Pista.** Multiplica por $R^{-1}$. Para la segunda parte, usa que $R\neq0$.

**Solución.** Multiplicando, $R=(q-q^{-1})\operatorname{id}+R^{-1}$, así que $R^{-1}=R-(q-q^{-1})\operatorname{id}$. $R^2=\operatorname{id}$ equivale a $(q-q^{-1})R=0$; como $R\ne0$, pide $q=q^{-1}$.

## Con la IA

### Prompt para la IA: Ponme a deformar diagramas

```
Dame una expresión con ∘ y ⊗ y pídeme otra distinta que valga lo mismo en toda categoría monoidal, dibujada con los diagramas leídos de abajo hacia arriba. Yo diré qué caja deslicé o qué regla usé. Comprueba cada paso y señala si atravesé una caja o crucé cuerdas sin tener una trenza.
```

### Prompt para la IA: Cartesiana, simétrica o compacta

```
Proponme una categoría con un tensor (conjuntos, relaciones, espacios vectoriales, procesos al azar) y pregúntame si tiene copiar natural, si tiene duales y qué dibujos quedan permitidos. Corrige mis respuestas con un contraejemplo concreto.
```

## La idea clave

Una categoría monoidal agrega a la composición una operación en paralelo, y la coherencia de Mac Lane permite olvidar los paréntesis. Con eso las expresiones se vuelven dibujos: la ley de intercambio es agrupar distinto, la trenza es un cruce, el dual es un doblez y la traza es un lazo. Qué deformaciones valen depende de la estructura: un cruce doble se deshace solo si la categoría es simétrica, y una cuerda se dobla solo si hay duales. **En una categoría monoidal las ecuaciones se demuestran deformando dibujos.**

## Pruébate

### Pruébate

- **¿Qué dos diagramas deben conmutar en una categoría monoidal?**
  Respuesta: El pentágono (cuatro objetos) y el triángulo (dos objetos y la unidad).
- **¿Qué quiere decir «razonable» en la coherencia?**
  Respuesta: Que las flechas se construyen formalmente con α, λ y ρ, no a partir de coincidencias entre objetos.
- **¿Qué distingue una categoría trenzada de una simétrica?**
  Respuesta: En la simétrica, cruzar dos veces es la identidad.
- **¿Qué es la traza en $\mathbf{Vect}_K$?**
  Respuesta: La suma de la diagonal, que se dibuja cerrando la cuerda en un lazo.
- **¿Por qué $(\mathbf{Set},\times)$ no es compacta?**
  Respuesta: Porque un objeto con dual tendría su identidad factorizando por el terminal.
- **¿Cuándo un proceso al azar conmuta con copiar?**
  Respuesta: Cuando es determinista.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el invariante de Jones de un nudo y cómo sale de una trenza y una traza?
   Pista: busca «Jones polynomial braid trace Temperley-Lieb».
2. ¿Cómo se enuncia la coherencia simétrica cuando las variables se permutan o se repiten?
   Pista: busca «symmetric monoidal coherence permutation Mac Lane».
3. ¿Qué son las álgebras de Frobenius y por qué las arañas obedecen sus leyes?
   Pista: busca «special commutative Frobenius algebra spider».
4. ¿Qué es la lógica lineal y por qué sus modelos son categorías monoidales cerradas?
   Pista: busca «linear logic star-autonomous category».
5. ¿Qué es una tricategoría y por qué no se puede estrictificar del todo?
   Pista: busca «Gray category strictification tricategory».

## Para saber más

### Para saber más

- [Monoidal category](https://en.wikipedia.org/wiki/Monoidal_category) · definición, ejemplos y coherencia, en inglés
- [Teorema de coherencia en nLab](https://ncatlab.org/nlab/show/coherence+theorem+for+monoidal+categories) · el enunciado preciso y su demostración, en inglés
- [A survey of graphical languages for monoidal categories](https://arxiv.org/abs/0908.3347) · Selinger: qué dibujos valen en cada clase de categoría, en inglés
- [Yang-Baxter equation](https://en.wikipedia.org/wiki/Yang%E2%80%93Baxter_equation) · la ecuación y sus soluciones, en inglés
- [A categorical semantics of quantum protocols](https://arxiv.org/abs/quant-ph/0402130) · Abramsky y Coecke: la teleportación como zigzag, en inglés
- [ZX-calculus for the working quantum computer scientist](https://arxiv.org/abs/2012.13966) · una introducción completa al cálculo ZX, en inglés
- [zxcalculus.com](https://zxcalculus.com/) · recursos y artículos sobre ZX, en inglés
- [A synthetic approach to Markov kernels](https://arxiv.org/abs/1908.07021) · Fritz: las categorías de Markov, en inglés
- [Seven Sketches in Compositionality](https://arxiv.org/abs/1803.05316) · Fong y Spivak: redes y categorías monoidales aplicadas, en inglés
- [Homotopy Type Theory](https://homotopytypetheory.org/book/) · el libro de la teoría de tipos homotópica, en inglés
- [numpy.kron](https://numpy.org/doc/stable/reference/generated/numpy.kron.html) · el producto de Kronecker en NumPy, en inglés
