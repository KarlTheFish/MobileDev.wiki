Füüsiliseks debugimiseks tuleb teha järgmised sammud:

Unitys tuleb:

1. Kirjutada koodijupp, millel on Debug.Log funktsioon sees
2. Pakkida äpp .apk failina


Arvutis:

1. Laadida alla Android Studio (et saada SDK pakettid)
2. Käivitada see korra, sest see peaks veel lisa installeerimist tegema
3. CMD käsureas leida ja navigeerida kausta "user/AppData\Local\Android\Sdk\platform-tools" ja kirjtuada koodijupp "adb.exe logcat -s Unity"

Android seadmes:

1. Ühendada seade arvutiga
2. Lubada seadme seadistustes USB-debugging (NB! Sellega võivad kaasneda riskid, millest seade hoiatab!)
4. Lubada installeerimine tundmatuest allikatest
4. Laadida seadmele .apk fail ning installeerida see
5. Käivitada installeeritud äpp

Korrata "Arvuti" alt 3. samm peale seadistamist

