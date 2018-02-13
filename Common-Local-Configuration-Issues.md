# NREL-isms

This guide covers common issues experienced by NREL users induced by various levels of network and system configuration. This may also assist non-NREL users hitting similar configuration issues

#### **NREL ONLY** Set environment variables or bypass SSL proxy
Either login to the SSL Developer VPN or set the environment variables below.

#### **NREL ONLY** Disable HTTPS
If you are inside the NREL firewall then you will need to disable HTTPS on rubygems and add http://rubygems.org to gem sources

```sh
$ gem sources -r https://rubygems.org/
https://rubygems.org/ removed from sources

$ gem sources -a http://rubygems.org/
https://rubygems.org is recommended for security over http://rubygems.org/
Do you want to add this insecure source? [yn]  y
http://rubygems.org/ added to sources
```

#### **NREL OSX ONLY**
By default, your laptop cannot build most binary gems. This is due to Sophos installing a set of dylibs (including libcrypto, libxml2, and openssl) that are, in some cases, over 5 years out of date. If you need to compile binary gems on OSX and are unable to, please contact Nick, Ry, Kat, or Anya.

#### **NREL Windows ONLY**
If you are an NREL Windows user, there are a few configuration issues you may run into. `%HOME%` itself is not set by default. To fix this issue do the following:

1. In the Control Panel, go to *System* > *Advanced System Settings* > *Advanced* tab >
   *Environment Variables...*  
   *You will be prompted with the NREL Run as Administrator prompt.*
2. Create a new user environment variable called `HOME` with the value `%USERPROFILE%`. Click *OK*.
3. Reboot.
4. Check your configuration at the command prompt via `set home`. You should now see something
   similar to the following:

```bat
C:\>set home
HOME=C:\Users\jdoe
HOMEDRIVE=U:
HOMEPATH=\
HOMESHARE=\\xhomea\home\jdoe
```

If you have already installed software that put things on the `U:` drive, then you'll also need to
manually copy the relevant folders/files from `U:\` to `C:\Users\[NREL username]`.

#### **Proxy Settings**

If you are behind a **proxy** then make sure to export the environment variables.  

##### Windows Users

Add the following to your environment variables as instructed above or, if you have administrator
rights, in the command line using the following commands:

```bat
set HTTP_PROXY=proxy.a.com:port  ( e.g. 192.168.0.1:2782 or a.b.com:8080 )
set HTTP_PROXY_USER=user 
set HTTP_PROXY_PASS=password
```

##### Mac / Linux Users

Add the following environment variables in a bash shell.

```bash
export HTTP_PROXY=proxy.a.com:port  ( e.g. 192.168.0.1:2782 or a.b.com:8080 )
export HTTP_PROXY_USER=user 
export HTTP_PROXY_PASS=password
```
