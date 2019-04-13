# Gdx

Welcome to the gdx wiki!

## Resources

**List of Telnet DX Clusters**

[http://www.g4bki.com/clusters.htm](http://www.g4bki.com/clusters.htm)

[CTY.DAT File format](https://www.country-files.com/cty-dat-format/)


**DXCluster Clients for Linux**

[XDX](https://sourceforge.net/projects/xdxclusterclient/)

**Client Commands**

* [http://www.dxcluster.info/commands.htm](http://www.dxcluster.info/commands.htm)
* [CC Cluster Commands](http://bcdxc.org/ve7cc/ccc/CCC_Commands.htm)
* [http://www.febo.com/packet/clx/clx-7.html](http://www.febo.com/packet/clx/clx-7.html)
## Application icon
Icon from [Flaticon](http://www.flaticon.com):

[![AppIcon](/data/icons/hicolor/48x48/apps/org.ampr.ct1enq.gdx.png "Application icon")](https://www.flaticon.com/free-icon/network_148800#term=network&page=1&position=33)


## Info on Frames

    Spot

	00000000011111111112222222222333333333344444444445555555555666666666677777777778
	12345678901234567890123456789012345678901234567890123456789012345678901234567890
	 14233.0  SV9OFS      19-May-2010 2215Z  tnx kontantinos 73          <YV5HNJ>    # Show Dx result
	144310.0  ON5NY       18-Aug-2018 1518Z  JO01JK<TR>JO10MV 57          <M0WGF>
	1296830.0  GB3MHZ/B    18-Aug-2018 1516Z  539 JO02PB                   <F5HRY>
	10368875.0  ON0EME/B    18-Aug-2018 1517Z  jo21jg<tr>jo41pu 539        <DL6NCI>

	DX de PY3CEJ:     1826.0  9U4M         559 Good signal live my site   2253Z GG40 # Real spot
	DX de DL6NCI: 10368875.0  ON0EME/B     jo21jg<tr>jo41pu 539           1517Z

    WWV data

	00000000011111111112222222222333333333344444444445555555555666666666677777777778
	12345678901234567890123456789012345678901234567890123456789012345678901234567890
        WCY de DK0WCY-1 <00> : K=1 expK=0 A=5 R=13 SFI=71 SA=qui GMF=qui Au=no #Ends here (VE7CC)
        WWV de VE7CC <00>:   SFI=70, A=5, K=0, No Storms -> No Storms #Ends here

	Date        Hour   SFI   A   K Forecast                               Logger
	19-May-2010   21    69   6   1 No Storms -> No Storms                <VE7CC>

	Date        Hour   SFI   A   K Exp.K   R SA    GMF   Aurora   Logger
	19-May-2010   21    69  12   3     0   0 qui   qui       no <DK0WCY>

## Bands

* 137 kHz (VLF)
* 1.8 MHz (160m)
* 3.5 MHz (80m)
* 5.3/5.4 MHz (60m) - Some channels / Some countries
* 7 MHz (40m)
* 10.1 MHz (30m)
* 14 MHz (20m)
* 18 MHz (17m)
* 21 MHz (15m)
* 24.9 MHz (12m)
* 28 MHz (10m)
* 50 MHz (6m)
* 70 MHz (4m)
* 144 MHz (2m)
* 430 MHz (70cm)
* 1.2 GHz (23cm)
* 2.4 GHz (12cm)
* Some more above

# Localization i18n

If there are changes in pot/po files then, inside the meson "build" folder, do:

- `ninja gdx-pot` for pot file
- `ninja gdx-update-po` for po files

More info [here](https://mesonbuild.com/Localisation.html)