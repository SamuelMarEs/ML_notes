#statistics #mean #variance 
Dada una **población** grande $\{x_1, ... ,x_N\}$ con media $\mu$ y varianza $\sigma^2$, vamos a crear una **muestra** $\{X_1, ..., X_n\}$, que es un subconjunto de la población, de tamaño $n$. Cada una de estas muestras es una [[VariableAleatoria|variable aleatoria]]. 
La idea de la estadística es preguntarnos, ¿podemos inferir algo sobre la **población** en base a la **muestra aleatoria**?

Para la **población** tenemos las siguientes "estadísticas":
$$\mu = \frac{1}{N}\sum_{i=1}^{N}x_i \quad\text{y}\quad \sigma^2=\frac{1}{N}\sum_{i=1}^{N}(x_i-\mu)^2.$$

De la misma forma tenemos las estadísticas equivalentes para la **muestra**:
$$\bar{X}=\frac{1}{n}\sum_{i=1}^{n}X_i \quad\text{y}\quad \hat{\sigma}^2=\frac{1}{n}\sum_{i=1}^{n}(X_i-\bar{X})^2,$$
que son la [[ValorEsperado|media]] muestral y la [[Varianza_DesviacionEstandar|varianza]] muestral.
En general, la media y la varianza de la población no se pueden calcular, pero se pueden aproximar utilizando la media muestral y la varianza muestral.

En total hay $\binom{N}{n}$ muestras aleatorias posibles, todas equiprobables. Esto se llama **muestreo aleatorio simple**. 

