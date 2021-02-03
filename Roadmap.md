## Here is our Roadmap towards an awesome game! (will be updated in English)

### MVP: 

* Sovelluksessa piilottaja saa merkittyä karttaan paikan (pisteen), johon on tehty piilo (piilossa on piilottajan jättämää tekstiä). Piilottajan pitää olla piilon sijainnissa tehdessään piilon.
* Etsijä voi löytää piilottajan tekemän pisteen ja saa merkinnän itselleen löytämästään piilosta.
* Kaikki piilot näkyvät kartalla. Etsijän jo löytämät piilot erottuvat joukosta. Kun piiloa klikkaa, näkyy piilottajan piilolle antama nimi.
* Etsijä voi valita pisteen, johon keskittyy/lukittautuu. Muut piilot näkyvät edelleen kartalla, mutta piste, johon on lukittauduttu, erottuu joukosta.
* Piilottaja voi poistaa piilonsa kartalta. Poiston voi tehdä missä vain. Piilo ei poistu sen löytäneiden etsijöiden saavutuksista.
* Sovelluksessa on käyttäjäprofiilit, joihin kirjataan piilottajan tekemät piilot ja etsijän löytämät piilot. 
* Piilojen täytyy olla vähintään 30 metrin etäisyydellä toisistaan. Sovellus valvoo, ettei pisteitä aseteta liian lähekkäin. 

### Versio 1.0: kuva ja arvostelut 

* Piilottaja voi ottaa puhelimellaan kuvan sovelluksessa. Piilottaja saa siten liitettyä piiloonsa kuvan. Kuva näytetään, kun etsijä on piilon koordinaateissa eli löytänyt piilon.
* Etsijä voi antaa arvostelun (peukku ylös/alas? tähtiä 1-5?) piilosta sen jälkeen, kun hän on löytänyt piilon. 
* Etsijä voi ilmiantaa piilon ylläpidolle. 
* Kun pelaaja klikkaa karttanäkymässä piilon pistettä, hän näkee piilon arvostelut. 

### Versio 2.0: fiksummat kuvat, ympyränmalliset piiloalueet 

* Kun piilottaja tekee piilon ja ottaa kyseisestä piilokohteesta kuvan, hän valitsee siitä kuvasta vihjeosan, joka näkyy etsijöille vinkkinä. 
* Kun piilottaja tekee piilon (asettaa pisteen kartalle), sovellus ”asettaa” pisteen ympärille ympyränmuotoisen alueen siten, että piilopiste voi olla missä tahansa ympyrän sisällä. Ympyrän halkaisija on tässä vaiheessa vakio: 100 m. 
* Kartassa ei enää näy piilojen pisteitä vaan piiloalueita. Etsijä lukittautuu alueeseen. Kun etsijä klikkaa piiloaluetta, hän voi katsoa etsijän jättämän vihjekuvan. 

### Versio 3.0: vihjeet, tunnisteet, pelaajan ohjaus 

Etsijä voi pyytää sovellukselta vihjettä: 
* Suuntaa etsijä, osoita oikeaan suuntaan? 
* Näytä vihjekuvasta isompi osa? 
* Anna etäisyys metreinä? 

Piiloon voi liittää tunnisteita, jotka voivat toimia sekä vihjeenä että tietona etsijöille. 
* Kohteen tyypin tunniste: maisema, esine, rakennus tms. 
* Sijainti: sisällä vai ulkona 


### Versio 4.0: keskustelu pelaajien välillä, suodatus 

* Piiloon liittyy keskusteluketju, jossa piilottaja ja piilon löytäneet etsijät voivat kirjoittaa toisilleen viestejä.  
* Piilottaja voi moderoida piilonsa keskusteluketjua, esimerkiksi poistaa/piilottaa muiden viestejä. 
* Piilon löytäneet etsijät voivat ylä- ja alapeukuttaa piilon keskusteluketjun viestejä. 
* Etsijä voi suodattaa piiloja karttanäkymässä 
* Suodatus arvostelujen perusteella 
* Suodatus tunnistetyypin mukaan 
* Etsijä voi valita näkyykö kartassa muut piiloalueet vai ei, kun hän on lukittautunut johonkin alueeseen. 

### Versio 5.0: piilon haasteellisuus ja muokkaaminen 

* Piilottaja voi päättää, kuinka hän määrittää piiloalueen.  
* Sovelluksessa voisi olla määritelty ennalta mahdollisuudet, esim. tosi helppo= 100 m halkaisija piiloympyrällä, helppo=150 m, keskitaso=200 m, vaikea= 300 m, tosi vaikea=500 m tms.   
* Piilottaja voi valita muita muotoja piiloalueiksi, esim. neliön, tähden tms. 
* Piilottaja voi vapaasti piirtää piiloalueen kartalle. 
* Etsijä voi suodattaa piiloja myös vaikeustason mukaan
* Piilottaja voi muokata tekemäänsä piiloa, kuten keksiä jännemmän nimen tai ottaa paremman kuvan. 
* Piilottaja voi tehdä ajastetun piilon eli sellaisen, joka on olemassa vain tietyn ajan, esimerkiksi kesäkuusta syyskuuhun. 

### Versio 6.0: kilpailu pelaajien välillä 

* Pistejärjestelmä
* Palkinnot 
* Leader Boards 

### Versio 7.0: Image recognition 

Piilon löytämiseksi etsijän pitää ottaa kuva kohteesta, jonka arvelee oikeaksi kohteeksi. Kuvaa verrataan piilottajan ottamaan kuvaan, ja jos kuva on oikeasta kohteesta, etsijä on löytänyt piilon.  
