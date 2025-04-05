El **ordenamiento de burbuja**, conocido en inglés como *Bubble Sort*, es uno de los algoritmos de ordenamiento más sencillos y populares que existen. Aunque no es el más eficiente, su simplicidad lo convierte en una excelente opción para aprender los fundamentos del análisis de algoritmos, estructuras de control, y comparaciones entre elementos.

![image](https://github.com/user-attachments/assets/f84167f5-bd6c-4973-b16c-295fec50fd01)

---

## ¿Qué hace exactamente Bubble Sort?

Imaginá que tenés una fila de números y querés ordenarlos de menor a mayor. Bubble Sort recorre esa fila comparando elementos vecinos. Si están en el orden incorrecto (por ejemplo, el de la izquierda es más grande que el de la derecha), los intercambia. Esto lo hace repetidamente, “barriendo” la lista de principio a fin, hasta que no necesita hacer más intercambios porque todo está ordenado.

La analogía del nombre viene del comportamiento de los elementos: los valores más grandes van "flotando" hacia el final de la lista, como burbujas subiendo a la superficie.

---

## ¿Qué es un pseudocódigo?

El **pseudocódigo** es una manera de representar un algoritmo usando una mezcla de lenguaje natural y estructuras de programación, sin necesidad de escribir en un lenguaje específico como C++ o Python. La idea es que sea lo suficientemente claro para que cualquier persona que sepa programar pueda entenderlo e implementarlo en el lenguaje que quiera.

---

## Pseudocódigo del Bubble Sort

```plaintext
procedure bubbleSort(A: lista de n elementos)

    para i desde 0 hasta n-1 hacer
        para j desde 0 hasta n-2-i hacer
            si A[j] > A[j+1] entonces
                intercambiar A[j] con A[j+1]
            fin si
        fin para
    fin para

fin procedimiento
```

</code></pre>
<hr>
<h2>Ejemplo paso a paso</h2>
<p>Supongamos que queremos ordenar la lista:<br>
<code inline="">[5, 3, 8, 4, 2]</code></p>
<ul>
<li>
<p>Primera pasada:</p>
<ul>
<li>
<p>5 vs 3 → intercambio → <code inline="">[3, 5, 8, 4, 2]</code></p>
</li>
<li>
<p>5 vs 8 → OK</p>
</li>
<li>
<p>8 vs 4 → intercambio → <code inline="">[3, 5, 4, 8, 2]</code></p>
</li>
<li>
<p>8 vs 2 → intercambio → <code inline="">[3, 5, 4, 2, 8]</code></p>
</li>
</ul>
</li>
<li>
<p>Segunda pasada:</p>
<ul>
<li>
<p>3 vs 5 → OK</p>
</li>
<li>
<p>5 vs 4 → intercambio → <code inline="">[3, 4, 5, 2, 8]</code></p>
</li>
<li>
<p>5 vs 2 → intercambio → <code inline="">[3, 4, 2, 5, 8]</code></p>
</li>
</ul>
</li>
</ul>
<p>Y así sucesivamente…</p>
<p>Al finalizar, todos los elementos estarán en el orden correcto.</p>
<hr>
<h2>Análisis de complejidad</h2>

Caso | Comparaciones | Intercambios | Complejidad
-- | -- | -- | --
Mejor caso | Lista ya ordenada | 0 | O(n²)
Peor caso | Lista en orden inverso | Máximo | O(n²)
Promedio | Lista aleatoria | Alta | O(n²)


<blockquote>
<p>Aunque el mejor caso hace menos intercambios, <strong>igual realiza todas las comparaciones</strong>, por lo que el tiempo sigue siendo cuadrático.</p>
Y es cuadradado porque tenemos dos ciclos for de como máximo N cantidad de elementos, los tratamos como un "límite", asumiendo que n puede puede ser muy grande ;)
</blockquote>
<hr>
<h2>Características del algoritmo</h2>
<ul>
<li>
<p>Es un algoritmo <strong>de comparación</strong>.</p>
</li>
<li>
<p>Es <strong>inestable</strong> (puede cambiar el orden relativo de elementos iguales).</p>
</li>
<li>
<p>Es <strong>in-place</strong> (no necesita memoria extra significativa).</p>
</li>
<li>
<p><strong>Fácil de implementar</strong>.</p>
</li>
<li>
<p><strong>Ineficiente</strong> para listas grandes.</p>
</li>
</ul>
<hr>
<h2>Breve historia del algoritmo</h2>
<p>Aunque se enseña ampliamente como uno de los primeros algoritmos de ordenamiento, el término <em>Bubble Sort</em> no aparece en los textos originales donde se lo analiza. En los años 50 y 60, se hablaba de él como “ordenamiento por intercambio” (<em>sorting by exchange</em>), pero no se usaba aún el nombre <em>bubble sort</em>.</p>
<p><strong>Donald Knuth</strong>, en su famoso libro <em>The Art of Computer Programming</em>, menciona este algoritmo, pero tampoco define claramente el origen del nombre. La terminología parece haberse popularizado más en contextos educativos que en entornos profesionales.</p>
<hr>
<h2>¿Por qué estudiar Bubble Sort si es ineficiente?</h2>
<p>Aprender Bubble Sort nos permite:</p>
<ul>
<li>
<p>Comprender cómo funcionan las comparaciones y los intercambios.</p>
</li>
<li>
<p>Analizar cómo crecen los algoritmos (notación Big O).</p>
</li>
<li>
<p>Introducirnos al diseño de algoritmos iterativos.</p>
</li>
<li>
<p>Desarrollar una base sólida para entender otros algoritmos más avanzados como QuickSort o MergeSort.</p>
</li>
</ul>
<hr>
<h2>¿Cuándo evitarlo?</h2>
<p>Cuando estés trabajando con grandes cantidades de datos. Para listas pequeñas, puede ser aceptable, pero en entornos reales se prefiere usar algoritmos más eficientes como <strong>QuickSort</strong>, <strong>HeapSort</strong> o <strong>MergeSort</strong>.</p>
<hr>

## Ejemplo en C++

```cpp
/**
 * @brief Ordenamiento por burbuja (Bubble Sort)
 *
 * @param vec Vector de enteros a ordenar, pasado como referencia NO constante, porque modificamos el vector.
 * @note Este algoritmo tiene complejidad O(n²)
 */
void bubbleSort(std::vector<int>& vec) {
    const size_t n = vec.size();

    for (size_t i = 0; i < n; ++i) {
        bool huboIntercambio = false;

        for (size_t j = 0; j < n - 1 - i; ++j) {
            if (vec[j] > vec[j + 1]) {
                std::swap(vec[j], vec[j + 1]);
                huboIntercambio = true;
            }
        }

        // Si no hubo intercambios, la lista ya está ordenada
        if (!huboIntercambio) break;
    }
}
```