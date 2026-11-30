# TP IMS Kamailio — commandes à taper sur Ubuntu 24.04

Toutes les commandes sont sur une seule ligne (ou avec `\` en fin de ligne) : vous pouvez les copier-coller.
Les coupures de ligne du PDF ne sont PAS à reproduire.

## 0. Avant de commencer

```bash
sudo -i                                   # passer en root pour tout le TP
hostname -I                               # noter votre adresse IP
export IP=192.168.10.50                   # REMPLACER par votre adresse
echo "export IP=$IP" >> /root/.bashrc     # pour la retrouver dans chaque nouveau terminal root
```

Dans la suite, `$IP` est remplacé automatiquement : vous n'avez rien d'autre à modifier.

---

## Étape 1 — Compiler Kamailio 6.1

```bash
hostnamectl set-hostname ims
apt update && apt upgrade -y
apt install -y git build-essential bison flex pkg-config make \
  libmysqlclient-dev libxml2-dev libssl-dev libcurl4-openssl-dev \
  libpcre2-dev libsctp-dev libmnl-dev libjansson-dev libevent-dev \
  libunistring-dev uuid-dev \
  mariadb-server bind9 dnsutils redis-server \
  python3-venv python3-dev sip-tester sngrep tshark
```
(Pendant l'installation de tshark, répondez « Non » à la question sur les paquets non-root.)

```bash
mkdir -p /usr/local/src && cd /usr/local/src
git clone --depth 1 -b 6.1 https://github.com/kamailio/kamailio
cd kamailio
ls misc/examples/ims
```

Compilation (la commande `make cfg` est longue : gardez les `\` et ne mettez rien après) :

```bash
make cfg prefix=/usr/local include_modules="db_mysql cdp cdp_avp \
  ims_auth ims_charging ims_dialog ims_icscf ims_ipsec_pcscf ims_isc ims_qos \
  ims_registrar_pcscf ims_registrar_scscf ims_usrloc_pcscf ims_usrloc_scscf \
  presence pua xmlrpc tls websocket sctp db_cluster dispatcher enum \
  siptrace rtpengine sqlops statistics outbound"
make -j$(nproc) all
make install
kamailio -v
```

Utilisateur et répertoires :

```bash
adduser --quiet --system --group --disabled-password --no-create-home kamailio
mkdir -p /var/run/kamailio_pcscf /var/run/kamailio_icscf /var/run/kamailio_scscf
chown kamailio:kamailio /var/run/kamailio_*
```

**Contrôle** :
```bash
kamailio -v                                              # version: kamailio 6.1.x
ls /usr/local/lib64/kamailio/modules | grep -c '^ims_'   # 11
```

---

## Étape 2 — DNS bind9

Création du fichier de zone :

```bash
cat > /etc/bind/ims.mnc001.mcc001.3gppnetwork.org <<'EOF'
$ORIGIN ims.mnc001.mcc001.3gppnetwork.org.
$TTL 1W
@                    1D IN SOA localhost. root.localhost. (
                         1      ; serial
                         3H     ; refresh
                         15M    ; retry
                         1W     ; expiry
                         1D )   ; minimum
                     1D IN NS   ns
ns                   1D IN A    <IP>

pcscf                        1D IN A    <IP>
_sip._udp.pcscf              1D SRV 0 0 5060 pcscf
_sip._tcp.pcscf              1D SRV 0 0 5060 pcscf

icscf                        1D IN A    <IP>
_sip._udp                    1D SRV 0 0 4060 icscf
_sip._tcp                    1D SRV 0 0 4060 icscf

scscf                        1D IN A    <IP>
_sip._udp.scscf              1D SRV 0 0 6060 scscf
_sip._tcp.scscf              1D SRV 0 0 6060 scscf

hss                          1D IN A    <IP>
EOF
sed -i "s/<IP>/$IP/g" /etc/bind/ims.mnc001.mcc001.3gppnetwork.org
```

Déclaration de la zone :

```bash
cat >> /etc/bind/named.conf.local <<'EOF'
zone "ims.mnc001.mcc001.3gppnetwork.org" {
    type master;
    file "/etc/bind/ims.mnc001.mcc001.3gppnetwork.org";
};
EOF
nano /etc/bind/named.conf.options
```

Dans `named.conf.options`, à l'intérieur du bloc `options { ... };`, ajoutez :
```
forwarders { 8.8.8.8; };
dnssec-validation no;
```
(Si `dnssec-validation auto;` existe déjà, remplacez-le par `no`.) Enregistrez : Ctrl+O, Entrée, Ctrl+X.

```bash
named-checkzone ims.mnc001.mcc001.3gppnetwork.org /etc/bind/ims.mnc001.mcc001.3gppnetwork.org
systemctl restart bind9
```

Résolveur de la machine :

```bash
mkdir -p /etc/systemd/resolved.conf.d
cat > /etc/systemd/resolved.conf.d/ims.conf <<EOF
[Resolve]
DNS=$IP
Domains=ims.mnc001.mcc001.3gppnetwork.org
EOF
systemctl restart systemd-resolved
```

**Contrôle** :
```bash
dig +short scscf.ims.mnc001.mcc001.3gppnetwork.org      # votre IP
dig +short SRV _sip._udp.ims.mnc001.mcc001.3gppnetwork.org   # 0 0 4060 icscf.ims...
ping -c1 pcscf
```

---

## Étape 3 — MariaDB

```bash
mysql -e "CREATE DATABASE pcscf; CREATE DATABASE scscf; CREATE DATABASE icscf;"
cd /usr/local/src/kamailio/utils/kamctl/mysql
for f in standard presence ims_usrloc_pcscf ims_dialog; do mysql pcscf < $f-create.sql; done
for f in standard presence ims_usrloc_scscf ims_dialog ims_charging; do mysql scscf < $f-create.sql; done
for f in standard ims_icscf; do mysql icscf < $f-create.sql; done
```

Déclarer le S-CSCF :

```bash
mysql icscf <<'EOF'
INSERT INTO nds_trusted_domains VALUES (1, 'ims.mnc001.mcc001.3gppnetwork.org');
INSERT INTO s_cscf VALUES (1, 'S-CSCF du TP', 'sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060');
INSERT INTO s_cscf_capabilities VALUES (1, 1, 0), (2, 1, 1);
EOF
```

Comptes d'accès :

```bash
mysql <<'EOF'
CREATE USER 'pcscf'@'localhost' IDENTIFIED BY 'heslo';
CREATE USER 'pcscf'@'127.0.0.1' IDENTIFIED BY 'heslo';
CREATE USER 'scscf'@'localhost' IDENTIFIED BY 'heslo';
CREATE USER 'scscf'@'127.0.0.1' IDENTIFIED BY 'heslo';
CREATE USER 'icscf'@'localhost' IDENTIFIED BY 'heslo';
GRANT DELETE, INSERT, SELECT, UPDATE ON pcscf.* TO 'pcscf'@'localhost', 'pcscf'@'127.0.0.1';
GRANT DELETE, INSERT, SELECT, UPDATE ON scscf.* TO 'scscf'@'localhost', 'scscf'@'127.0.0.1';
GRANT DELETE, INSERT, SELECT, UPDATE ON icscf.* TO 'icscf'@'localhost';
FLUSH PRIVILEGES;
EOF
```

**Contrôle** :
```bash
mysql -e "SHOW TABLES" icscf
mysql -u scscf -pheslo -h 127.0.0.1 -e "SELECT COUNT(*) FROM version" scscf
mysql -u icscf -pheslo -e "SELECT * FROM s_cscf" icscf
```

---

## Étape 4 — PyHSS

```bash
systemctl enable --now redis-server
cd /opt && git clone https://github.com/nickvsnetworking/pyhss && cd pyhss
python3 -m venv .venv && source .venv/bin/activate
pip3 install -r requirements.txt
```

Modifier `/opt/pyhss/config.yaml` (`nano config.yaml`, recherche avec Ctrl+W) — 4 lignes :

| Section | Clé | Nouvelle valeur |
|---|---|---|
| hss | bind_ip | `["VOTRE_IP"]` |
| hss | OriginHost | `"hss.ims.mnc001.mcc001.3gppnetwork.org"` |
| hss | OriginRealm | `"ims.mnc001.mcc001.3gppnetwork.org"` |
| api | bind_ip | `"0.0.0.0"` |

Démarrage : **trois terminaux root**, dans chacun :

```bash
cd /opt/pyhss && source .venv/bin/activate && cd services
python3 diameterService.py     # terminal 1
python3 hssService.py          # terminal 2
python3 apiService.py          # terminal 3
```

**Contrôle** (quatrième terminal) :
```bash
ss -ltnp | grep -E '3868|8080'
```

---

## Étape 5 — Configuration des trois CSCF

```bash
SRC=/usr/local/src/kamailio/misc/examples/ims
for x in pcscf icscf scscf; do
  cp -r $SRC/$x /etc/kamailio_$x
  cd /etc/kamailio_$x && for f in *.sample; do mv "$f" "${f%.sample}"; done
done
```

Mettre votre IP :

```bash
grep -rl '11\.22\.33\.44' /etc/kamailio_* | xargs -r sed -i "s/11\.22\.33\.44/$IP/g"
sed -i "s/10\.4\.128\.21/$IP/" /etc/kamailio_pcscf/pcscf.cfg
grep -rn '11\.22\.33\.44' /etc/kamailio_* | wc -l      # doit afficher 0
```

Désactiver Rx et IPsec sur le P-CSCF :

```bash
cd /etc/kamailio_pcscf
sed -i -E 's/^#!define (WITH_RX|WITH_RX_REG|WITH_RX_CALL|WITH_IPSEC)$/##!define \1/' pcscf.cfg
grep -nE '^##?!define WITH_(RX|IPSEC)' pcscf.cfg       # 4 lignes en ##!define
```

Vider la liste d'interconnexion du S-CSCF :

```bash
sed -i 's/^1 sip:/#1 sip:/' /etc/kamailio_scscf/dispatcher.list
```

Test de syntaxe :

```bash
kamailio -c -f /etc/kamailio_icscf/kamailio.cfg
kamailio -c -f /etc/kamailio_scscf/kamailio.cfg
kamailio -c -f /etc/kamailio_pcscf/kamailio.cfg
```
Chaque commande doit finir par `config file ok, exiting...`.

---

## Étape 6 — RTPEngine et démarrage

```bash
apt install -y rtpengine-daemon
nano /etc/rtpengine/rtpengine.conf
```
Dans la section `[rtpengine]` :
```
interface = VOTRE_IP
listen-ng = 127.0.0.1:2223
port-min = 30000
port-max = 40000
```
```bash
systemctl enable --now rtpengine-daemon
ss -lunp | grep 2223
```

Premier lancement au premier plan : **un terminal par instance**, dans l'ordre I → S → P.

```bash
kamailio -DD -E -u kamailio -g kamailio -f /etc/kamailio_icscf/kamailio.cfg -P /var/run/kamailio_icscf/kamailio_icscf.pid
kamailio -DD -E -u kamailio -g kamailio -f /etc/kamailio_scscf/kamailio.cfg -P /var/run/kamailio_scscf/kamailio_scscf.pid
kamailio -DD -E -u kamailio -g kamailio -f /etc/kamailio_pcscf/kamailio.cfg -P /var/run/kamailio_pcscf/kamailio_pcscf.pid
```

Vérifier les deux sessions Diameter :
```bash
ss -tnp | grep ':3868' | grep kamailio
```

Quand tout est correct, arrêtez les 3 instances (Ctrl+C) et passez en systemd :

```bash
cat > /etc/systemd/system/kamailio-ims@.service <<'EOF'
[Unit]
Description=Kamailio IMS %i
After=network-online.target mariadb.service named.service redis-server.service
Wants=network-online.target

[Service]
Type=simple
User=kamailio
Group=kamailio
RuntimeDirectory=kamailio_%i
ExecStart=/usr/local/sbin/kamailio -DD -E -f /etc/kamailio_%i/kamailio.cfg -P /run/kamailio_%i/kamailio_%i.pid
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
for x in icscf scscf pcscf; do systemctl enable --now kamailio-ims@$x; done
systemctl status 'kamailio-ims@*'
ss -lunp | grep kamailio
```

---

## Étape 7 — Abonnés et test

Alice (les 5 requêtes, une ligne chacune) :

```bash
A=http://$IP:8080
j() { curl -s -X PUT "$A/$1" -H 'Content-Type: application/json' -d "$2"; echo; }

j apn/ '{"apn":"internet","apn_ambr_dl":0,"apn_ambr_ul":0}'
j apn/ '{"apn":"ims","apn_ambr_dl":0,"apn_ambr_ul":0}'
j auc/ '{"imsi":"001010000010001","ki":"5BAD8598D1F631E3ED76F9333B8AA26F","opc":"BA5205DDC6FCA1DF6B83A1CC69859514","amf":"8000","sqn":1}'
j subscriber/ '{"imsi":"001010000010001","enabled":true,"auc_id":1,"default_apn":1,"apn_list":"1,2","msisdn":"10001","ue_ambr_dl":0,"ue_ambr_ul":0}'
j ims_subscriber/ '{"imsi":"001010000010001","msisdn":"10001","msisdn_list":"[10001]","ifc_path":"default_ifc.xml","scscf":"sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060","scscf_realm":"ims.mnc001.mcc001.3gppnetwork.org","scscf_peer":"scscf.ims.mnc001.mcc001.3gppnetwork.org"}'
```

Bob : refaites les **trois dernières** requêtes avec l'IMSI `001010000010002`, le MSISDN `10002` et `"auc_id":2`.
Pour `ki` et `opc` de Bob, reprenez les mêmes valeurs de test que ci-dessus, sauf instruction contraire de votre enseignant.

Scénario SIPp :

```bash
cat > ~/reg401.xml <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<scenario name="REGISTER jusqu'au 401">
  <send><![CDATA[
REGISTER sip:ims.mnc001.mcc001.3gppnetwork.org SIP/2.0
Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
Max-Forwards: 70
From: <sip:001010000010001@ims.mnc001.mcc001.3gppnetwork.org>;tag=[call_number]
To: <sip:001010000010001@ims.mnc001.mcc001.3gppnetwork.org>
Call-ID: [call_id]
CSeq: 1 REGISTER
Contact: <sip:001010000010001@[local_ip]:[local_port]>
Authorization: Digest username="001010000010001@ims.mnc001.mcc001.3gppnetwork.org",realm="ims.mnc001.mcc001.3gppnetwork.org",nonce="",uri="sip:ims.mnc001.mcc001.3gppnetwork.org",response=""
Expires: 600
Content-Length: 0

]]></send>
  <recv response="100" optional="true"/>
  <recv response="401"/>
</scenario>
EOF
```

Terminal 1 (capture) :
```bash
tshark -i any -w ~/reg.pcap -f "port 5060 or port 4060 or port 6060 or port 3868"
```

Terminal 2 (test) :
```bash
cd ~ && sipp -sf reg401.xml $IP:5060 -i $IP -p 5090 -m 1 -trace_msg
```

Puis Ctrl+C dans le terminal 1 et lecture de la capture :
```bash
tshark -r ~/reg.pcap -d tcp.port==3868,diameter -Y "sip || diameter"
grep -h "WWW-Authenticate" ~/reg401_*_messages.log
```
Attendu : `401 Unauthorized` avec `algorithm=AKAv1-MD5`, et Diameter 300 puis 303.

---

## Dépannage rapide

| Symptôme | Où regarder |
|---|---|
| `478 Unresolvable destination` | `dig` sur le nom en cause (étape 2) |
| Aucune session sur 3868 | `bind_ip` de PyHSS (étape 4) |
| `Access denied` MySQL | comptes `localhost` ET `127.0.0.1` (étape 3) |
| `bind: address already in use` | `grep -rn 11.22.33.44 /etc/kamailio_*` ; `ss -lntup` |
| `403`/`404` au lieu de `401` | abonné non créé ou IMPI incorrect dans PyHSS |
| Voir les logs | `journalctl -u kamailio-ims@scscf -f` ; `sngrep` |
