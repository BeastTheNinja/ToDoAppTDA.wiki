# Kode beskrivelse

## Struktur
* Funktioner
* Variabler
* Data

## Flowcharts
Du kan finde mit kode design her under [FlowChart til kode design](https://www.figma.com/board/LlJWu2fRGwEU6n1LFTXmdn/ToDoApp?node-id=0-1&p=f&t=fAJLy051BaphA2Qv-0)

### appLoading kræver data navn
* hent data fra local storage med det tilsendte navn
* er der data?
* hvis der er data send til evaluteData
* hvis der er ikke data lav "ny" data sæt gem data og send til evaluateData

### evaluateData
* modtag data
* tjek om det kan bruges
* hvis ja load page
* hvis nej load page med tomt side der siger lav ny liste

### homepageLoad
* modtag data fra evaluateData
* lav et loop lav eksisterende side fra data 
* ellers lav ny side 

### liste
* hent data
* er der data?
* hvis der er data send til evaluteData
* hvis der er ikke data lav "ny" data sæt gem data og send til evaluateData


