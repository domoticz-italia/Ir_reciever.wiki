### Welcome to the Ir reciever/transmitter wiki!

Salve gente. 
Per prima cosa prendiamo un wemos e flashamo l'ultima release di Tasmota.(ci sono mille guide a riguardo).
Prendiamo poi un ricevitore Ir ad esempio ir receiver 1838, come quelli che uso io:

https://s.click.aliexpress.com/e/0g4V5fuH9

Colleghiamo il ricevitore in questa maniera: vcc al 3,3v, gnd con gnd ed il pin out al pin d4 del nostro wemos.
Dopo essere entrati all'interno della web gui tasmota, entriamo in Configuration e settiamo il ``` D4 GPIO2 ``` con ``` Irrecv (51) ``` e salviamo.
settate con i vostri dati la parte mqtt e nel campo Topic  scrivete ``` ir2 ``` o il nome che più vi aggrada. 
salvate e riavviate. 
Cliccate su "console" e prendete un telecomando di un qualsiasi elettrodomestico, radio, tv, che volete domotizzare.
premete uno dei pulsanti verso il ricevitore ir e se tutto funziona a dovere, vedrete il led rosso del ricevitore lampaggiare ed in console apparire la stringa simile a questa: 
```java
{"IrReceived":{"Protocol":"<value>","Bits":<value>,"Data":<value>}}
```
che, nel caso del mio vacuum ilife, è così:
```java
"IrReceived":{"Protocol":"NEC","Bits":32,"Data":"0x02AA22DD"}}
```

Una volta salvati i nostri codici, passiamo a settare il wemos per la trasmissione. 
Prendiamo il nostro diodo ir 940 nm

https://s.click.aliexpress.com/e/MkYYBJyfp

e lo colleghiamo al ``` D0 ``` del nostro wemos. Entriamo nella web gui tasmota e stavolta settiamo al ``` D0 GPIO16 ``` con ``` IRsend (8) ``` e salviamo.
Torniamo in console e diamo questo comando ``` SetOption29 0 ```, necessario per far inviare a tasmota i codici in formato hex ovvero come li abbiamo ricevuti. 
Ora siamo pronti all'invio del codice ir precedentemente salvato.
### Flusso dei comandi 
Torniamo in console e diamo uno dei comandi in precedenza salvati, in questo modo:
```java
IRsend {"Protocol":"NEC","Bits":32,"Data":0x01FE48B7}
```
e se tutto è andato come dovrebbe, il codice verrà trasmesso e ricevuto dall'elettrodomestico unitamente alla scritta in console 
```java
"MQT: stat/ir2/RESULT = {"IRSend":"Done"}
```
che sta appunto a significare che il comando é stato correttamente inviato. 

### Settaggio in Home Assistant
Passiamo ora alla parte Home Assistant.
### Pubblicare un pacchetto (publish a packet)
Entrate nel menù ``` strumenti per gli sviluppatori ``` e cliccate su ``` mqtt ```. A questo punto, proviamo ad inviare al nostro wemos, una delle stringhe ir salvate in precedenza. Nel mio caso invierò quella che accenderà il mio termoconvettore:
nel riquadro ``` argomento (topic) ``` scriviamo ``` cmnd/ir2/IRsend ``` mentre nel riquadro ``` payload modello consentito (template allowed) ``` scriveremo ```{"Protocol":"NEC","Bits":32,"Data":0x01FE48B7} ``` 
Se tutto è andato come dovrebbe....per magia si accenderà il nostro elettrodomestico.
Per quanto riguarda la creazione dello ``` switch ``` invece, questa è la parte da aggiungere nel file configurator.yaml:
```java
Switch:
  - platform: mqtt
    name: "TV"
    command_topic: "cmnd/ir2/IRsend"
    payload_on: '{"Protocol":"samsung","Bits":32,"Data":"0xe0e09966"}'
    payload_off: '{"Protocol":"samsung","Bits":32,"Data":"0xe0e019e6"}' 
```
### Edited by jordantheripper

N.B. Non é tutta farina del mio sacco. Mi sono limitato a prendere vari pezzi di guide, unirli e tradurli in italiano. 



