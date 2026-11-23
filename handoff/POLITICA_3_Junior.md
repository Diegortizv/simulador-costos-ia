# Handoff: Política 3 (Junior)

Hola Junior. Este documento tiene todo lo que necesitas para hacer la **Política 3** del proyecto, y la comparación de políticas junto con Michelle. Está escrito para ti o para tu agente de IA: no hace falta haber leído el enunciado completo.

Archivos que recibes:
- `simulador_costos_ia.ipynb`: el notebook, ya ejecutado.
- `precios_modelos.csv`: los precios de los modelos.
- `consultas_reales.csv`: las consultas reales, para que no tengas que descargarlas.
- Este archivo.

## 1. Contexto en 5 líneas

- Simulamos un mes (30 días x 500 consultas) de la factura de un asistente de IA: cada consulta tiene tokens de entrada y de salida, y se cobra `(tokens_entrada * precio_entrada + tokens_salida * precio_salida) / 1,000,000`.
- Hay 3 modelos, con precios en USD por millón de tokens (entrada / salida): `pequeno` 0.25 / 1.25, `mediano` 3.00 / 15.00, `grande` 15.00 / 75.00.
- Cada modelo atiende bien consultas de hasta cierta cantidad de tokens de entrada (`CAPACIDAD`): pequeño 200, mediano 1000, grande sin límite práctico.
- Una **política** es la regla que decide qué modelo atiende cada consulta. La Política 1 (ya hecha) manda las cortas al pequeño, las medianas al mediano y las largas al grande.
- El objetivo de la Parte 8B es comparar 3 políticas con los **datos reales**: cuánto cuesta cada una y cuántas consultas atiende bien.

## 2. Qué ya está hecho (Diego)

| Sección del notebook | Qué hay |
|---|---|
| 0 Portada | Título, integrantes, resumen, cómo ejecutar, quién hizo qué |
| 1 Setup | Imports (numpy, pandas, matplotlib, seaborn) y estilo de gráficos |
| 2 Parámetros configurables | `MODELOS`, `PRECIOS`, `CAPACIDAD`, `UMBRALES`, `NUM_DIAS`, `CONSULTAS_POR_DIA`, etc. |
| 3 Funciones del simulador | `generar_consultas`, `asignar_modelo`, `calcular_costo`, `evaluar_atencion` |
| 4 Motor de simulación | El contrato de una política, `politica_por_tamano` (Política 1) y `ejecutar_simulacion` |
| 5 Simulación con datos simulados | El mes simulado con la Política 1 |
| 6 Dashboard | Estadísticas, los 5 gráficos y `crear_dashboard` |
| 7 Datos reales | Carga de `consultas_reales.csv`, `precios_csv`, matrices reales y la **Política 1 con datos reales** (`registro_p1`, `detalle_p1`) |
| 7b Simulado vs real | Tabla y gráfico comparando las dos fuentes |
| 8 y 8.1 | Lo que pide el enunciado para la Parte 8B y una guía para el equipo |
| 8.2 | La sección de Michelle (vacía) |
| 8.3 | **Tu sección** (vacía) |
| 8.4 | La comparación, de los dos (vacía) |
| 9 Adicional | Presupuesto con tope (Diego) |
| 10 Conclusiones generales | Pendiente, para los tres |

El notebook corre de inicio a fin sin errores tal como te llega, con las secciones 8.2, 8.3 y 8.4 vacías.

## 3. Cómo ejecutar

- **Colab:** sube `precios_modelos.csv` y `consultas_reales.csv` al panel de archivos (`/content`) y usa *Entorno de ejecución > Reiniciar sesión y ejecutar todo*.
- **Local:** abre el notebook en Jupyter con los dos CSV en la misma carpeta y ejecuta todo.
- El notebook ya viene **ejecutado**: puedes leer todas las salidas (números y gráficos) sin correr nada.

## 4. Código reutilizable

Reusar el código de Diego es **opcional**: si prefieres escribir lo tuyo, adelante, siempre que cumplas las reglas de la sección 7 de este documento. Pero con esto la política sale en pocas líneas.

