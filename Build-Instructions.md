`dbus-top` may be built for either a desktop Linux or for the OpenBMC linux.

## Build for desktop Linux (tested on Ubuntu 20.04)

1. Install prerequisites

`sudo apt install libsystemd-dev libfmt-dev libncurses-dev`

2. Build

`make`

3. Run

`sudo ./dbus-top`

Note: `dbus-top` monitors the system bus, so root privilege is needed.


***


## Build for OpenBMC

Note: in the following steps, **`bold`** monospaced text is user input, `non-bold` monospaced text is the output from the system.

1. Download the OpenBMC Yocto distribution. Assuming you are running this command from the `~/openbmc` folder and the repository will be cloned into `~/openbmc/openbmc`.

<pre>~/openbmc$ <b>git clone https://github.com/openbmc/openbmc.git</b></pre>

2. Enter the openbmc folder, set up the AST2500 Evaluation Board build configuration.

Note: Every time you create a new terminal window, you need to repeat this step to start the build environment called the "OE (OpenEmbedded) Build Dev".

<pre>
~/openbmc$ <b>cd openbmc</b>
~/openbmc/openbmc$ <b>TEMPLATECONF=meta-evb/meta-evb-aspeed/meta-evb-ast2500/conf . openbmc-env</b>
### Initializing OE build env ###
Common targets are:
     obmc-phosphor-image
</pre>

3. Copy dbus-top.bb into the OpenBMC distribution, then run `bitbake-layers` to check that Bitbake is able to detect dbus-top as part of the OpenBMC distribution.
<pre>
~/openbmc/openbmc/build$ <b>cd ..</b>
~/openbmc/openbmc$ ~/openbmc/openbmc$ <b>cp ~/dbus-top/dbus-top.bb meta-phosphor/recipes-phosphor/dbus/</b>
~/openbmc/openbmc$ <b>cd build</b>
~/openbmc/openbmc/build$ <b>bitbake-layers show-recipes|grep dbus-top</b>
dbus-top:
</pre>
Seeing `dbus-top:` indicates dbus-top has been detected by Bitbake and you should be able to build it.

4. Add `dbus-top` to the OpenBMC image by appending `IMAGE_INSTALL:append = "dbus-top"` to the end of `~/openbmc/openbmc/build/conf/local.conf`:
<pre>
~/openbmc/openbmc/build$ <b>echo 'IMAGE_INSTALL:append = "dbus-top"' >> conf/local.conf</b>
</pre>

5. Modify the `dbus-top` configuration, so it points to `~/dbus-top`:
<pre>
~/openbmc/openbmc/build$ <b>devtool modify -n dbus-top ~/dbus-top</b>
...
INFO: Recipe dbus-top now set up to build from /home/nitroglycerine/dbus-top
</pre>

After executing `devtool modify`, you should be able to see dbus-top show up with `devtool status`:
<pre>
~/openbmc/openbmc/build$ <b>devtool status</b>
NOTE: Starting bitbake server...
WARNING: Layer evb should set LAYERSERIES_COMPAT_evb in its conf/layer.conf file to list the core layer names it is compatible with.
WARNING: Layer evb-aspeed should set LAYERSERIES_COMPAT_evb-aspeed in its conf/layer.conf file to list the core layer names it is compatible with.
WARNING: Layer evb-ast2500 should set LAYERSERIES_COMPAT_evb-ast2500 in its conf/layer.conf file to list the core layer names it is compatible with.
dbus-top: /home/(your user name here)/dbus-top
</pre>

6. Build the MTD OpenBMC Flash Image that can be run in QEMU
<pre>
~/openbmc/openbmc/build$ <b>bitbake obmc-phosphor-image</b>
</pre>
This step takes around 45 minutes to hours depending on the specs of the PC you're using.

When the build succeeds, you will bind the `image-bmc` file in the output folder:
<pre>
~/openbmc/openbmc/build$ ls tmp/deploy/images/evb-ast2500/image-bmc -l
lrwxrwxrwx 2 (your user name) (your group) 57 Aug 24 07:11 tmp/deploy/images/evb-ast2500/image-bmc -> obmc-phosphor-image-evb-ast2500-20210824141101.static.mtd

~/openbmc/openbmc/build$ ls tmp/deploy/images/evb-ast2500/obmc-phosphor-image-evb-ast2500-*.static.mtd -l
-rw-r--r-- 2 (your user name) (your group) 33554432 Aug 24 07:26 tmp/deploy/images/evb-ast2500/obmc-phosphor-image-evb-ast2500-20210824141101.static.mtd
</pre>

