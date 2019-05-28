# Config File

New settings with a reference to the old one.

Format for old is `; setting in config | command line flag` with `---` meaning it doesn't exist

Format for the new ones is the same in the config and in command line, with short flags in parentheses, and all settings prefixed by groups. ie `factomd -app.home=path -p2p.port=8123 -log.level=debug`

```
[app]
; Network + --- | -net + -customnet
Network (-n): MAIN, TEST, LOCAL or a custom value. def MAIN
; HomeDir | -factomhome
Home (-h): path to the location where all files are kept, default blank for ~/.factom/m2/
; DirectoryBlockInSeconds | -blktime
BlockTime (-b): time in seconds of directory block, default 600
; --- | -faulttimeout
FaultTimeout: time in seconds before servers are faulted, should be higher than BlockTime/10, default 120
; --- | -roundtimeout
RoundTimeout: election round timer, default 30
; NodeMode | ---
Mode: enum FOLLOWER|LEADER, def FOLLOWER (previous FULL|SERVER)
; ExchangeRateChainId | ---
FERChain: "factoshi exchange rate" aka oracle, def "111111118d918a8be684e0dac725493a75862ef96d2d3f43f84b26969329bf03"
; ExchangeRateAuthorityPublicKey[xxxxx] | ---
FERPublicKey: hex of public key, def ""?
; CustomBootstrapIdentity | ---
BootstrapIdentity: the identity that signs the genesis block, def "0000000000000000000000000000000000000000000000000000000000000000"
; CustomBootstrapKey | ---
BootstrapKey:
; --- | -balancehash
BalanceHash: if true, add balance hashes to acks bool, def true
; --- | -nodename
Name: give the node a display name, def ""
; --- | -prefix
Prefix: give the node a name (affects database save location), def ""
; --- | -startdelay
StartDelay: delay in seconds for when to start processing messages, def: 10


[app.MAIN]
FERPublicKey: daf5815c2de603dbfa3e1e64f88a5cf06083307cf40da4a9b539c41832135b4a

[app.TEST]
FERPublicKey: 1d75de249c2fc0384fb6701b30dc86b39dc72e5a47ba4f79ef250d39e21e7a4f

[app.LOCAL]
FERPublicKey: 3b6a27bcceb6a42d62a3a8d02a6f0d73653215771de243a63ac048a18b59da29

[app.fct_community_test]
FERPublicKey: 58cfccaa48a101742845df3cecde6a9f38037030842d34d0eaa76867904705ae
BootstrapIdentity: 8888882f5002ff95fce15d20ecb7e18ae6cc4d5849b372985d856b56e492ae0f
BootstrapKey: 58cfccaa48a101742845df3cecde6a9f38037030842d34d0eaa76867904705ae


[identity]
; IdentityChainID | ---
Chain: chainid of the identity, def ""
; LocalServerPrivKey | ---
PrivateKey: def "4c38c72fc5cdad68f13b74674d3ffb1f3d63a112710868c9b08946553448d26d"
; LocalServerPublicKey | ---
PublicKey: def "cc1985cdfae4e32b5a454dfda8ce5e1361558482684f3367649c3ad852c8e31a"
; ChangeAcksHeight | ---
ActivationHeight: height at which to activate, def 0


[services]
; port | -port
APIPort: port of the api endpoint, def 8088
; ControlPanelSetting | -controlpanelsetting
ControlPanel: enum of disabled|readonly|readwrite, def readonly
; ControlPanelPort | -controlpanelport
ControlPanelPort: def 8090
; FactomdTlsEnabled | -tls
TLS: bool, def false
; --- | -selfaddr
TLSAddress: ip or host to add to generated certificate, repeatable?
; FactomdTlsPrivateKey | ---
TLSKey: path to PEM key, def "" (default will generate its own security certificate)
; FactomdTlsPublicCert | ---
TLSCertificate: path, def ""       ^
; FactomdRpcUser | rpcuser
Username: def "" (setting this will require Basic RFC 7235 http auth for api and cp)
; FactomdRpcPass | rpcpass
Password: def ""
; CorsDomains | ---
CORS: allow a custom CORS header for the API, def ""
; --- | -expose
PprofExpose: allow connections to pprof from outside localhost. bool, def false
; --- | -logPort
PprofPort: port for pprof, def 6060


[db]
; DBType | -db
Type: enum of LDB|Bolt|Map, def LDB
; LdbPath | ---
LdbPath: relative to homedir, def "database/ldb"
BoltDBPath:       ^         , def "database/bolt"
DataStorePath:    ^         , def "data/export"
ExportData: bool, def false
; ExportDataSubPath | ---
ExportDataPath: def "database/export/"
; FastBoot | -fast
FastBoot: bool, def true
; FastBootSaveRate | -fastsaverate
FastBootRate: save every x blocks, def 1000

[p2p]
; --- | enablenet
Enable: enable or disable connecting to a network. bool, def true
; "PeersFile" was a path to a file | ---
PeerFile: bool, def true (previous a path to a peers file but this really isn't needed like fastboot)
; [xxxxxx]NetworkPort | -networkport
Port: port for nodes to connect to, def 8108
; [xxxxxx]SeedURL | ---
Seed: url, def ""
; [xxxxxx]SpecialPeers | -peers (the p2p package differentiates between these)
SpecialPeer: "ip:port" combo, repeatable for multiple special peers
; --- | exclusive + exclusive_in
Exclusive: enum 0/1/2
    0 = normal
    1 = only dial to special peers
    2 = only dial to special peers and refuse incoming
; --- | -deadline
Timeout: time in seconds of how long connections have before timing out, def: 300


[p2p.MAIN]
Port: 8108
Seed: https://raw.githubusercontent.com/FactomProject/factomproject.github.io/master/seed/mainseed.txt


[p2p.TEST]
Port: 8109
Seed: https://raw.githubusercontent.com/FactomProject/factomproject.github.io/master/seed/testseed.txt

[p2p.LOCAL]
Port: 8110
Seed: https://raw.githubusercontent.com/FactomProject/factomproject.github.io/master/seed/localseed.txt

[p2p.fct_community_test]
Port: 8110
Seed: https://raw.githubusercontent.com/FactomProject/communitytestnet/master/seeds/testnetseeds.txt


[log]
; logLevel | -loglvl
Level (-l): enum debug|info|notice|warning|error|critical|alert|emergency|non, def error
; LogPath | ---
Path: path, def "database/Log"
; ConsoleLogLevel | ---
Console: enum debug|standard, def standard
; --- | -logjson
Json: save in json format, bool def false
; --- | -logstash + -logurl
Logstash: url. set to enable log stash. default ""


[walletd]
; WalletEncrypted | (not walletd)
Encryption: bool, def false
; WalletRpcUser | (not walletd)
Username: basic http auth, def ""
; WalletRpcPass | (not walletd)
Password: def ""
; WalletTlsEnabled | (not walletd)
TLS: bool, def false
; WalletTlsPrivateKey | (not walletd)
TLSKey: path to PEM key, def ""
; WalletTlsPublicCert | (not walletd)
TLSCertificate: path, def ""

[remote?]
; FactomdLocation | (not walletd/cli)
Factomd: "ip:port" of factomd endpoint, for wallet and cli, def "localhost:8088"
; WalletdLocation | (not cli)
Walletd: "ip:port" of walletd endpoint, for cli only, def "localhost:8089"

[sim]
; --- | -node
Focus: the sim node to focus to on default, def 0
; --- | -cnt
Count: number of sim nodes to launch, def 1
; --- | -net
Net: enum file|square|long|loops|alot|alot+|tree|circles, def "long"
; --- | -fnet
File: path sim node file if sim.Net=file, def ""
; --- | -drop
DropRate: simulated drop rate, def 0
; --- | -timedelta
TimeOffset: simulate a clock-delay, def 0


[debug]
; --- | -debugconsole
Console: (localhost|remotehost):port, default ""
; --- | -sim_stdin
StdIn: enable console input. bool, def true
; --- | -stdoutlog
StdOutLog: path to save console log, default ""
; --- | -stderrlog
ErrOutLog: path to save error log, default ""
; --- | -debuglog
MsgLog: regular expression, default ""
; --- | -checkheads
CheckChainHeads: check chain heads on boot, bool, default true
; --- | -fixheads
FixChainHeads: try to fix chain heads if ^ is set, bool, default true
; --- | -waitentries
WaitEntries: wait for validation before processing the processlist. bool, def false
; --- | -runtimelog
RuntimeLog: bool, def false
; --- | -rotate
OneLeader: write responsibility remains with one leader. bool, def: false
; --- | -keepmismatch
KeepMismatch: keep dbsigs even if signature doesn't mathc majority. bool, def: false
; --- | -mpr
MemoryProfileRate: pprof memory profiling rate, 0 to disable, 1 for everything. def: 524288 (512kibi)
; --- | -sync2
ForceSync2Height: force initial height for second sync pass, -1 to disable, default -1
; --- | -wrproc
SaveDBStates: save individual processed dblocks in ldbpath + network + dbstates + filename, bool def false

[journal]
; --- | -journaling
Write: bool, def false
; --- | -journal
File: path to read or write, def ""
; --- | -follower + -leader
Mode: enum auto|follower|leader, def auto

[plugins]
; --- | -plugin
Path: path to plugin binary folder, def ""
; --- | -tormanage
TorrentSync: enable torrent db state managing, must have plugin binary installed. bool def false
; --- | -torupload
TorrentUpload: be a torrent uploader. bool def false
```

