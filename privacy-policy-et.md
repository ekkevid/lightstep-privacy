---
title: "Lightstep: privaatsuspoliitika"
lang: et
---

# Lightstep: privaatsuspoliitika

Kehtib alates: 18.12.2026. Versioon 0.3 (beeta). Äpi nõusolekuversioon `2026-12-13.1`.

## Kes me oleme

Lightstepi arendab ja haldab eraisik **Ekke Helm Oja**, Tallinn, Eesti ("mina"). Küsimused ja taotlused:
lightstep.support@gmail.com. Mina olen sinu andmete vastutav töötleja.

## Lühidalt

Sinu märkmed on sinu telefonis. Kui salvestad häälmärkme või kirjutad teksti ja oled selleks loa andnud,
saadetakse see tehisintellekti teenustele, mis teevad heli tekstiks ja sorteerivad mõtted. Kui palud, jagab
tehisintellekt ühe asja väikesteks sammudeks. Minu server
sinu märkmete sisu ei salvesta ega logi. Kontot pole vaja.

## Mida äpp sinu andmetega teeb

1. **Häälmärge.** Heli liigub minu serveri (Supabase) kaudu kõnetuvastusele (OpenAI), mis teeb sellest
   teksti. Kui oled eraldi lubanud kahe kõnetuvastuse võrdluse, läheb heli kuni 31.01.2027 ka
   ElevenLabsile. Minu server heli ei salvesta.
2. **Sorteerimine.** Tekst liigub minu serveri kaudu Anthropicu tehisintellektile (Claude), mis jagab
   selle toimetusteks, ostudeks, märkmeteks ja ideedeks ning leiab kuupäevad. Kui võrdlus on lubatud ja
   kaks kõnetuvastust said erineva teksti, läheb sorteerimisele kaasa ka teine tekst. Minu server teksti
   ei salvesta.

   **2b. Sammudeks jagamine.** Kui puudutad asja juures „Jaga väikesteks sammudeks“, liigub selle asja
   pealkiri ja lisainfo minu serveri kaudu Anthropicu tehisintellektile (Claude), mis pakub välja mõned
   väikesed sammud. Kaasa lähevad ka asja liik ja äpi keel, muud mitte: ei salvestust, sinu sõnu ega
   isikupärastamise vastuseid. See juhtub ainult sinu puudutusel ja ainult siis, kui oled lubanud märkmeid
   pilves töödelda, mitte kunagi automaatselt, ka mitte käsitsi lisatud asjadega. Sammud jäävad sinu
   telefoni. Minu server pealkirja, lisainfot ega samme ei salvesta.
3. **Toetuse märge.** Kui sorteerimine või sammudeks jagamine leiab tekstist mõtteid endale haiget teha
   või ohtu iseendale, saab äpp selle kohta ühe märke ja näitab abikontakte; sammudeks jagamisel samme siis
   ei lisata. See märge jääb ainult sinu telefoni. See ei ole
   hinnang ega diagnoos.
4. **Telefonis.** Märkmed, salvestused, sinu sõnad, kohad, isikupärastamise vastused, "Täna olen" ja
   äpi õpitud harjumused on ainult sinu telefonis. Neid ei saadeta minu serverisse ega ühelegi
   tehisintellektile. iCloudi sünkroonimist äpp praegu ei kasuta; telefoni enda varukoopia võib äpi
   andmed sisaldada vastavalt sinu iCloudi seadetele. Asukohta kasutatakse ainult telefonis, et leida
   kohti sinu lähedal. Kohale jõudmise meeldetuletus tuleb hilisemas versioonis.
5. **Minu serveris** hoitakse ainult:
   - päringuloendureid kuritarvituse vältimiseks: räsitud paigaldus-ID ja räsitud IP-aadress (IP räsitakse
     koos iga päev vahetuva salajase soolaga), igaüks tunniaknas;
   - Apple'i App Attesti võtme ID-d ja avalikku võtit, et kontrollida, et päring tuleb päris äpist;
   - tehnilisi logisid ilma sisuta: olek, kestus, suurused, veakoodid;
   - hostimisteenuse Supabase'i enda võrgulogisid iga päringu kohta: aeg, olek, kestus, äpi ja iOS-i
     versioon (user-agent) ning võrgu tasandil võib-olla IP-aadress. Märkmete sisu (heli ega tekst) neisse
     ei jõua. Neid hoitakse kuni 30 päeva.

## Tundlik info

Märkmetes võib olla infot sinu tervise, tunnete, pere, töö, raha või asukoha kohta. Selliseid andmeid
saadan tehisintellekti teenustele ainult sinu sõnaselge nõusoleku alusel, mille annad äpis enne esimest
saatmist. Linnukesed ei ole eelnevalt tehtud. Nõusoleku saad igal ajal tagasi võtta: **Seaded › Privaatsus**.
Pärast seda äpp midagi pilve ei saada, ka mitte varem ootele jäänud märkmeid; märkmed jäävad telefoni.

