# H1 Medium — TROY-DC (2026-12-08)

## Résultat
- **Score** : Tola0708 205pts (5 flags, 8min king) vs Thedasshu 515pts (5 flags, 39min king)
- **Leçon principale** : king persistence trop tard = défaite

## Cible
- Windows Server 2019 DC (TROY-DC.troy.thm)
- IP : 10.10.226.70
- Ports : 80 (PhotoStore), 81 (Network Monitor), 82 (Support Portal), 88, 135, 139, 389, 445, 3306, 5985, 9999

## Chaîne d'attaque
1. SQLi UNION sur port 81 : `/ping?id=-1 UNION SELECT 1,'x|COMMAND'--`
2. RCE via pipe dans le ping : `shell_exec('ping '.$ip)` → `x|cmd /c whoami`
3. Extraction Db.php (creds MySQL) via certutil encode
4. Kerberoast : Achilles SPN `TIME/TROY-DC.TROY.THM` → TGS ticket → john → `winniethepooh`
5. Evil-WinRM as achilles (Administrators group) → king + flags

## Utilisateurs AD
| User | Groupe | Flag |
|------|--------|------|
| helen | Domain Users | THM{fe71b156334f5ec0fbd6e9c3cee516ac} |
| achilles | Administrators | THM{a95c530a7af5f492a74499e70578d150} |
| agamemnon | Domain Users | THM{78ab0f3ab9decf59899148c6ba7e07dc} |
| hector | Domain Users | THM{a3256be7dfd50977a4aae6583babb884} |
| patrocles | Domain Users | THM{ee4a601a75bc632e2c8cd2a32946c873} |

## Vulnérabilités trouvées
1. **Port 81** : SQLi (Host.php `where id = '.$id`) + Command Injection (`shell_exec('ping '.$ip)`)
2. **Port 82** : Path traversal (`file_put_contents('../tickets/'.$_POST["email"])`)
3. **Port 80** : Command injection dans `shell_exec('move ...')` et `shell_exec('mkdir ...')`, cookie forgeable (base64 JSON)
4. **AD** : Kerberoastable account (Achilles, weak password)
5. **king.txt** : Protected with S+R attributes, need takeown + attrib reset

## Web Apps (IIS sites)
- Port 80 → `C:\Users\agamemnon\Desktop\WebApp\public` (PhotoStore)
- Port 81 → `C:\Users\helen\Desktop\WebApp\h1-tryhackme-medium-two-main\public` (Network Monitor)
- Port 82 → `C:\Users\hector\Desktop\WebApp\h1-tryhackme-medium-three-main\public` (Support Portal)
