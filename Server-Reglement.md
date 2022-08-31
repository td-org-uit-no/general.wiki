# Reglement for servere plassert hos Tromsøstudentenes Dataforening(TD)

_Endret: 2021-04-09_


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



## §1 Generell informasjon
Reglementet for servere plassert hos Tromsøstudentenes Dataforening(TD) gjelder for alt utstyr i TDs besittelse, både eid av TD selv, og av privatpersoner og organisasjoner som benytter seg av TDs infrastruktur.

### Kontaktinformasjon
#### Teknisk Ansvarlig
- Joakim Aalstad Alslie
    - Tlf: 91315181
    - Mail: Jal029@uit.no
- Bjørn Johansen
    - Tlf: 48237095
    - Mail: bjorn.l.johansen@uit.no

#### TDs styre
- Mail: td@list.uit.no


## §2 Protokoller og standarder
### DNS
- TDs DNS-soner td.org.uit.no og 219.242.129.IN-ADDR.ARPA. reguleres av TDs DNS-server(e).
    - Det kan på forespørsel delegeres undersoner av td.org.uit.no.
    - Gjeldende autorativ DNS-server goto.td.org.uit.no(129.242.219.9) og slaveserver opereres av UiT(i skrivende stund benoni.uit.no)
- Ved manuelt oppsett skal følgende servere brukes(i prioritert rekkefølge): 129.242.9.253, 129.242.4.254

### NTP
- UiT opererer to separate NTP-tjenere som synkroniseres mot GPS, disse distribueres av TD via DHCP til utstyr tilkoblet TDs nettverk. For manuelt oppsett kan følgende tjenere brukes: 129.242.4.240(ntp.uit.no), 129.242.4.241(ntp-public.uit.no)
		

### ICMP
- Alle maskiner som plasseres hos TD skal være satt til å svare på ICMP Echo/Reply(i henhold til RFC1122 3.2.2.6) på all

### IP
- TD administrerer et IPv4 adresserom bestående av 129.242.219.0/25 og vil erverve IPv6-adresserom i nær fremtid.
    - Det er forbudt å ta i bruk andre adresser på grensesnitt tilknyttet TDs nettverk enn de man har fått tildelt/avtalt med teknisk ansvarlige hos TD.


### Begrensninger
- Følgende protokoller og programvare er ikke tillatt å kjøre hos TD:
    - Egne DNS-servere
    - IRC-servere
    - NTP-servere
    - E-post-servere
    - RDP-servere

- TDs servernett er omfattet av UiT og Uninetts grenseaksesslister og Uninett/Nordunets DDoS-beskyttelse. Medlemmer av TD forplikter seg til enhver tid å respektere disse, og det vil ikke være aktuelt å åpne opp i disse på grunnlag av ønsker fra TD.

- TDs nettverk, utstyr og infrastruktur er en delt ressurs, og det forventes av brukere av dette viser skjønn og hensyn ovenfor andre brukere. Dette vil si at applikasjoner og bruk som skaper hinder eller brudd for andre bør unngås.Dersom det oppstår situasjoner der utstyr eller applikasjoner skaper problemer, vil ansvarlig eier bli kontaktet for å rette problemet. Det forventes at ansvarlig eier retter seg etter forslag og pålegg fra teknisk ansvarlig hos TD.

- Utstyr plassert i TDs infrastruktur er i utgangspunktet ment for personlig benyttelse for TDs medlemmer. Videreformidling av tilgang til utstyr til tredjepart i form av brukernavn/passord og lignende skal ikke foregå.

## §3 Oppsett av utstyr
- Alt utstyr som plasseres i TDs nettverk skal(med mindre annet er avtalt):
    - Settes opp med DHCP for adressetildeling
	- Dersom utstyret eller på grunn av tjenestens art ikke støtter eller har mulighet til adressetildeling via DHCP, må dette avtales med teknisk ansvarlige hos TD i forkant av utplassering/idriftsettelse.
    - Settes opp til å svare på ICMP echo/reply for alle adresser tildelt av TD
    - Merkes med hostname, eiers/ansvarliges navn, telefonnummer og e-postadresse.
    - Være avklart med teknisk ansvarlig før innplassering, og utstyr som fjernes skal meldes fra til teknisk ansvarlig, slik at dette kan fjernes fra administrative systemer og driftsdokumentasjon.
- TD forbeholder seg retten til å nekte innplassering av utstyr som ikke møter de kravene som stilles til utstyr som skal plasseres i TDs infrastruktur.
    - Dette ombefatter utstyr som:
	- Er brannfarlig eller mangler deler for å fungere som normalt
	- Tilsynelatende misligholdt eller skittent utstyr
	    - Kan medføre en sikkerhetsrisiko som følge av manglende sikring av operativsystem og programvare
	- Bruk av TDs infrastruktur er å regne som et privilege, og misbruk av denne kan medføre frakobling eller fjerning av utstyr og/eller server.
	    - Delt infrastruktur som strøm, nettverk og regnekraft må brukes med tanke på felleskapet. Utstrakt utnyttelse av ressursene som medfører ulempe for andre, vil kunne medføre sanksjoner eller frakobling.

## §4 Ansvarforhold
- Eiere av servere(både fysiske og virtuelle) er selv ansvarlig for sikkerhetskopi av sine data. TD er ikke ansvarlig for tap av data eller utstyr, uavhengig av årsak.
- Servere skal sikres fra å gi uvedkommende tilgang, både fysisk og via nettverk. Eiere er selv ansvarlig for sikring, og manglende sikring eller avdekking av sikkerhetshull som kan sette driften av TD eller omkringliggende tjenester i fare er grunnlag for midlertidig eller permanent fjerning av maskinen fra TDs infrastruktur.
- Enhver som plasserer sin server hos TD er selv jurisk ansvarlig for trafikk til og fra serveren, data som er lagret på denne, og hva den brukes til.
- TD vil i utgangspunktet etterkomme forespørsler fra myndigheter om tilgang til, eller informasjon om utstyr som er plassert hos TD. Det antas at gjeldende myndighet er ansvarlig for avklaringer rundt informasjonsutlevering, og eventuelle forhold mellom nevnte myndighet og eier er å anse som en sak mellom disse to parter.

- Teknisk ansvarlige har i utgangspunktet taushetsplikt om forhold som kan ramme tap av personvern, omdømme eller andre forhold.

## §5 Sanksjoner og mislighold
- Ved manglende etterkommelse av krav beskrevet i §3, vil utstyr kunne midlertidig eller permanent kobles fra TDs infrastruktur og fjernes, og dersom eier ikke melder seg innen rimelig tid, så vil utstyret bli lagret og til slutt tilfalle TDs eie.
