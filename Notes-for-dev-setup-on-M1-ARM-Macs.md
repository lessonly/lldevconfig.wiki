# M1 Macbooks

There are several differences in native dependency builds and homebrew/userland which can cause issues while following the usual set up scripts in this repository.

### homebrew prefix

On M1 laptops, homebrew will install packages under `/opt/homebrew` instead of `/usr/local/`.  Any script or service that expects to work with config files under `/usr/local` or `/etc` will need to be updated to check for the correct install prefix before trying to make changes.

Homebrew can report its own prefix with `brew --prefix`.

### native ruby

The default llamaruby script currently does not include support for M1 native ruby, so if a gem tries to build a native extension for M1 the ruby interpreter may not be able to find or load the extension.

Use homebrew or asdf to directly configure a native ruby instead of the one from llamaruby.

### native dependencies

At the time of writing, ruby dependency `mini_racer` and yarn/node dependency `node-sass` both would fail to install due to native build issues.

For `bundler`/`mini_racer`: unlock the version requirement in the `Gemfile` and let bundler fetch a more recent version, which should be able to build successfully.  You may also need to update to a newer ruby, in my case ruby 2.7.5 and `mini_racer` 0.6.1 were enough to get going.

For `yarn`/`node_sass`: see issue [3033](https://github.com/sass/node-sass/issues/3033) in the `node-sass` repository, M1 devices are not yet officially supported.  Instead replace the `"node-sass": "^6.0.1"` dependency in `client/package.json` with `"sass": "^1.48.0"`.

### lldevconfig

In order for the `bin/lldevconfig` script to launch salt correctly, salt must be aware of the correct homebrew prefix.  The simplest way to do this is to add

    export HOMEBREW_PREFIX=`brew --prefix`

to the script before any calls to `salt-call`.

This will allow salt to function, but any part of the configuration that has a hardcoded file path may need to be updated to use the new prefix.  In my case the file `services/dnsmasq/dnsmasq-MacOS.sls` had two instances for dnsmasq configurations, and the `lessonly-test.conf` file needed to be manually moved from `/usr/local/etc/nginx/servers/lessonly-test.conf` to `/opt/homebrew/etc/nginx/servers/lessonly-test.conf`.

### diff

For reference, I've included the diff of changes I made to the lldevconfig repo:

```diff
diff --git a/bin/lldevconfig b/bin/lldevconfig
index 9732690..ae3859f 100755
--- a/bin/lldevconfig
+++ b/bin/lldevconfig
@@ -2,6 +2,7 @@

 CURRENT_USER=`whoami`
 CURRENT_HOME=$HOME
+export HOMEBREW_PREFIX=`brew --prefix`

 if [ $# -eq 0 ]; then
 salt-call -c ~/.lldev state.highstate --state-output=terse
diff --git a/services/dnsmasq/dnsmasq-MacOS.sls b/services/dnsmasq/dnsmasq-MacOS.sls
index fd2a054..ec8fd15 100644
--- a/services/dnsmasq/dnsmasq-MacOS.sls
+++ b/services/dnsmasq/dnsmasq-MacOS.sls
@@ -20,7 +20,7 @@ dnsmasq.conf:
     file.managed:
         - template: jinja
         - source: salt://services/dnsmasq/dnsmasq-MacOS.conf
-        - name: /usr/local/etc/dnsmasq.conf
+        - name: /opt/homebrew/etc/dnsmasq.conf
         - user: {{ grains['user']['install_user']}}
         - require:
             - pkg: dnsmasq
@@ -42,7 +42,7 @@ dnsmasq.conf:
     file.managed:
         - user: root
         - makedirs: True
-        - source: /usr/local/opt/dnsmasq/homebrew.mxcl.dnsmasq.plist
+        - source: /opt/homebrew/opt/dnsmasq/homebrew.mxcl.dnsmasq.plist
         - name: /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
         - require:
             - pkg: dnsmasq
```

Note again that I also had to manually run `cp /usr/local/etc/nginx/servers/lessonly-test.conf /opt/homebrew/etc/nginx/servers/` afterwards to make sure the SSL configuration worked correctly.  I think this can be fixed by editing the `pillar/MacOS.sls` config, but now that I have things working I haven't tried re-doing it all from a clean slate yet.