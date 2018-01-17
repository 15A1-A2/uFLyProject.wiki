Oplevering Iteratie 8

Project: uFlyProject

Opdrachtgever: 
- Ando Brouwer  
- Ando@frames.nl

Uitvoerders: 
- Glenn Ligthart: g.ligthart1990@gmail.com
- Erhun Yilman : erhun@perronwei.nl

Start- en einddatum iteratie: 30 november 2017 t/m 13 december 2017

- Kosten voor deze iteratie: N.V.T.
- Versiebeheer: https://github.com/15A1-A2/uFLyProject
- Bugs: https://github.com/15A1-A2/uFLyProject/issues
- Iteratielog: https://trello.com/b/1gR61Ny4/uflyproject
- Github: https://github.com/15A1-A2
- Testomgeving: ufly.perronwei.nl 
- Version: 0.8.2 pre-release

Gemaakte afspraken/bijzonderheden:           	
- Gebruiker krijgt map op server na verificatie
- Gebruiker kan bestanden uploaden via drag en drop
- Beheerder kan rechten verlenen via rechten namen	
- Beheerder kan domeinen toevoegen

**Gerealiseerde features**

Gebruiker krijgt map op server na verificatie
- Folder map toegankelijk
- Bestanden kunnen hier geupload worden doormideel van een button
- Bestanden kunnen naar drag en drop gesleept worden

Gebruiker kan bestanden uploaden via drag en drop
- Bestanden slepen naar het vak

Beheerder kan rechten verlenen via rechten namen
- Beheerder ziet het kopje account_type
- Doormiddel van een dropdown kan de beheerder kiezen uit een bepaald aantal rechten en deze verlenen aan gebruikers
- Klik op verzenden

Beheerder kan domeinen toevoegen
- Beheerder kan domeinen toevoegen doormiddel van input veld.

**Niet gerealiseerde features**
- Gebruiker kan kiezen uit aantal domeinen 


**Bugs opgelost (zie github issues)**
Gebruiker krijgt map op server na verificatie
- Bestand bleef in temp_map staan.
- Bestand wordt nu wel geupload naar de map uploads.

**Known issues (bugs die wel bekend, maar nog niet opgelost zijn)**
Gebruiker krijgt map op server na verificatie
- Redirect werkt niet. Header (html) conflict.
- Feedback messages ipv echo’s.

Beheerder kan rechten verlenen via rechten namen
- https://github.com/15A1-A2/uFLyProject/issues/8
- Leesbaarheid verbeteren 