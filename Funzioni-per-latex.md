### Notazione scientifica
`ns_tex(n,nrif)`  
Funzione della notazione scientifica di un singolo numero con un numero di riferimento nrif scritto in latex.
i parametri sono:
- n: numero da portare in notazione scientifico
- nrif: Opzionale, serve a dire a che ordine di grandezza deve essere portato il numero, se non specificato assume il valore di n

```python
# Es: Porto in notazione scientifica 45.897.241
>>> import menzalib as mz
>>> mz.ns_tex(45897241)

# Es: Porto in notazione scientifica 45.897.241 con l'ordine di grandezza di 135.627
>>> mz.ns_tex(45897241,135627)
```
Output:
```latex
$4.59\times 10^{7}$

$458.97\times 10^{5}$
```
### Notazione scientifica con errore
`ne_tex(x,dx)` Ritorna una stringa latex con il valore x e l'errore
Parametri:
- x: valore della misura
- dx: errore

```python
# Es: misuro x=45.897.241 +- 135.627
>>> import menzalib as mz
>>> mz.ne_tex(45897241,135627)
```
Output:
```latex
$(4.59\pm0.01)\times 10^{7}$
```

### Tabella per latex
`mat_tex(Matrice,titolo=None,file=None)`
Stampa su terminale una matrice fatta di stringhe per latex
- Matrice: matrice fatta di stringhe contenente tutti i valori
- titolo: Opzionale, il titolo della tabella
- file: Opzionale, file in cui la matrice viene stampata (ATTENZIONE SOVRASCRIVE IL FILE!)

```python
# Esempio:
>>> import menzalib as mz
>>> M=[['guardati','l\'attacco'],
		['dei','giganti']]
>>> mz.mat_tex(M,'titolo & a caso')
```
Output:
```latex
Copia tutto quello che c'è tra le linee
 --------------------------
 \begin{tabular}{cc}
 \hline
	titolo & a caso\\ 
 \hline
	guardati & l'attacco \\
	dei & giganti \\
 \hline
 \end{tabular}
--------------------------
```