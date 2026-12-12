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
