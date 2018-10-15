# Etapp 3 võtted

| Võte  | Planeeritud etapp | Saadavad punktid|
| ------------- | ------------- | ------------- |
| Otsingumootoritele optimeerimine | 4. | 3.6p |
| Külastajate statistika kogumine| 5.  | 8.4p |
| CDN failide test | 3. | 1p |
| Autentimine | 4. | 3.6p |
| Faililaadimisvorm | 3. | 1p |
| **Kokku** | | 17.6p |

### Otsingumootoritele optimeerimine

Vajalikud meta tagid, mis peavad HTMLi head elemendis sisalduma, on näha [siit.](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/resources/templates/fragments/head.html)

### Külastajate statistika kogumine

Statistika jaoks on kasutatud GoAccess tarkvara, statistika ise on näha [siit.](https://dev.punnar.eu/stats)

### CDN failide test

Skript, mis jookseb iga lehe laadimisel ning kontrollib, kas Bootstrap ning jQuery on lehele laetud, on näha [siit.](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/resources/static/scripts/libraryLoad.js)

### Autentimine

Lisaks tavalisele form loginile saab nüüd sisse logida ka Google abil. Nupp selleks on [sellel](https://dev.punnar.eu/loginform) lehel.

### Faililaadimisvorm

Ruumi küsimuse koostades saab falida faili, mida üles laadida. Controlleri meetod [siin.](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/java/byteMe/controllers/RoomStartupController.java#L40)
