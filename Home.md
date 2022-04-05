Welcome to the FSClient wiki!

# Introduction

Az FSClient egy programgyűjtemény, ami az FS2020 repülőgép szimulátorhoz készült azzal a céllal, hogy adatokat olvassunk és küldjünk a szimulátornak. Illetve bizonyos technikák felhasználásával könnyen tudjunk külső eszközöket – kapcsolók, fékszárny, stb – vezérelni. A vezérléshez web böngésző lett felhasználva, mert egyszerűen készíthetünk vizuális elemeket illetve javascriptben programozhatjuk az eszközeinket.

### MQTT
A különböző egységek között MQTT kommuikációs kapcsolat van, itt olvashatsz róla:
[MQTT Protocol](https://en.wikipedia.org/wiki/MQTT)

### MQTTPanel
ez egy InGamePanel, ami a szimulátorba épül be. Lehetőség van SimVar, GameVar, LocalVar változók olvasására és írásárára. Kezelni tudunk eseményfigyelőket – pl ATC – és CoherentGT hívásokat 

### FSGlassCockpit
ez egy C# írt program, ami különbőző csatornákról fogad és küld adatokat és azokat elhelyezi egy MQTT topicban, vagy egy MQTT topicot dolgoz fel. 
- HTTPServer: a böngészökhőz biztosítja a tartalmat
- SorosPort: serial/data topicba helyezi a soros port tratalmát
- vJoy:  vjoy/button topicban
- Átlátszó böngésző, amit „ráhúzhatunk” egy popup műszerre – G1000

  ![](https://github.com/jungervin/FSClient/blob/main/doc/images/TransparentWebView.png)



# Telepítés
Elsőként telepítsük egy MQTT Brokert. Pl. az [Eclipse Mosquitto™](https://mosquitto.org/)
A **Mosquitto** esetében módosítani kell a configurációt!
- allow_anonymous true
- listener 1883 0.0.0.0
- listener 1884 0.0.0.0
- protocol websockets

Az **MQTTPanelt** a **Community** mappában kell elehelyezni



# Fejlesztés
- VSCode
  - [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
  - [VSMQTT](https://marketplace.visualstudio.com/items?itemName=rpdswtk.vsmqtt)
- [Inkscape](https://inkscape.org/)
