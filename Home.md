# Lane Tracker

Ebben a dokumentumban részletesen bemutatom a Lane Tracker projektet: a célját, a használt technológiákat, a rendszer felépítését, az alkalmazott algoritmusokat, a fejlesztés során felmerült kihívásokat és az általam alkalmazott megoldásokat. 

---

## Tartalomjegyzék
- 1. Projekt összefoglaló
- 2. Felhasznált technológiák
- 3. Rendszerfelépítés és megvalósítás
  - 3.1 Szenzorok
  - 3.2 Vezérlő logika (algoritmus)
- 4. Vezérlési rétegek és algoritmusok
  - 4.1 Állapotgép (State Machine)
  - 4.2 PID / P szabályozó
  - 4.3 Reaktív biztonsági réteg (Cliff Protection / Timed Correction)
- 5. Megvalósítási részletek és kihívások (Lessons Learned)
  - 5.1 Kommunikációs hibák a bridge-del
  - 5.2 Instabil pályán maradás — „kacsázás”
  - 5.3 Szimulációs környezet hibái és a beragadt jármű
- 6. Paraméterek, hangolás és gyakorlati indítás
- 7. Hibakeresés és vizualizáció
- 8. Fejlesztési lehetőségek
- 9. Összegzés és források

---

## 1. Projekt összefoglaló

A Lane Tracker egy autonóm járműirányítási szimulációs projekt, amelyet ROS 2 (Humble) és Ignition Gazebo (Fortress) környezetben fejlesztettem. A célom egy olyan vezérlőrendszer létrehozása volt, amely képes egy differenciálhajtású robotot biztonságosan navigálni egy falak nélküli, emelt pályán.

A rendszernek három fő feladatot kellett ellátnia beavatkozás nélkül:
- Sávtartás: a jármű a kijelölt sáv közepén haladjon.
- Dinamikus akadálykikerülés: akadály észlelésekor önálló sávváltás.
- Leesés elleni védelem (Cliff Protection): a pálya szélét érzékelve aktív korrekció a leesés elkerülésére.

---

## 2. Felhasznált technológiák

A fejlesztés során a következő modern robotikai eszközöket és könyvtárakat használtam:
- ROS 2 Humble — kommunikációs middleware.
- Ignition Gazebo Fortress — fizikai szimuláció és világmodellezés.
- C++ (rclcpp) — a vezérlő logika implementálásához.
- ros_gz_bridge — a Gazebo és ROS 2 közötti topikátvitelhez.
- SDF — a robot és a környezet fizikai modelljei.

---

## 3. Rendszerfelépítés és megvalósítás

A rendszer szenzor-fúziós megközelítést alkalmaz: több szenzor adatait egyesítve döntök a manőverekről.

### 3.1 Szenzorok
- Elülső LIDAR (`/scan`): a jármű tetején helyeztem el, akadályok detektálására. Szoftveresen „csőlátás” szűrést alkalmazok (előre +/- 15°), így a sávon kívüli tárgyakat nem keveri össze a pályával.
- Cliff szenzorok (`/cliff_left`, `/cliff_right`): két lefelé néző (pitch = 90°) gpu_lidar a jármű első sarkain. Ezek adatai alapján döntök a talaj meglétéről.
- Odometria (`/odom`): a jármű pozícióját (különös tekintettel a Y koordinátára) és orientációját (Yaw) használom a sávközép követéséhez.

### 3.2 Vezérlő logika (Algoritmus)
- Fő komponens: `object_avoider` node (C++ / rclcpp).
- Bemenetek: `/scan`, `/odom`, `/cliff_left`, `/cliff_right`.
- Kimenet: `/cmd_vel` (geometry_msgs/Twist).
- A vezérlés három rétegből áll: döntéshozó állapotgép, PID-alapú pályakövetés és magas prioritású reaktív biztonsági réteg.

---

## 4. Vezérlési rétegek és algoritmusok

