Welcome to the Ir_reciever wiki!


Per prima cosa prendiamo un wemos e flashamo l'ultima release di Tasmota.(ci sono mille guide a riguardo).
Prendiamo poi un ricevitore Ir ad esempio ir receiver 1838, come quelli che uso io:

https://s.click.aliexpress.com/e/0g4V5fuH9

Colleghiamo il ricevitore in questa maniera: vcc al 3,3v, gnd con gnd ed il pin out al pin d4 del nostro wemos.
Dopo essere entrati all'interno della web gui tasmota, entriamo in Configuration e settiamo il gpio d4 con Irrecv (51) e salviamo.
settate con i vostri dati la parte mqtt e nel campo Topic  scrivete "ir2" (senza virgolette) o il nome che più vi aggrada. 
salvate e riavviate. 
Cliccate su "console" e prendete un telecomando di un qualsiasi elettrodomestico, radio, tv, che volete domotizzare.
premete uno dei pulsanti verso il ricevitore ir e se tutto funziona a dovere, vedrete il led rosso del ricevitore lampaggiare ed in console apparire la stringa simile a questa: 
{"IrReceived":{"Protocol":"<value>","Bits":<value>,"Data":<value>}} 
che, nel caso del mio vacuum ilife è così:
"IrReceived":{"Protocol":"NEC","Bits":32,"Data":"0x02AA22DD"}}. 
Una volta salvati i nostri codici, passiamo a settare il wemos per la trasmissione. 
Prendiamo il nostro diodo ir 940 nm

https://s.click.aliexpress.com/e/MkYYBJyfp

e lo colleghiamo al D0 del nostro wemos. Entriamo nella web gui tasmota e stavolta settiamo al D0 "IRsend (8)".
Ora siamo pronti all'invio del codice ir precedentemente salvato. 

