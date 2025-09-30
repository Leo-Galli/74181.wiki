# Architettura Interna

Questa pagina descrive l'architettura del **Simulatore ALU 74181** e il funzionamento interno sia della versione a 4 bit che della versione estesa a 32 bit.

---

## ALU 74181 (4 bit)

Il chip TTL **74181** è un’unità aritmetico-logica a **4 bit** che esegue:

- 16 operazioni logiche (AND, OR, XOR, NOT, etc.)
- 16 operazioni aritmetiche (somma, sottrazione, incremento, decremento)

### Ingressi principali

- **A[3:0]**, **B[3:0]** → operandi
- **S[3:0]** → selezione operazione
- **M** → modalità: aritmetica/logica
- **Cn** → carry in (riporto in ingresso)

### Uscite principali

- **F[3:0]** → risultato
- **C** → carry out
- **V** → overflow
- **Z** → zero
- **N** → negative

---

## ALU 32 bit (concatenazione)

La versione a **32 bit** utilizza **8 ALU 4 bit in cascata**, con gestione dei segnali di propagazione:

- **Carry look-ahead** per ridurre la latenza
- Propagazione dei flag tra i blocchi
- Permette operazioni aritmetiche e logiche su interi a 32 bit simulati

---

## Diagramma logico (semplificato)

```

A0-3  ──┐
B0-3  ──┤─> ALU 4 bit ──> F0-3
S0-3  ──┘
...
A28-31 ──┐
B28-31 ──┤─> ALU 4 bit ──> F28-31
S28-31 ──┘
Carry look-ahead tra ALU

```

> Nota: il diagramma mostra solo la concatenazione logica. Tutti i flag vengono calcolati per ogni blocco e combinati.

---

## Flag e segnali

- **Carry (C)**: riporto finale
- **Overflow (V)**: rilevato usando logica su MSB
- **Zero (Z)**: attivo se tutti i bit del risultato sono 0
- **Negative (N)**: MSB del risultato
