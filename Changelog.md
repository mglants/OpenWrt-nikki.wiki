# 📃 Changelog
## v1.26.0

- **Feature**: Added HWID support for gathering configs
- **Feature**: Removed China iplists, not relevant in Russia

## v1.25.0

- **Feature**: Added some DNS mixin options
- **Feature**: Added support for **Bypass FWMark**
- **Feature**: Added **Proxy Configuration → Misc**, including **Reserved Addresses**, **TUN Wait Timeout**, and **TUN Wait Interval**
- **Fix**: Corrected the placeholder for **Resource Limits → Open File Descriptors** (unlimited is not supported); when empty, the system default is used
- **Fix**: Fixed an issue where the generated password could be shorter than six characters on first installation
- **Other**: Added builds for **OpenWrt 25.12**

## v1.24.4

- **Feature**: Added mixin support for **Fake-IP6 range** and its **Ping hijacking**
- **Fix**: Fixed an issue where **Do Not Resolve** did not take effect when appending rules
- **Fix**: Fixed possible (non-fatal) errors during installation/update
- **Fix**: Fixed inaccurate proxying when using **Reserved Addresses** as the **Fake-IP range**

## v1.24.3

- **Feature**: Added **procd configuration**, supporting core resource limits
- **Change**: Validate core execution permissions at plugin startup
- **Change**: **Bypass Mainland China IP** can now be configured separately for IPv4 and IPv6
- **Change**: Improved firewall rule compatibility (use only 8-bit marks by default instead of full marks)

## v1.24.2

- **Feature**: Support appending proxy groups via mixin configuration files
- **Feature**: Subscriptions now support **Subscription Info URL**, allowing subscription info retrieval when the subscription URL is not directly used (e.g. after conversion)
- **Fix**: Fixed hijacking failures when `DNS` or `TUN` configuration is missing in the config file
- **Fix**: Fixed startup delay blocking other services

## v1.24.1

- **Fix**: Fixed inability to call API when **LuCI** is accessed via HTTPS
- **Fix**: Fixed false validation failure after reload even when the configuration file is correct

## v1.24.0

- **Feature**: Support appending proxy nodes via mixin configuration files
- **Change**: Moved **Reserved IP Addresses** to UCI configuration
- **Change**: Removed all mandatory plugin configuration; required parameters are now read from the configuration file

## v1.23.3

- **Feature**: Access control now supports configuring whether DNS is hijacked
- **Feature**: Appended rules now support **domain (wildcard)** type
- **Change**: Added **Traditional Chinese** support
- **Change**: Limited total subscription download time to 2 minutes

## v1.23.2

- **Fix**: Fixed cases where devices could not be retrieved via interfaces
- **Change**: Removed **Disable Safe Path Check**, replaced with **Safe Path**
- **Change**: Added environment variable **Skip System IPv6 Check**
- **Change**: Subscription validation now checks for `proxies` or `proxy-providers`
- **Change**: Switched to Mihomo release builds

## v1.23.1

- **Fix**: Fixed router access-control cgroups being incorrectly filtered, which previously allowed only running services to be controlled
- **Change**: Router access-control now uses cgroup paths instead of service names, supporting custom and nested cgroups
- **Change**: Default values are used when **Routing Parameters** are missing

## v1.23.0

- **Feature**: Added **Core Only** mode (disables mixin and proxy)
- **Feature**: Added **Routing Parameters** configuration
- **Feature**: Added **TUN Timeout** configuration

## v1.22.4

- **Change**: **UI Path** is no longer a required configuration
- **Change**: Appended rules now support **MATCH** type

## v1.22.3

- **Fix**: Fixed improper desensitization of `proxy-provider` in debug logs
- **Fix**: Ensured all override options in mixin configuration take effect correctly
- **Change**: Validate subscription format after download (YAML check)

## v1.22.2

- **Change**: LuCI now loads only required configuration items
- **Change**: Access control is hidden when router/LAN proxy is disabled
- **Change**: Improved debug log generation (desensitization, no error persistence)

## v1.22.1

- **Fix**: Fixed debug logs failing to generate
- **Change**: Do not generate corresponding chains when router/LAN proxy is disabled

## v1.22.0

- **Feature**: Refactored proxy configuration
- **Change**: Updated **Status** UI style
- **Change**: Improved debug log generation (auto enable/disable plugin, desensitization, error persistence)

## v1.21.2

- **Fix**: Ignore response header case when parsing subscription info for better compatibility
- **Change**: Compatible with dockerd (`cgroupfs-mount`)

## v1.21.1

- **Fix**: Read UI/API parameters from configuration file, fixing panel access issues when not mixed in
- **Change**: Updated default bypass cgroup configuration, removing `uhttpd` and `nginx` to avoid proxy failures

## v1.21.0

- **Feature**: Bypass traffic from router-specified resource control groups
- **Change**: Added **Zashboard (CDN Fonts)** option to **UI Address**
- **Change**: Added dependency **kmod-nft-socket**
- **Change**: Made **API Key** a required configuration
- **Change**: Updated default mixin options

## v1.20.3

- **Feature**: Added mixin options **Disable TCP Keep Alive** and **Global Client Fingerprint**
- **Feature**: Support disabling TCP/UDP proxy

## v1.20.2

- **Change**: Added placeholders for non-required mixin options

## v1.20.1

- **Fix**: Fixed panel connection issues in certain cases (API key should not be URL-encoded; URLSearchParams handles it)

## v1.20.0

- **Change**: Removed global mixin toggle; options are now controlled individually
- **Change**: Changed **External Control** and **DNS** ports to listen mode (IP:Port configurable)

