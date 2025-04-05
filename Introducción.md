Si esta es la primera vez que escuchás la palabra "algoritmo", es probable que te suene compleja o te recuerde a algo matemático y aburrido. Por ese motivo estás leyendo estas notas: fueron escritas para acompañar el repositorio 2025 y brindar un enfoque simple y claro sobre los conceptos teóricos fundamentales del mundo de los algoritmos y las estructuras de datos.

Estas notas están pensadas para vos, que estás dando tus primeros pasos en programación o simplemente querés entender qué ocurre del otro lado de una línea de código. No te preocupes, vamos a desarmar esa palabra y entender qué hay realmente detrás.

---

## ¿Qué es un algoritmo?

Un algoritmo es simplemente una receta. Es una secuencia de pasos bien definidos para resolver un problema. Si queremos una definición un poco más formal, podemos decir que es una serie de instrucciones claras y precisas que permiten resolver una tarea específica.

El problema puede ser tan simple como preparar un mate, o tan complejo como planificar rutas para todos los ómnibus de una ciudad.

**Ejemplo: cómo preparo un mate**

1. Pongo el agua en el termo  
2. Caliento el agua hasta la temperatura ideal  
3. Preparo el mate (recipiente) con yerba  
4. Agrego jengibre al agua  
5. Sirvo el mate  
6. Lo disfruto  

Cada paso tiene un orden. Si los alteramos, el resultado cambia. Lo mismo pasa con los algoritmos: si están mal diseñados, los programas no funcionan como deberían.

---

## ¿Por qué son importantes?

Los algoritmos son el corazón de cualquier programa. Le dicen a la computadora qué hacer, cómo y en qué orden. La eficiencia del algoritmo puede hacer la diferencia entre una aplicación usable y otra que se traba constantemente.

Incluso si tu computadora es rápida, un mal algoritmo puede hacer que todo funcione lento o incorrectamente. Por eso diseñar buenos algoritmos es fundamental.

---

## ¿Cómo se analiza un algoritmo?

Saber qué es un algoritmo está bien. Pero también necesitamos aprender a analizar su desempeño. Esto se logra midiendo la cantidad de recursos que necesita para ejecutarse, como el tiempo o la memoria.

La medida más común es el **tiempo de ejecución**, y no lo medimos con un cronómetro, sino por la cantidad de operaciones que realiza en función del tamaño de la entrada.

Usamos un modelo de cómputo abstracto llamado **RAM (Random Access Machine)**, que asume que todas las operaciones cuestan lo mismo. Bajo este modelo, contamos cuántas veces se ejecutan las instrucciones para estimar el tiempo de ejecución teórico.

---

## Tipos de análisis

- **Peor caso (Worst Case):** evalúa el comportamiento del algoritmo en el escenario más desfavorable. Nos da una **cota superior**.

- **Mejor caso (Best Case):** mide el rendimiento cuando el algoritmo tiene suerte. Por ejemplo, cuando la entrada está ordenada. Da una **cota inferior**.

- **Caso promedio (Average Case):** estima el rendimiento considerando entradas aleatorias.

Generalmente trabajamos con el peor caso, ya que nos da garantías sólidas.

---

## Notaciones para medir el rendimiento

Para describir el rendimiento usamos tres notaciones fundamentales:

- **Big O (O grande):** describe la **cota superior** del crecimiento del algoritmo. Es decir, cuánto tarda como máximo.

- **Omega (Ω):** describe la **cota inferior**. El mínimo de operaciones que podría ejecutar.

- **Theta (Θ):** se utiliza cuando el mejor y el peor caso coinciden. Es una **cota ajustada**.