| Nombre | Qué es | Sección |
|---|---|---|
| `MODELOS`, `PRECIOS`, `CAPACIDAD`, `UMBRALES`, `NUM_DIAS`, `CONSULTAS_POR_DIA`, `COLORES_MODELO` | Parámetros. `MODELOS = ["pequeno", "mediano", "grande"]` | 2 |
| `asignar_modelo(tokens_entrada, umbrales) -> np.ndarray` | Regla por tamaño: índice de modelo por consulta | 3 |
| `politica_por_tamano(tokens_dia) -> np.ndarray` | Política 1, ejemplo del contrato de una política | 4 |
| `ejecutar_simulacion(tokens_entrada, tokens_salida, politica, precios, capacidad, modelos, presupuesto=None) -> (registro, detalle)` | Corre cualquier política día por día | 4 |
| `tokens_entrada_sim`, `tokens_salida_sim`, `registro_sim`, `detalle_sim` | Datos simulados y su resultado con la Política 1 | 5 |
| `calcular_estadisticas(registro, detalle) -> dict` | Estadísticas del mes: `costo_total`, `pct_bien_atendidas`, `costo_por_consulta_bien_atendida`, `consultas_bien_atendidas`, `consultas_totales` y más | 6 |
| `imprimir_estadisticas(stats, titulo) -> None` | Imprime el bloque de estadísticas | 6 |
| `graficar_costo_acumulado(ax, registros, titulo, escala_log=False, presupuesto=None) -> None` | Dibuja una línea de costo acumulado por cada entrada del `dict` `registros` | 6 |
| `crear_dashboard(registro, detalle, stats, modelos, umbrales, titulo, ruta_png=None) -> plt.Figure` | Dashboard completo de 2 x 3 de cualquier política | 6 |
| `tokens_entrada_reales`, `tokens_salida_reales` | Matrices reales, forma `(30, 500)` | 7 |
| `precios_csv` | Precios leídos de `precios_modelos.csv`, matriz 3 x 2 | 7 |
| `registro_p1`, `detalle_p1` | Política 1 con datos reales | 7 |

Qué devuelve `ejecutar_simulacion`:
- `registro`: un `DataFrame` con una fila por día y columnas `dia`, `consultas`, `tokens_entrada`, `tokens_salida`, `costo_dia`, `costo_acumulado`, `bien_atendidas`, `consultas_<modelo>` y `costo_<modelo>`.
- `detalle`: un `DataFrame` con una fila por consulta (15,000) y columnas `dia`, `consulta`, `tokens_entrada`, `tokens_salida`, `modelo`, `costo`, `bien_atendida`.

Los ejemplos de abajo usan una **política inventada** (una regla por tamaño con umbrales más bajos) para no resolver tu tarea. Se pueden pegar tal cual en tu sección y corren.

**Escribir y correr una política:**

```python
def politica_ejemplo(tokens_dia: np.ndarray) -> np.ndarray:
    """Ejemplo: regla por tamaño con umbrales más bajos. Retorna un índice de modelo por consulta."""
    return asignar_modelo(tokens_dia, [100, 500])

registro_ej, detalle_ej = ejecutar_simulacion(tokens_entrada_reales, tokens_salida_reales, politica_ejemplo,
                                              precios_csv, CAPACIDAD, MODELOS)
print(registro_ej.shape, detalle_ej.shape)
```

**Sacar sus estadísticas:**

```python
stats_ej = calcular_estadisticas(registro_ej, detalle_ej)
imprimir_estadisticas(stats_ej, "Datos reales - Política de ejemplo")
print(f"Costo total: USD {stats_ej['costo_total']:,.2f} | bien atendidas: {stats_ej['pct_bien_atendidas']:.2f}% "
      f"| costo por consulta bien atendida: USD {stats_ej['costo_por_consulta_bien_atendida']:.6f}")
```

**Dibujar la comparación del costo acumulado:**

```python
fig, ax = plt.subplots(figsize=(10, 5))
graficar_costo_acumulado(ax, {"Política 1": registro_p1, "Ejemplo": registro_ej},
                         "Aquí va un título que diga la conclusión", escala_log=True)
plt.show()
```

**Opcional, un dashboard completo:**

```python
fig = crear_dashboard(registro_ej, detalle_ej, stats_ej, MODELOS, UMBRALES, "Datos reales - Política de ejemplo")
plt.show()
```

## 5. Tu tarea: Política 3

Lo que dice el enunciado: **"Todo al modelo pequeño: mínimo costo, sin importar la capacidad"**.

- **Contrato de una política:** `politica(tokens_dia: np.ndarray) -> np.ndarray`. Recibe los tokens de entrada de **un día** (un array 1-D de 500 valores) y retorna **un índice de modelo por consulta** (enteros que apuntan a `MODELOS`, con la misma forma que `tokens_dia`). `ejecutar_simulacion` la llama una vez por día.
- **Tip:** busca el índice del modelo por su nombre, `MODELOS.index("pequeno")`, en vez de escribir `0` a mano. Así sigue funcionando si alguien cambia el orden de `MODELOS`.
- Corre tu política con los **datos reales** y con `precios_csv`: `tokens_entrada_reales`, `tokens_salida_reales`, `precios_csv`, `CAPACIDAD`, `MODELOS`.
- **Nombres de salida obligatorios:** `registro_p3` y `detalle_p3`. La comparación de la 8.4 y la integración dependen de estos nombres exactos.
- Agrega una celda markdown antes de cada celda de código explicando qué hace y por qué, y una celda markdown con tu interpretación: qué pasa con el costo y con las consultas bien atendidas, comparado con la Política 1.

## 6. Tarea compartida: comparación 8.4 (Michelle y Junior)

Lo que pide el enunciado para esta sección:
- "Un gráfico comparando el costo acumulado de las tres políticas a lo largo de los días"
- "Una tabla resumen con el costo total, el porcentaje de consultas bien atendidas y el costo por consulta bien atendida de cada política"
- "Un párrafo de conclusión respondiendo: **¿Qué política conviene a la empresa y por qué?**"

