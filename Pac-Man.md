Idé:
Efter att ha tagit ett "power pill" så avfyras pilar med automatik - så snart de verkligen kommer att träffa sitt mål. Kul logik att implementera... så att man hela tiden "prov-avfyrar" pilar och beräknar om pilen efter X ms kommer att befinna sig där ett mål (spöke/skelett/spindel/?) kommer att befinna sig om samma X ms. I i så fall skjuter man - annars inte.

Skiljer sig såklart en hel del från originalet. Osäker på om det är bra eller dåligt - men i alla fall en idé!

En sak till. I LARV jobbade jag mot ett rutsystem (Square[,]) - men nu när jag konverterar det till Unity så har jag tänkt konvertera rutsystemet mot noder i stil med:

    class Junction
    {
      public Vector3 Position;
      public Dictionary<Direction, Junction> Junctions;
    }

Jag tror det kommer att bli enklare att jobba med.

Och en sak till:  jag tycker att det är mycket enklare att själv avgöra "träff" genom att själv beräkna avståndet mellan två objekt än att använda Colliders, så länge det ger önskad precision. Alltså samma sak som två sphere colliders, fast utan att be Unity mo hjälp. Men det är kanske bara jag som tycker det. :-)