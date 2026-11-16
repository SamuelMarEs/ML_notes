#classification #regression #ISLP #ML #statistics 
Recall the [[DistribucionPoisson|Poisson distribution]], which states that if $Y\sim \mathrm{Poisson}(\lambda)$, then 
$$
	P(Y=k)=\frac{e^{-\lambda}\lambda^{k}}{k!}.
$$
Here, $\lambda>0$ is the expected value of $Y$, i.e. $E(Y)$. It can be interpreted as the average number of occurrences of an event in a determined interval. It also happens that $\lambda$ is also the variance of the distribution $\mathrm{Var}(Y)=\lambda$. 
The Poisson distribution is typically used to model *counts*. If we wanted to predict, for example, the number of bike users given the month, time, weather, etc, then Poisson distribution is a natural fit for out response variable $Y$, which denotes the number of users given a set of predictors $X$. 
If we assume $Y$ to be a Poisson distributed variable, then all that's left is to estimate our mean $\lambda=E(Y)$, which we'll write as $\lambda(X_{1},\dots,X_{p})$, as it is a function of our predictors.
We can estimate this mean as 
$$
	\ln(\lambda(X_{1},\dots,X_{p}))=\beta_{0}+\beta_{1}X_{1}+\dots+\beta_{p}X_{p},
$$
or equivalently 
$$
	\lambda(X_{1},\dots,X_{p})=e^{\beta_{0}+\beta_{1}X_{1}+\dots+\beta_{p}X_{p}},
$$
where $\beta_{0},\dots,\beta_{p}$ are the parameters we want to estimate. Taking the $\log$ of $\lambda$ to be linear, instead of $\lambda$ itself being linear, ensures that $\lambda$ remains a positive value.
To estimate the coefficients, we use the same *maximum likelihood* approach used in [[LogisticRegression|logistic regression]], which in this case takes the form 
$$
	\ell(\beta_{0},\beta_{1},\dots,\beta_{p})=\prod_{i=1}^{n} \frac{e^{-\lambda(x_{i})}\lambda(x_{i})^{y_{i}}}{y_{i}!},
$$
where $n$ is our number of independent observations from the model, and we want to estimate our coefficients in order to maximize the likelihood $\ell$.
