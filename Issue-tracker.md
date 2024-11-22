# Issues

## Major runtime issues

| local | upstream | PR | component | summary |
|------:|---------:|---:|:----------|:--------|
| [#4](https://github.com/ossobv/sonic-buildimage/issues/4) | [#18237](https://github.com/sonic-net/sonic-buildimage/issues/18237) | - | broadcom | orchagent SIGABRTs after subinterfaces are created ; fix is editing `td3-as7326-48x25G+8x100G.config.bcm`; alt. fix is patching orchagent code ; see also #40
| [#40](https://github.com/ossobv/sonic-buildimage/issues/40) | - | - | broadcom | syncd fails on Trident 3 because of poor hwsku, platform, bcm, port_config
| [#40](https://github.com/ossobv/sonic-buildimage/issues/50) | [#20837](https://github.com/sonic-net/sonic-buildimage/issues/20837) | [sonic-swss#3377](https://github.com/sonic-net/sonic-swss/pull/3377) | broadcom | [orchagent/syncd] Adding Loopback0 IP causes orchagent/syncd crash/dump on Accton-AS9716-32D Tomahawk 3 #20837

## Minor runtime issues

| local | upstream | PR | component | summary |                       
|------:|---------:|---:|:----------|:--------|                                
| [#2](https://github.com/ossobv/sonic-buildimage/issues/2) | [#20579](https://github.com/sonic-net/sonic-buildimage/issues/20579) | [#20740](https://github.com/sonic-net/sonic-buildimage/pull/20740) | system | /etc/hosts regulary updated with identical records #20579
| [#39](https://github.com/ossobv/sonic-buildimage/issues/39) | [#20725](https://github.com/sonic-net/sonic-buildimage/issues/20725) | - | broadcom | [master only!] syncd/orchagent dump at boot ; old fix for master: reverting [ffb9bc0](https://github.com/sonic-net/sonic-buildimage/commit/ffb9bc0212803f94487b7a6b43b4658aac81d045) + [433d039](https://github.com/sonic-net/sonic-buildimage/commit/433d039a4ff87b038bde293c1083b9e5a8e570d0)

## Minor runtime improvements

| local | upstream | PR | component | summary |
|------:|---------:|---:|:----------|:--------|
| -     | -        | [sonic-utilities#3621](https://github.com/sonic-net/sonic-utilities/pull/3621) | show version | [broadcom] Add broadcom ASIC info to "show version" click command #3621

## Major build issues

| local | upstream | PR | component | summary |
|------:|---------:|---:|:----------|:--------|
| [#22](https://github.com/ossobv/sonic-buildimage/issues/22) | [#20755](https://github.com/sonic-net/sonic-buildimage/issues/20755) | -     | sonic hosted files | Concerns over sonicstorage.blob.core.windows.net downtime #20755

## Minor build issues

| local | upstream | PR | component | summary |
|------:|---------:|---:|:----------|:--------|
| [#18](https://github.com/ossobv/sonic-buildimage/issues/18) | - | [#20452](https://github.com/sonic-net/sonic-buildimage/pull/20452) | build | Fix bookworm reproducible build permission issue #20452
| [#19](https://github.com/ossobv/sonic-buildimage/issues/19) | [#5982](https://github.com/sonic-net/sonic-buildimage/issues/5982) | - | build | compile failed when enable SONIC_DEBUGGING_ON or SONIC_PROFILING_ON #5982
| [#24](https://github.com/ossobv/sonic-buildimage/issues/24) | [#20772](https://github.com/sonic-net/sonic-buildimage/issues/20772) | [#20773](https://github.com/sonic-net/sonic-buildimage/pull/20773) | build | [build] The build process leaves stray tmp.XXXXXX dirs in ./dpkg dir #20772

----

# Remote repos/PRs

## Edge-core has its own repo with probably goodness for 7326 and 9716

- https://github.com/edge-core/sonic-buildimage/

## May or may not be relevant / affect us

- https://github.com/sonic-net/sonic-buildimage/issues/20725 - Orchagent exiting due to unsupported SAI_*_ATTR_SELECTIVE_COUNTER_LIST attr #20725
- https://github.com/sonic-net/sonic-buildimage/issues/20687 - Accton AS7312-54-XS broken. Regression? #20687
- https://github.com/sonic-net/sonic-buildimage/issues/20643 - syncd Container Abnormal Exit During Boot-Up on M2-W6940-64OC with Tomahawk 5 Chip Compatibility #20643
- https://github.com/sonic-net/sonic-buildimage/issues/20282 - Very slow but steady increase in memory usage for orchagent #20282
- https://github.com/sonic-net/sonic-buildimage/issues/20087 - Interface is not coming up in the kernel after reboot (AS7326) #20087
- https://github.com/sonic-net/sonic-buildimage/issues/19253 - [Seastone2] no interfaces are shown #19253
- https://github.com/sonic-net/sonic-buildimage/issues/18012 - [master] Orchagent exits abruptly, Syncd coredumps repeatedly on bootup #18012

## Interesting other PRs to look into

- https://github.com/SovereignCloudStack/sonic-buildimage/pull/1 "Fix/scs 459" (LED fixes for AS7326-56X)
- https://github.com/SovereignCloudStack/sonic-buildimage/pull/4 "Port open PRs .. for edge-core .. AS7326-56X"

----

# History

## Historic minor runtime issues

| fixed   | local | upstream | PR | component | summary |
|--------:|------:|---------:|---:|:----------|:--------|
| 2024/11 | [#17](https://github.com/ossobv/sonic-buildimage/issues/17) | [#20636](https://github.com/sonic-net/sonic-buildimage/issues/20636) | [#20726](https://github.com/sonic-net/sonic-buildimage/pull/20726) | docker-database | Syntax of the line program:redisprogram:redis_bmp#012 in processes file is incorrect #20636

## Historic minor build issues

| fixed   | local | upstream | PR | component | summary |
|--------:|------:|---------:|---:|:----------|:--------|
| 2024/11 | [#23](https://github.com/ossobv/sonic-buildimage/issues/23) | [#20757](https://github.com/sonic-net/sonic-buildimage/issues/20757) | [#20759](https://github.com/sonic-net/sonic-buildimage/pull/20759) | rdb-cli | redis-cli build broken on Debian/Bookworm (librdb use-after-free) #20757