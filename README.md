# wireguard

Wireguard docker compose ready to go

## REQUIREMENTS:

you need docker installed on your machine

## SETUP:

rename .env.example -> .env

```bash
mv .env.example .env
```

write your global ip and port (or use default 51820 as port)

```bash
nano .env
```

open port 51820 (or which you prefered at .env file) for `UDP` from your modem interface. (NAT)

start wireguard

```bash
docker compose up
```

## NOTES:

if you are using ufw (uncomplicated firewall) don't disable iptables for docker. it is very important. otherwise wireguard won't work.

❌ DON'T DISABLE IPTABLES! wireguard need it!

```bash
sudo nano /etc/docker/daemon.json
```

```json
{
  "iptables": false
}
```

if yo want ufw not to clash with docker do this instead:

✅ DO THIS

```bash
sudo nano /etc/ufw/after.rules
```

add this to very end after *filter's `COMMIT` line. (yes, there will be multiple commits)

```
# --- Docker & WireGuard ---
*nat
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -s 10.13.13.0/24 -o eth0 -j MASQUERADE
COMMIT
```