You can see the image size is 32 MiB.

7. Download, extract and build QEMU 5.0.1, assuming we're downloading to `~/Downloads`

Download:
<pre>
~/openbmc/openbmc/build$ <b>cd ~/Downloads</b>
~/Downloads$ <b>wget https://download.qemu.org/qemu-5.0.1.tar.xz</b>
~/Downloads$ <b>tar xf qemu-5.0.1.tar.xz</b>
~/Downloads$ <b>cd qemu-5.0.1</b>
</pre>

Configure:
<pre>
~/Downloads/qemu-5.0.1$ <b>./configure --target-list=arm-softmmu</b>
</pre>
Note: if you run into any dependency errors, install the required dependencies as indicated in the output.

Build:
<pre>
~/Downloads/qemu-5.0.1$ <b>make -j4</b>
</pre>

Note: `-j4` launches 4 processes. You can use more or fewer as you like.

8. Run the OpenBMC image built in Step 6
<pre>
~/Downloads/qemu-5.0.1$ <b>arm-softmmu/qemu-system-arm -m 1024 -M romulus-bmc -nographic \
                           -drive file=$HOME/openbmc/openbmc/build/tmp/deploy/images/evb-ast2500/image-bmc,format=raw,if=mtd \
                           -net nic -net user,hostfwd=:127.0.0.1:2222-:22,hostfwd=:127.0.0.1:2443-:443,hostname=qemu</b>

U-Boot 2016.07 (Aug 24 2021 - 13:30:03 +0000)

       Watchdog enabled
DRAM:  1008 MiB
Flash: 32 MiB
*** Warning - bad CRC, using default environment

In:    serial
Out:   serial
Err:   serial
Net:   MAC0 : RMII/NCSI
MAC1 : RMII/NCSI
FTGMAC100#0
Error: FTGMAC100#0 address not set.
, FTGMAC100#1
Error: FTGMAC100#1 address not set.

Hit any key to stop autoboot:  0

(Messages from the serial console)

Phosphor OpenBMC (Phosphor OpenBMC Project Reference Distro) nodistro.0 evb-ast2500 ttyS4

evb-ast2500 login:
</pre>

Note: if you are running `screen`, press `Ctrl+A` `A` `X` to quit QEMU. If you are running directly from a terminal, press `Ctrl+A` `X` to quit QEMU.

9. Log in to the QEMU-emulated AST2500 Evaluation Board

<pre>
evb-ast2500 login: <b>root</b>
Password: <b>0penBmc</b>
</pre>
Note: there won't be echo characters during password entry.

10. Run `dbus-top` in QEMU

(In QEMU)
<pre>
root@evb-ast2500:~# <b>dbus-top</b>
+---------------------------------------------------------------------------------------------------------------------------+
|Message Type          | msg/s |Method Call Time (us) Histogram|History     (Total msg/s)                                   |
|Method Call              0.00 |                               |-                                                -10        |
|Method Return            0.00 |              (Empty)          |-                                                -7         |
|Signal                   0.01 |                               |-                                                -5         |
|Error                    0.00 |                               |-                                                -2         |
|Total                    0.01 |                               |-                                               .-0         |
+------------------------------------------------------------+--------------------------------------------------------------+
| Columns 1-3 of 1                             0 sensors     | Sender<           Destination         Sender PID  Sender CMD |
|                                                            | systemd           :1.57               1           (unknown)  |
|                                                            |                                                              |
|                                                            |                                                              |
|                                                            |                                                              |
|                                                            |                                                              |
|                                                            |                                                              |
|                                                            |---------------------Press [Enter] to show/hide---------------|
|                                                            |Bus fields for aggregating and sorting results:               |
|                                                            |--[ Available Fields ]--      --- Active Fields ---           |
|                                                            |    Interface                     Sender                      |
|                                                            |    Path                          Destination                 |
|                                                            |    Member                   -->  Sender PID                  |
|                                                            |    Msg/s                         Sender CMD                  |
+------------------------------------------------------------+--------------------------------------------------------------+
 Thu Jan  1 00:02:16 1970                                                                 Press [Tab] to cycle through views
</pre>

Note: There won't be any sensors on the QEMU-emulated AST2500 evaluation board, and no much interesting stuff will show up yet.

It is possible to install some mock sensor programs and DBus benchmark programs to make the DBus a bit more noisy and have more interesting stuff to look at through `dbus-top`. Those might be added later.