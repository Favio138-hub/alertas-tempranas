# Alertas tempranas de deforestación

GFP Subnacional mantiene este visor para la lectura de las alertas de pérdida de bosque que GeoBosques (Ministerio del Ambiente, PNCB) publica dentro de las Áreas de Conservación Regional y de su zona de influencia. El polígono, el código y la fecha de detección llegan de esa fuente. El visor los contrasta con un par Sentinel-2, muestra una propuesta de la red neuronal y registra la clase, la causa y la confianza al guardar el formulario.

En línea: https://www.gfpsubnacional.pe/sistema-de-alertas-tempranas-de-deforestacion/

La red propone. El registro lo produce el formulario. Las claves de ingreso no están en este repositorio.

## Lectura de la alerta

La unidad de trabajo es la alerta ya publicada: polígono, código, fecha de imagen y territorio (región, ámbito, ACR y periodo). El contorno de trabajo es el de GeoBosques. Si el contorno se edita, la edición queda registrada sobre ese mismo polígono.

La evidencia óptica es Sentinel-2 L2A, catálogo Earth Search. Alrededor de la fecha de detección se buscan dos escenas, una anterior y una posterior, con tope de nubosidad. Ese par orienta la fotointerpretación. El reporte guarda las escenas elegidas en el formulario.

La capa de Global Forest Watch es una referencia visual del año en curso, de enero a la fecha, recortada al ACR y a su zona de influencia. Queda fuera de la bandeja de clasificación y fuera del PDF.

La constatación de campo adjunta una fotografía. La coordenada se guarda en UTM. Si el archivo trae la ubicación del celular, el visor usa esa coordenada en lugar del centro de la alerta. La fotografía de campo va en el reporte de constatación. El informe de la alerta reúne la ubicación, el mapa, el par de imágenes, la clase asignada y la afectación.

## La red neuronal

La sugerencia automática sale de una ResNet18 con dos cabezas. El visor no ejecuta PyTorch: lee un archivo estático, `propuestas.json`, armado antes de publicar. Si una alerta no tiene recorte evaluado, la ficha lo dice y no se inventa una causa.

La arquitectura sigue el artículo de McCallum y colaboradores (*Remote Sensing* 2023, 15, 5204). En ese trabajo, sobre recortes Sentinel-2 en color, ResNet18 superó a VGG16, ResNet34 y MobileNetV2. La etiqueta del artículo es binaria: hay pérdida visible, o no. Aquí se conserva esa cabeza y se añade una segunda, porque el catálogo del visor pide la causa (`cat_causa`), no solo el sí o el no.

### Bloque residual

ResNet parte de He y colaboradores (CVPR 2016). En una red plana, cada capa tiene que aprender la función completa. En un bloque residual aprende el residuo y se lo suma a la entrada:

$$
\mathbf{y} = \mathcal{F}(\mathbf{x}) + \mathbf{x}
$$

$\mathcal{F}$ son dos convoluciones $3\times 3$, cada una con normalización por lotes. La activación ReLU va después de la primera y después de la suma. Cuando el número de canales o el tamaño espacial cambian, el atajo deja de ser la identidad y pasa por una convolución $1\times 1$:

$$
\mathbf{y} = \mathcal{F}(\mathbf{x}) + W_s\mathbf{x}
$$

Esa suma es lo que permite afinar una red de 18 capas partiendo de pesos ya entrenados, en lugar de aprender el extractor desde cero con el cuaderno de las ACR.

### Cuerpo ResNet18

La entrada es un recorte RGB de $224\times 224$. El cuerpo es el ResNet18 de torchvision con los pesos ImageNet-1K V1. La capa final de 1 000 clases de ImageNet se retira (`Identity`). Queda un vector de 512 números, el promedio espacial de la última etapa.

| Etapa | Operación | Canales | Tamaño |
|---|---|---:|---:|
| Entrada | recorte RGB | 3 | 224 |
| Tallo | convolución $7\times 7$, paso 2, y max-pool $3\times 3$ | 64 | 56 |
| Etapa 1 | 2 bloques residuales | 64 | 56 |
| Etapa 2 | 2 bloques; el primero con paso 2 | 128 | 28 |
| Etapa 3 | 2 bloques; el primero con paso 2 | 256 | 14 |
| Etapa 4 | 2 bloques; el primero con paso 2 | 512 | 7 |
| Agregado | promedio global | 512 | 1 |

Ocho bloques por dos convoluciones, más la convolución del tallo, dan las 17 convoluciones del cuerpo. Las dos cabezas lineales ocupan el lugar de la capa densa original. Por eso el nombre sigue siendo ResNet18: misma profundidad, otra salida.

```mermaid
flowchart LR
  chip["Recorte RGB 224 px"] --> tallo["Convolución 7×7 y pool"]
  tallo --> etapas["Cuatro etapas residuales"]
  etapas --> vector["Vector de 512"]
  vector --> binaria["Cabeza binaria · 2 clases"]
  vector --> causa["Cabeza de causa · 16 clases"]
```

### Dos cabezas sobre el mismo vector

Las dos salidas leen el mismo vector de 512. No hay una red para el sí/no y otra para la causa.

$$
z^{\mathrm{bin}} = W_{\mathrm{bin}}\, h + b_{\mathrm{bin}}, \qquad
z^{\mathrm{causa}} = W_{\mathrm{causa}}\, h + b_{\mathrm{causa}}
$$

$h\in\mathbb{R}^{512}$. La cabeza binaria tiene 2 logits (sin pérdida visible / con pérdida visible). La cabeza de causa tiene un logit por cada identificador de `cat_causa`:

| Id | Causa | Id | Causa |
|---:|---|---:|---|
| 1 | Agricultura | 9 | Energía |
| 2 | Ganadería | 10 | Transporte |
| 3 | Extracción forestal | 11 | Ocupación humana |
| 4 | Extracción de fauna | 12 | Restos arqueológicos |
| 5 | Hidrobiológicos | 13 | Otros |
| 6 | Minería | 14 | Natural |
| 7 | Hidrocarburos | 15 | Incendio antrópico |
| 8 | Turismo | 99 | Falsa alerta |

La falsa alerta (99) es la clase negativa del artículo: en el cuaderno, esa fila enseña «no» a la cabeza binaria y «falsa alerta» a la cabeza de causa.

La probabilidad de cada cabeza es un softmax. La causa propuesta es la de mayor probabilidad. La confiabilidad Alta exige que esa probabilidad llegue a 0,80, el umbral con el que en el artículo la mayoría de las imágenes quedó en consenso. Por debajo de 0,80 la ficha marca Baja. En el catálogo del visor, Alta es el id 1 y Baja es el id 2.

### Qué entra a la red

El recorte es la imagen en color del momento posterior (`chip_despues`), guardada con la alerta. Se redimensiona a 224 px. En entrenamiento se voltea al azar en horizontal y en vertical, igual que en el artículo. Luego se normaliza con la media y la desviación de ImageNet, canal por canal:

$$
x' = \frac{x - \mu}{\sigma}, \quad
\mu = (0{,}485;\ 0{,}456;\ 0{,}406), \quad
\sigma = (0{,}229;\ 0{,}224;\ 0{,}225)
$$

La red ve el color verdadero del recorte. No recibe las bandas del infrarrojo de onda corta ni los índices NDVI o NBR. Esa es la misma familia de entrada del artículo, y también su límite: una lectura visual del JPEG, no una clasificación espectral píxel a píxel.

### Cómo se arma el cuaderno

Entran solo las alertas que ya tienen `causa_id` y un recorte posterior guardado en la base. La etiqueta es la causa registrada en el formulario. El cuaderno no se etiqueta a mano por segunda vez ni se completa con polígonos nuevos.

La partición es por causa, con semilla fija: 60 % entrenamiento, 20 % validación y 20 % prueba. Una causa con menos de cinco filas se queda entera en el entrenamiento, para no evaluar una clase con un solo ejemplo. Si el cuaderno es demasiado corto para sostener la validación, el script lo advierte: ese número deja de ser una prueba independiente.

### Cómo se entrena

Se parte de los pesos ImageNet y se afinan el cuerpo y las dos cabezas juntos. El optimizador es el de la sección 2.7 del artículo: descenso por gradiente estocástico con momento.

| Parámetro | Valor |
|---|---|
| Tasa de aprendizaje | $10^{-3}$ |
| Momento | 0,9 |
| Penalización L2 | $5\times 10^{-4}$ |
| Tamaño de lote | 32 |
| Lado del recorte | 224 px |
| Épocas por defecto en este cuaderno | 20 |

