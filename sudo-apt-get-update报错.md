### 使用sudo aptget update后报错:

```
*** Error in `appstreamcli': double free or corruption (fasttop): 0x0000000001db06e0 ***
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x777e5)[0x7fa75b4fb7e5]
/lib/x86_64-linux-gnu/libc.so.6(+0x8037a)[0x7fa75b50437a]
/lib/x86_64-linux-gnu/libc.so.6(cfree+0x4c)[0x7fa75b50853c]
/usr/lib/x86_64-linux-gnu/libappstream.so.3(as_component_complete+0x439)[0x7fa75b880d19]
/usr/lib/x86_64-linux-gnu/libappstream.so.3(as_data_pool_update+0x44a)[0x7fa75b881f0a]
/usr/lib/x86_64-linux-gnu/libappstream.so.3(as_cache_builder_refresh+0x1c2)[0x7fa75b877272]
appstreamcli(ascli_refresh_cache+0x12e)[0x4049de]
appstreamcli(as_client_run+0x6fb)[0x403ceb]
/lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0xf0)[0x7fa75b4a4830]
appstreamcli(_start+0x29)[0x403519]
======= Memory map: ========
00400000-00408000 r-xp 00000000 08:01 915763                             /usr/bin/appstreamcli
00607000-00608000 r--p 00007000 08:01 915763                             /usr/bin/appstreamcli
00608000-00609000 rw-p 00008000 08:01 915763                             /usr/bin/appstreamcli
010bf000-02c17000 rw-p 00000000 00:00 0                                  [heap]
...
...
7ffc203d2000-7ffc203d4000 r-xp 00000000 00:00 0                          [vdso]
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]
Aborted (core dumped)
Reading package lists... Done
E: Problem executing scripts APT::Update::Post-Invoke-Success 'if /usr/bin/test -w /var/cache/app-info -a -e /usr/bin/appstreamcli; then appstreamcli refresh > /dev/null; fi'
E: Sub-process returned an error code
```

如何解决

```
sudo apt-get purge libappstream3
sudo apt-get update
```