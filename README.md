# ichroc.github.io

Mon portfolio : **[ichroc.github.io](https://ichroc.github.io)**

Je suis élève ingénieur en 5e année à l'ESEO Angers, spécialité Cloud, Systèmes et Sécurité. Je cherche un stage de fin d'études à partir de fin janvier 2027 (SOC, sécurité, réseau, cloud et DevOps).

[![Aperçu du portfolio : mes projets en trois dimensions, une infrastructure où une attaque simulée est repérée par le SOC puis bloquée](og.png)](https://ichroc.github.io)

## L'idée

Au lieu d'une liste de projets, le site assemble mes projets en **une seule infrastructure**, dessinée en trois dimensions : un poste client, une passerelle, un cœur de réseau Cisco, un cluster Kubernetes, une ferme de VM… et un SOC Wazuh qui surveille le tout.

Le visiteur peut **lancer une attaque simulée** (force brute SSH, injection SQL, élévation de privilèges) : la machine d'attaque frappe, le SOC repère l'attaque et la bloque, et la console affiche les alertes comme le ferait Wazuh.

En faisant défiler la page, le plan se déplace d'une machine à l'autre et chaque machine raconte son projet.

## Les projets présentés

| Machine du plan | Projet | Code |
| --- | --- | --- |
| SOC Wazuh | Projet de fin d'études : détection et réponse avec Wazuh | Projet d'école |
| Machine d'attaque | Writeups de challenges de cybersécurité | [Cyber-writeups](https://github.com/Ichroc/Cyber-writeups) |
| Poste client et serveur isolé | VPN OpenVPN avec sa propre autorité de certification | [openvpn-pki-lab](https://github.com/Ichroc/openvpn-pki-lab) |
| Passerelle | NAT avec iptables et rebond SSH | Projet d'école |
| Cœur réseau Cisco | Réseau multi-sites | Projet d'école |
| Cluster Kubernetes | Jeu Neon Snake déployé avec Helm | [neon-snake-helm](https://github.com/Ichroc/neon-snake-helm) |
| Stack Docker Compose | Infrastructure DVWA en conteneurs | [docker-dvwa-compose](https://github.com/Ichroc/docker-dvwa-compose) |
| Ferme de VM | ESEO Teaching Cloud : des VM de TP à la demande | Projet d'école |
| Jarvis | Assistant IA qui tourne en local | [Jarvis](https://github.com/Ichroc/Jarvis) |

## Comment c'est construit

- **Un seul fichier** `index.html` : HTML, CSS et JavaScript, sans framework, sans bibliothèque et sans étape de compilation. GitHub Pages le sert tel quel.
- **La 3D est faite à la main** sur un `<canvas>` 2D : chaque machine est un volume dont les sommets sont tournés puis projetés (projection orthographique, comme sur un plan d'architecte), et la scène est redessinée à chaque image. Pas de WebGL, donc ça marche aussi sur les vieux ordinateurs.
- **Accessible** : sans JavaScript, le plan est remplacé par une liste de liens ; avec l'option « réduire les animations » du système, les mouvements s'arrêtent ; les boutons de la console se pilotent au clavier.
- **Léger** : aucune requête vers un autre site, pas de traceur, pas de cookie.
- `og.png` est l'aperçu affiché quand on partage le lien (LinkedIn, Discord, etc.).

## Le lancer chez soi

```bash
git clone https://github.com/Ichroc/Ichroc.github.io.git
cd Ichroc.github.io
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Me contacter

- LinkedIn : [ichroc-fassassi](https://www.linkedin.com/in/ichroc-fassassi)
- Courriel : [ichroc_fassassi@reseau.eseo.fr](mailto:ichroc_fassassi@reseau.eseo.fr)

