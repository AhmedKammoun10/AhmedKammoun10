# Salut, moi c'est Ahmed KAMMOUN 👋

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=00B4D8&center=true&vCenter=true&width=750&lines=Ing%C3%A9nieur+Syst%C3%A8mes+%C3%89lectroniques+%26+Embarqu%C3%A9s;Sp%C3%A9cialis%C3%A9+en+Software+Automobile;Passionn%C3%A9+d'IoT%2C+Edge+AI+%26+Temps+R%C3%A9el" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Software_Automobile-0077b6?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/RTOS-FreeRTOS-0096c7?style=for-the-badge&logo=freertos&logoColor=white" />
  <img src="https://img.shields.io/badge/Bus-CAN_%2F_J1939_%7C_LIN-03045e?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Edge_AI-YOLOv8_%7C_CNN-ffb703?style=for-the-badge&logo=opencv&logoColor=black" />
</p>

---

## 👨‍💻 Profil & Vision Professionnelle

Ingénieur diplômé en **Génie des Systèmes Électroniques et Communication** (Spécialité : **Systèmes Embarqués**) et actuellement en **Master Professionnel M2 en Technologies de l'Information et de la Communication** (Spécialité : **Ingénierie Automobile et Aéronautique**) à l'ENET'Com.

🎯 **Positionnement Technique :**  
Je concentre pleinement mon expertise sur l'**ingénierie logicielle automobile (Automotive Software)** : développement de firmwares temps réel critiques, implémentation de protocoles de communication et de diagnostic véhiculaire, émulation système et intégration de l'Edge AI dans les architectures embarquées.

- 🚗 **Logiciel Automobile & Systèmes Temps Réel** : Maîtrise de l'OS temps réel **FreeRTOS**, intégration de piles de communication **CAN (SAE J1939)**, **LIN**, protocoles de diagnostic (**OBD-II**, **XCP**), gestion des interruptions matérielles et synchronisation multitâche (mutex, sémaphores, files de messages).
- 🧠 **Edge AI & Vision Embarquée** : Optimisation et déploiement de modèles Deep Learning (**YOLOv8n**, **CNNs**) sur microprocesseurs et cibles contraintes (**Raspberry Pi 4/5**, **ESP32**).
- ⚙️ **Conception, Émulation & Test** : Développement firmware en **C / C++**, validation sur banc de test et bus CAN avec **Vehicle Spy**, émulation matérielle avec **QEMU (ARM)** et simulation de circuits avec **Wokwi**.

---

## 💼 Expériences & Réalisations Professionnelles

