# Tutorial Samba Active Directory

Tutorial per realizzare un Domain Controller con Samba AD su **Debian**.

## 🖥️ Specifiche della VM

| Risorsa     | Valore  |
|-------------|---------|
| OS          | Debian  |
| RAM         | 2 GB    |
| CPU         | 2 vCPU  |
| Disco       | 20 GB   |

---

## 1. Configurazione iniziale del Domain Controller

### 1.1 Imposta l'hostname

```bash
sudo hostnamectl set-hostname dc1.corso.lab
```

### 1.2 Modifica `/etc/hosts`

Aggiungi la riga seguente (sostituendo l'IP con il tuo):

```
192.168.56.10  dc1.corso.lab  dc1
```

Verifica con:

```bash
getent hosts dc1.corso.lab
```

> **⚠️ Importante:** elimina eventuali righe del tipo `127.0.1.1 HOSTNAME HOSTNAME`.  
> Il nome del Domain Controller **non deve** risolversi su un indirizzo di loopback.  
> In questo modo il DC risolve internamente i DNS senza fare query a resolver esterni.

### 1.3 Imposta IP statico

Configura un IP statico per l'interfaccia di rete.

> **📝 Nota per Debian:** `netplan` non è presente di default (è tipico di Ubuntu).
> Su Debian puoi usare invece:
> - **`/etc/network/interfaces`** (metodo classico con `ifupdown`)
> - **`systemd-networkd`**
>
> Esempio con `/etc/network/interfaces`:
> ```
> auto enp0s3
> iface enp0s3 inet static
>     address 192.168.56.10/24
> ```

### 1.4 Aggiornamenti di sistema, timezone e orologio

```bash
sudo apt update && sudo apt full-upgrade -y
sudo timedatectl set-timezone Europe/Rome
sudo apt install -y chrony
sudo systemctl disable --now systemd-timesyncd
sudo systemctl enable --now chrony
timedatectl status
```

> **⚠️ Nota su Kerberos:** tollera al massimo **5 minuti** di scarto dell'orologio.  
> Verifica che `System clock synchronized: yes`.

### 1.5 Risoluzione DNS per Samba

Il DNS interno di Samba ascolta sulla **porta 53**, che di default è occupata da `systemd-resolved`.  
Disabilita lo stub listener per liberare la porta:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nDNSStubListener=no\n' | sudo tee /etc/systemd/resolved.conf.d/no-stub.conf
sudo systemctl restart systemd-resolved
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

### 1.6 Disabilita il firewall

Se `ufw` è presente (altrimenti installalo con `sudo apt install -y ufw`):

```bash
sudo ufw disable
```

> **📝 Nota per Debian:** `ufw` non è preinstallato in una Debian minima.
> Puoi installarlo con `sudo apt install -y ufw` oppure, in alternativa, usare direttamente `iptables` / `nftables`.
>
> Le porte che il DC utilizzerà:
> - **53** — DNS
> - **88** — Kerberos
> - **135, 137-139** — RPC / NetBIOS
> - **389, 636** — LDAP / LDAPS
> - **445** — SMB
> - **464** — kpasswd
> - **3268-3269** — Global Catalog
> - **49152-65535** — RPC dinamico

### 1.7 Installa i pacchetti

Configura Kerberos in modalità non interattiva:

```bash
echo "krb5-config krb5-config/default_realm string CORSO.LAB" | sudo debconf-set-selections
echo "krb5-config krb5-config/kerberos_servers string dc1.corso.lab" | sudo debconf-set-selections
echo "krb5-config krb5-config/admin_server string dc1.corso.lab" | sudo debconf-set-selections

sudo DEBIAN_FRONTEND=noninteractive apt install -y \
  samba krb5-user krb5-config winbind libpam-winbind libnss-winbind \
  smbclient acl attr dnsutils
```

### 1.8 Ferma e disabilita i servizi Samba standard

Il Domain Controller gestirà i servizi da solo, quindi ferma quelli predefiniti:

```bash
sudo systemctl stop smbd nmbd winbind
sudo systemctl disable smbd nmbd winbind
sudo rm -f /etc/samba/smb.conf
```

### 1.9 Verifica finale prima del provisioning

Esegui questi controlli per assicurarti che tutto sia pronto:

```bash
hostname -f                 # deve restituire → dc1.corso.lab
ping -c2 dc1.corso.lab      # deve rispondere  → 192.168.56.10
chronyc tracking
timedatectl | grep synchron # deve risultare  → yes
ss -lntup | grep :53        # nessun listener di systemd-resolved sulla 53
samba --version
```

---

## 📌 Prossimi passi

- Provisioning del dominio Samba AD
- Configurazione Kerberos
- Join di macchine client al dominio

*(in arrivo)*