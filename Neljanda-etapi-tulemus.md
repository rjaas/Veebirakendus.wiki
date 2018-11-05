[Väljaanne](https://github.com/Aeryan/Veebirakendus/releases/tag/v0.4)

## **Funktsionaalsus**

Neljanda etapiga said kasutajad endale personaalsed nimekirjad ning avalehe külastajatelt küsitakse informatsiooni nende endi kohta. Ka on lisatud mitmeid kasutusmugavusega seotud muudatusi: kasutaja loomisel logitakse loodud kasutaja automaatselt sisse, sisse-välja logimisel saadetakse sessioon võimaluse korral viimasele logimiseelsele lehele, viimast otsingut peetakse meeles uue otsingu tegemiseni (otsingulehele naastes kuvatakse külastaja viimase otsingu tulemus). Samuti pole edasistes versioonides repositooriumis andmebaasi parooli ja muid autentimissaladusi.

## **Varem sooritatud võtted**

* SSL kasutamine (Teine etapp)

## **Sooritatud võtted**

* interaktiivne ehk rakendusesisene abiinfo (Kui ei täideta kõiki välju sisselogides/registreerudes, palutakse seda teha. Kui otsides raamatuid ei täideta otsinguvälja, palutakse seda teha.)

* CDN failide test (jQuery fallback [saab testida Meist lehel, väljad IP ja riik] ja fontawesome fallback [suurendusklaasi ikoon pealehel])

* AJAX kasutamine (IP ja riik Meist lehel, kood asub failis static/booksearch/ipinfo.js)

* Otsingumootoritele optimeerimine

* Külastajate statistika kogumine (Meist lehel)

* Erinevad kehtivused: Html kehtivus, CSS kehtivus, aknasuuruste tugi, heade praktikate järgimine, veebilehitsejate tugi, WCAG standard AAA.