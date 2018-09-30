# Etapp 2 võtted

| Võte  | Planeeritud etapp | Saadavad punktid|
| ------------- | ------------- | ------------- |
| AJAX kasutamine | 4. | 3.6p |
| Automaatteavitus  | 3.  | 1.2p |
| Autoriseerimine | 4. | 3.6p |
| Autentimine | 4. | 3.6p |
| Andmete surumine | 4. | 3.6p |
| **Kokku** | | 15.6p |

### AJAX kasutamine

Kui host teeb uue ruumi, siis teiste kasutajate joinimisel ilmuvad nende kasutajanimed hosti ekraanile
Skripti saab näha [siit.](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/resources/static/scripts/hostwait.js)

### Automaatteavitus

Uue kasutaja registreerimisel saadetakse registreerumisel kasutatud aadressile teavitus.
Koodi saab näha [siit](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/java/byteMe/services/AuthService.java#L33) klassist.

### Autoriseerimine

Autoriseerimine on teostatud Spring Securityga. Konfiguratsioon on saadaval [siin.](https://github.com/MarkusPunnar/ByteMe/blob/master/src/main/java/byteMe/config/WebSecurityConfig.java)

### Autentimine

Uut ruumi luua ning olemasolevaga liituda saavad ainult sisse logitud kasutajad. Sisse logimata neile minna üritades redirectitakse login lehele.

### Andmete surumine

Kui oled olemasoleva ruumiga liitunud, siis ilmub su ette ooteleht, kus sa oled nii kaua, kuni ruumi host toa käima paneb.


