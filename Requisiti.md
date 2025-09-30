# Installazione e Requisiti

Questa pagina descrive i requisiti software e hardware necessari per eseguire il **Simulatore ALU 74181** e le istruzioni per installarlo correttamente.

---

## Requisiti di Sistema

- **Sistema operativo**: Windows, Linux o macOS
- **Processore**: qualsiasi CPU moderna, compatibile con GCC/Clang
- **RAM**: almeno 512 MB (consigliati 2 GB per simulazioni lunghe)
- **Spazio su disco**: 10 MB minimo

---

## Requisiti Software

- **Compilatore C conforme a C99**
  - GCC (≥ 5.0)
  - Clang (≥ 3.5)
  - Compatibile con MSVC (opzionale, richiede modifiche)
- **Terminale/Console** per eseguire il simulatore
- **Editor di testo** per modificare i file di input/output (es. VS Code, Notepad++, Vim)

---

## Dipendenze

Il simulatore **non richiede librerie esterne** oltre a quelle standard del C (stdio.h, stdlib.h, string.h).

---

## Installazione

1. Clonare la repository:

```bash
git clone https://github.com/Leo-Galli/74181.git
cd 74181
````

2. Compilare il simulatore:

```bash
gcc 74181.c -o simulatore_74181
```

3. Eseguire il simulatore:

```bash
./simulatore_74181
```

---

## Note

* Tutti i file di input/output vengono generati automaticamente se non presenti.
* Per simulazioni avanzate a 32 bit, verificare che il compilatore supporti **operazioni su interi a 32 bit**.
* È consigliato eseguire il simulatore in un terminale con supporto a UTF-8 per una corretta visualizzazione dei risultati.


