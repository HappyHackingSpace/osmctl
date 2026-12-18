# osmctl

[English](README.md) · Kurmancî

**OpenStreetMap ji termînalê.** Amûrek ji bo xwendina nexşeyê, lêgerîna tê de, guhertina wê û beşdarîkirina ji nû ve ji wê re.

```sh
osmctl find amenity=drinking_water --in "Diyarbakır"   # search
osmctl tag node/2187164523 opening_hours="Mo-Sa 08:00-20:00"
osmctl diff                                              # review
osmctl push -m "Add opening hours from survey" --source survey   # contribute
```

Amûrên din ên rêza fermanê yên OSMê her yek karekî tenê digirin ser xwe: osmium pelan bi rê ve dibe, Overpass û Nominatim APIyên webê ne, û ji bo guhertinê JOSM pêwîst e. osmctl van hemûyan li pişt navrûyeke yekgirtî datîne:

| | |
|---|---|
| **Xwendin** | element, dîroka tevahî, changeset bi gotûbêjên wan, bikarhêner, daneyên xav ên nexşeyê |
| **Lêgerîn** | lêgerîna tagan li nêzî xalekê, di qutiyekê de an li cihekî binavkirî; Overpass QL a xav; geocoding û reverse geocoding |
| **Guhertin** | herikîneke karê wekî gitê: tag, node, way, livandin û jêbirinan stage bike, diffê binirxîne, li şaşiyan kontrol bike, changesetekê atomîk push bike |
| **Beşdarî** | notên nexşeyê biafirîne, şîrove bike, bigire û ji nû ve veke; li ser changesetan şîrove bike |
| **Xebata offline** | extractên herêmî dakêşe, pelên `.osm.pbf` binirxîne, taybetmendiyan li gorî tag an deverê derxe |
| **Entegrasyon** | her ferman `text`, `json`, `xml` an `geojson` çap dike, amade ji bo `jq`, QGIS, JOSM an skrîptên te |

## Sazkirin

Bi Go 1.27 an nûtir:

```sh
go install github.com/happyhackingspace/osmctl/cmd/osmctl@latest
```

An ji [rûpela releaseyan](https://github.com/happyhackingspace/osmctl/releases) binaryekê ji bo Linux, macOS an Windows dakêşe. Arşîv rûpelên manê (`docs/man`) û temamkirinên shellê ji bo bash, zsh û fish (`completions/`) jî dihewînin; `osmctl completion --help` nîşan dide ka wan çawa saz bikî.

## Gereke bilez

```sh
# Read
osmctl get node/1                                  # the first node ever mapped
osmctl get w50637691 --full -o geojson > gate.geojson
osmctl history n1
osmctl changeset list --user "Some Mapper"
osmctl browse w42                                  # open it on openstreetmap.org

# Search
osmctl geocode "Hevsel Gardens"
osmctl reverse 37.9144,40.2306
osmctl find amenity=cafe --near 37.9144,40.2306 --radius 500
osmctl find tourism=museum --in "Berlin" -o geojson > museums.geojson
osmctl query -f my-query.overpassql

# Notes
osmctl note list --near 37.9144,40.2306 --radius 2000
osmctl note create --at 37.9144,40.2306 -m "This bakery closed; it is a pharmacy now."

# Edit (practice on the sandbox first: --server dev)
osmctl auth login
osmctl tag node/123 wheelchair=yes fixme-
osmctl add node --at 37.9144,40.2306 amenity=bench backrest=yes
osmctl status
osmctl diff
osmctl check
osmctl push -m "Add bench and wheelchair access from survey" --source survey

# Offline
osmctl data download turkey
osmctl data info turkey-latest.osm.pbf
osmctl data filter turkey-latest.osm.pbf amenity=drinking_water -o geojson > water.geojson
```

## Belge

- [Destpêk](docs/getting-started.md): element, server, formatên derketinê
- [Rastkirin](docs/authentication.md): têketin, token, CI, instanceyên li cem xwe hostkirî
- [Lêgerîn](docs/searching.md): `find`, `query`, `geocode` û `reverse`
- [Guhertin](docs/editing.md): herikîna karê stage, diff û push, nakokî, pratîka baş
- [Not](docs/notes.md): ragihandin û çareserkirina pirsgirêkan
- [Daneyên herêmî](docs/local-data.md): extract, pelên `.osm.pbf` û veguherandin
- [Referansa fermanan](docs/commands/osmctl.md): her ferman û flag, ji kodê hatiye çêkirin

Her ferman xwe bi xwe jî belge dike: `osmctl <command> --help`.

## Mîheng

osmctl pelekî mîhengê naxwaze. Ev guherbarên jîngehê pêşdanasînên wê diguherînin:

| Guherbar | Armanc |
|---|---|
| `OSMCTL_SERVER` | servera pêşdanasînê: `osm` (production), `dev` (sandbox) an URLyek |
| `OSMCTL_TOKEN` | tokena gihîştinê ya OAuth 2.0, ji bo CI û makîneyên bê keychain |
| `OSMCTL_CLIENT_ID` | ida sepana OAuth ji bo servera dev an instanceyeke li cem xwe hostkirî (openstreetmap.org rasterast dixebite) |
| `OSMCTL_OVERPASS_URL` | instanceyeke din a Overpass |
| `OSMCTL_NOMINATIM_URL` | instanceyeke din a Nominatim |
| `OSMCTL_API_URL` | URLya bingehîn a APIyê biguherîne |
| `OSMCTL_STAGE_DIR` | guhertinên stagekirî li ku têne hilanîn |

## Nexşekirina bi berpirsiyarî

OpenStreetMap ji aliyê mirovan ve, ji bo mirovan tê guhertin. osmctl guhertinê bilez dike, ji ber vê yekê:

- **Li ser sandboxê pratîk bike.** `--server dev` her fermanê ber bi [servera pêşxistinê](https://master.apis.dev.openstreetmap.org) ve dibe, ku li wir tiştê tu dikî bandorê li nexşeya rastîn nake.
- **Şîroveyeke changesetê ya bikêr binivîse.** Bibêje te çi guherand û çima, û `--source` a xwe bi nav bike.
- **Guhertinên bi komî û bi skrîptê pêşî gotûbêjê dixwazin.** [Automated Edits code of conduct](https://wiki.openstreetmap.org/wiki/Automated_Edits_code_of_conduct) bişopîne. osmctl berî push kirina changesetên mezin te hişyar dike.
- **Rêz li servîsan bigire.** Nominatim û Overpass ji aliyê dilxwazan ve têne xebitandin. osmctl xwe dide nasîn, bi nezaket ji nû ve diceribîne û qet queryan bi hev re naxebitîne; ji kerema xwe barên giran bi skrîptê li hember instanceyên giştî nexebitîne.

## Beşdarî

Raporên bugan, raman û pull request bi kêfxweşî têne pêşwazîkirin. Li [CONTRIBUTING.md](CONTRIBUTING.md) binêre. Pirsgirêkên ewlehiyê bi taybetî ragihîne, wekî ku di [SECURITY.md](SECURITY.md) de hatiye ravekirin.

## Lîsans

osmctl bi [lîsansa MIT](LICENSE) e. Daneyên nexşeyê © [beşdarên OpenStreetMap](https://www.openstreetmap.org/copyright) in, di bin [Open Database License](https://opendatacommons.org/licenses/odbl/) de berdest in.

Ji aliyê [Happy Hacking Space](https://github.com/happyhackingspace) ve hatiye çêkirin.
