- Cum sa lucram cu GitHub
- Labirint de link-uri construit in echipa

**Exemplu:** Harta Timisoarei - creeam urmatoarele fisiere, toate in acelasi folder:

Fisierul `opera.html`:
```
<a href="libertatii.html">Mergi catre Piata Libertatii</a>
<br>
<a href="catedrala.html">Mergi catre Catedrala</a>
<br>
<a href="700.html">Mergi catre Piata 700</a>
```

Fisierul `libertatii.html`:
```
<a href="opera.html">Mergi catre Piata Operei</a>
<br>
<a href="700.html">Mergi catre Piata 700</a>
```

Fisierul `catedrala.html`:
```
<a href="opera.html">Mergi catre Piata Operei</a>
```

Fisierul `700.html`:
```
<a href="opera.html">Mergi catre Piata Operei</a>
<br>
<a href="libertatii.html">Mergi catre Piata Libertatii</a>
```