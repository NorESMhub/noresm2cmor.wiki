![Version chart](https://raw.githubusercontent.com/NorESMhub/noresm2cmor/master/versions/versions.svg)

## v20190815
* The first major data version
## v20190909
* There is a bug in the code (some code are duplicated), so that time slices were missing every second month.
* Fields in Table Emon are affected
* Wrong fields are retracted and removed from ESGF
* v20190909 version only includes fixed Emon table fields
* refer to [Issue #15: duplicated code snippet](https://github.com/NorESMhub/noresm2cmor/issues/15)

## v20190917
* time bounds in history files of clm are wrong, so that the first month of 1850-01 are missing
* Fields in Table Lmon, Limon are affected
* Wrong fields are retracted and removed, fixed in v20190917 version
* v20190917 version only includes fixed Lmon LImon table fields
* refer to [Issue #18: bi-monthly output of 'loadxxx' variables](https://github.com/NorESMhub/noresm2cmor/issues/18)

## v20190920
* The second major data version
* Include merged fields of v20190815, v20190909 and v20190917
 
## v20191009
* Add daily fields (zg500_AERday and ta850_Eday) for PAMIP experiments
* Refer:
 - [Issue #59: add daily fields for PAMIPs](https://github.com/NorESMhub/noresm2cmor/issues/59)
 - [Issue #28: CMOR-ization of first two PAMIP experiments](https://github.com/NorESMhub/noresm2cmor/issues/28)

## v20191018
* different ensemble members are the same (all as member 1)
* v20191009 of pdSST-futArcSIC and pdSST-pdSIC are affected
* fixed the bug in the script to set the ensemble members of the experiments
* v20191018 is released as an fix of the v20191009
* Refer [Issue #78 zg500 (AERday): different members have identical values ](https://github.com/NorESMhub/noresm2cmor/issues/78)

## v20191022
* fix missing values in some omon bgc fields
* add intpp for omon bgc
* updated omip1/omip2 experiments
* refer [Issue #33: omip1/omip2 experiments](https://github.com/NorESMhub/noresm2cmor/issues/33)

## v20191108
* correct fields in 'fx' table
* refer [Issue #162: Possible bug in cmorized fx variable sftlf](https://github.com/NorESMhub/noresm2cmor/issues/162)

## v20200206
* fix wrong missing values in CFmon tables
* refer [Issue #172: cltisccp _FillValue error](https://github.com/NorESMhub/noresm2cmor/issues/172)

## v20200217
* only used for NorESM2-LM piControl 
* refer [Issue #172: cltisccp _FillValue error](https://github.com/NorESMhub/noresm2cmor/issues/177)

## v20200218
* [Issue #109: add 6hr/6hrPlev/6hrPlevPt high-frequencies output](https://github.com/NorESMhub/noresm2cmor/issues/109)

## v20200702
* Add support to cmorize pre-processed LUMIP experiments
* Issues [#186](https://github.com/NorESMhub/noresm2cmor/issues/186); [#216](https://github.com/NorESMhub/noresm2cmor/pull/216)

## v20201001
* redo cmorization for issues [#205](https://github.com/NorESMhub/noresm2cmor/issues/205), [#235](https://github.com/NorESMhub/noresm2cmor/issues/205)
* extend piClim-* experiment 2015-2100, issues [#217](https://github.com/NorESMhub/noresm2cmor/issues/217) to [#228](https://github.com/NorESMhub/noresm2cmor/issues/228)

## v20211108
* some piClim-*, abrupt-4xCO2 and piControl experiments are retracted and republished as a single data version

## v20210203
* Cmorized with additional iLAMB variables [#262](https://github.com/NorESMhub/noresm2cmor/issues/262), AERday zg500 [#263](https://github.com/NorESMhub/noresm2cmor/issues/263) and corrected fNup [#251](https://github.com/NorESMhub/noresm2cmor/issues/251).

## v20210218
* cmorize and publish new experiments with merged updates

## v20210319
* fix issues [#270](https://github.com/NorESMhub/noresm2cmor/issues/270), [#271](https://github.com/NorESMhub/noresm2cmor/issues/271), [#272](https://github.com/NorESMhub/noresm2cmor/issues/272) and [#273](https://github.com/NorESMhub/noresm2cmor/issues/273) 

## v20210521
* fix issues [#280](https://github.com/NorESMhub/noresm2cmor/issues/280)

## v20210811
* fix issues [#281](https://github.com/NorESMhub/noresm2cmor/issues/281), [#282](https://github.com/NorESMhub/noresm2cmor/issues/282) and [#299](https://github.com/NorESMhub/noresm2cmor/issues/299)

## v20210818
* fix issues [#286](https://github.com/NorESMhub/noresm2cmor/issues/286)

## v20210908
* add snowmxrat for Esmon and 6hrPlevPt, issue [#79](https://github.com/NorESMhub/noresm2cmor/issues/79), [#109](https://github.com/NorESMhub/noresm2cmor/issues/109), [#307](https://github.com/NorESMhub/noresm2cmor/issues/307)