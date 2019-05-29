Viktors vinklar dokumentation!
* Ip adress router 172.16.0.1
* Ip adress switch 172.16.0.2
* Ip adress DHCP server 172.16.0.3
* Jag har konfigurerat switch 1 med ip adressen 172.16.0.2 och nätmask 255.255.0.0.
* Jag har satt lösenord på Switch 1 med lösenordet Vinklar_AV_VIKTOR
* Jag har satt SSID på accespunkter till ViktorsVinklarUmea och lösenordet till Viktors_VINKLAR






Windows server setup
Mitt netbios namn VIKTOR

* Börja med att välja språk och keyboard layout och tryck nästa.
* Tryck på installera nu.
* Välj jag har ingen produktnyckel.
* Välj windows server 2016 standard skrivbordsmiljö och tryck nästa.
* Kryssa i lådan där det står att du accepterar licensvillkoren och tryck nästa.
* Välj anpassad installation och sedan välj vart du vill lagra allt och tryck nästa.
* Efter installationen kan du trycka på starta om nu.
* Vänta sedan tills du får en windows logga och under tiden tryck inte på tangentbordet.
* Sen ska du välja ett lösenord se till att du kommer ihåg det.
* Efter det ska du logga in (På virtualbox ska du gå upp till input sedan till keyboard och tryck på insert-ctrl-alt-del för att kunna logga in).
* När du kommer in så ska serverhanteraren startas efter ett tag annars får man starta den manuellt. 
* När du väl är inne i serverhanteraren ska du trycka på lägg till roller och funktioner.
* Sedan ska du trycka nästa när du fått upp roller och funktioner.
* Sen ska du välja rollbaserad installation och tryck nästa.
* Tryck sedan nästa igen.
* Tryck sedan på active directory domain services och tryck sen på lägg till funktioner och sen nästa.
* På nästa ruta ska du bara trycka på nästa.
* Tryck sedan nästa igen.
* Tryck sedan på installera.
* När installationen är klar ska du göra servern till en domänkontrollant.
* När du har kommit till distributionkonfiguration ska du välja ny skog, välj ett namn för skogen och tryck nästa.
* Välj senaste versionen de båda funktionsnivåerna och ta bort dns funktionen och sedan välj ett lösenord.
* Sen ska du komma till netbios namn där du får ett förslag på ett namn, men det går att ändra och sen tryck nästa.
* På nästa sida ska du bara trycka nästa om du inte vill själv bestämma vart filerna ska vara.
* Tryck sedan nästa.
* Tryck sen nästa.
* Tryck sedan installera.
* Servern ska nu startas om
* När server har startas om gå in på serverhanteraren och gå på hantera och sedan användare och datorer och sedan högerklicka, och välj "Nytt" och sedan organisationsenhet, välj sedan namn till organisationsenheten Tex Umeå.
* Sedan så går du in i "Umeå" och tryck på nytt och sedan välj grupp och skapa olika grupper Tex Chef, Arkitekt etc.
* Sen så trycker du på nytt igen och väljer användare och skapa en användare och sedan lägg till användaren i gruppen.