### 4.1 Állapotgép (State Machine)
A felső szintű logika egy véges állapotgéppel működik; az állapotok:
- DRIVING_RIGHT — alapállapot; cél: jobb sáv közepe (Y = -2.0).
- SWITCHING_LEFT — akadály miatt bal sávba váltás (cél Y = 2.0).
- DRIVING_LEFT — haladás a bal sávban (előzés).
- SWITCHING_RIGHT — visszatérés a jobb sávba.
- CLIFF_CORRECTION — felülíró vészállapot, ha a cliff szenzorok veszélyt jeleznek.

Az FSM kezeli a sávváltás indítását és lezárását, valamint integrálja a cliff események miatti prioritásváltásokat.

### 4.2 PID / P szabályozó (pályakövetés)
- Az állapotgép által meghatározott Y_target követését egy egyszerű P vagy PID szabályozó végzi.
- Laterális hiba: e = Y_target − Y_current; ebből számolom a headinget (kormányzási parancs).
- Alkalmazok korlátokat (max_angular, max_linear), hogy megakadályozzam a túl agresszív manővereket.

### 4.3 Reaktív biztonsági réteg — Cliff Protection / Timed Correction
- Feltétel: ha a lefelé néző szenzor mérése nagyobb, mint `cliff_threshold` (pl. 1.0 m) → cliff event.
- Hatás: azonnali felülírás: PID és állapotgép háttérbe szorul, és aktiválódik a timed correction.
- Timed correction: fix időre (pl. 1.0 s) csökkentett sebességet és határozott ellenkormányzást (pl. angular.z = ±0.4) adok, hogy határozott visszairányítást biztosítsak.
- Miért szükséges? A rövid talajérzékelési „visszakapcsolások” megakadályozására: az időzítés biztosítja, hogy a jármű orra egyértelműen visszaforduljon a pálya belseje felé, és ne maradjon instabil állapotban.

---

## 5. Megvalósítási részletek és kihívások (Lessons Learned)

Az alábbiakban összegzem a főbb problémákat, diagnózisukat és az általam bevezetett megoldásokat.

### 5.1 Kommunikációs hiba a szenzoroknál
- Probléma: a cliff szenzorokat az SDF-ben definiáltam, de a C++ vezérlő kezdetben nem kapta meg az adatokat — a jármű „vak” volt a pálya szélével szemben.
- Ok: a `ros_gz_bridge` konfigurációja a launch fájlban téves topicneveket adott át.
- Megoldásom: javítottam a `lane_tracker_launch.py`-t, explicit mappinget adtam a `/cliff_left` és `/cliff_right` topikokra, és biztosítottam, hogy azokat `sensor_msgs/LaserScan` típusban továbbítsa a bridge.

### 5.2 Instabil pályán maradás — "kacsázás"
- Probléma: amikor cliff esemény történt, a jármű elkezdett visszakormányozni, de a szenzor rövid időre újra talajt érzékelt, a PID leállította a korrekciót, majd újraindult — ez instabilitáshoz és végül leeséshez vezetett.
- Megoldásom: bevezettem az Időzített Korrekciót (Timed Correction Logic):
  - Amint cliff-et detektáltam, aktiváltam egy 1.0 s időzítőt.
  - Az idő alatt a jármű csökkentett sebességen és folyamatos, határozott ellenkormányzással tért vissza a pálya belseje felé.
  - Az idő lejárta után a PID simán stabilizálta a mozgást.
- Eredmény: ez a kényszerített manőver megszüntette a rövid, visszakapcsolódó szituációkból adódó „kacsázást”.

### 5.3 Szimulációs környezet hibái és a "beragadt jármű"
- Probléma: fekete képernyő az indításnál.
  - Ok: hiányzó globális megvilágítás a SDF-ben.
  - Megoldás: hozzáadtam a `<scene>` elemet és környezeti fényt az SDF-hez.
- Újabb probléma: jármű beragad / ugrál az indításkor.
  - Diagnózis: a spawn Z koordinátája túl alacsony (Z = 0.2) — a kerekek fizikailag beleértek a pálya geometriájába és a physics engine folyamatos ütközést érzékelt.
  - Javítás: megemeltem a spawn Z-et 0.3-ra; így a jármű a pálya felett spawnol, majd „ráesik” az aszfaltra, elkerülve a geometriai ütközést.
