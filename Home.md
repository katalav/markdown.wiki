(risuaita) # Markdown-kieli
markdown-kielen avulla voidaan luoda dokumetteja, joka sisältävät tekstejä, kuvia ja hyberlinkkejä. muotoilu perustuu yksinkertaisiin muotoilumerkkeihin eli tageihin. kielen avulla tehtyjä dogumentteja voi upottaa **Web-sivuille** (kaksi tähteä*) Myös suosittu ilmainen muistiinpanosovellus **Obsidian** perustuu Markdown-kieleen.

#Powershell-oikeudet 
Jotta voit käyttää visualstudio codessa virtuaaliympäristössä tarvitswr oikeudet **PoverShell**-skriptien suorittamiseen. Se tehdään PowerShell-ikkunassa komennolla: `Set-ExecutionPolity - ExecutioinPolicy RemoteSigned` .

##Koodilohkot
koodilohkolle ei ole valmista painiketta. Koodilohko alkaa kolmella _backtick_ merkillä ja päättyy kolmeen _backtick_ merkkiin. Alkumerkkien perään voi kirjoittaa ohjelmointikielen nimen:
```python
print (`hippopotumbs`)
```

näin teet Taulukon
| Sarakeotsikko 1 | sarakeotsikko 2 |
|---|---|
arvo 1 | arvo 2
arvo A | arvo B

# HTML-tagit
Markdown-koodin joukkoon voi myös kirjoittaa **HTML-koodia (Hyber Text Markup Language)**
Githubissa normaalit Markdown-kielen ylä- ja alaindeksit eivät toimi, vaan ne pitää korvata HTML- tageilla, esim:

Huoneen pinta-ala on 25 m<sup>2</sup>

H<sub>2</sub>O on veden kemiallinen kaava.

> :bulb: kätevä tapa tuottaa koodia on varastaa se kaverilta tai pistää Github Copilot varstamaan se. Näin saa tehdä!