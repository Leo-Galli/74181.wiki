# Simulatore ALU 74181

Il **Simulatore ALU 74181** è un progetto scritto in **C (C99)** che riproduce il comportamento del chip TTL **74181**, storica unità aritmetico-logica (ALU) a 4 bit utilizzata nei calcolatori degli anni ’70.  
Il simulatore include anche una versione estesa a **32 bit**, realizzata tramite concatenazione di più ALU in cascata, con gestione dei segnali di propagazione.

---

## Obiettivi

- Fornire uno strumento didattico per comprendere il funzionamento interno di un’ALU reale.  
- Simulare operazioni logiche e aritmetiche su 4 e 32 bit.  
- Analizzare flag (Carry, Overflow, Zero, Negative) e segnali di controllo.  
- Valutare il comportamento in presenza di clock simulato e latenza.

---

## Funzionalità principali

- Simulazione completa del **74181**  
- Operazioni logiche: AND, OR, XOR, NOT, ecc.  
- Operazioni aritmetiche: somma, sottrazione, incremento, decremento  
- Conversione **binario ↔ decimale**  
- Estensione a **32 bit (8 ALU in cascata)**  
- Input/output tramite file di testo  
- Misurazione cicli di clock simulati  
- Esportazione dei risultati e visualizzazione dei flag  

---

## Struttura documentazione

- [Installazione e Requisiti](./Installazione-e-Requisiti.md)  
- [Uso del Simulatore](./Uso-del-Simulatore.md)  
- [Struttura File](./Struttura-File.md)  
- [Architettura Interna](./Architettura-Interna.md)  
- [Flag e Segnali](./Flag-e-Segnali.md)  
- [Benchmark e Clock Simulato](./Benchmark-e-Clock-Simulato.md)  
- [Contributi e Bug Tracking](./Contributi-e-Bug-Tracking.md)  
- [Licenza e Crediti](./Licenza-e-Crediti.md)  

---

## Riferimenti

- Datasheet originale Texas Instruments – **SN74181**  
- [Wikipedia – 74181](https://en.wikipedia.org/wiki/74181)  
- [Schema logico CircuitVerse](https://circuitverse.org/users/311719/projects/alu-74181-final)  
