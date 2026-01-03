# Datasets

## House prices

### Sept 2017

[sept-2017.csv](https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads)

	"{582D0637-9A94-8F22-E053-6C04A8C01BAC}",	guid
	"299995",																	price
	"2017-03-31 00:00",												date
	"IG11 0WN",																postcode
	"F",																			"D" detached, "S" semi-detached, "T" terraced, "F" flat, "O" other
	"Y",																			New build "Y", not new build "N"
	"L",																			freehold "F", leasehold "L"
	"SANDY HOUSE, 1",													paon (primary addressable object name)
	"FLAT 27",																saon (secondary addressable object name)
	"SACKETT ROAD",														street
	"",																				locality
	"BARKING",																town/city
	"BARKING AND DAGENHAM",										district
	"GREATER LONDON",													county
	"A",																			?
	"D"																				?
	

## Geography

### Postcode to census lookup

[PCD_OA21_LSOA21_MSOA21_LAD_NOV25_UK_LU](https://geoportal.statistics.gov.uk/datasets/c4f84c38814d4b82aa4760ade686c3cc/about)

	pcd7					7 letter postcode
	pcd8					8 letter postcode
	pcds
	dointr
	doterm
	usertype
	oa21cd				Output area code
	lsoa21cd			LSOA code
	msoa21cd			MSOA code
	ladcd					LAD code
	lsoa21nm			LSOA name
	msoa21nm			MSOA name
	ladnm					LAD name
	ladnmw				LAD Welsh name

### GeoJSON

[Lower_Layer_Super_Output_Areas_December_2011_Super_Generalised_Clipped__Boundaries_in_England_and_Wales.geojson](http://geoportal.statistics.gov.uk/datasets/da831f80764346889837c72508f046fa_3?geometry=-2.231%2C53.056%2C-2.088%2C53.074#)

### ONS 

/OpenGeography/CTRY_DEC_2024_UK_BSC

ONS codes:
	BFC		Boundary, Full Clipped.					Full-resolution boundaries clipped to the coastline (Mean High Water mark).
	BFE		Boundary, Full Extent. 					Full-resolution boundaries, not generalized, extending to the full extent of the UK.
	BGC		Boundary, Generalised Clipped.	Generalized to 20m and clipped to the coastline.
	BSC		Boundary, Super Ceneralised. 		Generalized to 200m and clipped to the coastline.
	BUC		Boundary, Ultra Ceneralised. 		Generalized to 500m and clipped to the coastline.


## Population

### General election results summary

general-election-2015-results-summary.csv

	ons_id	
	ons_region_id	
	constituency_name	
	county_name	
	region_name	
	country_name	
	result	
	first_party	
	second_party	
	electorate	
	majority	

### Education

2021 census

-	TS067-2021-census-education-output-area.csv
	- by output area (lowest level of census, 100-625 people, there are 188,880 of them)

- TS067-2021-census-education-lsoa.csv
	- by LSOA (1000-3000 people)

### Population density

https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/datasets/lowersuperoutputareapopulationdensity

- sapelsoapopulationdensity20222024.xlsx						mid 2024
- SAPE19DT11-mid-2016-lsoa-population-density.xls		mid 2016

2021 census

- RM204-2021-census-num-dewllings-by-lsoa.csv


### Indices of deprivation

Index of Multiple Deprivation, decile by LSOA

[LSOA_IMD2025_OSGB1936_-7580747902701771840.csv](https://communitiesopendata-communities.hub.arcgis.com/datasets/4da63019f25546aa92a922a5ea682950_0/about)

[indices-of-deprivation-2015.csv](http://opendatacommunities.org/slice?dataset=http%3A%2F%2Fopendatacommunities.org%2Fdata%2Fsocietal-wellbeing%2Fimd%2Findices&http%3A%2F%2Fopendatacommunities.org%2Fdef%2Fontology%2Fcommunities%2Fsocietal_wellbeing%2Fimd%2Findices=http%3A%2F%2Fopendatacommunities.org%2Fdef%2Fconcept%2Fgeneral-concepts%2Fimd%2Fcombineddeprivation)
	
### Societal wellbeing

societal-wellbeing-imd-indices.csv

### Census 2011

[https://www.nomisweb.co.uk/census/2011/data_finder](https://www.nomisweb.co.uk/census/2011/data_finder)

- age-structure.csv
- dwelling-type.csv
- economic-activity.csv
- highest-level-of-qualification.csv
- main-language.csv
- welsh-language-profile.csv

### Populated places

[https://github.com/alasdairrae/gb-places](https://github.com/alasdairrae/gb-places)

- gb_populated_places_all_BNG.geojson
- gb_populated_places_all_BNG.csv


## Journey times

[https://www.gov.uk/government/statistics/journey-time-statistics-2015-revised](https://www.gov.uk/government/statistics/journey-time-statistics-2015-revised)

[https://www.gov.uk/government/statistical-data-sets/journey-times-to-key-services-by-lower-super-output-area-jts05](https://www.gov.uk/government/statistical-data-sets/journey-times-to-key-services-by-lower-super-output-area-jts05)

- CON0331b - time to major road junctions by LSOA, 2013 morning peak
- JTS0501 - time to employment centres by LSOA, 2015
- JTS0507 - time to food stores by LSOA, 2015
- JTS0508 - time to town centres by LSOA, 2015
- JTS0905a - average minimum journey times for airports by LSOA
- JTS09025a - average minimum journey times for rail stations by LSOA, 2015 morning peak
- JTS09026a - average minimum journey times by car for rail stations by LSOA, 2015 morning peak


## Pubs

WhatPub database as of 2013.  See [https://github.com/simegeorge/camra-pubs](https://github.com/simegeorge/camra-pubs)

	{
		"PubID":"AAA%2F1",
		"Name":"Blacksmiths Arms",
		"Town":"Adversane",
		"County":"SUSXW",
		"Posttown":"BILLINGSHURST",
		"Latitude":"50.998287200928",
		"Longitude":"-0.47130861878395",
		"Postcode":"RH14 9JH",
		"PremisesStatus":"O",			O = open ?, C = closed ?, X = ex pub ?
		"RealAle":"y",
		"Cider":"n"
	}