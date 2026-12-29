# Pacchetto Kaio: Ferramenta

Un pacchetto per [Kaio PMI](https://studio.akaion.com) scritto da fuori, per la ferramenta di paese.

Aggiunge tre flussi, che in Kaio compaiono come sezioni di Operations:

| Flusso | Unità | Stati |
| --- | --- | --- |
| Ordini su richiesta | Articolo | Da ordinare → Ordinato → Arrivato → Cliente avvisato → Ritirato (o Annullato) |
| Lavori al banco | Lavoro | Lasciato → Pronto → Ritirato |
| Noleggio attrezzi | Attrezzo | Prenotato → Dal cliente → Rientrato (resta aperto finché non è rientrato tutto) |

e due campi sulla commessa: telefono per l'avviso e acconto ricevuto.

## Installarlo

In Kaio: **Workspace › Pacchetti › Scegli dal catalogo**, cercando «Ferramenta». Oppure
**Da un repository** incollando l'indirizzo di questo repo: Kaio legge `kaio-package.json` dal ramo `main`.

## Come è fatto

Tutto il pacchetto è `kaio-package.json`. Una versione pubblicata non cambia più: per una modifica si alza
`version` e si scrive cosa cambia in `changelog`. Un pacchetto pubblico passa dalla revisione di Akaion prima
di comparire nel catalogo degli altri.

Licenza: MIT.
