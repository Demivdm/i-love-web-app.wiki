## Debugging

Het eerste probleem waar ik tegenaan liep is dat de data niet werd opgehaald. Dit kwam omdat ik mijn variabel DATO_API_KEY had genoemd, en DATOCMS_API_KEY had aangeroepen. Dit was vrij makkelijk om op te lossen.

Vervolgens was het gelukt om de data op te halen maar toen kreeg ik de losse markdown. Het lijkt erop dat de markdown door astro niet wordt geparst omdat het niet in een md file zit. Ik kan de data niet in een md file inladen omdat ik daar geen javascript kan gebruiken om de data mee op te halen.

Als oplossing heb ik gekeken naar de remark library. 