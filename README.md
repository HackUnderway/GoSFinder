<h1 align="center">GoSFinder 🥷🏼</h1>

<p align="center">
  GoSFinder es una herramienta de seguridad ofensiva diseñada para fines educativos y de pruebas de penetración autorizadas. <strong>Su objetivo principal es ayudar a profesionales de la ciberseguridad y desarrolladores a identificar paneles de administración expuestos en aplicaciones web durante evaluaciones de seguridad controladas.</strong> (ver sección Legal / Ética).
</p>

<p align="center">
  <img src="assets/GoSFinder.png" title="GoSFinder" alt="GoSFinder" width="600"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white" alt="Python version">
  <img src="https://img.shields.io/badge/License-MIT-green?logo=open-source-initiative&logoColor=white" alt="License">
</p>

---

## 🚀 Características

- Escaneo de directorios y rutas comunes de paneles de administración.
- Progreso visual en tiempo real con porcentaje y velocidad.
- Detección de respuestas HTTP (ej. estado 200).
- Compatible con listas personalizadas de rutas.

## 📌 Requisitos

- Python 3.8+

- Librerías: `requests`, `tqdm`, `colorama`

## ⚠️ Legal / Ética

<strong>Esta herramienta solo debe utilizarse en:</strong>

- Sitios web propios.
- Entornos con autorización explícita.
- Laboratorios de práctica (CTF, entornos aislados).
- Auditorías de seguridad contratadas.

🔴 **No utilices esta herramienta para actividades ilegales.**

🟢 **El autor no se hace responsable del mal uso que otros puedan darle.**

---
## ⚙️ Instalación

Clona el repositorio:

```bash
git clone https://github.com/HackUnderway/GoSFinder.git
```
```bash
cd GoSFinder
```
```bash
pip install -r requirements.txt
```

## 🐍 Uso básico 
##### Ejecuta el script:

Puedes usar tu propio diccionario, especificando la ruta del archivo. Si quieres usar el diccionario por default, no es necesario poner la ruta del wordlist.

```
python3 GoSFinder.py -h    
```

```                             
                   _.-,
              _ .-'  / .._
           .-:'/ - - \:::::-.
         .::: '  e e  ' '-::::.
        ::::'(    ^    )_.::::::
       ::::.' '.  o   '.::::'.'/_
   .  :::.'       -  .::::'_   _.:
 .-''---' .'|      .::::'   '''::::
'. ..-:::'  |    .::::'        ::::
 '.' ::::    \ .::::'          ::::
      ::::   .::::'           ::::
       ::::.::::'._          ::::
        ::::::' /  '-      .::::
         '::::-/__    __.-::::'
           '-::::::::::::::-'
               '''::::'''

usage: GoSFinder.py [-h] -n NOMBRE -s SITIO [-f FILE]

Web Crawler - Admin Panel Finder

options:
  -h, --help           show this help message and exit
  -n, --nombre NOMBRE  Nombre del usuario
  -s, --sitio SITIO    Sitio web para escanear (sin http:// ni https://)
  -f, --file FILE      Archivo de diccionario (por defecto: gosadmin.txt)
```

```bash
python3 GoSFinder.py -n nombre_usuario -s target.com -f wordlist_panel.txt
```

> **El proyecto está abierto a colaboradores.**

# DISTRIBUCIONES SOPORTADAS
|Distribución | Versión verificada | 	¿Soportado? | 	Estado |
|--------------|--------------------|------|-------|
|Kali Linux| 2025.4| si| funcionando   |
|Parrot Security OS| 6.3| si | funcionando   |
|Windows| 11 | si | funcionando   |
|BackBox| 9 | si | funcionando   |
|Arch Linux| 2024.12.01 | si | funcionando   |

# SOPORTE
Preguntas, errores o sugerencias: info@hackunderway.com

# LICENSE
- [x] GoSFinder tiene licencia.
- [x] Consulta el archivo [LICENSE](https://github.com/HackUnderway/GoSFinder#MIT-1-ov-file) para más información.

# CYBERSECURITY RESEARCHER

* [Victor Bancayan](https://www.offsec.com/bug-bounty-program/) - (**CEO at [Hack Underway](https://hackunderway.com/)**) 

## 🔗 ENLACES
[![Patreon](https://img.shields.io/badge/patreon-000000?style=for-the-badge&logo=Patreon&logoColor=white)](https://www.patreon.com/c/HackUnderway)
[![Web site](https://img.shields.io/badge/Website-FF7139?style=for-the-badge&logo=firefox&logoColor=white)](https://hackunderway.com)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/HackUnderway)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@JeyZetaOficial)
[![Twitter/X](https://img.shields.io/badge/Twitter/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JeyZetaOficial)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/hackunderway)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/JeyZeta)

## ☕️ Apoya el proyecto

Si te gusta esta herramienta, considera invitarme un café:

[![Buy Me a Coffee](https://img.shields.io/badge/-Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/hackunderway)

## Plataforma de OSINT:
https://hackunderway.io

## Versión anterior

Este proyecto es una versión actualizada de mi repositorio anterior:

- [GoSFinder](https://github.com/HackingEnVivo/GoSFinder)

La herramienta original estaba desarrollada en **Python 2**.  
Este repositorio contiene la versión **actualizada y mejorada en Python 3**.

## 🌞 Suscripciones

###### Suscríbete a: [Jey Zeta](https://www.facebook.com/JeyZetaOficial/subscribe/)

[![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](https://www.kali.org/)

from <img src="https://i.imgur.com/ngJCbSI.png" title="Perú"> made in <img src="https://i.imgur.com/NNfy2o6.png" title="Python"> with <img src="https://i.imgur.com/S86RzPA.png" title="Love"> by: <font color="red">Victor Bancayan</font>

© 2025