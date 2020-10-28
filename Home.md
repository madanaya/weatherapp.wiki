### Generate SSH Key to configure for GIT
#### Note: Machine used is 18.04

> ssh-keygen 
( passphrase - boring )

### Install GIT
> sudo apt install git

### Install Wget
> sudo apt -y install vim bash-completion wget


### Configure SSH access
> ssh -vT git@github.com

( Enter passphrase - boring for prompt )

### Follow the setup wiki 
https://github.com/the-boring-company/eryx/wiki 

### Configure SSH for session
> eval $(ssh-agent)

> ssh-add 

> git pull 

### Do npm install for OpenMCT
> cd /home/boring/eryx/data-system/telemetry-interface
> npm install

### Login to pubsub machine fails
ssh boring@172.16.202.11 ( password is . )

### Open MCT
Removed the Google authentication, so works !!

The order of service -> Postgres -> Pubsub -> Archivist
# Setup Pubsub
* bazel build //data-system:pubsub
* Build pubsub and save it in /tbc/pubsub
* Configure config.toml as below

```
# Dev toml configuration for running PubSub locally

# Statistics reporting
Site = "development"                    # Site where broker is located
BrokerName = "dev-broker"               # Name of broker
StatInterval = 10                       # Interval in which to report statistics (seconds)

# TCP TLS Listener settings
[[TcpTlsListener]]
Enabled = false
Network = "tcp4"                        # Network the server should listen on.
Address = ":8081"                       # Address and port the server should bind to.
TxMsgBufferSize = 1000                  # Size of client transmitt buffer
UseTLS = false                          # Use TLS to secure connections

# UDP Listener settings
[[UdpListener]]
Network = "udp4"                        # Network the server should listen on.
Address = ":8080"                       # Address and port the server should bind to.
TxMsgBufferSize = 1000                  # Size of client transmitt buffer

# WebSocket Listener settings
[[WebSocketListener]]
TxMsgBufferSize = 1000                  # Size of client transmitt buffer
Address = ":8082"                       # Address and port the server should bind to.
UseTLS = false                          # Use TLS to encrypt the WebSocket connection
AllowPublish = true                     # Allow or ignore messages published by WebSocket clients
VerifyGoogleJWT = false                 # Authenticate WebSocket connections using Google's JWT

# Forwarding connection to remote broker
[[ForwardingConnection]]
Network = "unix"                        # Network of remote broker
Address = "/tbc/archivist/archivist.sock"    # Address and port of the remote broker
MsgBuffer = 10000                       # Message buffer to remote broker
UseTLS = false                          # Use TLS when connecting to server
```

( Don't forget to add the After command )

# Setup Archivist 
* bazel build //data-system:archivist
* Add config.toml

```
# Archivist configuration

## Connection options
Network = "unix"
Address = "/tbc/archivist/archivist.sock"

## Database options
TargetDB = "postgres://postgres:postgres@localhost/telem"

## Processing options
NumWorkers = 4              # Number of concurrent decoders at each stage of the pipeline
QueueSize = 75              # Maximum queue size before flushing
QueueInterval = 3000        # Time interval between flushing queues (ms)

## Statistics
StatisticsInterval = 1000   # Statistics reporting interval (ms)
Name = "staging"            # Name of the instance
```
( Don't forget to add After Postgres Service like Pubsub staging )

# Setup Postgres
ALTER USER postgres WITH password 'L00p@Tbc!!'

Timescaledb requires postgres 12 or 11
https://docs.timescale.com/latest/getting-started/installation

```
> sudo apt update
> sudo apt -y install vim bash-completion wget
> sudo apt -y upgrade
> wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
> echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list
> sudo apt update
> sudo apt -y install postgresql-12 postgresql-client-12

```

### Install timescaledb extension
```
> sudo add-apt-repository ppa:timescale/timescaledb-ppa
> sudo apt-get update
> sudo apt install timescaledb-postgresql-12

This can be done by editing the config file at: /etc/postgresql/12/main/postgresql.conf
and adding 'timescaledb' to the list in the shared_preload_libraries config.
	# Modify postgresql.conf:
	shared_preload_libraries = 'timescaledb'

Another way to do this, if not preloading other libraries, is with the command:
	echo "shared_preload_libraries = 'timescaledb'" >> /etc/postgresql/12/main/postgresql.conf 


```
# Setup RFID
```
[Unit]
Description=RFID Bridge
After=pubsub.service
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=boring
WorkingDirectory=/tbc/rfid
ExecStart=/usr/bin/env /tbc/rfid/rfid /tbc/rfid/config-loop.toml

[Install]
WantedBy=multi-user.target

```
# Setup OpenMCT
```
[Unit]
Description=OpenMCT telemetry
After=archivist.service
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=boring
WorkingDirectory=/home/boring/eryx/data-system/telemetry-interface
ExecStart=/usr/bin/env npm start -- --port 8080 --postgresql postgresql://postgres:L00P@Tbc!!@localhost/telem --nxUser boringtv@boringcompany.com --nxPassword "!!Television2Watch!!"

[Install]
WantedBy=multi-user.target

```

* Probably have to add IpTable to route http traffic, install nginx server / apache