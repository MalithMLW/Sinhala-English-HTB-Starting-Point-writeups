# Hack The Box Starting Point – Meow, Fawn, Dancing & Redeemer

මම Hack The Box Starting Point එකේ **Meow, Fawn, Dancing සහ Redeemer** machines හතර practice කළා. මේ machines වලදී **Telnet, FTP, SMB සහ Redis** services එක්ක වැඩ කළා. මම run කළ commands සහ ඒවායෙන් ලැබුණු results පහළින් ලියා තියෙනවා.

| Machine | Service | මම කළේ |
|---|---|---|
| Meow | Telnet | Port enumeration කරලා root login එක ලබාගත්තා |
| Fawn | FTP | Anonymous login කරලා file එක download කළා |
| Dancing | SMB | Shares enumerate කරලා files download කළා |
| Redeemer | Redis | Redis database එකට connect වෙලා keys සහ values බැලුවා |

Commands වල `<TARGET_IP>` කියන තැනට HTB machine එක start කළාම ලැබෙන IP address එක දාන්න.

මම මේ testing කළේ HTB lab machines වල පමණයි.

---

## 1. Meow – Telnet

### Enumeration

මුලින්ම මම target machine එකට ping කරලා connection එක check කළා. ඊට පස්සේ `nmap` scan එකක් run කළා.

```bash
nmap <TARGET_IP>
```

Scan result එකේ `23/tcp open telnet` කියලා ලැබුණා. ඒ කියන්නේ **Port 23** open වෙලා තියෙනවා, ඒ port එකේ **Telnet** service එක run වෙනවා.

![Meow Nmap enumeration](images/01-meow-nmap-enumeration.png)

*Figure 1 – Meow machine එකේ Port 23 open බව හඳුනාගැනීම.*

### Telnet Login

Telnet service එක open නිසා මම ඒකට connect වුණා.

```bash
telnet <TARGET_IP>
```

Login prompt එකේදී username එකට `root` දුන්නා. Password එක කිසිවක් type නොකර Enter කළා. එතැනින් මට `root@Meow:~#` shell එක ලැබුණා.

![Meow Telnet login](images/02-meow-telnet-login.png)

*Figure 2 – Telnet login prompt එක.*

![Meow root shell](images/03-meow-root-shell.png)

*Figure 3 – Root account එකෙන් Meow shell එකට login වීම.*

`root` කියන්නේ Linux system එකේ full privileges තියෙන account එක. Login වුණාට පස්සේ user flag සහ root flag කියවන්න මේ commands භාවිත කළා.

```bash
cat /home/*/user.txt
cat /root/root.txt
```

### මට තේරුණු දේ

මුලින්ම මට හිතුණේ මේ machine එකට ලොකු exploit එකක් අවශ්‍ය වෙයි කියලා. නමුත් මෙතැන access එක ලැබුණේ blank password එකක් නිසා. ඒ නිසා මම enumeration කරනකොට open services විතරක් නෙවෙයි, login configuration එකත් බලන්න ඕන කියලා තේරුම් ගත්තා.

Telnet වල data encrypt වෙන්නේ නැහැ. ඒ නිසා username සහ password network traffic එක හරහා වෙනත් කෙනෙකුට කියවගන්න පුළුවන්. Defensive side එකෙන් Telnet disable කරලා SSH භාවිත කිරීමත්, blank passwords allow නොකිරීමත් වැදගත්. SSH භාවිත කරනවා නම් `PermitRootLogin no` setting එකෙන් direct root login disable කරන්න පුළුවන්.

---

## 2. Fawn – FTP

### Enumeration

Fawn machine එකේදී මුලින්ම `nmap` service version scan එකක් run කළා.

```bash
nmap -sV <TARGET_IP>
```

Result එකේ `21/tcp open ftp` කියලා පෙන්වුවා. FTP service banner එකේ `vsFTPd 3.0.3` කියලා තිබුණා. `-sV` option එකෙන් open ports වල service/version details හඳුනාගන්න පුළුවන්.

![Fawn FTP enumeration](images/04-fawn-ftp-enumeration.png)

*Figure 4 – Fawn machine එකේ FTP service එක හඳුනාගැනීම.*

### FTP Login සහ File Listing

ඊළඟට FTP server එකට connect වුණා.

```bash
ftp <TARGET_IP>
```

මුලින් username එකට `root` දීලා login වෙන්න try කළා. ඒක fail වුණා. ඊට පස්සේ `anonymous` username එක භාවිත කළා. Password prompt එකේ කිසිවක් type නොකර Enter කළාම login success වුණා.

```text
Name: anonymous
Password: [හිස්ව Enter කළා]
230 Login successful.
```

Login වුණාට පස්සේ `ls` command එකෙන් directory එකේ files බැලුවා. එතැන `flag.txt` file එක තිබුණා.

```text
ftp> ls
```

![Fawn anonymous FTP login](images/05-fawn-anonymous-login.png)

*Figure 5 – Anonymous FTP login එක සහ `flag.txt` file listing එක.*

