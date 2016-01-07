## Climate impact of harvested wood

![system](https://www.lucidchart.com/publicSegments/view/52a1774e-7722-4ebf-8e1a-e8fc6837bfee/image.png)
### Key Findings

+ Harvested wood in California resulted in avoided emissions of XXX MMTCO2e
+ Logging residuals not used in bioenergy production contributed emissions of XXX MMTCO2e
+ Un-utilized slash from non-commercial management activities on National Forest System lands contributed emissions of XXX MMTCO2e
+ Forest Inventory and Analysis re-sample data has been used in the southeast to quantify removals resulting from non-commercial management activity and could be used for this purpose in California
+ The [Prescribed Fire Information Reporting System](https://ssl.arb.ca.gov/pfirs/) (PFIRS) may be a usefull tool in quantifying emissions from pile burns and prescribed fire. However, at this time it is not a requirement for California Air Quality Management Districts to report emissions through this system, and thus it is not comprehensive. It is a requirment that prescribed fires and pile burns on National Forest System Lands are reported through PFIRS. It is not possible at this point to associate burns in PFIRS with commercial harvest activities.

### Wood Displacement Factors
Wood harvested from California's forests is used in construction, landscaping and consumer products. In all of its applications, a range of other products can be used in place of wood. For example, in residential construction, precast concrete and structural steel framing are competitive alternatives to wood. The choice of materials used in construction has a profound impact on GHG emissions from the construction sector. This impact can be expressed as a displacement factor (DF). A displacement factor quantifies the amount of emissions reduction achieved per unit of wood used. A [meta analysis](https://docs.google.com/uc?id=0B9-9Vlx0SkkFNjVGU0NrTm9HZ3M&export=download) conducted by Rodger Sathre and Jenifer O'Connor (2010) compared empirical analysis from 21 international studies and found an average emissions reduction of 2.1 tons of carbon (3.9 t CO2e) per ton of dry wood used. Studies ranged substantially around the average, the authors found that the majority of published displacement factors ranged between 1 and 3 tC/t dry wood. The displacement factors published in Sathre and O'Connor (2010) and used in this analysis include the following sources emissions reduction:

1. **Reduced emissions from manufacturing:** Wood products require total energy than than manufacturing most alternative materials.
2. **Avoided process emissions:** Wood-alternatives such as cement have substantial CO2 emissions associated with production.
3. **Carbon storage in products:** Carbon in harvest wood was drawn from the atmosphere through photosynthesis and will remain fixed through the useful life of the wood product.
4. **Carbon storage in forests:** Forests producing wood continue to grow. It is assumed that forests producing wood in California are managed to sustain forest growth (not converted to non-forest land uses).
5. **Avoided fossil fuel emissions due to bioenergy substitution:** Logging and milling residuals used to produce energy avoid emissions from fossil energy sources in the energy sector.
6. **Carbon dynamics in landfills:** A fraction of carbon in wood deposited in landfills post use remains in semi-permanent storage. The remainder is converted to methane through biological decomposition in the landfill. Capture and use of the methane as an energy source, in turn reduces emissions from fossil energy sources.


### Displacement Factors Applied to Timber Products Output
To evaluate the climate impact of harvested wood in California I use harvested roundwood estimates from the [Timber Products Output (TPO)](http://srsfia2.fs.fed.us/php/tpo_2009/tpo_rpa_int1.php) database. We use two estimates of the DF applied to the harvested wood reported in the TPO based on weather logging residuals are used in bioenergy or left in the woods to decompse or burn. 
![flow](https://www.lucidchart.com/publicSegments/view/fb78eea4-7fba-4a78-8e98-25fdd66a3df2/image.png)

### Emissions from non-commercial management residuals
*Note: Residues from non-commercial management activities are assumed to be small in comparison with logging residues. In addition, there is presently no empirical data available. As such, estimating these volumes has not been prioritied. I have attempted to provide an estimate for public lands in the National Forest System.  
The TPO in California does not report wood volume produced from non-commercial management activities. This includes management activities such as pre-commercial thinning, sanitation thinning, and fuels reduction thinning. To estimate the volume of material produced from these activities we use the following sources:

1. **Public lands:** The USFS Forest Service Activity Tracking System (FACTS) reports management activities conducted on National Forest System Lands. To ensure estimates of biomass volume using FACTS are not duplicative of reported volume in the TPO a series of filters are applied to the FACTS attributes to identify only non-commercial management activities.
2. **Private industrial timber lands:** CalFIRE's [Forest Practice Geographical Information System](http://www.calfire.ca.gov/resource_mgt/resource_mgt_forestpractice_gis). **TODO**


#### Forest Service Activity Tracking System (FACTS)
Data from TPO does not account for forest management activities that do not result in commercial products (timber sales, biomass sales). The USFS [reports](http://data.fs.usda.gov/geodata/edw/datasets.php?dsetParent=Activities) Hazardous Fuels Treatment (HFT) activities as well as Timber Sales (TS) derived from the FACTS database. We use these two data sets to estimate the number of acres treated that did not produce commercial material (sawlogs or biomass) and where burning was not used. The first step is to eliminate all treatments in the HFT data set that included timber sales. We accomplish this by eliminating all rows in the HFT data set that have identical `FACTS_ID` fields in the TS dataset. We further filter the HFT dataset by removing any planned but not executed treatments (`nbr_units1 >0` below -- `nbr_units1` references `NBR_UNITS_ACCOMPLISHED` in the USFS dataset, see metadata for HFT [here](http://data.fs.usda.gov/geodata/edw/edw_resources/meta/S_USA.Activity_HazFuelTrt_PL.xml)), and use text matching in the 'ACTIVITY' and 'METHOD' fields to remove any rows that contain reference to 'burning' or 'fire'. Finally, we remove all rows that that reference 'Biomass' in the method category as it is assumed that this means material was removed for bioenergy.We use a range of 10-35 BDT/acre to convert acres reported in FACTS to volume. The following table presents descriptive statistics for estimates of residual unutilized wood biomass on an annual basis in million cubic feet.

|       |   nf_ncmr |    nf_lr |   opriv_lr |    fi_lr |   opub_lr |
|:------|----------:|---------:|-----------:|---------:|----------:|
| count |  11       |  4       |     4      |  4       |   4       |
| mean  |  12.0194  | 17.7     |    28.95   | 66.425   |   2.4     |
| std   |   4.68948 |  5.07346 |    16.1593 |  6.07639 |   1.79444 |
| min   |   2.37421 | 11.2     |    11.2    | 59.6     |   0.3     |
| 25%   |   8.92407 | 15.025   |    19.525  | 62.225   |   1.275   |
| 50%   |  13.3557  | 18.5     |    27.75   | 66.85    |   2.5     |
| 75%   |  14.5349  | 21.175   |    37.175  | 71.05    |   3.625   |
| max   |  17.8532  | 22.6     |    49.1    | 72.4     |   4.3     |

**TODO**
- [x] Public lands non-commercial management residuals 
- [ ] Private land non-commercial management residuals
- [x] Public lands logging residuals
- [x] Private lands logging residuals