El artículo usó 50 épocas sobre 43 108 imágenes. Con el cuaderno de las ACR el valor por defecto baja a 20: alargar el entrenamiento sobre pocas filas memoriza el cuaderno.

La pérdida es la suma de dos entropías cruzadas, una por cabeza:

$$
\mathcal{L} = \operatorname{CE}\!\left(z^{\mathrm{bin}}, y^{\mathrm{bin}}\right) + \operatorname{CE}\!\left(z^{\mathrm{causa}}, y^{\mathrm{causa}}\right)
$$

Para que una causa frecuente no se quede con el gradiente, cada fila se sortea con peso inverso a su frecuencia:

$$
w_i = \frac{1}{n_{c(i)}}
$$

$n_{c(i)}$ es cuántas filas del entrenamiento comparten la causa de la fila $i$. En cada época el muestreo repone filas, así las causas raras aparecen tantas veces como las comunes.

Se conserva el estado de la época con menor pérdida de validación. El acuerdo que imprime el entrenamiento compara esa salida con las causas ya guardadas. Mide consistencia con el formulario. No es un censo nuevo y no es una exactitud global del sistema de alertas. Por eso este repositorio no publica un porcentaje de acierto de la red.

### Cómo se lee una alerta

Sobre el recorte posterior, sin volteos:

$$
p_{\mathrm{def}} = \operatorname{softmax}\!\left(z^{\mathrm{bin}}\right)_{1}, \qquad
p_k = \operatorname{softmax}\!\left(z^{\mathrm{causa}}\right)_{k}
$$

La causa propuesta es $\arg\max_k p_k$. Hay pérdida visible para la cabeza binaria cuando $p_{\mathrm{def}} \ge 0{,}5$. La ficha del visor guarda la causa, su probabilidad, la confiabilidad (Alta si $p_k \ge 0{,}80$) y $p_{\mathrm{def}}$.

La ficha publicada reúne 2 284 lecturas. En 820 la probabilidad de la causa llega al umbral 0,80. En 1 464 queda por debajo. Esas dos cifras describen la confianza que la red se asigna. No describen cuántas coinciden con una revisión posterior.

En el visor, la propuesta rellena el formulario solo cuando la alerta sigue pendiente y todavía no hay una clasificación guardada. Al guardar, queda la elección del formulario. En una alerta ya clasificada, la ficha muestra la propuesta y no pisa lo registrado.

### Mapa de oclusión

El artículo localiza la pérdida dentro del recorte tapando la imagen, no con una red de segmentación. Aquí se hace igual, y solo en la lectura individual, fuera de la ficha masiva.

Se recorre el recorte con una ventana de $32\times 32$ px. Cada ventana se pone a cero y se vuelve a pasar por la red. El calor de ese cuadro es cuánto cae la probabilidad de la causa ganadora:

$$
\Delta(u,v) = \max\bigl(0,\ p(c\mid I) - p(c\mid I \text{ sin la ventana } w_{u,v})\bigr)
$$

Las ventanas se promedian donde se solapan. La zona caliente, por encima de 0,55 del máximo del mapa, se encierra en un rectángulo. Con la extensión del recorte (Web Mercator, columnas `rec_*`) ese rectángulo pasa a coordenadas geográficas y se guarda como borrador.

Ese rectángulo es una hipótesis de dónde miró la red. El polígono de la alerta sigue siendo el de GeoBosques.

## Límite de la propuesta

La red repite, sobre un recorte en color, el patrón de las causas ya registradas en el visor. Una alerta sin recorte utilizable queda fuera de la ficha. Una probabilidad alta no sustituye el par Sentinel ni el formulario. El contorno oficial no sale del mapa de oclusión.

## Referencias

- He, K.; Zhang, X.; Ren, S.; Sun, J. Deep Residual Learning for Image Recognition. CVPR, 2016.
- McCallum et al. *Remote Sensing* 2023, 15, 5204. ResNet18 sobre recortes Sentinel-2 en color; etiqueta binaria; localización por oclusión; umbral de consenso 0,80.
- Pesos de partida: ResNet18 ImageNet-1K V1, torchvision.
