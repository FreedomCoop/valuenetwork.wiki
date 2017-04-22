# Workflows in case of faircoin wallet issues

- Check the logs:
```
sudo /etc/init.d/daemon_service status
electrum-fair daemon status
vim ~/.electrum-fair/daemon.log #daemon wallet log
vim [installation dir]/valuenetwork/faircoins.log #ocp faircoin log
vim [installation dir]/valuenetwork/faircoin_nrp/daemon/daemon.log #daemon_service log
```
- In case you need to check number of addresses in the wallet:
```
electrum-fair listaddresses | wc -l
```
- In case you need to check if db addresses are in the wallet and which deterministic order they have:
```
electrum-fair listaddresses > wallet_addresses.txt
echo "select digital_currency_address from valueaccounting_economicresource;" | psql ocpdb > db_addresses.txt
```
and compare both lists. Possible howto:
```
vim wallet_addresses.txt
```
Add to the top:
```
# -*- coding: utf-8 -*-
import sys

sys.stderr.write("Checking addresses\n")
wallet_addresses =
```
Add to the bottom:
```
total_addresses = 0
total_not_in_db_addresses = 0
height_addresses = []

for line in open('db_addresses.txt'):
    total_addresses += 1 
    line = str(line).strip()
    if line not in wallet_addresses:
        sys.stderr.write(line + "\n")
        total_not_in_db_addresses += 1
    else:
        height_addresses.append(wallet_addresses.index(line))  

sys.stderr.write("\n-------------\nTotal addresses: " + str(total_addresses) + "\nNOT in wallet: " + str(total_not_in_db_addresses) + "\n-------------\n" + str(height_addresses) + "\n\n")
```
Rename file from .txt to .py, and run the script: `python wallet_addresses.py`
This will give db addresses not in wallet, and the deterministic order in wallet of the db addresses.

- In case you need to rebuild the wallet:
0. Put a candle to your favorite sysadmin god ;-)
1. Stop the service
2. Rename the wallet for backup (it's in ~/electrum-fair/wallets/)
3. Start the service (this creates an empty wallet)
4. There's a script called `gen_address.sh` which generates 500 addresses Change the number to your needs.

- If you need to know the addresses in the db:
```
$ echo "select digital_currency_address from valueaccounting_economicresource;" | psql [db name] | sed '/^\s*$/d'
```
or
```
$ python manage.py shell_plus
>>> fas = EconomicResource.objects.filter(digital_currency_address__isnull=False)
>>> addresses = fas.values_list('digital_currency_address', flat=True)
```
- In some cases, you'll need to know transactions in "new" or "external" state:
```
$ python manage.py shell_plus
>>> new_tx = EconomicEvent.objects.filter(digital_currency_tx_state="new")
>>> external_tx = EconomicEvent.objects.filter(digital_currency_tx_state="external")
```

# Workflows upgrading django version

### Local workflow

```
cd [install dir]
git clone -b exchanges --single-branch https://github.com/freedomcoop/valuenetwork.git
virtualenv env
cd valuenetwork
source ../env/bin/activate
pip install --upgrade pip setuptools
vim requirements.txt # edit to the desired django version
pip install -r requirements.txt --trusted-host dist.pinaxproject.com
pip install Image
python manage.py check
python manage.py makemigrations --dry-run
python manage.py migrate
python manage.py test valuenetwork.valueaccounting.tests
python manage.py createsuperuser
python manage.py runserver
```

### Test and production workflow

**1. Before git pull**
- Backup db
```
$ pg_dump ocpdb > ocpdb_backup.sql
```
(in testocp, copy sqlite file with other name)

- Backup pip versions
```
$ source ../env/bin/activate
(env)$ pip freeze > pip_old_versions.txt
```
- Take a look at hashes of upgrade states. Keep last hash
```
$ git reflog
```

**2. Git pull & upgrade dependencies**

```
$ git pull (or git fetch & git merge)
(env)$ pip install --upgrade -r requirements.txt --trusted-host dist.pinaxproject.com
(env)$ python manage.py makemigrations --dry-run
(env)$ python manage.py migrate
(env)$ python manage.py check
$ sudo /etc/init.d/apache2 restart
```

**3. Panic! It doesn't work. How to revert it?**

- Revert code changes
```
$ git reflog
```
(Take the hash of pre-last update state, like c8b03bf)
```
$ git reset --hard <hash>
```
- Revert pip dependencies
```
(env)$ pip install --upgrade -r pip_old_versions.txt
```
- Restore db
```
$ dropdb ocpdb
$ createdb ocpdb
$ psql ocpdb < ocpdb_backup.sql
```
(in testocp, rename the sqlite backup to current db)

- That's all!