<p align="center">
  <b>Mapas sin conexión de LiteDash</b><br>
  <i>LiteDash offline maps</i><br><br>
  <a href="https://github.com/IrvingGuerra/litedash">LiteDash</a> ·
  <a href="https://litedash.dev/">litedash.dev</a> ·
  <a href="https://litedash.dev/en/">English</a>
</p>

<p align="center">
  <a href="https://ko-fi.com/irvingguerradev"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apóyame en Ko-fi"></a>
</p>

Paquetes de mapa por estado o región para [LiteDash](https://github.com/IrvingGuerra/litedash), el launcher para
pantallas Android de auto. **Este repo no tiene la app**: solo los datos que la app baja cuando eliges tu estado en
Ajustes, publicados en sus [Releases](https://github.com/IrvingGuerra/litedash-maps/releases).

Cada región trae tres archivos:

| Archivo | Qué es |
| --- | --- |
| `<región>.pmtiles` | El mapa ([PMTiles v3](https://github.com/protomaps/PMTiles), esquema [OpenMapTiles](https://openmaptiles.org/), zooms 12–14): calles, agua, parques, edificios y nombres |
| `<región>.ldm` | Las calles para calcular rutas sin internet (sentido, tipo de vía, velocidad, vueltas prohibidas) |
| `<región>.srch` | El índice para buscar calles, colonias, localidades y lugares sin internet |

Se arman a partir de los extractos de [Geofabrik](https://download.geofabrik.de/) con
[Planetiler](https://github.com/onthegomap/planetiler) y los scripts de LiteDash. Hoy: **México** (32 estados),
**Estados Unidos** (50 estados, Washington D. C. y Puerto Rico), **Canadá** (10 provincias y 3 territorios),
**Colombia** (33 departamentos), **Ecuador** (24 provincias), **Perú** (24 departamentos y el Callao), **Chile** (16 regiones), **Argentina** (23 provincias y la Ciudad de Buenos Aires), **Venezuela** (23 estados, Caracas y las Dependencias Federales), **Bolivia** (9 departamentos), **Paraguay** (17 departamentos y Asunción), **Nicaragua** (17), **Costa Rica** (7 provincias), **El Salvador** (14 departamentos), **Brasil** (26 estados y el Distrito Federal), **España** (sus 50 provincias, con Baleares y Canarias, Ceuta y Melilla) e **Italia** (20 regiones). Desde LiteDash 1.5.19: **Panamá** (10 provincias y 4 comarcas), **Honduras** (18 departamentos), **República Dominicana** (31 provincias y el Distrito Nacional), **Pakistán** (4 provincias, Islamabad, Azad Cachemira y Gilgit-Baltistán), **Bosnia y Herzegovina** (sus dos entidades y Brčko), **Irán** (31 provincias), **Serbia** (24 distritos y Belgrado), **Marruecos** (12 regiones), **Malasia** (13 estados y 3 territorios federales), **Emiratos Árabes Unidos** (7 emiratos), **Arabia Saudita** (13 regiones), **Argelia** (68 wilayas), **Tailandia** (76 provincias y Bangkok), **Rumania** (41 distritos y Bucarest), **Grecia** (13 regiones), **Turquía** (81 provincias), **Filipinas** (18 regiones), **Ucrania** (27 regiones), **Australia** (6 estados y 2 territorios), **India** (28 estados y 8 territorios), **Polonia** (16 voivodatos), **Omán** (11 gobernaciones), **Hungría** (19 condados y Budapest), **Portugal** (18 distritos, Azores y Madeira), **Túnez** (24 gobernaciones), **Sudáfrica** (9 provincias), **Francia** (las 13 regiones metropolitanas), **Alemania** (16 estados), **Rusia** (sus 83 sujetos federales), **Guatemala** (sus 22 departamentos), **Uruguay** (sus 19 departamentos), el **Reino Unido** (las 9 regiones de Inglaterra, Escocia, Gales e Irlanda del Norte), **Jordania** (12 gobernaciones), **Egipto** (27 gobernaciones), **Camerún** (10 regiones), **Lituania** (10 condados), **Qatar** (8 municipios), **Eslovaquia** (8 regiones), **Suecia** (21 condados), **Indonesia** (38 provincias), **Austria** (9 estados), **Chequia** (14 regiones), **Kuwait** (6 gobernaciones), **Baréin** (4 gobernaciones), **Irak** (19 gobernaciones), **Letonia** (35 municipios y 7 ciudades), **Estonia** (15 condados), **Georgia** (9 regiones, Tiflis, Adjaria, Abjasia y Osetia del Sur), **Azerbaiyán** (78 distritos y ciudades), **Armenia** (10 provincias y Ereván), los **Países Bajos** (12 provincias), **Bélgica** (10 provincias y Bruselas), **Suiza** (26 cantones), **Israel** (6 distritos), **Nueva Zelanda** (16 regiones y las islas Chatham), **Kazajistán** (17 provincias, Astaná, Almatý, Shymkent y Baikonur), **Uzbekistán** (12 provincias, Taskent y Karakalpakistán), **Bulgaria** (28 provincias), **Croacia** (20 condados y Zagreb), **Andorra** (7 parroquias), **Palestina** (16 gobernaciones de Cisjordania y Gaza), **Singapur** (todo el país), **Belarús** (6 provincias y Minsk), **Líbano** (9 gobernaciones), **Vietnam** (34 provincias) y **Antigua y Barbuda** (6 parroquias, Barbuda y Redonda). ¿Falta tu país? Pídelo desde LiteDash o abre un issue.

---

Offline map packages per state or region for [LiteDash](https://github.com/IrvingGuerra/litedash), the launcher for
Android car head units. **This repo doesn't hold the app**, only the data the app downloads when you pick your
region, published in [Releases](https://github.com/IrvingGuerra/litedash-maps/releases). Each region has a map
(`.pmtiles`), the streets for offline routing (`.ldm`) and an offline search index (`.srch`). Available today:
**Mexico** (32 states), the **United States** (50 states, Washington, D.C. and Puerto Rico), **Canada** (10 provinces
and 3 territories), **Colombia** (33 departments), **Ecuador** (24 provinces), **Peru** (24 departments and Callao), **Chile** (16 regions), **Argentina** (23 provinces and the City of Buenos Aires), **Venezuela** (23 states, Caracas and the Federal Dependencies), **Bolivia** (9 departments), **Paraguay** (17 departments and Asunción), **Nicaragua** (17), **Costa Rica** (7 provinces), **El Salvador** (14 departments), **Brazil** (26 states and the Federal District), **Spain** (its 50 provinces, including the Balearic and Canary Islands, Ceuta and Melilla) and **Italy** (20 regions). From LiteDash 1.5.19: **Panama** (10 provinces and 4 comarcas), **Honduras** (18 departments), the **Dominican Republic** (31 provinces and the National District), **Pakistan** (4 provinces, Islamabad, Azad Kashmir and Gilgit-Baltistan), **Bosnia and Herzegovina** (its two entities and Brčko), **Iran** (31 provinces), **Serbia** (24 districts and Belgrade), **Morocco** (12 regions), **Malaysia** (13 states and 3 federal territories), the **United Arab Emirates** (7 emirates), **Saudi Arabia** (13 regions), **Algeria** (68 provinces), **Thailand** (76 provinces and Bangkok), **Romania** (41 counties and Bucharest), **Greece** (13 regions), **Turkey** (81 provinces), the **Philippines** (18 regions), **Ukraine** (27 regions), **Australia** (6 states and 2 territories), **India** (28 states and 8 union territories), **Poland** (16 voivodeships), **Oman** (11 governorates), **Hungary** (19 counties and Budapest), **Portugal** (18 districts, the Azores and Madeira), **Tunisia** (24 governorates), **South Africa** (9 provinces), **France** (the 13 metropolitan regions), **Germany** (16 states), **Russia** (its 83 federal subjects), **Guatemala** (its 22 departments), **Uruguay** (its 19 departments), the **United Kingdom** (the 9 regions of England, Scotland, Wales and Northern Ireland), **Jordan** (12 governorates), **Egypt** (27 governorates), **Cameroon** (10 regions), **Lithuania** (10 counties), **Qatar** (8 municipalities), **Slovakia** (8 regions), **Sweden** (21 counties), **Indonesia** (38 provinces), **Austria** (9 states), **Czechia** (14 regions), **Kuwait** (6 governorates), **Bahrain** (4 governorates), **Iraq** (19 governorates), **Latvia** (35 municipalities and 7 cities), **Estonia** (15 counties), **Georgia** (9 regions, Tbilisi, Adjara, Abkhazia and South Ossetia), **Azerbaijan** (78 districts and cities), **Armenia** (10 provinces and Yerevan), the **Netherlands** (12 provinces), **Belgium** (10 provinces and Brussels), **Switzerland** (26 cantons), **Israel** (6 districts), **New Zealand** (16 regions and the Chatham Islands), **Kazakhstan** (17 regions, Astana, Almaty, Shymkent and Baikonur), **Uzbekistan** (12 regions, Tashkent and Karakalpakstan), **Bulgaria** (28 provinces), **Croatia** (20 counties and Zagreb), **Andorra** (7 parishes), **Palestine** (16 governorates of the West Bank and Gaza), **Singapore** (the whole country), **Belarus** (6 regions and Minsk), **Lebanon** (9 governorates), **Vietnam** (34 provinces) and **Antigua and Barbuda** (6 parishes, Barbuda and Redonda).

## Atribución y licencia · Attribution and license

- Datos del mapa © [colaboradores de OpenStreetMap](https://www.openstreetmap.org/copyright), disponibles bajo la
  [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Map data © OpenStreetMap
  contributors, available under the ODbL 1.0.
- Esquema de teselas © [OpenMapTiles](https://openmaptiles.org/) ([CC-BY 4.0](https://github.com/openmaptiles/openmaptiles/blob/master/LICENSE.md)).
- Las bases de datos de este repo se comparten bajo la misma ODbL 1.0 (ver [LICENSE.md](LICENSE.md)).
