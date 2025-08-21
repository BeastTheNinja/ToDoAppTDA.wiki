# Kode beskrivelse

## Struktur
* Funktioner
* Variabler
* Data

## Flowcharts
Du kan finde mit kode design her under [FlowChart til kode design](https://www.figma.com/board/LlJWu2fRGwEU6n1LFTXmdn/ToDoApp?node-id=0-1&p=f&t=fAJLy051BaphA2Qv-0)

### appLoading kræver data navn
* hent data fra local storage med det tilsendte navn
* send resultatet videre til evaluateData

### evaluateData
* modtag data
* tjek om det kan bruges
* hvis ja load page
* hvis nej load page med tomt side der siger lav ny liste

### homepageLoad
* modtag data fra evaluateData
* lav et loop lav eksisterende side fra data 
* ellers lav ny side 

### liste (eksiterende data)
* hent data fra local storage
* send resultatet videre til evaluateData

### darklightMode
* hent data fra localstorage med det tilsendte
* send resultatet til evaluateData

### evaluateData (darklightMode)
* modtag data
* tjek om det kan bruges
* hvis ja start side med det gemte data
* hvis nej lav nyt data sæt gem det, og skift farve

### addListe (knap)
* hent data fra local storage
* send resultatet videre til evaluateData

### settings (knap)
* hent data fra local storage
* send resultatet videre til evaluateData



