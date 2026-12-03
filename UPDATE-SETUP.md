# Money webapp publiceren

Het centrale project `money` publiceert rechtstreeks uit `tommyvercettiseh/money/app/src/main/assets/`, zonder tweede bronkopie. Voeg een fijnmazig `PROJECT_READ_TOKEN` toe met Contents: Read op de private Money-repository. Bestaande publieke projecten blijven het eigen GitHub-token gebruiken.

Kies vervolgens handmatig Central Hostnet Deploy → money. Controleer `/money/`, de manifest- en serviceworker-URL, online/offline gedrag en import/export. De route is pas live nadat een echte publicatie is uitgevoerd. Hostnet-secretinstellingen zijn via deze wijziging niet aangepast.
