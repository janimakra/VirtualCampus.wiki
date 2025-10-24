# VirtualCampus

## Virtuaalikoneen asetukset

[Virtuaalikoneen tarkemmat asetukset tästä tarvittaessa](https://github.com/Raision-seudun-koulutuskuntayhtyma/virtualCampus/wiki#virtualcampus)

Virtuaalikone toimii `vmnet2`-verkossa, jossa ei ole DNS-palvelua tai DHCP-palvelinta. Verkossa on NAT-palvelin, joka mahdollistaa internetin käyttämisen.

> :bulb: VMWaresta pitää valita erikseen verkkokortiksi Custom `vmnet2`, vaikka se on määritelty NAT-verkoksi. NAT-valinta käyttää alkuperäistä `vmnet8`-verkkoa.