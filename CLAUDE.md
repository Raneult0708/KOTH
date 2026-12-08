# KOTH Framework — Claude Code Instructions

## Context
Ce repo contient le framework KotH (King of the Hill) pour les compétitions TryHackMe.
Pseudo du joueur : **Tola0708**
Toute communication en **français**.

## Stratégie KotH — Ordre de priorité absolu

Dès qu'un KotH commence, tout se fait EN PARALLÈLE et SANS RÉPIT :

```
Phase 0 (instant)    : Recon (nmap + gobuster + enum) TOUS les ports
Phase 1 (< 2 min)    : Exploitation premier vecteur trouvé
Phase 2 (< 5 min)    : Privesc → KING → persistence king agressive IMMÉDIATEMENT
Phase 3 (continu)    : Flags + patch vulns + changement mdp + bloquer adversaire
Phase 4 (boucle)     : Monitor king + kill adversaire + re-patch si reset
```

**Règle d'or** : Dès qu'on a admin/root → écrire king.txt AVANT tout le reste.

## Leçons apprises (H1 Medium TROY-DC)

### Ce qui a marché
- SQLi UNION → command injection (port 81 Network Monitor)
- Kerberoast : PowerShell sur cible → certutil encode → crack local avec john
- `takeown /f` + `attrib -r -s -h` + `icacls /grant` pour forcer king.txt Windows
- impacket-wmiexec comme fallback quand WinRM est bloqué/tué
- Lire TOUS les flags d'un coup avec admin : `dir C:\Users\*\Desktop\flag.txt` + takeown

### Ce qui a échoué — À NE PLUS REFAIRE
- King persistence trop tard (8 min vs 39 min adversaire)
- Perte de temps sur exfiltration ticket Kerberos (backslash dans paths)
- Evil-WinRM heredocs multi-lignes cassent → utiliser one-liners ou base64 PowerShell
- `taskkill /f /im wsmprovhost.exe` dans un bat tue NOTRE session WinRM aussi
- Auto-mode Claude bloque les commandes offensives → désactiver AVANT le KotH

### Ordre post-admin OBLIGATOIRE
1. Écrire king.txt immédiatement
2. Lancer persistence king (schtasks SYSTEM ou boucle PowerShell)
3. Changer TOUS les mots de passe (notre compte en dernier)
4. Trouver/tuer les process adversaires (binaires random dans C:\Windows)
5. Chercher les flags
6. Patcher les vulns web

## Stack technique
- **Attaque** : Kali Linux, nmap, gobuster, evil-winrm, impacket, john, hashcat
- **Script** : kothFull.sh (Bash orchestration) + modules Python (Kerberoast, SQLi, etc.)
- **Cibles** : Windows (AD/DC) et Linux

## Structure du repo
```
KOTH/
├── CLAUDE.md              # Ce fichier — instructions Claude Code
├── kothFull.sh            # Script principal (Bash)
├── modules/               # Modules Python
├── payloads/              # Reverse shells, webshells, persistence scripts
├── wordlists/             # Wordlists custom pour KotH
├── notes/                 # Notes de matches passés
└── README.md
```

## Commandes utiles rappel
```bash
# Scan rapide
nmap -sS -T4 --top-ports 5000 --open <IP>

# Kerberoast Windows
impacket-GetUserSPNs domain/user:pass@IP -request -outputfile hashes.txt
john hashes.txt --wordlist=/usr/share/wordlists/rockyou.txt

# King persistence Windows (schtasks SYSTEM)
schtasks /create /tn "King" /tr "cmd /c echo PSEUDO > C:\king.txt" /sc once /st 00:00 /ru SYSTEM /f
schtasks /run /tn "King"

# King persistence Linux
while true; do echo PSEUDO > /root/king.txt; sleep 1; done &

# Fallback quand WinRM est mort
impacket-wmiexec domain/user:pass@IP 'command'
```