### 🚘 **Intégration de FreeRTOS sur une plateforme embarquée**
*ACTIA Aeronautic Services Tunisie*  
- **Architecture & OS Temps Réel** : Intégration de **FreeRTOS** sur microcontrôleur **Renesas RL78/G14** dédié à un combiné d'instruments pour véhicule lourd.
- **Réseaux Embarqués** : Conception et développement en **C embarqué** d'une couche de communication **CAN/SAE J1939** et **LIN** via contrôleur externe **MCP2518FD**.
- **Synchronisation & Robustesse** : Implémentation de mécanismes multitâches temps réel (gestion de priorités, mutex, sémaphores et files d'attente pour la synchronisation).
- **Validation Véhiculaire** : Analyse, capture et validation des trames CAN et des signaux au banc avec **Vehicle Spy**.

---

### 🤖 [Conception et réalisation d’un robot de nettoyage](https://github.com/AhmedKammoun10/robot-nettoyage-intelligent)
*TN SMART IOT*  
- **Navigation & Traitement Embarqué** : Conception en **Python** d'un algorithme de navigation autonome déployé sur **Raspberry Pi 4**.
- **Vision par Ordinateur & Inférence** : Intégration d'un modèle léger **YOLOv8n** avec **OpenCV** pour la détection et la localisation en temps réel des déchets et obstacles.
- **Supervision Connectée** : Développement d'une interface mobile en **Flutter** communicant en IoT pour la télémesure, les alertes et le pilotage à distance.

---

### 🔌 **Développement d’un outil de diagnostic I²C**
*Artibedded*  
- **Diagnostic Matériel** : Développement en **C++** d'un outil autonome d'analyse et de diagnostic pour identifier les périphériques connectés au bus I²C.
- **Gestion de Bus Multiplexé** : Résolution des conflits d'adresses matérielles via multiplexeur **TCA9548A**.
- **Prototypage & Validation** : Conception d'un banc de test couplant un microcontrôleur **ESP32-C6** et deux nœuds cibles **ATtiny85**, validé sur simulateur **Wokwi**.

---

## 🔬 Projets Académiques & R&D Personnelle

### 🧠 **Développement d’un système intelligent d’analyse émotionnelle**
*Projet Académique — ENET'Com (Système Cockpit Intelligent / ADAS)*  
- Analyse comparative de performances et d'empreinte mémoire entre architectures CNN (**VGG16**, **ResNet50**).
- Optimisation et inférence du réseau neuronal sur cible **Raspberry Pi 5** pour le traitement vidéo en temps réel.
- Prototype orienté sécurité du conducteur : asservissement d'actionneurs du véhicule selon l'état émotionnel détecté.

### 🐧 [Validation de Logiciel Embarqué en Environnement Virtuel](https://github.com/Ahmedkammoun10/projet-qemu-raspberry)
*Virtualisation & Linux Embarqué*  
- Mise en place d'un environnement de virtualisation avec **QEMU** pour émuler une carte **Raspberry Pi 3B (ARM)**.
- Déploiement d'un système **Linux embarqué**, compilation croisée de programmes en **C** et débogage distant avec **GDB**.
- Automatisation des scénarios de test et de validation de binaires sans plateforme matérielle physique via scripts **Bash**.

### 🌱 [Système d'Irrigation Intelligent](https://github.com/AhmedKammoun10/Agriculture-Intelligente)
*Système Embarqué IoT & Machine Learning*  
- Contrôleur autonome articulé autour d'un **ESP32-C6** couplé à un modèle d'inférence **MLP**.
- Acquisition multicanale de métriques agronomiques (humidité du sol, température, humidité de l'air, ensoleillement).
- Interface web de monitoring développée en **Flask** adossée à une base **SQLite** pour la persistance des données.

---

## 🛠️ Stack Technique

<table>
  <tr>
    <td width="25%"><b>🚗 Protocoles Véhicule & Bus</b></td>
    <td><code>CAN / SAE J1939</code>, <code>LIN</code>, <code>OBD-II</code>, <code>XCP</code>, <code>I²C</code>, <code>SPI</code>, <code>UART</code>, <code>TCP/IP</code></td>
  </tr>
  <tr>
    <td><b>💻 Langages & OS Temps Réel</b></td>
    <td><code>C (C embarqué)</code>, <code>C++</code>, <code>Python</code>, <code>Assembleur</code>, <code>FreeRTOS</code>, <code>Linux Embarqué</code>, <code>Bash</code></td>
  </tr>
  <tr>
    <td><b>🔌 Cibles & Microcontrôleurs</b></td>
    <td><code>STM32</code>, <code>Renesas RL78/G14</code>, <code>ESP32 / ESP32-C6</code>, <code>Raspberry Pi (3B, 4, 5)</code>, <code>ATtiny85</code>, <code>MCP2518FD</code>, <code>TCA9548A</code></td>
  </tr>
  <tr>
    <td><b>🧠 Edge AI, Vision & Web</b></td>
    <td><code>YOLOv8</code>, <code>TensorFlow / Keras</code>, <code>OpenCV</code>, <code>CNN (ResNet50, VGG16)</code>, <code>MLP</code>, <code>Flutter</code>, <code>Flask</code>, <code>SQLite</code></td>
  </tr>
  <tr>
    <td><b>🧰 Outils & Bancs de Test</b></td>
    <td><code>Vehicle Spy</code>, <code>STM32CubeIDE</code>, <code>IAR Embedded Workbench</code>, <code>QEMU</code>, <code>GDB</code>, <code>Wokwi</code>, <code>VS Code</code>, <code>Git / GitHub</code></td>
  </tr>
</table>

---

## 🎓 Parcours Académique

- **2026 — Présent** : **Master Professionnel M2 en Technologies de l'Information et de la Communication**  
  *Spécialité : Ingénierie Automobile et Aéronautique* — École Nationale d'Électronique et des Télécommunications de Sfax (ENET'Com)
- **2023 — 2026** : **Ingénieur en Génie des Systèmes Électroniques et Communication**  
  *Spécialité : Systèmes Embarqués* — École Nationale d'Électronique et des Télécommunications de Sfax (ENET'Com)
- **2021 — 2023** : **Cycle préparatoire Physique-Technique**  
  Institut Préparatoire aux Études d'Ingénieurs de Sfax (IPEIS)

---

## 📊 Statistiques & Activité GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=AhmedKammoun10&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AhmedKammoun10&layout=compact&theme=tokyonight&hide_border=true" width="48%" />
</p>

---

## 📬 Me contacter

<p align="left">
  <a href="mailto:ahmedkamoun2002@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/ahmed-kammoun-b79196308" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/AhmedKammoun10">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>
