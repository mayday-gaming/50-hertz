# Cinquanta hertz

Gioco horror 3D in prima persona per browser, pensato per il telefono e ispirato all'immaginario delle backrooms.

**[Gioca](https://its-me-mayday.github.io/50-hertz/)** (meglio con le cuffie)

> Contiene luci tremolanti e spaventi improvvisi. Dal menu di pausa si possono ridurre i lampeggi.

## I livelli

| Livello | Obiettivo | Regola |
| --- | --- | --- |
| Primo piano | Tre fusibili, seguendo i cavi arancioni | Lui sente i passi e vede la tua luce |
| Piano meno uno | Tre valvole, seguendo i tubi verdi | Lui nuota: guarda le increspature |
| Lunedì mattina | Tre timbrature, seguendo i cavi blu | Si muove solo quando non lo guardi |
| Ultimo corridoio | Arrivare in fondo | Continua a camminare |

La mappa cambia a ogni partita. In giro ci sono specchi veri: di solito riflettono solo te. Nei primi tre livelli sono nascoste sei cassette (due per livello): si riconoscono dal fruscio e dalla lucina rossa, e restano salvate tra una partita e l'altra. Trovarle tutte cambia il finale.

## Comandi

| Azione | Telefono | Tastiera e mouse |
| --- | --- | --- |
| Camminare | Pollice sinistro | WASD |
| Correre | Levetta a fondo corsa | Maiusc |
| Andare piano | Levetta a metà | C |
| Guardare | Pollice destro | Mouse |
| Agire | Pulsante giallo | E |
| Luce | Luce | F |
| Trattenere il respiro | Trattieni il respiro | Spazio |
| Pausa | Pulsante in alto a destra | P o Esc |
| Mostrare o nascondere i tasti | | H |

Con il mouse agganciato, il clic sinistro agisce e il destro accende la luce. I comandi mostrati si adattano da soli a quelli che usi.

## Sviluppo

Tutto il gioco è in `index.html`, senza passaggi di build. Usa [three.js](https://threejs.org) 0.160 da CDN; texture, modelli e suoni sono generati dal codice.

```sh
python3 -m http.server 8000
```

- L'equilibrio del gioco si regola in `CFG` e `LEVELS`, all'inizio dello script.
- Dalla console, `GAME` permette di avanzare la simulazione a mano (`GAME.hold = true`, `GAME.step(1/30)`, `GAME.setLevel(3)`).
- Aprendo la pagina con `#prova` in fondo all'indirizzo, il menu mostra l'ultimo corridoio e il secondo finale senza doverli sbloccare.
- Impostazioni, tempi migliori, cassette e numero di tentativi restano nel `localStorage` del browser.
