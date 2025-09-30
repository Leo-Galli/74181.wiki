# Benchmark e Clock Simulato

Questa sezione documenta le prestazioni del **Simulatore ALU 74181** e il modello di **clock virtuale** utilizzato per misurare tempi e latenza.

---

## Clock Simulato

- **Frequenza virtuale:** configurabile (default: 1 MHz)  
- **Periodo di clock:** 1 µs  
- **Granularità:** ogni operazione è conteggiata come **1 ciclo ALU**  
- **Pipeline:** non presente, ma la versione a 32 bit propaga carry e overflow tra più unità.

> Lo scopo del clock simulato è fornire una misura relativa delle prestazioni, utile per comprendere la complessità temporale delle operazioni.

---

## Benchmark

### Operazioni logiche (AND, OR, XOR, NOT)
- Tempo medio: **1 ciclo**  
- Latenza minima, nessun carry.

### Operazioni aritmetiche (somma, sottrazione)
- Tempo medio: **1 ciclo** (4 bit)  
- Tempo medio: **8 cicli** (32 bit in cascata)  
- Include propagazione carry tra le ALU a 4 bit.

### Conversioni (binario ↔ decimale)
- Tempo medio: **n cicli**, con n proporzionale al numero di cifre.  
- Operazioni di I/O file possono aumentare la latenza.

---

## Output di benchmark

Il simulatore genera un file dedicato:

- `benchmark_results.txt` — statistiche di esecuzione con:
  - tempo medio per operazione
  - numero totale di cicli simulati
  - throughput in operazioni/sec

Esempio di log:

```

Operazioni eseguite: 120
Cicli totali: 980
Tempo simulato: 0.98 ms
Throughput: 122.448 ops/ms

```

---

## Note

- I valori non rappresentano un clock hardware reale, ma una **stima didattica**.  
- Il modello è utile per confrontare logiche a 4 bit e 32 bit.  
- La simulazione permette di osservare differenze tra operazioni logiche e aritmetiche in termini di cicli consumati.
