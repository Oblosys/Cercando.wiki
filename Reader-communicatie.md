Aantal events per seconde voor 1 reader: ~200.

### Opgelost / onbelangrijk

##### Reader firmware upgrade
Bij inactiviteit kan de reader zichzelf uitzetten. Dit is een bug:
[[https://atgsupportcentral.motorolasolutions.com/content/emb/docs/ReleaseNotes/Release%20Notes%28Rev%200.7%29%20-%20FX9500_1.5.5_files.htm]]
Voor het uitvoeren van de upgrade is het handig als er iemand in de buurt van het KVI is om de reader eventueel te resetten als hij onbereikbaar wordt via het netwerk.

#### Onderbreking in event registratie door reader server
Zo'n 17 minuten nadat de connectie met de reader is gemaakt treedt er elke minuut een pauze van 15 a 17 seconden op in de stroom van events tussen de reader en de reader server.
**Oorzaak** OS X instelling 'Wake on network access' blijkt de Mac weliswaar wakker te maken bij netwerkverkeer, maar niet voorkomen dat deze na een minuut weer gaat slapen (zelfs al blijft het netwerkverkeer doorgaan). 


##### VPN verbinding Utrecht-Groningen
Soms pauzeert de VPN verbinding voor een aantal seconden. Ook standaard terminal windows krijgen dan geen updates. Dit heeft geen gevolgen voor de lokale reader server.

##### Eerste versie reader server was single threaded
Dit betekende dat een geblokkeerde socket communicatie (bv. door VPN problemen) de hele server kon ophouden en ook lokale reader events kon blokkeren. Een nieuwe versie van de server is multi-threaded en gebufferd.