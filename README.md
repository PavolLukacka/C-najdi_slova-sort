# Nájdi slová a zoraď ich (C)

Program v **C**, ktorý v súbore nájde slová, zoradí ich podľa abecedy a vypíše počet. Tri verzie podľa algoritmu:

| Súbor | Algoritmus |
|---|---|
| `lukacka_pavol Bubble sort.c` | Bubble sort |
| `lukacka_pavol Quicksort.c` | Quicksort |
| `lukacka_pavol Radixsort.c` | Radix sort |

Súbory `.graphml` sú vývojové diagramy jednotlivých algoritmov (otvoria sa napr. v yEd).

```sh
gcc "lukacka_pavol Quicksort.c" -o quicksort && ./quicksort
```

Nastavenie (filter interpunkcie, dĺžka testovacieho reťazca, meranie času) je v makrách na začiatku súboru.
