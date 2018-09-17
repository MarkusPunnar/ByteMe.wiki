# Etapp 1 plaanitavad võtted

| Võte  | Planeeritud etapp | Saadavad punktid|
| ------------- | ------------- | ------------- |
| Rakenduse koodirepositooriumi üles seadmine  | 1. | 1p |
| Prototüüp  | 1.  | 3p |
| Projektiplaan | 1. | 5p |
| Rakenduse üles seadmine testkkeskkonda | 2. | 6p |
| XML-põhiste keelte kooskasutus | 3. | 1.4p |
| Andmete salvestamine andmebaasi | 3. | 1.4p |
| Agregeeritud andmete esitamine | 3. | 1.4p |
| Andmebaasi andmete esitamine  | 3. | 1.4p |
| Javascript-ga lehel muudatuste tegemine | 3. | 1.4p |
| Interaktiivne ehk rakendusesisene abiinfo | 3. | 1.4p |
| Veebilehel sisu esitamine kaardil | 4. | 4.8p |
| SSL kasutamine | 5. | 10.8p |
| **Kokku** | | 37.6p |

### XML-põhiste keelte kooskasutus

Kasutame projektis ThymeLeaf template enginet.

### Andmete salvestamine andmebaasi

INSERT päringut sisaldavat koodi saab näha [siit](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/java/byteMe/services/RoomRepository.java#L12).

### Agregeeritud andmete esitamine

Päringut, kus on kasutatud COUNT(*), saab näha [siit](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/java/byteMe/services/RoomRepository.java#L9).

### Andmebaasi andmete esitamine

SELECT päringut, kus on kasutatud JOINi, saab näha [siit](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/java/byteMe/services/RoomRepository.java#L18).

### Javascript-ga lehel muudatuste tegemine

Skript, mida jooksutatakse createroom.html lehel, on [siin](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/resources/static/scripts/create.js).

### Veebilehel sisu esitamine kaardil

About lehel esitatakse kaardil J.Liivi 2 asukohta.

### SSL kasutamine

Vaata kontrollimiseks tähelepanelikult testkeskkonna URLi.

### Interaktiivne ehk rakendusesisene abiinfo

Registreerimisel antakse abiinfot, kui kasutaja sisestatud passwordid ei matchi või selle nimega kastutaja on juba olemas.
Ruumiga liitumisel antakse abiinfot, kui sellise ID'ga ruumi pole olemas või ID on vales vormingus.