- Tanulság: a fizikai modell apró finomhangolása (szenzorok helyzete, spawn magasság) kritikus a megbízható viselkedéshez.

---

## 6. Paraméterek és konfiguráció

A rendszer működését befolyásoló értékek két csoportra oszthatók:

**A. ROS 2 Paraméterek:**
- `drive_speed`: A jármű előrehaladási sebessége (alapérték: 1.0 m/s).
- `kp`: A sávtartó szabályozó arányos erősítése (alapérték: 2.0).

**B. Belső működési konstansok (Forráskódban rögzített):**
- **Sávok pozíciója:** Y = ±2.0 m.
- **Akadály detektálás:** 4.0 méteren belül avatkozik be.
- **Cliff küszöbérték:** 1.0 méter (ennél nagyobb távolság esetén jelez szakadékot).
- **Vész-korrekció ideje:** 1.0 másodperc.
- **Biztonsági limitek:** Max. szögsebesség 1.0 rad/s.

Gyakorlati indítás:
```bash
cd ~/ros2_ws
colcon build --packages-select lane_tracker
source install/setup.bash
ros2 launch lane_tracker lane_tracker_launch.py
```

---

## 7. Hibakeresés és vizualizáció

Parancsok, amiket rendszeresen használok:
- `ros2 topic list`
- `ros2 topic echo /cmd_vel`
- `ros2 node info /object_avoider`

---

## 8. Fejlesztési lehetőségek

Néhány továbblépési irány, amelyeken érdemes dolgozni:
- Dinamikus sebességszabályozás (szabályozott lassítás kanyaroknál / sávváltásnál).
- Kamerás sávfelismerés (OpenCV): odometria kiegészítése vizuális detektálással.
- Nav2 integráció: az egyszerű FSM helyett valós útvonaltervezés.
- Formalizált verifikáció: timed-correction viselkedés automatizált tesztelése headless Gazebo CI környezetben.

---

## 9. Összegzés és források

A projekt sikeresen bemutatta az autonóm vezérlőrendszer teljes fejlesztési ciklusát: a szimuláció tervezésétől, a szenzor-integráción át a vezérlő algoritmusok finomhangolásáig. A legfontosabb tanulságok:
- a cliff szenzorok és a timed correction bevezetése kulcsfontosságú a falak nélküli pályán való megbízható navigációhoz;
- a ros_gz_bridge helyes konfigurációja kritikus az érzékelőadatok eljutásához;
- a fizikai spawn és szenzorelhelyezés apró változtatásai jelentős hatással vannak a viselkedésre.

---

Felhasznált források

- ROS 2 Humble Documentation: A ROS 2 keretrendszer hivatalos leírása, különös tekintettel az rclcpp könyvtárra és a node-ok felépítésére.  
  https://docs.ros.org/en/humble/

- Ignition Gazebo (Fortress) Documentation: A szimulációs környezet, az SDF formátum és a szenzorok (Lidar, GPU Lidar) beállításának dokumentációja.  
  https://gazebosim.org/docs/fortress

- ROS GZ Bridge: A ROS 2 és az Ignition Gazebo közötti üzenetküldés (bridge) konfigurációs leírása.  
  https://github.com/gazebosim/ros_gz/tree/ros2/ros_gz_bridge

- PID Szabályozás (PID Control): Az arányos-integráló-deriváló szabályozók elmélete, amelyet a sávtartásnál alkalmaztam (P-tag dominanciával).  
  Forrás: Aström, K. J., & Murray, R. M. (2010). Feedback Systems: An Introduction for Scientists and Engineers.

- Differenciálhajtás kinematikája (Differential Drive Kinematics): A kétkerekes robotok mozgásmodellje, amely alapján a geometry_msgs/Twist üzenetek a kerekek sebességévé alakulnak.

- Sensor Messages (sensor_msgs): A LaserScan üzenettípus struktúrája, amelyet a LIDAR és a Cliff szenzorok használnak.  
  http://docs.ros.org/en/api/sensor_msgs/html/msg/LaserScan.html

- Geometry Messages (geometry_msgs): A Twist üzenet struktúrája a sebességvezérléshez.  
  http://docs.ros.org/en/api/geometry_msgs/html/msg/Twist.html