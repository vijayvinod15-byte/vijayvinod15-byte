<h1 align="center">Hi 👋, I'm Vijay Murugesan</h1>

<p align="center">
  <a href="https://github.com/vijayvinod15-byte">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=2F81F7&center=true&vCenter=true&width=620&lines=Mechatronics+%26+Cyber-Physical+Systems+Engineer;IMU+%C2%B7+Sensor+Fusion+%C2%B7+Robotics;ROS2+%C2%B7+Embedded+Systems+%C2%B7+Simulation" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=vijayvinod15-byte&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

I'm a Mechatronics and Cyber-Physical Systems Master's student at **Deggendorf Institute of Technology** 🇩🇪, living in Fürth, Germany. I come from mechanical engineering 🇮🇳 and have worked on embedded firmware for battery systems and on transmission assembly at Hindustan Aeronautics Limited ✈️. I like projects where mechanics, electronics and software meet: sensors, robots and the code that makes sense of them. Outside engineering, I'm a powerlifter 🏋️.

---

### 🛸 Featured project: SLAM Quad, a drone that flies without GPS

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-orange?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/stage-Phase%200%20of%203-2F81F7?style=for-the-badge" alt="Stage" />
  <img src="https://img.shields.io/badge/ROS2-Humble-22314E?style=for-the-badge&logo=ros&logoColor=white" alt="ROS2 Humble" />
  <img src="https://img.shields.io/badge/ArduPilot-SITL-0B7FC7?style=for-the-badge" alt="ArduPilot" />
</p>

> **An autonomous F450 quadcopter that navigates and maps where GPS is jammed, blocked or unavailable, and sees through darkness and smoke with thermal sensing.**

<!-- When you add a picture to the repo, show it here:
<p align="center"><img src="https://raw.githubusercontent.com/vijayvinod15-byte/slam-quad/main/docs/images/f450-sim.png" width="600" alt="F450 in Gazebo" /></p> -->

GPS can be jammed, blocked by buildings or simply missing underground and indoors, and darkness and smoke blind normal cameras. I'm building a drone that navigates with **lidar SLAM**, switches to GPS when it's available, and detects people and objects with a **thermal camera**. Every step is proven **in simulation first** (ArduPilot SITL + Gazebo + ROS 2) and only then flown on the real F450.

**Applications:**
🛡️ Defence & security: navigation under GPS jamming, indoor and urban reconnaissance · 🆘 Search & rescue in collapsed buildings and disasters · 🔥 Firefighting · ⛏️ Tunnels, mines and underground mapping · 🏭 Industrial inspection: plants, tanks, bridges · 📦 Warehouse inventory · ☢️ Hazardous sites, where it's too dangerous to send people

| Phase | Goal | Status |
|:---:|---|:---:|
| 0 | Simulation stack: ArduPilot SITL + Gazebo Harmonic + ROS 2 Humble | 🟡 In progress |
| 1 | Fly and map indoors with lidar SLAM, GPS off (sim, then real F450) | ⚪ Next |
| 2 | Fuse GPS and SLAM: switch between them without drifting | ⚪ Planned |
| 3 | See in darkness and smoke: thermal camera, later mmWave radar | ⚪ Planned |

📰 **Latest update (Dec 2026):** simulator running in a Ubuntu 22.04 container, F450 modelled in Gazebo; collecting parts for the real drone. 📝 Writing a 6-part blog series about the build.

👉 **[See the project](https://github.com/vijayvinod15-byte/slam-quad)**

### 🔭 I'm also working on

<p align="center">
  <a href="https://github.com/vijayvinod15-byte/bike-imu-prep">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=vijayvinod15-byte&repo=bike-imu-prep&hide_border=true" alt="bike-imu-prep" />
  </a>
</p>

- 🚵 **Bike IMU analysis**: detecting suspension activity and airtime from IMU data, in Python and C++

### 🌱 I'm currently learning

<p>
  <img src="https://skillicons.dev/icons?i=cpp,docker,ubuntu&theme=dark" alt="C++, Docker, Ubuntu" />
  &nbsp;
  <img src="https://flagcdn.com/48x36/de.png" height="40" alt="German" title="German" />
</p>

C++ · Docker · Linux (Ubuntu) · SLAM · Kalman filters & sensor fusion · German 🇩🇪

### 🛠️ Tools & technologies

<p>
  <img src="https://skillicons.dev/icons?i=py,c,cpp,ros,matlab,arduino,raspberrypi,linux,git,github,docker,vscode&theme=dark" alt="Skills" />
</p>

SolidWorks · Ansys FEA · Gazebo · URDF · Simulink · Google Colab

### 📂 Projects

| | Project | Tech |
|---|---|---|
| 🛸 | **[SLAM Quad](https://github.com/vijayvinod15-byte/slam-quad)**: GPS-free F450 drone with lidar SLAM, simulation-first *(in development)* | ROS2, ArduPilot, Gazebo, Raspberry Pi |
| 🚵 | **[Bike IMU analysis](https://github.com/vijayvinod15-byte/bike-imu-prep)**: suspension and airtime detection from IMU data | Python, C++ |
| 🤖 | **7-DOF robot arm**: modelled in URDF and simulated in Gazebo with ROS2 | ROS2, Gazebo, Python |
| 🏭 | **Digital twin & XR smart factory**: connecting a digital twin to an XR interface | Digital twin, XR |
| 🌍 | **Seismic signal classification**: filtering seismic signals and classifying events | MATLAB, Simulink |
| ⚙️ | **CAD topology optimization**: making a part lighter and checking it with FEA | SolidWorks, Ansys |
| 🔋 | **Embedded sensor monitoring**: microcontroller firmware that reads and monitors sensors | C, Arduino/AVR |

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=vijayvinod15-byte&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vijayvinod15-byte&layout=compact&hide_border=true" alt="Top languages" />
</p>

---

<p align="center">💬 Open to <b>Werkstudent</b> and <b>Master's thesis</b> positions in IMU / sensor fusion, robotics and embedded systems.</p>
