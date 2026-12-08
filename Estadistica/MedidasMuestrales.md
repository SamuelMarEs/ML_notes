#statistics #mean #variance
Sea $\{ X_{1},\dots,X_{n} \}$ una [[MuestrasAleatorias|muestra aleatoria]]. Sabemos que la [[ValorEsperado|media]] muestral y la [[Varianza_DesviacionEstandar|varianza]] muestral están definidas como 
$$
	\bar{X}=\frac{1}{n} \sum_{i=1}^{n}X_{i},\quad\text{y}\quad \hat{\sigma}^{2}=\frac{1}{n}\sum_{i=1}^{n}(X_{i}-\bar{X})^{2}.
$$
Estas dos medidas son en si mismas [[VariableAleatoria|variables aleatorias]], puesto que su valor depende de la muestra aleatoria tomada.
### Media muestral
Se puede mostrar que $E(\bar{X})=\mu$.  
Sabemos que 
$$E(\bar{X})=E\left(\frac{1}{n}\sum_{i=1}^{n}X_i\right)=\frac{1}{n}\sum_{i=1}^{n}E(X_i).$$
Tomemos en cuenta que $E(X_i)=\mu$ y $Var(X_i)=\sigma^2$  para todos los $X_i$. Por lo tanto se sigue de forma inmediata que 
$$E(\bar{X})=\mu.\quad\square$$
¿Y que hay de la varianza de esta media muestral? Es decir, que sucede con $Var(\bar{X})$. 

Si asumimos que todas las muestras $X_i$ son independientes entre sí, tenemos
$$Var(\bar{X})=Var\left(\frac{1}{n}\sum_{i=1}^{n}X_i\right)=\frac{1}{n^2}\sum_{i=1}^{n}Var(X_i),$$
de lo cuál se sigue inmediatamente que 
$$Var(\bar{X})=\frac{\sigma^2}{n}.$$
De forma más general, es decir sin asumir independencia entre las muestras, se tiene que
$$Var(\bar{X})=\frac{\sigma^2}{n}\left[1-\frac{n-1}{N-1}\right].$$
Para mostrar esto primero tenemos que enunciar el siguiente lema:
**Lema:** $Cov(X_i, X_j)=-\frac{\sigma^2}{N-1}$ si $i\neq j$.
Entonces, tenemos que:
$$\begin{align}
Var(\bar{X})&=Cov(\bar{X},\bar{X}) \\
			&=Cov\left(\frac{1}{n}\sum_{i=1}^{n}X_i, \frac{1}{n}\sum_{j=1}^{n}X_j\right) \\
			&=\frac{1}{n^2}\sum_{i=1}^{n}\sum_{j=1}^{n}Cov(X_i,X_j) \\
			&=\frac{1}{n^2}\left[\sum_{i=j}Cov(X_i,X_j)+\sum_{i\neq j}Cov(X_i,Xj)\right]  \\
			&=\frac{1}{n^2}\left[n\sigma^2+n(n-1)\left(-\frac{\sigma^2}{(N-1)}\right)\right] \\
			&=\frac{\sigma^2}{n}\left[1-\frac{n-1}{N-1}\right].\quad\square
\end{align}$$

Por el [[TeoremaLimiteCentral|teorema central del límite]], se puede mostrar que $\bar{X}\sim \mathcal{N}(\mu,\sigma^{2} / n)$.
En base a esto, es directo ver que, conforme $n\to \infty$, se tiene que 
$$
	\underbrace {\frac{\bar{X}-\mu}{\sigma / \sqrt{ n }}\sim \mathcal{N}(0,1)}_{n\to \infty}.
$$
Lo que esto nos permite es ver que 
$$
	P\left(\frac{\bar{X}-\mu}{\sigma / \sqrt{ n }}\leq a\right)=\Phi(a),
$$
donde $\Phi$ es la cdf de $Z\sim \mathcal{N}(0,1)$. En base a esto es que se construyen los [[IntervalosDeConfianza|intervalos de confianza]].

### Varianza muestral

^1e408e

Ahora vamos a trabajar con la varianza muestral. En particular, ¿qué sucede si calculamos su valor esperado? Es decir:
$$\begin{align}
E(\hat{\sigma}^{2})&=\frac{1}{n}\sum_{i=1}^{n}E[X_{i}^{2}-\bar{X}^{2}]  \\
 & = \frac{1}{n}\sum_{i=1}^{n}[(Var(X_{i})+E(X_{i})^{2})-(Var(\bar{X})+E(\bar{X})^{2})]  \\
 & = \frac{1}{n}\sum_{i=1}^{n}\left[ \sigma^{2}-\frac{\sigma^{2}}{n}\left( 1-\frac{n-1}{N-1} \right) \right] \\
 & =\frac{\sigma^{2}}{n} \frac{N(n-1)}{N-1}.
\end{align}$$
Entonces tenemos que 
$$
	E\left( \frac{n(N-1)}{N(n-1)} \hat{\sigma}^{2} \right) = \sigma^{2}.
$$
Lo que esto nos dice es que $\frac{n(N-1)}{N(n-1)}\hat{\sigma}^{2}$ es una estimación imparcial o "buena" de la varianza de la población.
Es decir, la varianza muestral está directamente relacionada con la varianza de la población, tomando un factor de corrección $\frac{N(n-1)}{N-1}$.

Lo que esto nos permite hacer es dar una nueva expresión para la varianza de la media muestral como variable aleatoria: 
$$
	\mathrm{Var}(\bar{X})=\hat{\sigma}^{2} \frac{N-n}{N(n-1)}.
$$
