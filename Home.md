# Tables and maps
Six tables can be rendered as map, as part of their postgis geometry structure.
(1) **tr_countries_cou** table. This table contains a column for country order which corresponds to the order  which the wgeel follows to produce tables. It also contains the identification of the country as used by wgeel (ISO2-two letter names) and the ISO3 code (three letter names).

![map of countries sorted by order as used by wgeel](https://cloud.githubusercontent.com/assets/26055877/23749491/b2f443b4-04c8-11e7-8044-6637e2e5a9dc.PNG)
**ref.tr_countries_cou**

(2-3)  Eel managment unit (EMU) tables. **The tr_emu_emu** table contains a table of all eel management units (EMUs) as extracted from the wise layer. One EMU can be part of two countries (e.g. IE_Norw) in which case two lines will be present in the emu table, one for each country. Another table the **tr_emusplit_ems** adds more detail, as some EMUs can flow in two differents seas, or belong to different RBDs. For instance the Atlantic and the Mediterranean. For EU countries for which a wise layer was available, those will correspond to different lines and different polygon geometries.

![Map of the emu](https://cloud.githubusercontent.com/assets/26055877/23757651/b960a066-04e7-11e7-9912-5ad9eb7a0906.png)
**ref.tr_emu_emu**

![The tr_emusplit_ems showing divisions (in Red) in some of the emus](https://cloud.githubusercontent.com/assets/26055877/23750084/97e13cb4-04cb-11e7-8c9f-dcc1a55dad4c.png)
**ref.tr_emusplit_ems**

(4-5) ICES Areas (or FAO codes). The **tr_faoareas** was built using ICES division level, and the **ref.tr_ices_ecoregions** is also provided as it could provide a more suitable cut for wgeel. 

![ICES Ecoregions](https://cloud.githubusercontent.com/assets/26055877/23750764/c31b6866-04ce-11e7-8a97-7f3068061367.png)
**ref.tr_ecoregion**

![fao areas](https://cloud.githubusercontent.com/assets/26055877/23751170/656f63dc-04d0-11e7-9801-11d62c535a1b.png)
**ref.tr_faoarea**

(6) The series. The table contains the location of sampling, indicated as point so far. They can be used to perform calculations such as closest area from ICES or distance to the Sargasso (shown on the figure, see view for code)

![series according to distance to sargasso](https://cloud.githubusercontent.com/assets/26055877/23789744/74567906-057c-11e7-9086-fb854fc9dc37.png)
**datawg.t_series_ser**

# Data structure

The data corresponding to stock indicators, catch, aquaculture are stored in the **datawg.t_eelstock_eel** table.
The data corresponding to data series, e.g. time series of recruitment or silver eel production are stored in the **datawg.t_dataseries_dat** table.
The description of the series themselves (site, unit, type of effort...) are all stored in the **datawg.t_series_ser** table

![physical diagram v1.0](https://cloud.githubusercontent.com/assets/26055877/23749736/ebdc4b8a-04c9-11e7-8b19-9e54c07002b5.PNG)
**Physical Diagram for the dbeel database**