## Õiguslikud alused

- Märkmete töötlemine: teenuse osutamine sinu soovil (GDPR art 6 lg 1 p b) ja sinu sõnaselge nõusolek
  (art 9 lg 2 p a).
- Kahe kõnetuvastuse võrdlus: sinu eraldi nõusolek (art 6 lg 1 p a ja art 9 lg 2 p a), kuni 31.01.2027.
- Paigaldus-ID, IP-loendur, App Attest ja tehnilised logid: minu õigustatud huvi hoida teenus turvaline ja
  kuritarvitusteta (art 6 lg 1 p f).
- Beetakatsete loendurid telefonis: sinu nõusolek (art 6 lg 1 p a).

## Kellele andmed liiguvad

| Kes | Milleks | Kus |
|---|---|---|
| Supabase | server ja andmebaas | andmebaas Frankfurdis; serverifunktsioonid käivad sinule lähimas Supabase'i piirkonnas |
| OpenAI Ireland Ltd | kõnetuvastus | USA / globaalne |
| Anthropic Ireland, Limited | sorteerimine; sammudeks jagamine sinu puudutusel | USA / globaalne |
| ElevenLabs | kõnetuvastuse võrdlus, ainult eraldi nõusolekul kuni 31.01.2027 | USA |
| Apple | TestFlight ja App Store, Apple'i enda tingimuste järgi | — |

Need teenusepakkujad töötlevad andmeid minu nimel lepingu alusel. USA-sse edastatakse Euroopa Komisjoni
standardsete lepinguklauslite alusel ja ElevenLabsi puhul ka EL–USA andmekaitseraamistiku alusel. OpenAI ja
Anthropic ei kasuta API kaudu saadetud andmeid oma mudelite treenimiseks; ElevenLabsis on mudelite
treenimine meie kontol välja lülitatud.

## Kui kaua andmeid hoitakse

- **Telefonis:** kuni sa need kustutad (Seaded › Privaatsus › Kustuta kõik andmed) või äpi eemaldad.
  Tehtud ülesanded ja ostud kustuvad ise 7 päeva pärast tegemist, ülesanded koos sammudega. Aega saad
  muuta: Seaded › Hoia tehtud (7 päeva, 30 päeva või Ei kustuta). Häälmärge või tekst kustub koos
  viimase asjaga, mis sellest tehti. Häälmärge või tekst, millest asju veel pole tehtud, jääb nähtavale
  vaates Kõik, kuni sa selle kustutad.
- **Minu serveris:**
  - päringuloendurid (räsitud paigaldus-ID ja räsitud IP): kuni 2 tundi; beeta päevane koguloendur, milles
    pole ühtegi ID-d ega IP-d: kuni 2 päeva;
  - App Attesti võtmed: kuni 90 päeva pärast viimast kasutust;
  - tehnilised logid ilma sisuta: kuni 30 päeva.
- **Teenusepakkujate juures:** nende tingimuste järgi. OpenAI kõnetuvastus ei säilita sisu kuritarvituse
  logis. Anthropic kustutab sisendid ja väljundid oma tingimuste järgi kuni 30 päeva jooksul, välja arvatud
  siis, kui sisu märgitakse kasutustingimuste rikkumiseks (siis kuni 2 aastat). ElevenLabs: tema tingimuste
  järgi.

## Sinu õigused

Sul on õigus oma andmetega tutvuda, neid parandada, kustutada, piirata, üle kanda ja esitada vastuväiteid.
Enamikku saad teha äpis endas:

- **Ekspordi minu andmed** (Seaded › Privaatsus): JSON-fail ja loetav tekstifail jagamislehel.
- **Kustuta kõik andmed** (Seaded › Privaatsus): kustutab telefonist märkmed, salvestused, sõnad, kohad,
  isikupärastamise, beetalogi ja nõusolekud ning teeb uue paigaldus-ID.
- Serveris on ainult räsitud loendurid ja App Attesti võti. Kui tahad nende kohta küsida, saada mulle oma
  paigaldus-ID (Seaded › Privaatsus, "Kopeeri").

Vastan ühe kuu jooksul. Kaebuse saad esitada Andmekaitse Inspektsioonile ([www.aki.ee](https://www.aki.ee)).

## Vanus

Beeta on mõeldud 18-aastastele ja vanematele.

## Oluline

Lightstep on igapäevaelu korraldamise abivahend. See ei ole meditsiiniline teenus ega asenda spetsialisti
abi. Kui sul on raske, leiad abikontaktid äpist (Seaded › Abi).

## Muudatused

Olulistest muudatustest teatan äpis enne nende kehtima hakkamist; nõusolekut küsitakse siis uuesti.
