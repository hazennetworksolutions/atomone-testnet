<div align="center">

# ⚛️ AtomOne Testnet Full Node & Validator Setup Guide

**A complete guide to running an AtomOne testnet full node and registering as a validator**  
*System preparation, binary installation, Cosmovisor setup, snapshot sync, and validator creation — step by step.*

[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04+-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![AtomOne](https://img.shields.io/badge/AtomOne-Testnet-6B7CFF?style=flat-square)](https://atom.one)
[![Version](https://img.shields.io/badge/Node%20Version-v4.2.0--rc.2-brightgreen?style=flat-square)](https://github.com/atomone-hub/atomone/releases/tag/v4.2.0-rc.2)
[![Chain ID](https://img.shields.io/badge/Chain%20ID-atomone--testnet--1-blue?style=flat-square)](https://docs.atom.one)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

[hazennetworksolutions.com](https://hazennetworksolutions.com)

</div>

---

> **Author:** HazenNetworkSolutions  
> **Network:** AtomOne Testnet (Chain ID: atomone-testnet-1)  
> **Version:** v4.2.0-rc.2  
> **Last Updated:** November 2026

---

## Table of Contents

- [Hardware Requirements](#hardware-requirements)
- [Network Endpoints](#network-endpoints)
- [Step 1 — System Verification](#step-1--system-verification)
- [Step 2 — System Update and Dependencies](#step-2--system-update-and-dependencies)
- [Step 3 — Install Go](#step-3--install-go)
- [Step 4 — Download and Build Binary](#step-4--download-and-build-binary)
- [Step 5 — Install Cosmovisor](#step-5--install-cosmovisor)
- [Step 6 — Create Systemd Service](#step-6--create-systemd-service)
- [Step 7 — Initialize the Node](#step-7--initialize-the-node)
- [Step 8 — Download Genesis and Addrbook](#step-8--download-genesis-and-addrbook)
- [Step 9 — Configure Ports, Gas Prices and Pruning](#step-9--configure-ports-gas-prices-and-pruning)
- [Step 10 — Configure Seeds and Peers](#step-10--configure-seeds-and-peers)
- [Step 11 — Sync the Node](#step-11--sync-the-node)
- [Step 12 — Start the Node](#step-12--start-the-node)
- [Step 13 — Create a Wallet](#step-13--create-a-wallet)
- [Step 14 — Register as a Validator](#step-14--register-as-a-validator)
- [Monitoring the Node](#monitoring-the-node)
- [Useful Commands](#useful-commands)
- [Staying Updated](#staying-updated)

---

## Hardware Requirements

| Component | Minimum | Recommended |
|---|---|---|
| Operating System | Ubuntu 22.04+ | Ubuntu 24.04 |
| CPU | 4 cores | 8 cores |
| RAM | 16 GB | 32 GB |
| Disk | 500 GB NVMe SSD | 2 TB NVMe SSD |
| Network | 100 Mbps | 1 Gbps |

> ⚠️ Disk usage grows over time. Plan for long-term storage growth if running an archival node.

---

## Network Endpoints

Public endpoints operated by HazenNetworkSolutions:

| Type | Endpoint |
|---|---|
| RPC | `https://atomone-testnet-rpc.hazennetworksolutions.com` |
| REST API | `https://atomone-testnet-api.hazennetworksolutions.com` |
| gRPC | `atomone-testnet-grpc.hazennetworksolutions.com:443` |
| Seed | `9925b6c9cbd612af6b52685e9299996714a1473e@atomone-testnet-seed.hazennetworksolutions.com:44666` |
| Peer | `1c4242d91a999194a41ee86cc31a0d2fd2847018@atomone-testnet-peer.hazennetworksolutions.com:44656` |
| Explorer | https://explorer.hazennetworksolutions.com/atomone-testnet/ |
| GitHub | https://github.com/atomone-hub/atomone |

---

## Step 1 — System Verification

After SSH-ing into your server, verify the system meets requirements:

```bash
lsb_release -a          # Should be Ubuntu 22.04 or higher
uname -r                # Kernel version
lscpu | grep -E "Model name|CPU\(s\)|Thread|Socket|Core"
free -h                 # Minimum 16 GB RAM
df -h                   # Minimum 500 GB free disk
```

---

## Step 2 — System Update and Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git wget htop tmux build-essential jq make lz4 gcc unzip
```

---

## Step 3 — Install Go

AtomOne v4.2.0-rc.2 requires **Go 1.26.4**. `make build` compares the installed Go version with `go.mod` and stops if they are not exactly the same:

```bash
cd $HOME
VER="1.26.4"
wget "https://golang.org/dl/go$VER.linux-amd64.tar.gz"
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf "go$VER.linux-amd64.tar.gz"
rm "go$VER.linux-amd64.tar.gz"

echo "export PATH=\$PATH:/usr/local/go/bin:\$HOME/go/bin" >> $HOME/.bash_profile
source $HOME/.bash_profile
[ ! -d ~/go/bin ] && mkdir -p ~/go/bin
```

Verify the installation:

```bash
go version
```

Expected output: `go version go1.26.4 linux/amd64`

---

## Step 4 — Download and Build Binary

```bash
cd $HOME
rm -rf atomone
git clone https://github.com/atomone-hub/atomone
cd atomone
git checkout v4.2.0-rc.2
make build

mkdir -p $HOME/.atomone/cosmovisor/upgrades/v4.2/bin
mv build/atomoned $HOME/.atomone/cosmovisor/upgrades/v4.2/bin/
rm -rf build

ln -sfn $HOME/.atomone/cosmovisor/upgrades/v4.2 $HOME/.atomone/cosmovisor/current
sudo ln -sfn $HOME/.atomone/cosmovisor/current/bin/atomoned /usr/local/bin/atomoned
```

> The binary goes into `cosmovisor/upgrades/v4.2` (the name of the latest on-chain upgrade) instead of `genesis`, because the node starts from a recent snapshot (Step 11) and Cosmovisor must already be on that upgrade.

Verify:

```bash
atomoned version
```

Expected output: `v4.2.0-rc.2`

> **Alternatively**, download the pre-built binary and verify its checksum:
> ```bash
> cd $HOME
> wget https://github.com/atomone-hub/atomone/releases/download/v4.2.0-rc.2/atomoned-v4.2.0-rc.2-linux-amd64
> wget https://github.com/atomone-hub/atomone/releases/download/v4.2.0-rc.2/SHA256SUMS-v4.2.0-rc.2.txt
> sha256sum --ignore-missing -c SHA256SUMS-v4.2.0-rc.2.txt   # must print: OK
> chmod +x atomoned-v4.2.0-rc.2-linux-amd64
> mkdir -p $HOME/.atomone/cosmovisor/upgrades/v4.2/bin
> mv atomoned-v4.2.0-rc.2-linux-amd64 $HOME/.atomone/cosmovisor/upgrades/v4.2/bin/atomoned
> rm SHA256SUMS-v4.2.0-rc.2.txt
> ln -sfn $HOME/.atomone/cosmovisor/upgrades/v4.2 $HOME/.atomone/cosmovisor/current
> sudo ln -sfn $HOME/.atomone/cosmovisor/current/bin/atomoned /usr/local/bin/atomoned
> ```

---

## Step 5 — Install Cosmovisor

Cosmovisor handles automatic binary upgrades:

```bash
go install cosmossdk.io/tools/cosmovisor/cmd/cosmovisor@v1.6.0
```

Verify:

```bash
cosmovisor version
```

---

## Step 6 — Create Systemd Service

Set your moniker and port prefix before creating the service:

```bash
MONIKER="YOUR_MONIKER"
PORT="26"   # Default is 26. Change to avoid conflicts (e.g. 27, 28...)
```

Create the service file:

```bash
sudo tee /etc/systemd/system/atomoned.service > /dev/null << EOF
[Unit]
Description=AtomOne Node Service
After=network-online.target

[Service]
User=$USER
ExecStart=$(which cosmovisor) run start --home $HOME/.atomone
Restart=on-failure
RestartSec=10
LimitNOFILE=65535
Environment="DAEMON_HOME=$HOME/.atomone"
Environment="DAEMON_NAME=atomoned"
Environment="UNSAFE_SKIP_BACKUP=true"
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:$HOME/.atomone/cosmovisor/current/bin"

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable atomoned
```

---

## Step 7 — Initialize the Node

```bash
atomoned config set client chain-id atomone-testnet-1
atomoned config set client keyring-backend os
atomoned config set client node tcp://localhost:${PORT}657

atomoned init $MONIKER --chain-id atomone-testnet-1
```

Set environment variables permanently:

```bash
echo "export MONIKER=$MONIKER" >> $HOME/.bash_profile
echo "export ATOMONE_CHAIN_ID=\"atomone-testnet-1\"" >> $HOME/.bash_profile
echo "export ATOMONE_PORT=$PORT" >> $HOME/.bash_profile
source $HOME/.bash_profile
```

---

## Step 8 — Download Genesis and Addrbook

```bash
wget -O $HOME/.atomone/config/genesis.json \
  https://atomone.fra1.digitaloceanspaces.com/atomone-testnet-1/genesis.json

wget -O $HOME/.atomone/config/addrbook.json \
  https://server-1.itrocket.net/testnet/atomone/addrbook.json
```

> The address book is refreshed regularly by [ITRocket](https://itrocket.net).

Verify genesis checksum:

```bash
sha256sum $HOME/.atomone/config/genesis.json
```

---

## Step 9 — Configure Ports, Gas Prices and Pruning

### Custom Ports

If you changed the default port prefix, apply it here:

```bash
sed -i.bak -e "s%:1317%:${ATOMONE_PORT}317%g;
s%:8080%:${ATOMONE_PORT}080%g;
s%:9090%:${ATOMONE_PORT}090%g;
s%:9091%:${ATOMONE_PORT}091%g" $HOME/.atomone/config/app.toml

sed -i.bak -e "s%:26658%:${ATOMONE_PORT}658%g;
s%:26657%:${ATOMONE_PORT}657%g;
s%:6060%:${ATOMONE_PORT}060%g;
s%:26656%:${ATOMONE_PORT}656%g;
s%^external_address = \"\"%external_address = \"$(wget -qO- eth0.me):${ATOMONE_PORT}656\"%;
s%:26660%:${ATOMONE_PORT}660%g" $HOME/.atomone/config/config.toml
```

### Gas Prices

```bash
sed -i 's|minimum-gas-prices =.*|minimum-gas-prices = "0.01uatone,0.01uphoton"|g' \
  $HOME/.atomone/config/app.toml
```

> Transaction fees on AtomOne are paid in **PHOTON** (`uphoton`). ATONE (`uatone`) is accepted as a fee only for `MsgMintPhoton`. The chain's `x/dynamicfee` module is enabled and sets the required gas price on-chain (minimum base price `0.01uphoton`), so this local value is only a fallback.

### Pruning

```bash
sed -i -e "s/^pruning *=.*/pruning = \"custom\"/" $HOME/.atomone/config/app.toml
sed -i -e "s/^pruning-keep-recent *=.*/pruning-keep-recent = \"100\"/" $HOME/.atomone/config/app.toml
sed -i -e "s/^pruning-interval *=.*/pruning-interval = \"19\"/" $HOME/.atomone/config/app.toml
```

### Enable Prometheus (optional)

```bash
sed -i -e "s/prometheus = false/prometheus = true/" $HOME/.atomone/config/config.toml
```

### Disable Indexer (saves disk space)

```bash
sed -i -e "s/^indexer *=.*/indexer = \"null\"/" $HOME/.atomone/config/config.toml
```

---

## Step 10 — Configure Seeds and Peers

```bash
SEEDS="9925b6c9cbd612af6b52685e9299996714a1473e@atomone-testnet-seed.hazennetworksolutions.com:44666,6f6a3a908634b79b6fe7c4988efec2553f188234@atomone.test.seed.nodeshub.online:29956"
PEERS="1c4242d91a999194a41ee86cc31a0d2fd2847018@atomone-testnet-peer.hazennetworksolutions.com:44656,bddf062a8328bcc50e37f83448e770e2e385c72f@atomone-testnet-peer.itrocket.net:62656,9c2e0452539d913214048111afd4872ea2edd32f@65.108.206.118:61356,dd27a23e0adc98d6dc53802d95ce581b06723845@185.252.233.217:26656"

sed -i -e "/^\[p2p\]/,/^\[/{s/^[[:space:]]*seeds *=.*/seeds = \"$SEEDS\"/}" \
       -e "/^\[p2p\]/,/^\[/{s/^[[:space:]]*persistent_peers *=.*/persistent_peers = \"$PEERS\"/}" \
       $HOME/.atomone/config/config.toml
```

> The first seed and the first peer are run by HazenNetworkSolutions. The others are taken from the [Cosmos Chain Registry](https://github.com/cosmos/chain-registry) and [atomone-hub/networks](https://github.com/atomone-hub/networks/tree/master/atomone-testnet-1).

---

## Step 11 — Sync the Node

AtomOne has gone through several chain upgrades, so syncing from genesis means running every historical binary in turn (see [atomone-hub/networks](https://github.com/atomone-hub/networks/tree/master/atomone-testnet-1)). The fastest way to join is a recent pruned snapshot (~0.7 GB, provided by [ITRocket](https://itrocket.net) and refreshed every few hours):

```bash
cp $HOME/.atomone/data/priv_validator_state.json $HOME/.atomone/priv_validator_state.json.backup
rm -rf $HOME/.atomone/data

SNAP_NAME=$(curl -s https://server-1.itrocket.net/testnet/atomone/.current_state.json | jq -r .snapshot_name)
echo "Snapshot: $SNAP_NAME"
curl -L https://server-1.itrocket.net/testnet/atomone/$SNAP_NAME | lz4 -dc - | tar -xf - -C $HOME/.atomone

mv $HOME/.atomone/priv_validator_state.json.backup $HOME/.atomone/data/priv_validator_state.json
```

> ⚠️ On an existing validator, stop the service first (`sudo systemctl stop atomoned`) and always keep your own `priv_validator_state.json` as shown above.

---

## Step 12 — Start the Node

```bash
sudo systemctl start atomoned
sudo journalctl -u atomoned -f --no-pager -o cat
```

Verify the service is running:

```bash
sudo systemctl status atomoned --no-pager
```

The service should show `active (running)`.

Check sync status:

```bash
atomoned status 2>&1 | jq .sync_info
```

Wait until `catching_up` is `false` before proceeding to validator registration.

---

## Step 13 — Create a Wallet

```bash
atomoned keys add wallet
```

> ⚠️ **CRITICAL:** Save your mnemonic phrase in a secure location. Without it, you cannot recover your wallet.

To recover an existing wallet:

```bash
atomoned keys add wallet --recover
```

Check your balance (after receiving testnet tokens):

```bash
atomoned query bank balances $(atomoned keys show wallet -a)
```

### Mint PHOTON for transaction fees

Every transaction except `MsgMintPhoton` pays its fee in PHOTON. If the wallet only holds ATONE, mint a small amount of PHOTON first. ⚠️ **Minting burns the ATONE permanently.** Check the current rate before minting:

```bash
atomoned query photon conversion-rate

atomoned tx photon mint wallet 1000000uatone \
  --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.01uatone -y
```

---

## Step 14 — Register as a Validator

> The node must be **fully synced**, and the wallet needs **ATONE** (self-delegation) and **PHOTON** (fees) before creating a validator.

### Get your pubkey:

```bash
atomoned comet show-validator
```

### Create validator JSON:

```bash
cat > $HOME/validator.json << EOF
{
  "pubkey": $(atomoned comet show-validator),
  "amount": "1000000uatone",
  "moniker": "YOUR_MONIKER",
  "identity": "",
  "website": "",
  "security": "",
  "details": "",
  "commission-rate": "0.05",
  "commission-max-rate": "0.20",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1"
}
EOF
```

> AtomOne enforces a chain-wide commission of exactly **5%** (`min_commission_rate` = `max_commission_rate` = `0.05`), so keep `commission-rate` at `0.05`.

### Submit the transaction:

```bash
atomoned tx staking create-validator $HOME/validator.json \
  --from wallet \
  --chain-id atomone-testnet-1 \
  --gas auto \
  --gas-adjustment 1.5 \
  --gas-prices 0.02uphoton \
  -y
```

> `0.02uphoton` is twice the current on-chain base gas price. If the network is busy, check the required price with `atomoned query dynamicfee gas-price uphoton` and raise `--gas-prices` accordingly.

### Verify your validator:

```bash
atomoned query staking validator $(atomoned keys show wallet --bech val -a)
```

---

## Monitoring the Node

### Watch live block commits:

```bash
sudo journalctl -u atomoned -f --no-pager | grep "committed state"
```

Expected output:

```
INF committed state app_hash=... height=XXXXXX
```

### Full logs:

```bash
sudo journalctl -u atomoned -f --no-pager
```

### Sync status:

```bash
atomoned status 2>&1 | jq .sync_info
```

### Service management:

```bash
# Restart service
sudo systemctl restart atomoned

# Stop service
sudo systemctl stop atomoned

# Check status
sudo systemctl status atomoned
```

---

## Useful Commands

### Wallet

```bash
# List wallets
atomoned keys list

# Show wallet address
atomoned keys show wallet -a

# Check balance
atomoned query bank balances $(atomoned keys show wallet -a)

# Current on-chain gas price for fees
atomoned query dynamicfee gas-price uphoton
```

### Staking

```bash
# Delegate tokens
atomoned tx staking delegate $(atomoned keys show wallet --bech val -a) 1000000uatone \
  --from wallet --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Redelegate tokens
atomoned tx staking redelegate $(atomoned keys show wallet --bech val -a) <NEW_VALOPER> 1000000uatone \
  --from wallet --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Undelegate tokens
atomoned tx staking unbond $(atomoned keys show wallet --bech val -a) 1000000uatone \
  --from wallet --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y
```

### Rewards

```bash
# Withdraw all rewards
atomoned tx distribution withdraw-all-rewards \
  --from wallet --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Withdraw commission
atomoned tx distribution withdraw-rewards $(atomoned keys show wallet --bech val -a) --commission \
  --from wallet --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y
```

### Governance

```bash
# List proposals
atomoned query gov proposals

# Vote on a proposal (options: yes, no, abstain)
atomoned tx gov vote 1 yes \
  --from wallet --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y
```

### Validator Operations

```bash
# Edit validator
atomoned tx staking edit-validator \
  --new-moniker "NEW_MONIKER" \
  --identity "" \
  --from wallet --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Unjail validator
atomoned tx slashing unjail \
  --from wallet --chain-id atomone-testnet-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Check validator signing info
atomoned query slashing signing-info $(atomoned comet show-validator)
```

---

## Staying Updated

Follow these channels to stay informed about upgrades and announcements:

- Discord: [AtomOne Discord](https://discord.com/invite/atomone)
- GitHub Releases: [atomone-hub/atomone Releases](https://github.com/atomone-hub/atomone/releases)
- Official Docs: [docs.atom.one](https://docs.atom.one/guides/node-guide/)
- Network info and upgrade history: [atomone-hub/networks](https://github.com/atomone-hub/networks/tree/master/atomone-testnet-1)

### Latest Upgrade: v4.2 (v4.2.0-rc.2)

Proposal #18 scheduled the `v4.2` upgrade at block **9,732,700** (executed on 4 November 2026). Nodes that synced from an older height need the v4.2.0-rc.2 binary in the `v4.2` Cosmovisor folder; Cosmovisor switches to it at that height. Go 1.26.4 is required (Step 3).

```bash
cd $HOME
rm -rf atomone
git clone https://github.com/atomone-hub/atomone
cd atomone
git checkout v4.2.0-rc.2
make build

mkdir -p $HOME/.atomone/cosmovisor/upgrades/v4.2/bin
mv build/atomoned $HOME/.atomone/cosmovisor/upgrades/v4.2/bin/
rm -rf build

$HOME/.atomone/cosmovisor/upgrades/v4.2/bin/atomoned version   # v4.2.0-rc.2
```

If your node already stopped at block 9,732,700 with `UPGRADE "v4.2" NEEDED`, run the commands above and then `sudo systemctl restart atomoned`.

### Future Upgrades with Cosmovisor

Take the upgrade name from the on-chain plan and the release tag from the proposal, then prepare the binary before the upgrade height:

```bash
atomoned query upgrade plan

PLAN_NAME="<plan name>"     # e.g. the "name" field of the plan above
RELEASE="<release tag>"     # e.g. the tag announced in the proposal

cd $HOME/atomone
git fetch --tags
git checkout $RELEASE
make build

mkdir -p $HOME/.atomone/cosmovisor/upgrades/$PLAN_NAME/bin
mv build/atomoned $HOME/.atomone/cosmovisor/upgrades/$PLAN_NAME/bin/
$HOME/.atomone/cosmovisor/upgrades/$PLAN_NAME/bin/atomoned version
```

Cosmovisor will automatically switch to the new binary at the upgrade block height.

---

*Guide maintained by [HazenNetworkSolutions](https://hazennetworksolutions.com)*
