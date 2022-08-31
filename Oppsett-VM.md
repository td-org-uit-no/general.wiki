# Oppsett Virtual Machine

Steg for steg hvordan sette opp en virtual machine på TD sine servere
<br/>
Ps. (Må ha bruker med sudo rettigheter på @foto.td.org.uit.no)

## 1. Lag en virtual machine

### Sett opp ny vm
<details>
    Gå til [server GUI](https://td-pve.td.org.uit.no/#v1:0:18:4:::::::)
    Logg inn med root og {PASSWD}

    1. Trykk på "Create VM" i øvre høyre hjørne
    2. General:
        - Node: td-pve-02
        - VM id: La stå!
        - Name: {navnPåVm}.td.org.uit.no
    3. OS:
        - ISO: Det operativ systemet ønsket. Om ingen preferanse ubuntu x.x
    4. System:
        - Ingen endring
    5. Hard Disk:
        -Disk Size: 100Gb(standard)
    6. CPU:
        - 4 cores
    7. Memory:
        - 4096(4Gb)
    8. Network:
        - VLAN Tag: 847
    9. Confirm:
        - Check "Start after"

Nå vil den nye VMen bootes opp og kan finnes i listen under serveren den ble opprettet med aliaset du ga den.
</details>

## Sett opp riktig konfigurasjon på VM

Trykk på VMen listet under serveren på venstre side, og trykk på "console", som gir oss tilgang på grafisk grensesnitt til VMen. Velg språk og keyboard layout.

#### Network connections

VMen har per np ikke noen internett eller ip siden den ikke er konfigurert i DNS protokollen til TD/IFI/UIT. Dette kan vi se ved at "DHCPv4" mangler ip adresse.

Logg inn på goto serveren

    $ ssh {bruker}@goto.td.org.uit.no
    $ {PASSWD}

Inne på serveren 
##### Finn Entry

<details>
Naviger til

    $ cd /home/bjorn/zones

Åpne

    $ sudo vi 129.242.219

Som vil se liknende det her ut

```c
63 ;broadcast
64      PTR     td3.net.uit.no.
65      PTR td-gsw.infra.uit.no. ; gateway

66      PTR pool8.td.org.uit.no.
        TXT "ASLAK BJOR <aslakbjordal@icloud.com>"

67      PTR prod.td.org.uit.no.
        TXT "Tromsostudentenes Dataforening"

73      PTR     thnetii-ilo.td.org.uit.no.
        TXT     "Fredrik Høisæther Rasch <fredrik.rasch@gmail.com>"
74      PTR     uithack.td.org.uit.no.
        TXT     "Tromsøstudentenes Dataforening <td@list.uit.no>"
```

Finn en entry som ikke er i bruk, det vil si et ledig tall av de vist på venstre siden, som vil representere din VM.

Sett inn en entry slik som gjort ellers i riktig plassering:

    ```c
    68      PTR     {NavnetPåVm}.td.org.uit.no.
            TXT     "{kort beskrivelse av VM eier} <Mail@tilEieravVM.no>"
    ```

Til slutt endre øverst til riktig dato+løpenummer på endringer gjort den datoen og lagre

    2022083106; serial # YYYYMMDDxx
    2022, 31.August, endring denne dagen #06

</details>

##### Reverse proxy

<details>

Naviger til

    $ cd /home/bjorn/zones

Åpne

    $ sudo vi td.org.uit.no

Som vil se liknende ut

```c
    berntsServer    A       129.242.219.118
                    TXT     "Bernt Julian Klevstad <berntjulian@gmail.com> +4795475440"

    BishServer      A       129.242.219.87
                    TXT     "Jan Ailo Nordsletta <ailonordsletta@gmail.com>"

    box             TXT     "Bjørn Johansen td@bjornj.no +4748237095"
                    A       129.242.219.80
    catbox          A       129.242.219.92
                    TXT     "Thomas Bye Nilsen <thomasbn94@gmail.com>"
    monitor.catbox  A       129.242.219.92
                    TXT     "Thomas Bye Nilsen <thomasbn94@gmail.com>"
```

Bla ned til der navnet du ga til serveren passer inn etter alfabetisk rekkefølge, og legg inn navnet på serveren din og den ip entryen du fant i det forrige fil, fks. 68 i vårt eksempel.

```c
{navnetPåDinServer} A       129.242.219.68
                    TXT     "{kort beskrivelse av VM eier} <Mail@tilEieravVM.no>"
```

Deretter endre løpenummer øverste slik som ble gjort i forrige dokument og lagre.

</details>

##### DHCP

<details>
Åpne

    $sudo vi /etc/home/bjorn/dhcpd.conf

som vil se liknende ut

```c
    subnet 129.242.219.0 netmask 255.255.255.224 {
        option routers                  129.242.219.1;
        option broadcast-address        129.242.219.31;

        host httpd.td.org.uit.no {
                hardware ethernet DA:41:0D:10:2B:9F;
                fixed-address 129.242.219.4;
        }

    host goto-ny.td.org.uit.no {
                hardware ethernet c8:1f:66:db:ad:70;
                fixed-address 129.242.219.8;
        }

        host goto-ny2.td.org.uit.no {
                hardware ethernet 36:44:d9:7f:9d:8c;
                fixed-address 129.242.219.8;
        }
```

Bla ned til der "subnet 129.242.219.XX" hvor XX er vil være det nærmeste verdien mindre enn entryen man fant i "129.242.129". I vårt tilfelle vil det være under subnet 129.242.129.64.

Legg inn en ny entry som korresponderer med ip addresse vi har tilegnet VMen og dens MAC addresse. Entryen skal legges i stigende rekkefølge innenfor subnettet slik

```c
subnet 129.242.219.64 netmask 255.255.255.192 {
        option routers              129.242.219.65;
        option broadcast-address        129.242.219.127;

    host pool8.td.org.uit.no {
        hardware ethernet DA:71:0E:B0:AE:EA;
        fixed-address 129.242.219.66;
    }
    host prod.td.org.uit.no {
        hardware ethernet 2E:41:7D:3E:50:3C;
        fixed-address 129.242.219.67;
    }
     host {navnetPåVm}.td.org.uit.no {
        hardware ethernet {MAC addresse};
        fixed-address 129.242.219.68;
    }

```

MAC addressen finnes på GUIen til goto serveren:
trykk på VMen du lagde->hardware->network device(dobbelt klikk)->MAC address.

Endre løpenummer her også og lagre.

</details>

##### Restart Services

Alle konfigurasjoner er gjort slik at VMen kan få en ip og ethernet. Det neste er da å restarte alle services som bruker config filene slik at endringene blir tatt i bruk

    $ sudo service isc-dhcp-server restart

    $ sudo rndc reload td.org.uit.no

    $ sudo rndc reload 219.242.129.in-addr.arpa.

VMen skal nå ha automatisk fått en ip addresse, som kan sees i konsollen vi sjekket i starten, og resten av oppsettet bør gå smertefritt. 