![image](https://github.com/user-attachments/assets/83438064-724c-4105-8140-6ee5209d4355)


### Ejemplos

- `O(n)` → crece a lo sumo como `n`  
- `Ω(n)` → crece al menos como `n`  
- `Θ(n)` → crece exactamente como `n`

Si un algoritmo tiene complejidad `O(n²)`, significa que al duplicar la entrada, el número de pasos se cuadruplica.
Esta imagen va a estar referenciada siempre, en el eje vertical esta la cantidad de operaciones mientras que en el horizontal la cantidad de elementos

![image](https://github.com/user-attachments/assets/b03ba45e-baff-45ed-b226-d28e7b0b9a54)


---

## ¿Qué es una estructura de datos?

Una estructura de datos es una forma de organizar y almacenar información en la memoria de manera eficiente. Cada estructura tiene sus propias ventajas, dependiendo del problema a resolver.

### Ejemplos

- Una **lista** permite almacenar elementos secuencialmente.
- Una **cola (queue)** permite insertar al final y extraer del principio.
- Una **pila (stack)** permite insertar y quitar del mismo extremo.
- Un **árbol** organiza información jerárquicamente.
- Una **tabla hash** permite acceder rápidamente a elementos por clave.

Elegir la estructura adecuada es tan importante como elegir un buen algoritmo.

---

## ¿Por qué estudiar esto?

Porque muchos sistemas modernos dependen de algoritmos y estructuras eficientes. Desde buscadores hasta redes sociales, juegos, bancos o compiladores, todos los sistemas usan algoritmos. Incluso si no los programás directamente, vas a usarlos a través de librerías y herramientas.

Un buen algoritmo puede ser 1000 veces más rápido que otro, incluso en una computadora más lenta. Aprender esto te da superpoderes como programador.

---

## Diseño de algoritmos

Diseñar un algoritmo es más que escribir código. Es aplicar técnicas clásicas para resolver problemas de forma clara y eficiente.

### Técnicas comunes:

**Método incremental:** tomamos un elemento a la vez y lo insertamos en su lugar apropiado. Por ejemplo: `Insertion Sort`.

**Dividir y conquistar:** separamos el problema en subproblemas más pequeños, resolvemos cada uno y combinamos las soluciones. Ejemplo: `Merge Sort`.

#### Pasos típicos de dividir y conquistar

1. Dividir el problema en subproblemas más pequeños
2. Resolverlos recursivamente
3. Combinar las soluciones

---

## El mundo del ordenamiento

Ordenar datos es una de las tareas más comunes en programación. Ya sea ordenar nombres alfabéticamente o números por tamaño, ordenar facilita búsquedas, detección de patrones y mejora el rendimiento de muchos algoritmos.

### ¿Por qué ordenar es tan importante?

- Muchas aplicaciones lo necesitan directamente (bancos, informes, etc.)
- Muchos algoritmos lo usan como subrutina (por ejemplo, para pintar objetos en pantalla en cierto orden)
- Existen muchas técnicas diferentes para hacerlo
- Podemos demostrar límites teóricos y óptimos para el problema
- Ayuda a pensar en términos de eficiencia, estructura y diseño algorítmico

---

## Principales algoritmos de ordenamiento

**Bubble Sort:** fácil de entender. Compara pares de elementos y los intercambia si están mal ordenados. Repite hasta que todo esté ordenado. Es muy lento en listas largas.

**Insertion Sort:** eficiente si la lista ya está casi ordenada. Toma cada elemento y lo inserta en el lugar correcto.

**Merge Sort:** divide la lista en mitades, ordena cada una recursivamente y luego las fusiona. Tiene buen rendimiento y es estable.

**Quick Sort:** también usa divide y conquista. Elige un pivote, separa los menores y mayores y ordena cada parte. Es muy rápido, pero no siempre estable.

**Heap Sort:** usa una estructura especial llamada heap. Muy eficiente y no requiere memoria adicional. Más complejo de implementar.

---

## Conclusión

Entender los algoritmos y estructuras de datos no es solo para aprobar una materia: es una habilidad fundamental para cualquier programador. Te permite escribir código eficiente, entender cómo funcionan las herramientas que usás todos los días y tomar decisiones inteligentes en tus proyectos.

Estudiarlos es como aprender a cocinar bien: podés seguir recetas, pero cuando entendés los ingredientes, podés improvisar, mejorar y resolver cualquier problema con estilo.