# deprecated settings

* FastBootLocation - this is currently not really used, just puts it in homedir
* ControlPanelFilesPath - unused
* ExchangeRate - the default FER is in the genesis block
* CloneDBType 
* LogstashURL - rolled into Logstash

# command line only setting
config (-c): path to config file, default ""

# additional settings from the future p2p package:

```ini
[p2p]
NodeID: manually set an id across reboots, default 0
PeerRequestInterval: how often to request peers in seconds, default 180
PeerReseedInterval: how often to refresh from seed, default 14400 (4 hours)
ShareAmount: the number of peers to share, def 128
Incoming: number of connections to accept, default 150
Outgoing: number of peers to dial: default 32
Fanout: how many peers to broadcast to. def 16
LimitIncoming: maximum incoming peers per IP, 0 for unlimited. def 0
LimitOutgoing: maximum peers to dial per IP, 0 for unlimited. def 0
Persist: save peers across reboots, bool def true
PersistInterval: how frequently to save to disk in seconds, def 900
PersistLevel: enum 0|1|2, def 2
    0 - all
    1 - only peers we have had a connection with for at least minimum duration
    2 - only peers have successfully dialed to 
PersistMinimum: minimum duration for persist level 1+ in secs, def 60
PersistAge: how long a peer can be offline before being considered outdated in secs, def 48 hours

BindIP: local network interface to bind to, blank for all. def ""
Port: same as p2p.Port above
Throttle: throttle limit for connections from a single ip in seconds, def 1
PingInterval: time in seconds of no activity before sending a ping, def 15
RedialInterval: time in seconds to wait between dial attempts, def 20
RedialAttempts: how often to try to connect, def 5
RedialReset: time in seconds to reset attempts, def 12 hours
RedialLock: time to wait to connect to a peer that dialed to us after connection breaks, def 3 minutes
ReadDeadline: read timeout on connections, def 5 minutes
WriteDeadline: write timeout on connections, def 5 minutes
HandshakeTimeout: duration for handshake, def 10 seconds
DialTimeout: timeout for dialing, def 10 seconds
Prometheus: enable prometheus, bool def true
```
  
