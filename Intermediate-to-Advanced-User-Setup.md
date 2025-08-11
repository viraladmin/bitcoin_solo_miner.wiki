A step by step guide to installing bitcoin solo miner with moderate computer experience.

# Intermediate Users

## Setting up WLS (Windows 10/11 Users Only):

Start by opening a windows PowerShell as administrator

To do this simply type "powershell" in a search
Right click and select "run as administrator"

Inside PowerShell type:

```
wsl --install
```

During the process your computer will likely require you to reboot. 

Upon restarting it will open automatically and you will see a message similar to the following. 

```
Installing, this may take a few minutes...
Please create a default UNIX user account.
Enter new UNIX username: 
```

After typing in a username you will see something similar to:

```
Enter new UNIX password:
Retype new UNIX password:
```

This is where you type the user password.

This password is important for using any root based commands (called sudo commands) later in the setup.

At this point you will be auto logged into your new linux virtual machine.

In the future you will need to open a PowerShell as a user and type:

```
wsl
```

You should see a message similar to the following upon  logging in:

```
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

Welcome to Ubuntu 24.04.2 LTS (GNU/Linux 5.15.167.4-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Aug  9 13:31:37 MDT 2025

  System load:  0.0                 Processes:             56
  Usage of /:   8.2% of 1006.85GB   Users logged in:       2
  Memory usage: 33%                 IPv4 address for eth0: 172.25.131.166
  Swap usage:   1%

 * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
   just raised the bar for easy, resilient and secure K8s cluster deployment.

   https://ubuntu.com/engage/secure-kubernetes-at-the-edge

This message is shown once a day. To disable it please create the
/home/your_username/.hushlogin file.
your_username@your_username:/mnt/c/Users/your_windows_user$
```

Then type:

```
cd ~
```

This is your linux users "home directory" where you will setup and install everything else.

From here type: 

```
sudo apt update && sudo apt upgrade
```

You will have to type the password you created in the above steps after issuing this command. 

This will ensure you have an up to date Linux system.

---

## Setting up a Bitcoin Node (Linux and WSL users)

Type each of the following four commands.

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt install -y bitcoind
```

This installs bitcoind as well as the bitcoin-cli tools.

Next type 

```bash
mkdir ~/.bitcoin/
nano ~/.bitcoin/bitcoin.conf
```

In the screen that opens paste the following information:

```text
dbcache=32768        # Use 32 GB RAM as cache
maxmempool=1000      # Allow 1 GB mempool (optional but safe)
par=8                # Use 8 threads for block validation
disablewallet=1      # Skip wallet if not needed
txindex=0            # Don't index all txs unless you're a block explorer
prune=550            # Full prune mode

server=1
rpcuser=admin
rpcpassword=password
```

You need to change the dbcache to be roughly 50% of what your system memory is.
You need to change the admin to a rpccuser of your own selection.
You need to change the rpcpassword to a password only you know.

Press `CTRL+O` to save   
Press `CTRL+X` to exit

After you are back to the command line prompt type:

```
bitcoind -daemon -conf=~/.bitcoin/bitcoin.conf
```

Be sure not to miss that the conf starts with a ~/ not a /

---

## Setting up Bitcoin Balance ETL (Linux and WSL users)

From a command prompt type the following:

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
sudo service postgresql start
```

Follow any onscreen instructions during this process if there are any.

Next type:

```bash 
sudo -u postgres psql
```

You should now be inside postgres terminal.

Type each of the following commands one by one:

```sql
CREATE USER myuser WITH PASSWORD 'mypassword';
ALTER USER myuser CREATEDB CREATEROLE;
CREATE DATABASE myuser OWNER myuser;
\q
```

change "myuser" and "mypassword" to your own linux username with a custom password just for postgres in all above commands.

From the command line type exit and you should be back in your user account.

Next type 

```bash
psql
```

To log into postgres as your user. Then type:

```sql 
CREATE DATABASE btc_wallets;
\q
```

From your command promt type 

```bash
cd ~
mkdir bitcoin_balance_etl
cd bitcoin_balance_etl
wget https://github.com/viraladmin/bitcoin_balance_etl/releases/download/v0.1.2/linux_bitcoin_balance_etl.zip
unzip linux_bitcoin_balance_etl.zip
```

If the unzip command does not work you may need to install unzip using the following command:

```bash
sudo apt update
sudo apt install -y unzip
```

Next type:

```bash
nano .env
```

You should see the following file:

```text
# Your postgres database username,
# passwords, port and database in
# URL format:
DATABASE_URL="postgres://user:password@localhost:5432/wallet_balances"

# Your bitcoin start command
BITCOIN_START_CMD="bitcoind -daemon -conf=/path/to/bitcoin.conf"

# Path to bitcoin node
BITCOIN_PATH="/home/user/.bitcoin"

# How often in hours to update the
# database (24 recommended)
LOOPTIME="24"
```

Channe the DATABASE_URL the username and password you created during the postgres setup.  
Change the `wallet_balances` to `btc_wallets`
Change BITCOIN_PATH to your linux account username

Then press CTRL+O to save  
and CTRL+X to exit

After this has ben completed type the following series of commands:

```bash
sudo mkdir /etc/bitcoin_balance_etl
sudo mv ./.env /etc/bitcoin_balance_etl
sudo mv ./bitcoin_balance_etl /usr/local/bin/
sudo mv ./balance_api /usr/local/bin/
```

The last step in the setting up the Bitcoin Balance ETL is setting it up as a service. Type:

```bash
sudo nano /etc/systemd/system/bitcoin_balance_etl.service
```

Paste the following:

```text
[Unit]
Description=Bitcoin Balance ETL Service
After=network.target

[Service]
ExecStart=/usr/local/bin/bitcoin_balance_etl --unsafe
Restart=always
RestartSec=3
User=YourUserName
WorkingDirectory=/etc/bitcoin_balance_etl
StandardOutput=append:/var/log/bitcoin_balance_etl.log
StandardError=append:/var/log/bitcoin_balance_etl.err.log

[Install]
WantedBy=multi-user.target
```

Change the YourUserName to your linux account user.

Press `CTRL+O` to save  
and `CTRL+X` to exit

Then type:

```bash
sudo systemctl daemon-reload
sudo systemctl enable bitcoin_balance_etl
sudo systemctl start bitcoin_balance_etl
sudo systemctl status bitcoin_balance_etl
```

Your Bitcoin Balance ETL should now be fully operational. 

---

## Setting up Bitcoin Mass Address Generator (Linux and WSL users)

From a command prompt type the following:

```bash
cd ~
mkdir bitcoin_mass_address_generator
cd bitcoin_mass_address_generator
wget https://github.com/viraladmin/bitcoin_mass_address_generator/releases/download/v0.1.5/linux_bitcoin_mass_address_generator.zip
unzip linux_bitcoin_mass_address_generator.zip
```

Next you need to issue the following sudo commands

```bash
sudo mkdir /etc/bitcoin_mass_address_generator
sudo mkdir /bitcoin_mass_address_generator/bip39
sudo mv ./wordlist.txt /bitcoin_mass_address_generator/bip39
sudo mv ./bitcoin_mass_address_generator /usr/local/bin
```

Now you are going  to need a postgres database. If you have been following the guide exactly, the command below should work. If not you may have to login as your postgres user account before completing the steps. 

```sql
psql
CREATE db wallet_addresses;
CREATE TABLE keys (id BIGINT, words SMALLINT[] NOT NULL);
CREATE TABLE addresses (id BIGINT, seed_id BIGINT NOT NULL, address TEXT NOT NULL);
\q
```

Next type:

```bash
nano .env
```

You should see the following file:

```text
# PostgreSQL connection string
DATABASE_URL="postgres://user:pass@localhost:5432/wallet_addresses"

# PostgreSQL connection string for Bitcoin Balance ETL
# Leave empty if not installed.
# DATABASE_URL2="postgres://user:pass@localhost:5432/btc_wallets"
DATABASE_URL2=""

# Path for to bip39 wordlist
WORDLIST="/etc/bitcoin_mass_address_generator/bip39/wordlist.txt"

# Address types to generate (comma-separated)
# Valid: legacy, segwit, segwit_native, taproot
TYPES="legacy, segwit, segwit_native, taproot"

# Total number of threads to run (parallel tasks)
THREADS=20

# Number of seeds to generate
SEEDS=1000000

# Number of addresses per seed
ADDRESSES=4000000

# How often to flush to DB (e.g. 2 = write every 2 seeds)
WRITES=2
```

First add a # in front on the `DATABASE_URL2=""` and remove # from the line about. 

Then change the user and apss in both `DATABASE_URL` and `DATABASE_URL2` to match your own username and password that you have setup for your postgres as defined in earlier steps.

Next change `TYPES` to only contain `segwit_native`

Then change `seeds` to 1

Finally change `ADDRESSES` to 2000

then press `CTRL+O` to save  
and `CTRL+X` to exit

As a last step type this final sudo command

```text
sudo mv ./.env /etc/bitcoin_mass_address_generator
```

Now Bitcoin Mass Wallet Generator should now be fully operational.  

The next step is to generate your wallet addresses. To do this type the following command:

```bash
./bitcoin_mass_address_generator generate
./bitcoin_mass_address_generator write_file addresses addresses.txt 2000
```

Windows users should type the following command changing `Your_Windows_User` to your actual windows user account name.

```Windows
mv addresses.txt /mnt/c/Users/Your_Windows_User/Downloads/
```

You should now be set and ready for the final stage of the install.

__Windows users should not use WSL for this part of the install. Linux users can skip past this section to the Linux instructions.__

---

## Install Bitcoin Solo Miner (Windows Users)

Download https://github.com/viraladmin/bitcoin_solo_miner/releases/download/v0.1.2/windows_64_bitcoin_solo_miner.zip to your Downloads folder.

Open your downloads folder and create a new folder called "Solo Miner".

Copy the `windows_64_bitcoin_solo_miner.zip` and the `addresses.txt` file into the `Solo Miner` folder.

Extract the zip file to the `Solo Miner` folder.

Right click the .env file and chose `open` and select `notepad` to open the file.

You should see a file that looks like the following:

```text
RPC_URL="http://127.0.0.1:8332"
RPC_USER="admin"
RPC_PASS="pass"
PAYOUT_ADDRESSES="addresses.txt"
STRINGS_FILE="strings.txt"
NUM_TASKS=20
```

Change the `RPC_USER` to the user you set in your bitcoin configuration file during the Bitcoin Node setup.  

Change the `RPC_PASS` to the password you set in your bitcoin configuration file during the Bitcoin Node setup.

Save the file and exit nodepad.

Now you should be able to run the `bitcoin_solo_miner.exe` file. 

A terminal will open that you should keep open while mining. 

You can increase or decrease `NUM_TASKS` based on CPU usage for your own personal preferences.

/// unfinished more coming soon