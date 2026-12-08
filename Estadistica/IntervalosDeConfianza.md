#statistics
#### Definición
Dada una [[MuestrasAleatorias|muestra aleatoria]] $\{ X_{1},\dots,X_{n} \}$ con media de población $\mu$ y [[MedidasMuestrales|media muestral]] $\bar{X}$.
Un intervalo de confianza de $p\%$ para $\mu$ es un intervalo aleatorio, centrado alrededor de $\bar{X}$, que contiene a $\mu$ con una probabilidad $p\%$.

En general, no se dice que hay una probabilidad de $p\%$ de que el intervalo contenga a $\mu$, si no que se interpreta como que si generamos $\bar{X}$ de forma aleatoria, y establecemos el intervalo alrededor de esta $\bar{X}$, y repetimos esto varias veces, entonces el $p\%$ de las veces el intervalo va a contener a $\mu$.

¿Cómo calculamos los intervalos de confianza? 
Sea $[\bar{X}-q,\bar{X}+q]$, $q>0$, el intervalo de confianza de $p\%$. Entonces $q$ es un valor real tal que 
$$
	P(-q\leq \bar{X}-\mu\leq q)=p=1-\alpha,
$$
para $\alpha=1-p$. Por ejemplo si queremos el intervalo de confianza de $95\%$, entonces $p=0.95$ y $\alpha=0.05$.
La forma más sencilla de resolver esta ecuación para $q$, es transformar $\bar{X}$ en una distribución [[DistribucionNormal|normal estándar]]. 
Sea $\Phi$ la cdf de una variable aleatoria $\mathcal{N}(0,1)$, entonces si $\Phi(Z)=p=1-\alpha$, entonces existe un número $Z(\alpha)$ que satisface la ecuación anterior (en particular este número sería $\Phi ^{-1}(1-\alpha)$).
Entonces, tenemos que 
$$
	P\left( -z\left( \frac{\alpha}{2} \right)\leq \frac{\bar{X}-\mu}{\sigma / \sqrt{ n }}\leq z\left( \frac{\alpha}{2} \right) \right) =p=1-\alpha,
$$
y dado que $\frac{\bar{X}-\mu}{\sigma / \sqrt{ n }}\sim \mathcal{N}(0,1)$, entonces $z\left( \frac{\alpha}{2} \right)$ se puede calcular mediante tablas o computacionalmente de forma sencilla. Por ejemplo, para $p=0.95$, tenemos $\alpha=0.05$ y $Z(0.025)=1.96$.
En general, tenemos que el intervalo de confianza del $p\%$ para $\mu$ es 
$$
	\bar{X}\pm \frac{\sigma}{\sqrt{ n }}\cdot z\left( \frac{\alpha}{2} \right).
$$
Esta fórmula para calcular los intervalos de confianza depende de que es conozca $\sigma$, de lo contrario se suele usar una fórmula distinta.

