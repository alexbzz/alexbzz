<h1 align="left">Hey, moi c'est Alexandre 👋</h1>

**Étudiant en Cybersécurité — Ynov Campus Montpellier, France**
Je construis des labs d'attaque & détection, des infras sécurisées et des applis web concrètes.
🎯 **À la recherche d'une alternance en cybersécurité.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexandre-bozzi-46364a332/)
[![Portfolio](https://img.shields.io/badge/Portfolio-alexandre--bozzi.fr-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://alexandre-bozzi.fr)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alexandre.bozzi.et@gmail.com)

---

## 🚀 Projets phares

| Projet | Ce que c'est | Stack | Liens |
|---|---|---|---|
| **Homelab Proxmox** | Mon serveur perso : 10 machines (LXC + VM), firewall pfSense avec DMZ, SIEM Wazuh, Active Directory, VPN, DNS filtrant, reverse proxy et monitoring | Proxmox VE · pfSense · Wazuh · Windows Server | [Détails ⬇️](#️-homelab-proxmox) |
| **DVWA Attack & Detection** | Lab offensif/défensif : DVWA en DMZ derrière pfSense, attaques depuis Kali (SQLi Low/Medium/High, brute force Hydra, XSS, command injection), détection par règles Suricata custom et corrélation dans Wazuh | pfSense · Suricata · Wazuh · Kali · DVWA | [Code](https://github.com/alexbzz/NOM-DU-REPO) |
| **Ymmo — Infra sécurisée** | Infrastructure Windows complète pour une entreprise fictive : AD, GPO, DHCP relay, DNS, routage VyOS, VPN, ACL/firewall, IIS, sauvegardes + doc technique | Windows Server · VMware · VyOS | [Code](https://github.com/alexbzz/ymmo-infra-securisee) |
| **Poulets du Ménial** | Site vitrine pour un éleveur (projet client en stage) : back-office admin, auth, RLS Supabase, modération IA des recettes, carte interactive | Next.js · TypeScript · Tailwind · Supabase · Vercel | [🌐 Live](https://LIEN-DU-SITE) |
| **Chat LAN chiffré** | Messagerie réseau local : serveur TCP multi-threads, salons, messages privés, historique, chiffrement AES des messages | Java 17 · JavaFX · Sockets | [Code](https://github.com/alexbzz/NOM-DU-REPO) |

---

## 🖥️ Homelab Proxmox

**Conteneurs LXC — services réseau**

| ID | Nom | Rôle |
|---|---|---|
| 100 | VPN | Accès distant sécurisé au lab |
| 101 | AdGuard | DNS filtrant (blocage pubs / trackers / domaines malveillants) |
| 102 | Uptime Kuma | Monitoring et alertes de disponibilité des services |
| 103 | Reverse-proxy | Point d'entrée unique vers les services web + HTTPS |

**Machines virtuelles — sécurité & infra**

| ID | Nom | Rôle |
|---|---|---|
| 104 | IA | VM d'expérimentation IA |
| 105 | pfSense | Firewall / routeur, segmentation LAN / DMZ, IDS Suricata |
| 106 | Administration | Poste d'administration du lab |
| 107 | web-dmz | Serveur web exposé en DMZ (cible de mes labs d'attaque) |
| 108 | Wazuh | SIEM / XDR : collecte des logs et détection d'attaques |
| 109 | WIN-SRV | Windows Server : Active Directory, DNS, DHCP, GPO |

**Stockage :** `local` · `local-lvm` · `hdd2to` (HDD 2 To) — **Réseau :** bridge `localnetwork`

---

## 🛡️ Cyber

- 🏴 **30+ machines Hack The Box / TryHackMe** — IDOR, XSS stockée, blind SQLi, exploitation de CVE, énumération d'API, privesc
- 🔍 **Audit de sécurité** d'une app Flask (Gitleaks, Semgrep, Trivy, Bandit) + rapport d'audit
- 🚨 **Analyse SOC** d'une chaîne d'injection PE malveillante — mapping MITRE ATT&CK, requêtes ES|QL dans Kibana
- 🧠 **Threat modeling STRIDE** d'un portail médical
- 🧪 **Pentest** d'un site client pendant mon stage chez Cypigo

---

## 🛠️ Tech Stack

**Offensif / Défensif**
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-EF7B22?style=for-the-badge&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-3595F9?style=for-the-badge&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?style=for-the-badge&logo=kibana&logoColor=white)

**Infra & Réseau**
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![pfSense](https://img.shields.io/badge/pfSense-212121?style=for-the-badge&logo=pfsense&logoColor=white)
![AdGuard](https://img.shields.io/badge/AdGuard_Home-68BC71?style=for-the-badge&logo=adguard&logoColor=white)
![Uptime Kuma](https://img.shields.io/badge/Uptime_Kuma-5CDD8B?style=for-the-badge&logo=uptimekuma&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Langages**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**Web**
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## 📊 GitHub Stats

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=alexbzz&show_icons=true&hide_border=true&theme=tokyonight&count_private=true" alt="stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=alexbzz&layout=compact&hide_border=true&theme=tokyonight&langs_count=8" alt="top langs" />
</p>

---

## 🌱 En ce moment

- Monter mon propre réseau Cisco de A à Z
- Faire évoluer mon homelab Proxmox (détection Wazuh, durcissement AD, labs d'attaque)
- Détection & réponse : règles Suricata, corrélation SIEM

> *"Break it, detect it, fix it, repeat."*