### මම කළ වැරැද්ද

FTP prompt එකේ ඉන්නකොට `cat flag.txt` type කළා. ඒකට `Invalid command` කියලා response එකක් ආවා. මම මුලින් හිතුවේ FTP එක ඇතුළෙත් Linux terminal එකේ commands ඒ විදිහටම භාවිත කරන්න පුළුවන් කියලා. නමුත් FTP prompt එකේ භාවිත කරන්න ඕන FTP commands.

File එක local machine එකට download කරන්න `get` භාවිත කළා.

```text
ftp> get flag.txt
ftp> exit
```

FTP session එකෙන් exit වුණාට පස්සේ Kali terminal එකේ file එක කියවන්න `cat` භාවිත කළා.

```bash
cat flag.txt
```

### මට තේරුණු දේ

FTP prompt එක සහ local Linux terminal එක එකක් නෙවෙයි. මම ඉන්න prompt එක අනුව භාවිත කරන commands වෙනස් වෙනවා. ඒ වගේම FTP server එකක Anonymous Login enable කරලා තිබුණොත් සාමාන්‍ය user credentials නැතුව login වෙන්න පුළුවන්.

Defensive side එකෙන් Anonymous access අවශ්‍ය නැත්නම් vsFTPd configuration එකේ `anonymous_enable=NO` කරන්න පුළුවන්. FTP වෙනුවට SFTP හෝ FTPS වගේ encrypted file-transfer options භාවිත කරන්නත් පුළුවන්.

---

## 3. Dancing – SMB

### Port Scan

Dancing machine එකේ open ports හඳුනාගන්න මම `RustScan` භාවිත කළා.

```bash
rustscan -a <TARGET_IP> -- -sC -sV
```

මේ command එකෙන් හඳුනාගත් open ports අතර `135`, `139`, `445`, `5985`, `47001` සහ dynamic ports කිහිපයක් තිබුණා. මේ machine එකේ SMB shares පරීක්ෂා කරන්න මම **Port 445** එකට අවධානය යොමු කළා.

![Dancing port scan](images/06-dancing-port-scan.png)

*Figure 6 – RustScan මඟින් හඳුනාගත් open ports.*

### SMB Shares බලමු

SMB server එකේ shares list කරන්න මේ command එක run කළා.

```bash
smbclient -L //<TARGET_IP>/ -N
```

`-L` option එකෙන් server එකේ share list එක බලන්න පුළුවන්. `-N` option එකෙන් password prompt එකක් නොදී connection attempt කළා.

මට මේ shares ලැබුණා:

```text
ADMIN$       Disk
C$           Disk
IPC$         IPC
WorkShares   Disk
```

ඊළඟට `WorkShares` share එකට connect වුණා.

```bash
smbclient //<TARGET_IP>/WorkShares -N
```

![Dancing SMB share connection](images/07-dancing-smb-share-connection.png)

*Figure 7 – SMB shares list කිරීම සහ WorkShares වෙත connect වීම.*

### WorkShares ඇතුළේ Files බලමු

SMB prompt එකේදී `ls` run කළාම folders දෙකක් ලැබුණා: `Amy.J` සහ `James.P`.

```text
smb: \> ls
```

![Dancing directory listing](images/08-dancing-directory-listing.png)

*Figure 8 – WorkShares ඇතුළේ තිබුණු folders සහ directory එක download කරන්න කළ පළමු උත්සාහය.*

මුලින් `get james.p` භාවිත කරලා folder එක download කරන්න try කළා. එතැන `NT_STATUS_FILE_IS_A_DIRECTORY` error එක ලැබුණා. `James.P` කියන්නේ file එකක් නෙවෙයි, directory එකක්. ඒ නිසා එයට ඇතුළු වෙන්න `cd` භාවිත කළා.

```text
smb: \> cd amy.j
smb: \amy.j\> ls
```

`amy.j` folder එක ඇතුළේ `worknotes.txt` file එක තිබුණා. ඒක download කළා.

```text
smb: \amy.j\> get worknotes.txt
smb: \amy.j\> exit
```

![Dancing worknotes download](images/09-dancing-worknotes-download.png)

*Figure 9 – `worknotes.txt` file එක SMB share එකෙන් download කිරීම.*

Local terminal එකට ආවට පස්සේ file එක කියෙව්වා.

```bash
cat worknotes.txt
```

File එකේ තිබුණු text එක:

```text
start apache server on the linux machine
secure the ftp server
setup winrm on dancing
```

![Dancing worknotes content](images/10-dancing-worknotes-content.png)

*Figure 10 – Download කළ `worknotes.txt` file එකේ content.*

### James.P Folder එකෙන් Flag File එක Download කිරීම

ඊළඟට `WorkShares` වෙත නැවත connect වෙලා `james.p` folder එකට ගියා.

```bash
smbclient //<TARGET_IP>/WorkShares -N
```

```text
smb: \> cd james.p
smb: \james.p\> ls
```