## v1.19.5

- **Change**: Removed **Normal** option from **DNS Mode**
- **Change**: Made **DNS IPv6** and **Fake-IP Cache** required configurations

## v1.19.4

- **Fix**: Fixed access-control interfaces not taking effect

## v1.19.3

- **Fix**: Fixed DNS module not being enabled in certain cases

## v1.19.2

- **Fix**: Fixed firewall script failures caused by specific values of **Proxy Target Ports**
- **Fix**: Fixed some mixin enable switches not taking effect

## v1.19.1

- **Feature**: Added **Fake-IP Ping Hijacking**
- **Fix**: Fixed IPv6 proxy failures caused by incorrect routing rule parameters

## v1.19.0

- **Feature**: Added **Debug Logs**
- **Change**: Refactored mixin logic
- **Change**: Simplified firewall rules

## v1.18.0

- **Feature**: Added mixin options for **Rule Providers** and **Rules**
- **Fix**: Fixed **Override DNS Hijacking** not overriding correctly

## v1.17.5

- **Feature**: Added **DNS Hijacking** mixin option
- **Fix**: Fixed TUN wait timeout when using custom TUN device names
- **Fix**: Correctly set procd limits parameters

## v1.17.4

- **Feature**: Hijack TCP-based DNS requests

## v1.17.3

- **Fix**: Fixed DNS requests not being routed correctly when DNS hijacking is disabled

## v1.17.2

- **Fix**: Fixed **Override Hosts** not taking effect

## v1.17.1

- **Fix**: **Bypass DSCP** no longer applies to connections targeting Fake-IP addresses

## v1.17.0

- **Feature**: Bypass support for traffic with specific DSCP values

## v1.16.0

- **Feature**: Added mixin options **Unified Delay**, **TCP Concurrency**, and **Sniffer**
- **Change**: Made **Mode** and **Process Matching** required configurations

## v1.15.0

- **Feature**: Added **TUN Device** mixin option
- **Change**: Bypass multicast / broadcast / anycast traffic in routing tables
- **Fix**: Fixed TUN device failing to start when modifying TUN-related settings while the service is running

## v1.14.0

- **Change**: Refactored LuCI interface

## v1.13.3

- **Change**: Preserve delayed startup logs
- **Change**: Adjusted log format

## v1.13.2

- **Fix**: Fixed mixin failures when options start with `*`

## v1.13.1

- **Fix**: Fixed subscriptions downloading every time even when **Prefer Local** is set

## v1.13.0

- **Feature**: Display subscription information (used / total / expiry / last updated)

## v1.12.0

- **Feature**: Support for some commonly used core environment variables

## v1.11.1

- **Change**: Added APK support

## v1.11.0

- **Feature**: Access control supports port configuration
- **Feature**: Bypass traffic from specific router users
- **Feature**: Bypass traffic from specific router user groups
- **Change**: Hide password-related configuration

## v1.10.0

- **Feature**: Cache subscriptions to local files
- **Feature**: Use local files when subscription download fails
- **Feature**: Support editing local subscription files
- **Feature**: Added manual subscription update
- **Change**: Added port **853** to **Common TCP Ports**

## v1.9.3

- **Feature**: Added delayed startup

## v1.9.2

- **Change**: Compatible with dockerd (`kmod-br-netfilter`)

## v1.9.1

- **Change**: Improved TCP proxy performance in non-Redirect modes
- **Fix**: Fixed retaining all files incorrectly during system upgrade (correctly preserve only required files)

## v1.9.0

- **Fix**: Fixed process-matching feature not working (removed `procd-ujail`)
- **Fix**: Fixed `direct-nameserver` not being overridden when **Override DNS Server** is enabled
- **Change**: Bypass traffic from dnsmasq, ntp, and logd

## v1.8.7

- **Feature**: Added toggle for **Include Mixin File Content**

## v1.8.6

- **Feature**: Support for `direct-nameserver`
- **Feature**: Support adding/removing entries in **Edit DNS Server** list
- **Fix**: Made **DNS Mode** and **Fake-IP Range** required configurations
- **Change**: Improved LuCI parameter validation
- **Change**: Default proxy mode is now **Redirect + TUN**
- **Change**: Default log level set to **warning**

## v1.8.5

- **Change**: Mark required configurations with `*`
- **Change**: Made **Allow LAN Access** and **Override Authentication** required configurations

## v1.8.4

- **Feature**: Support for `doh-prefer-h3`
- **Feature**: Support adding/removing entries in **Edit DNS Server** list
- **Fix**: Fixed `too many open files` error
- **Fix**: Fixed inability to save configuration after deleting the currently selected config file
- **Fix**: Fixed subscription download failures under default configuration
- **Change**: Moved logs to `/var/log/mihomo`
- **Change**: Remove `firewall.include` configuration on uninstall
- **Change**: Default **User Agent (UA)** set to `clash`

## v1.8.3

- **Fix**: Fixed transparent proxy failures caused by listening mode

## v1.8.1

- **Fix**: Fixed panel access issues on iOS Safari
- **Fix**: Fixed IPv6 proxy failures

## v1.8.0

- **Feature**: Separate proxy mode configuration for TCP and UDP
- **Feature**: Preserve related files during system upgrade
- **Change**: Removed some mixin options
- **Change**: Removed subscription conversion

## v1.7.8

- **Change**: Optimized nftables rules to automatically bypass traffic that does not need to enter the core; no longer requires configuring the `wan` interface or reading port forwarding / port opening / UPnP rules
- **Change**: Compatible with MWAN3 (may require specific MWAN3 configuration)
