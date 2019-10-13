- Pentru a rula javascript online putem folosi: https://rextester.com/l/js_online_compiler
- Exemplul 1: afisarea numerelor de la a la b

```
a = 10;
b = 20;

for (x = a; x <= b; x = x + 1) {
    print(x)
}
```

- Exemplul 2: suma numerelor dintr-un array
```
n = 5
a = [4,-6,3,0,2]
suma = 0
for (x = 0; x < n; x = x + 1) {
    suma = suma + a[x]
}
print("Suma este " + suma)
```

- Exemplul 3: cate numere pare sunt intr-un array
```
n = 5
a = [4,-6,3,0,2]
pare = 0
for (x = 0; x < n; x = x + 1) {
    if (a[x] % 2 == 0) {
        pare = pare + 1
    }
}
print("Avem " + pare + " numere pare in array")
```

- Probleme cu care putem exerseza si aprofunda:
** https://www.pbinfo.ro/?pagina=probleme&id=109
** https://www.pbinfo.ro/?pagina=probleme&id=105
https://www.pbinfo.ro/?pagina=probleme&id=832
https://www.pbinfo.ro/?pagina=probleme&id=469
https://www.pbinfo.ro/?pagina=probleme&id=106