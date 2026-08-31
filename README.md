# Systèmes embarqués · Edge AI · Spatial

Je conçois des architectures qui font de l’IA **sur le terrain**, pas dans le cloud —  
de la carte au firmware jusqu’à l’inférence temps réel.

> Des systèmes autonomes, frugaux, capables de tenir dans des environnements contraints.

---

## 🚧 En ce moment

**Banc d’essai 0-DoF** — courbe de poussée \( F(t) \) d’un AeroTech F32 (pic 61 N).

| Élément | Choix figé |
|---|---|
| Mesure | Jauge poutre 10 kg + ADS1220 (≥1000 SPS) |
| Acquisition | Teensy 4.1 → CSV `t_ms, raw, F_N` |
| Montage | Vertical, tuyère bas, compression uniquement |
| Avant tir | Étalonnage masses 1–7 kg, même point de contact |
| Hors scope | 1-DoF, TVC, IMU, vol — tant que le CSV n’existe pas |

---

## 🛰️ Domaines

**Edge AI & vision**  
Déploiement de modèles et pipelines temps réel sur **NVIDIA Jetson**  
*(TensorRT, OpenCV, TinyML)*

**Embarqué & IoT**  
Firmware, acquisition multicanale, gestion d’énergie  
*(ESP32, STM32, FreeRTOS, PlatformIO)*

**R&D spatiale**  
Charges utiles, télémétrie robuste, modules pour environnements contraints  
*(masse, conso, radio)*

---

## 🛠️ Stack

| Couche | Outils |
|---|---|
| Hardware | Jetson · ESP32 · STM32 · Teensy 4.1 · IMU · jauges · radio |
| Protocoles | I2C · SPI · UART · CAN · MQTT · Wi-Fi · BLE · LoRa / LoRaWAN |
| Langages | C · C++ · Python |
| IA | TinyML · TensorRT · PyTorch · OpenCV |
| Système | Linux embarqué · FreeRTOS · PlatformIO · Git |