**Orden de trabajo:**
1. Cada uno hace su política (8.2 y 8.3) y se la manda a Diego.
2. Diego integra las dos en el notebook maestro y se los redistribuye.
3. Ustedes dos arman la 8.4 sobre el notebook integrado.

Mientras esperan el paso 2 pueden escribir la 8.4 solo con la Política 1, armada sobre un `dict` de políticas (por ejemplo `{"Política 1": (registro_p1, detalle_p1)}`), para que agregar P2 y P3 después sea agregar dos entradas.

**Reparto sugerido** (es solo una sugerencia, cámbienlo si quieren): Michelle el gráfico, Junior la tabla, y la conclusión entre los dos.

**Tips:**
- La Política 2 cuesta aprox. 10 veces lo que la Política 1 y aprox. 60 veces lo que la Política 3. En escala lineal las otras dos líneas quedan aplastadas contra el piso: usen `escala_log=True` en `graficar_costo_acumulado` o etiquetas al final de cada línea (la función ya anota el total final de cada una).
- `calcular_estadisticas` ya da las tres columnas de la tabla: `costo_total`, `pct_bien_atendidas` y `costo_por_consulta_bien_atendida`.
- **Ojo con la trampa:** la Política 3 tiene el costo por consulta bien atendida **más bajo** de las tres, pero deja aprox. 16.8% de las consultas mal atendidas. La conclusión tiene que pesar eso, no solo mirar el número más chico.

## 7. Reglas

- Trabaja **solo entre tus marcadores**: `### INICIO - Política 3 (Junior)` y `### FIN - Política 3 (Junior)`. Para la 8.4, entre `### INICIO - Comparación de políticas (Michelle y Junior)` y `### FIN - Comparación de políticas (Michelle y Junior)`. No edites nada fuera de ellos.
- No modifiques las funciones de Diego. Si necesitas un cambio, pídeselo.
- No reasignes nombres de Diego (`registro_p1`, `MODELOS`, `precios_csv`, `PRESUPUESTO`, etc.): la sección 9 corre después de la tuya y los usa. Usa nombres propios con sufijo, como `politica_todo_pequeno` o `stats_p3`.
- El único `for` sobre los datos es el que recorre los días, y ya lo hace `ejecutar_simulacion`. Nada de `for` ni comprehensions sobre consultas, ni `df.apply(axis=1)` ni `iterrows`.
- Nombres en español y el estilo del notebook: comentarios y textos en español (los términos técnicos en inglés como array o DataFrame están bien), type hints y un docstring de una línea en cada función, una función por celda, gráficos con título y ejes con unidades.
- **Regla de caracteres:** solo caracteres que se escriben con un teclado en español (Latinoamérica): letras, números, puntuación ASCII, `á é í ó ú ü ñ`, `¿ ¡ ° ¬`. Nada de emojis, rayas largas, flechas, comillas curvas, el signo de multiplicación ni el de aproximadamente. En su lugar: `-`, `->`, `x` (o `*` en fórmulas) y `aprox.`. Aplica al código, a los markdown, a los títulos de los gráficos y a lo que se imprime.
- El notebook tiene que seguir pasando *Reiniciar sesión y ejecutar todo* sin errores.
- No se usan librerías de proveedores de IA.

## 8. Cómo verificar

Con los datos reales y el `precios_modelos.csv` que te mandamos, deberías obtener:

| Política | Costo total | % bien atendidas | Mal atendidas | Costo por consulta bien atendida |
|---|---|---|---|---|
| 1, Regla por tamaño | USD 12.67 | 100.00% | 0 | USD 0.000844 |
| 3, Todo al pequeño | USD 2.08 | 83.17% | 2,524 | USD 0.000166 |

Si el profesor publica otro `precios_modelos.csv` con precios distintos, estos números cambian y Diego actualiza la tabla.

## 9. Cómo entregar

Mándale a Diego el notebook con tus celdas **ejecutadas**, con salidas (o solo las celdas que están entre tus marcadores). Antes de mandarlo revisa:

- [ ] *Reiniciar sesión y ejecutar todo* corre sin errores.
- [ ] Existen `registro_p3` y `detalle_p3`, con esos nombres exactos.
- [ ] Los números coinciden con la tabla de la sección 8 de este documento.
- [ ] Hay markdown explicando la política y su resultado.
- [ ] Todo cumple la regla de caracteres.

## 10. Para el informe y la exposición

- **Informe:** se necesita la interpretación del gráfico comparativo de políticas (qué muestra y qué se concluye) y la conclusión de cuál política conviene y por qué. Pueden reusar lo que escriban en la 8.4.
- **Exposición:** hay un bloque de 2 minutos de "Análisis de políticas": resultados con datos reales, la tabla comparativa y qué política conviene. Es de ustedes dos.
- El profesor puede preguntarle a cualquiera sobre cualquier parte del código, así que conviene que entiendas también las secciones 3, 4 y 9 (las funciones, el motor y el presupuesto), y que Diego y Michelle entiendan tu política.
