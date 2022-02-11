
# 1. PostgreSQL Database Configuration
For Local MacOs
```brew install postgresql
 psql postgres
 brew info postgres
 brew services restart postgresql
```
Modify configuration files:
```
echo "host all all all md5" | tee -a /usr/local/var/postgres/pg_hba.conf
echo "listen_addresses = '*'" | tee -a /usr/local/var/postgres/postgresql.conf
brew services restart postgresql
```
Log into PostgreSQL and create database log and schema logs:
```
psql postgres

CREATE ROLE Sherlock PASSWORD '<password>';
ALTER ROLE Sherlock WITH LOGIN;
CREATE DATABASE log;
GRANT ALL PRIVILEGES ON DATABASE log TO Sherlock;
\c log;
CREATE SCHEMA logs;
GRANT ALL PRIVILEGES ON SCHEMA logs TO Sherlock;
\q
```
Finally, import log data to PostgreSQL.

# 2. Kibana Development
Fork, then clone the Kibana repo and change directory into it:
```
git clone https://github.com/<YOUR_USERNAME>/kibana.git kibana
cd kibana

# better use a stable version like:
git clone --branch 7.13 https://github.com/<YOUR_USERNAME>/kibana.git kibana-7.13
cd kibana-7.13
```
Install dependencies(In the Kibana folder):
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash
npm install --global yarn
nvm use
```
Bootstrap Kibana:
```
yarn kbn bootstrap
```
Run an Elasticsearch server (a Kibana default version). Open one terminal and in kibana folder:
```
yarn es snapshot
# The above one provides BASIC license, which doesn't include xpack
# If you want to use all the TRIAL functions, run:
yarn es snapshot --license trial
```
Then open another terminal and go to .es/8.0.0 folder to run:
```
bin/elasticsearch
```
Run Kibana to develop and debug:
```
yarn start --no-base-path
```
# 3. ESAdaptor 
PostgreSQL -> Elasticsearch


Before running the code, remember to modify <user_name> and <password> in the local.ini and open PostgreSQL and Elasticsearch services.
Run the code:
```
python3 adaptor.py <trace_name>
```
# 4. Visualization
**Statistical-based Visualization**
open Kibana web page and go to [Stack Management] - [Saved Objects] - [Import] and import Provenance Data `Statistics.ndjson`
**Graph-based Visualization**
Copy this to the kibana development directory `kibana/plugins` to develop. 
