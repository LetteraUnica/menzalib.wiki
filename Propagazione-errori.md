### Errore rapporto
`drapp(x, dx, y, dy)` Propaga l'errore su x/y
```python
# Es: Calcolo dell'errore su (1 +- 0.1) / (2 +- 0.3)
>>> import menzalib as mz
>>> mz.drapp(1, 0.1, 2, 0.3)
array(0.09013878)
>>> mz.drapp([1,2,3], [0.1, 0.2, 0.3], 10, 0.5)
array([0.01118034, 0.02236068, 0.03354102])
```
### Errore prodotto
`dprod(x, dx, y, dy)` Propaga l'errore su x*y

```python
# Es: Calcolo dell'errore su (1 +- 0.1) * (2 +- 0.3)
>>> import menzalib as mz
>>> mz.dprod(1, 0.1, 2, 0.3)
array(0.36055513)
>>> mz.prod([1,2,3], [0.1, 0.2, 0.3], 10, 0.5)
array([1.11803399, 2.23606798, 3.35410197])
```

### Errore potenza
`dpoli(x, dx, a, da=0)` Propaga l'errore su x^a, di default l'errore sull'esponente è nullo
```python
# Es: Calcolo dell'errore su (1 +- 0.1)^2
>>> import menzalib as mz
>>> mz.dpoli(1, 0.1, 2)
array(0.2)
>>> mz.poli([1,2,3], [0.1, 0.2, 0.3], 4)
array([ 0.4,  6.4, 32.4])

# Es: Calcolo dell'errore su 2^(3+-0.2)
>>> mz.dpoli(2, 0, 3, 0.2)
1.1090354888959124
```
### Errore logaritmo
`dlog(x, dx, base="e")` Propaga l'errore sul logaritmo naturale di x

```python
# Es: Calcolo dell'errore su log(1 +- 0.1)
>>> import menzalib as mz
>>> mz.dlog(1, 0.1)
0.1
>>> mz.dlog([1,2,3], [0.1, 0.2, 0.3])
array([0.1, 0.1, 0.1])

# Es: Errore su f(x) = log_10(1 +- 0.2) (base 10)
>>> mz.dlog(1, 0.2, 10)
0.08685889638065036
```

### Errore decibel
`d_dB(x, dx)` Propaga l'errore sulla funzione f(x)=20*log_10(x), utile per fare l'errore sui decibel

```python
# Es: Calcolo dell'errore su 20*log(1+-0.1) (Errore sulla conversione di 1 +- 0.1 in decibel)

>>> import menzalib as mz
>>> mz.d_dB(1, 0.1)
0.8685889638065035
>>> mz.d_dB([1,2,3], [0.1, 0.2, 0.3])
[0.86858896 0.86858896 0.86858896]
```
### Propagazione errore generico
`dy(f, x, pcov,jac=None)`
sia f:Rn->Rm e x in Rn, y=f(x) in Rm e pcov la matrice di covarianza di x `dy` calcola la matrice di covarianza di y. Detto in poche parole, propaga l'errore di una funzione generica.
I parametri sono:
- f: funzione che lega la x e la y
- x: valore sperimentale o di fit
- pcov: matrice di covarianza, o vettore di errori
- jac: Opzionale, jacobiana di f, se non inserita viene calcolata numericamente
```python
# Es: Calcolo l'errore di y=f(x)=x^2+1/sin(x) con x=2+-0.1
>>> import menzalib as mz
>>> def f(x):
...    return x**2+1/np.sin(x)
>>> y=f(2)
>>> dy=mz.dy(f,2,0.1)
>>> print(y,'+-',dy)
5.099750170294616 +- 0.4503308973344342


# Es: Calcolo l'errore di y=f(x)=[x^2+1/sin(x),x^2 + 1/cos(x)] con x=2+-0.1
>>> def f(x):
...    return [x**2+1/np.sin(x),x**2 + 1/np.cos(x)]
>>> y=f(2)
>>> dy=mz.dy(f,2,0.1)
>>> print(y,'+-',dy)
[5.099750170294616, 1.597002038277619] +- [0.4503309  0.92506463]

# Es: Calcolo l'errore di z=f(x,y)=[x^2+1/sin(y),y^2 + 1/cos(x)] con x=2+-0.1 e y=3+-0.2
>>>def f(x,y):
...    return [x**2+1/np.sin(y),y**2 + 1/np.cos(x)]
>>>print(mz.dy(f,[2,3],[0.1,0.2]))
#Matrice di covarianza in uscita
[[22.26750442  7.85835627]
 [ 7.85835627  3.15546014]]

# Es: Calcolo l'errore di z=f(x,y)=[x^2+1/sin(y),y^2 + 1/cos(x)] scritta in forma
# "vettoriale" con x=2+-0.1 e y=3+-0.2
>>>def f(x):
...    return [x[0]**2+1/np.sin(x[1]),x[1]**2 + 1/np.cos(x[0])]
>>>print(mz.dy(f,[2,3],[0.1,0.2]))
#Matrice di covarianza in uscita
[[22.26750442  7.85835627]
 [ 7.85835627  3.15546014]]
```

### Jacobiana
`jacobiana(f,x)`
Calcola la jacobiana di una funzione f in un punto x. Ovvero la matrice delle derivate prime di f: R^n->R^m in x   Parametri:  
- f(x, y, ...): funzione multidimensionale di cui fare la jacobiana  
- x: tupla, array o numpy array che indica il punto in cui calcolare la jacobiana  

```python
# Es: Calcolare la jacobiana di f(x)=exp(x) in x=2
>>> import numpy as np
>>> import menzalib as mz
>>> def f(x):
...     return np.exp(np.sin(x)) 
>>> mz.jacobiana(f,2)
7.38905609893065

# Es: Calcolo della jacobiana di g(x,y)=[sin(x)*cos(y), y*exp(x)] in (x, y) = (1, 3)
>>> def g(x,y):
...     return [np.sin(x)*np.cos(y), y*np.exp(x)]
>>> mz.jacobiana(g, [1,3])
array([[-0.53489523, -0.11874839],
    [ 8.15484549,  2.71828183]])
```    
Casi particolari:  
Indico con J(x) la jacobiana di f in x  
Se f: R->R ==> J(x)=f'(x)  
Se f: R^n->R ==> J(x)=gradiente(f)(x)