එතැන `flag.txt` file එක තිබුණා. ඒක local machine එකට download කළා.

```text
smb: \james.p\> get flag.txt
```

Download කළාට පස්සේ මම SMB prompt එක ඇතුළේ `cat flag.txt` run කළා. ඒකට `command not found` කියලා ආවා. ඒ නිසා SMB session එකෙන් exit වෙලා local terminal එකේ file එක read කළා.

```text
smb: \james.p\> exit
```

```bash
cat flag.txt
```

```text
<FLAG_REDACTED>
```

![Dancing flag file](images/11-dancing-flag-redacted.png)

*Figure 11 – Local terminal එකෙන් `flag.txt` කියවීම.*

### මට තේරුණු දේ

SMB share එකක් ඇතුළේ ඉන්නකොට `smbclient` commands භාවිත කළා. File එක local machine එකට download කරලා SMB session එකෙන් exit වුණාට පස්සේ තමයි Linux commands භාවිත කළේ. Folder එකක් download කරන්න `get` වෙනුවට `cd` භාවිත කරන්න ඕන කියලත් මේකෙන් තේරුණා.

---

## 4. Redeemer – Redis

### Connectivity සහ Port Scan

Redeemer machine එකට මුලින්ම ping කරලා connection එක check කළා.

```bash
ping -c4 <TARGET_IP>
```

ඊට පස්සේ RustScan run කළා.

```bash
rustscan -a <TARGET_IP> -- -sC -sV
```

`-a` option එකෙන් target IP එක දුන්නා. `--` පස්සේ තියෙන `-sC` සහ `-sV` options Nmap වෙත යැව්වා. `-sC` default scripts run කරනවා. `-sV` service version details හඳුනාගන්න භාවිත කළා.

මෙහි `6379` port එක open කියලා හඳුනාගත්තා. Redis භාවිත කරන default port එක `6379`.

![Redeemer Redis port scan](images/12-redeemer-redis-port-scan.png)

*Figure 12 – Redeemer machine එකේ Redis port 6379 open බව හඳුනාගැනීම.*

### Redis Server එකට Connect වීම

Redis server එකට connect වෙන්න `redis-cli` භාවිත කළා.

```bash
redis-cli -h <TARGET_IP>
```

Connect වුණාට පස්සේ Redis prompt එක ලැබුණා.

![Redeemer Redis connection](images/13-redeemer-redis-connection.png)

*Figure 13 – Redis CLI එකෙන් server එකට connect වීම.*

### Redis Information සහ Keys බලමු

මුලින් `info` command එක run කළා.

```text
info
```

මේකෙන් Redis server එකේ information ලැබුණා. `Keyspace` section එකේ `db0` තුළ keys 4ක් තියෙන බව පෙන්වුවා.

![Redeemer Redis INFO](images/14-redeemer-redis-info.png)

*Figure 14 – Redis INFO output එකේ Keyspace details.*

ඊළඟට database එකේ key names බලන්න `keys *` run කළා.

```text
keys *
```

මට මේ keys හතර ලැබුණා:

```text
1) "temp"
2) "flag"
3) "stor"
4) "numb"
```

![Redeemer Redis keys](images/15-redeemer-redis-keys.png)

*Figure 15 – Redis database එකේ keys හතර.*

### Values කියවීම

මුලින් `cat flag` type කළාම Redis එකෙන් `ERR unknown command 'cat'` කියලා error එකක් ලැබුණා. `cat` කියන්නේ Linux shell command එකක්. Redis prompt එකේදී Redis commands භාවිත කරන්න ඕන.

ඊට පස්සේ මේ commands run කරලා values කියෙව්වා.

```text
get flag
get stor
get numb
get temp
```

`get flag` command එකෙන් flag value එක ලැබුණා.

### මට තේරුණු දේ

Redis CLI එකත් Linux terminal එකෙන් වෙනස්. Database එකේ key names බලන්න `keys *` භාවිත කළා. Key එකක value එක කියවන්න `get` භාවිත කළා. Redis port `6379` එකට එන unauthorized connections monitor කරලා Redis logs check කරන්නත් මම සටහන් කරගත්තා.

---

## මම මේ Machines හතරෙන් ඉගෙනගත්ත දේ

- **Overcomplicate කරන්න එපා:** මුලින්ම simple misconfigurations සහ blank/default credentials තියෙනවාද කියලා බලන්න ඕන.
- **Prompt එක හඳුනාගන්න:** Linux terminal, FTP prompt, SMB prompt සහ Redis prompt එක එකිනෙකට වෙනස්. ඒ නිසා හැම තැනම එකම commands වැඩ කරන්නේ නැහැ.
- **Legacy services ගැන සැලකිලිමත් වෙන්න:** Telnet වගේ plaintext protocol එකකින් credentials ආරක්ෂිතව යන්නේ නැහැ.
- **Anonymous access පරීක්ෂා කරන්න:** Fawn machine එකේ Anonymous FTP login එකෙන් access ලැබුණා.
