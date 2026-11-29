Een instructable is een stappenplan - zonder verdere uitleg - hoe je vertrekkend van de bill of materials en gebruik makend van de technische tekeningen de robot kan nabouwen. Ook de nodige stappen om de microcontroller te compileren en te uploaden staan beschreven.

**Stap 1**
Bestel alle componenten uit de bill of materials

**Stap 2**
Test alle componenten aan de hand van de proof of concepts.

**Stap 3**
Verbind de arduino met de PC. Selecteer de juiste com poort en het juiste bord. Druk op uploaden. Zorg dat de seriele monitor in arduino IDE op de juiste baudrate staat (115200).
En dat de seriele monitor op Both NL & CR staat.

**Stap 4**
Soldeer alle componenten op een printplaat met een lay-out die logisch lijkt: de motoren achteraan aan de zijkanten; de batterijhouder en batterijen ook best achteraan aangezien ze het zwaarst zijn; de arduino, startknop en bluetooth module waar er plaats is; de QTR-8A sensor onderaan het bord aan de voorkant zodat het naar de vloer kijkt. Voor het bedraden volg je het schema onder technische tekeningen.
Voorzie 10 male headers op de pcb voor het connectoren met de sensor via dupont draadjes. Voorzie ook de nodige female headers voor de arduino, motor driver, bluetooth module zodat je eenvoudig kan verwisselen indien kapot.

**Stap 5**
Test ofdat alles werkt na het solderen, de commands, het eeprom geheugen, de knop.
Controleer ofdat de motoren in de juiste richting draait, test met behulp van een testblad. Hiervoor kan je onder parcours de testbaan.pdf afdrukken.

**Stap 6**
Calibreer de sensor door linefollower op zwarte lijn te plaatsen en via Seriele Bluetooth terminal calibrate black te sturen.
Plaats hem nu op de witte achtergrond en gebruik calibrate white.

**Stap 7**
Verbind via arduino IDE en geef het command debug in. Zet nu de cycle time iets groter dan de calc tijd.

**Stap 8**
Gebruik nu de commands voor kp = 1 , diff = 0,1 , ki en kd = 0, power = 100.
Controleer met debug of er nergen Nan staat.

**Stap 9**
Test nu ofdat de motoren in de juiste richting draait door middel van het test blad uit stap 5. In het midden => beiden draaien vooruit
Links => Linkerwiel sneller dan rechter of rechter draait trager/achteruit.
Rechts => Rechterwiel sneller dan linker of linker draait trager/achteruit. Afhankerlijk van je diff zal hij trager of achteruit gaan.

**Stap 10**
Begin nu met instellen van PID regelaar.
Speel met Kp, diff en power hiermee zou hij al 3 toeren moeten kunnen rijden.

**stap 11**
Introduceer nu de Kd en/of ki zodat hij soepeler rijd.
Ki heb ik niet gebruikt. Nu je power omhoog en blijven tunen todat hij stabiel rijdt.
