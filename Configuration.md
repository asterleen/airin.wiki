# Configuration
Before using of Airin you need to configure it. Airin stores the most of configuration in the database but uses config file for database connection and server settings.
## Configuration file
Airin's config is a simple INI-formatted file. It has three sections: `server`, which describes generic server settings (port, TLS capability, etc), `external_auth` (it has only one parameter) and `database` (obviously, database connection settings).
### `server` section
| Name | Description | Default value |
| --- | --- | --- |
| `log_level` | Log verbosity. 0 means no logging, 4 is for maximal verbosity | `4` |
| `log_file` | Log facility. Set `stdout` to output logs to your console | `stdout` |
| `port` | Port that Airin will use to listen for new connections | `1337` |
| `init_timeout` | Time in milliseconds when Airin will close connection in case of inactivity. 0 means never | `0` |
| `secure_salt` | Cryptographic salt that will be used to enhash users' IP addresses | `_replace_me_plz` |
| `secure_mode` | Tells Airin to use WebSocket Secure (WSS) or not | `0` |
| `ssl_certificate` | If `secure_mode` is set to `1`, specifies the SSL/TLS certificate file for WSS | empty |
| `ssl_intermediate_cert` | Optional intermediate CA certificate file | empty |
| `ssl_key` | SSL key for the certificate | empty |
| `continue_on_db_fault` | Tells Airin to start up even when database is inaccessible or not | 0 |

### `database` section
| Name | Description | Default value |
| --- | --- | --- |
| `dbms` | Database management system that will be used. Can be `mysql` or `pgsql` | `mysql` |
| `hostname` | DBMS server's hostname | `localhost` |
| `database` | Database name to connect | `airin` |
| `username` | Database user name | `airin` |
| `password` | Database password | `paswd` |
| `server_ping` | By default MySQL server disconnects after 8 hours of inactivity. If this parameter is set, Airin will execute `SELECT 1` every `n` milliseconds to prevent this behavior. 0 disables this feature | `0` |

### `external_auth` section
| Name | Description | Default value |
| --- | --- | --- |
| `enable` | If set to 0, Airin will accept any connection without authorization | `1` |