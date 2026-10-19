## Team Members
* **Gary Carpender**: gcarpender@angelo.edu
* **Brodey Barylak**: bbarylak@angelo.edu

## Project Repo:
* https://github.com/[bbarylak/CS4330-CrimeStatisticsProject](https://github.com/bbarylak/CS4330-CrimeStatisticsProject)

***

# Project Description:
* With this project, we plan to compare and contrast reported crime data from different major US Cities to show patterns and differences in criminal activity across the United States. We hope to uncover trends in where crimes are commited, the frequency of criminal incidents, most/least common incidents, and other trends in associated details of the data. Visualizing this data, and learning what we can from it, can give us insights into criminal activity that can then be used by others to take preventative and/or progressive steps to address illegal behaviors and patterns to promote public safety and address dangerous/harmful trends in urban life and society as a whole.

## Datasets:
**LAPD Crime Data from 2020 to 2024**: https://catalog.data.gov/dataset/crime-data-from-2020-to-present?from_hint=eyJrZXl3b3JkIjoiY3JpbWUifQ%3D%3D
* A CSV file containing 28 columns and a little over 1 million rows that give detailed descriptions of crimes, perpetrators, victims, etc.
* "DR_NO" gives unique identifiers to each row, and "Date Rptd", "DATE OCC", "TIME OCC" give the date and time when the crime was reported and when it actually occurred.
* "AREA" and "AREA NAME" give the location the crime was reported from in both integer ID and readable text format.
* "Premis Cd" and "Premis Cd Desc" give descriptions of the setting the crime took place in (For example: Single Family Home, Sidewalk, Parking Lot, etc).
* "Crm Cd" and "Crm Cd Desc" give the type of crime(s) committed in an integer ID and readable text format. ("Crm Cd" has 5 total columns to account for multiple crimes being committed by a single person at one time. The first column has no number at the end and is the 9th column, while the rest have the numbers 1-4 at the end and are towards the end of the table)
* "Vict Age", "Vict Sex", and "Vict Descent" give details about the victim of each crime.
* "Weapon Used Cd" and "Weapon Desc" give the type of weapon, if any, used in a crime in integer and text format.
* "Status" and "Status Desc" give the current status of this report (as of this dataset's last update) in integer and text format.
* "LOCATION", "LAT", and "LON" give the written name of the location the crime was committed, as well as the latitude/longitude coordinates. 

**Chicago PD Crimes - 2001 to Present**: https://catalog.data.gov/dataset/crimes-2001-to-present?from_hint=eyJrZXl3b3JkIjoiY3JpbWUifQ%3D%3D
* A CSV file containing 22 columns and ~412,000 rows that record information of reported incidents of crime in Chicago.
* "ID" and "Case Number" give unique identifiers for the incident, and Date records the day and time of the incident.
* "Block" records the address/location of the incident.
* "IUCR" (short for Illinois Uniform Crime Reporting) is a 4-digit code that classifies/categorizes criminal incidents.
* "Primary Type" is a brief description of the incident (Theft, burglary, etc.)
* "Description" gives more descriptive details of the incident.
* "Location Description" gives a simple description of the location where the incident took place (apartment, street, parking lot, etc.)
* "Arrest" and "Domestic" are true/false columns that records if an arrest was made during the incident and if the incident was a domestic dispute.
* "Beat" and "District" use numerical codes to represent the police jurisdiction.
* "Ward" and "Community Area" also use numerical codes to represent the areas of the city that the incident took place.
* "FBI Code" uses numerical codes used by the FBI to classify the incident by the type of criminal activity.
* "Latitude", "Longitude", "Location", "X Coordinate" and "Y Coordinate" give more precise location data for each incident using latitude and longitutde.
* "Year" and "Updated On" detail the year of the incident and when the record was last updated.

**NYPD Arrest Data (Year to Date)**: https://catalog.data.gov/dataset/nypd-arrest-data-year-to-date?from_hint=eyJrZXl3b3JkIjoiY3JpbWUifQ%3D%3D
* A CSV file containing 19 columns and ~141,200 rows that record information regarding arrests made by the NYPD.
* ARREST_KEY and ARREST_DATE record a unique identifier and time for the arrest.
* PD_CD, PD_DESC, KY_CD, OFNS_DESC, LAW_CODE, and LAW_CAT_CD all classify and categorize the offense related to the arrest, as well as the actions taken (or to be taken) regarding the offense, including specific codes and descriptions for offenses in NYPD standard format.
* ARREST_BORO records the borough the arrest took place in using a single letter (B = Bronx, Q = Queens, etc.).
* ARREST_PRECINT records the police precinct of the officer who made the arrest.
* ARREST_JURISDICTION records which precinct has jurisdiction for the arrest.
* X_COORD and Y_COORD give specific latitude and longitude coordinates for the location where the arrest was made.
* AGE_GROUP, PERP_SEX, PERP_RACE give basic descriptions and identifiers of the arrested individual.

## Project Details:
**Learning Tasks**
* **Predict** the amount/types of crimes likely to occur on a given day (or multiple days) by using graphs and regression models based on instances throughout a year and trends across multiple years.
* **Classify** data into categories that are easier to understand and more uniform across the different datasets.
* **Clustering** reported instances of crimes by category and/or location to discover and visualize similarities and frequencies.
* **Test/Validate** regression models built on data from one city using data from another city to investigate differences and similarities across different regions of the U.S.
* **Inference for Multiple Proportions**, or infering details and testing hypotheses by comparing one parameter (such as a city's/borough's population density) to another parameter (frequency of criminal incidents).

## References: