# 2025-10-9

## Incoming release of Data Dictionary 4.1
* Two final PRs before release: magnetics `flux_loop` of _differential_ type (https://github.com/iterorganization/IMAS-Data-Dictionary/pull/137) and rationalisation of GGD structures between edge* and plasma* IDSs (https://github.com/iterorganization/IMAS-Data-Dictionary/pull/150 --> one test is failing and requires fix)
* Identifiers in this version introduce the possibility of keeping old names as _alias_ after a renaming, for backward compatibility (AL has been patched to handle this capability)
* `summary` in this version was extended to better track important metadata in simdb, which is now in production at ITER: https://simdb.iter.org

## Test of data for magnetic equilibrium reconstruction
* Done with EFIT++ on a few test datasets kindly made available for this purpose: works for HL3, issues spotted on AUG (old structure for storing `Ip`) and with MAST-U (coils/loop with no current, error in EFIT++ solver) 
    > "In the case of PC I would recommend constraining it to 0 current because the coil exists but is not connected. If you set the weight to zero then EFIT will be free to put current there when there is actually none " 
* Advise to use [issues](https://github.com/iterorganization/IMAS-Data-Mapping/issues) in this github repo to keep track of potential issues and fixes

## Update from EUROfusion / DMP
* During the general assembly, EF agreed to have IO releasing key software that include their BIP under LGPL (imas-core, idstools, access-layer APIs)
   * ets-core is already released under EUPL (could be extended to a more permissive one if needed)
   * preparation work had started for imas-core, towards a distribution package made available in PyPI that contains both HDF5 and UDA backend (Linux, only HDF5 in Windows package for the moment, and none with MDSplus which has difficulties building and at runtime)
* DMP (Data Management Plan) hope to pursue scenario D with a few full discharges mapped and made available, and open-access data is expected (after embargo period) for both WEST and TCV. The timescale for this project is 2 years, but it will benefit extra fundings.

## Reminder of the data-mapping workshop 
* Please forward to interested parties --> subscribe on [INDICO](https://indico.iter.org/e/imas-data-mapping-2026)
* Working session to test/fix example data, aim at unifying mapping syntax and sharing good practices and tips
* Discuss and decide on top priorities + use-cases (modelling and analysis) for extending the mappings  


# 2025-09-17

## Quick overview of the GitHub [repository](https://github.com/iterorganization/IMAS-Data-Mapping)
* A few PR require work before merging.
* Additional information could be hosted in separated folders in this repository and linked from the top-level table (links can also lead to external pages if these are publicly accessible).
* Examples of open-access IDS data for ITER are being hosted on Zenodo for part of the [machine description](https://zenodo.org/records/17113713) and a few [simulations](https://zenodo.org/records/17062700).

## Announcement of the in-person workshop from 27-29 January 2026
* Registrations are open in [INDICO](https://indico.iter.org/e/imas-data-mapping-2026).
* Please register before 31 October and forward the link to relevant people.

## Updates from EUROfusion DMP 
* [@DavidPCoster](https://github.com/DavidPCoster) presented the current status as gathered by the DMP (Data Management Plan in EUROfusion) about the available mappings of various European tokamaks.
* Here _available_ means that there are existing tools and mappings that can be applied to potentially any pulses.
* This is a living DMP internal document, could serve to help structure the information in this repository (DD version, raw vs reconstructed signals, suit of codes --e.g. ETS or IDA-- that can make use of the various IDS data...).
* Some mappings are the result of analysis codes, e.g. TRANSP, it will be interesting to know which version of the code.

## Introduction of the TT-1 team
* [@ApiwatWis](https://github.com/ApiwatWis) introduced briefly the current effort to try mapping and using IMAS on TT-1 in Thailand.
* He Mentioned issues to install some dependencies of IMAS software locally, which needs to be described in the relevant repositories or any other channels such as the IMAS team can advise.

## Information on IDS with imas-mcp
* [@DavidPCoster](https://github.com/DavidPCoster) pointed to this [discussion](https://github.com/iterorganization/IMAS-Data-Dictionary/discussions/147) about which IDS to use to store some diagnostic data, and the initial answers given with ChatGPT 5 and the IMAS [MCP server](https://imas-dd.iter.org/mcp) by [@Simon-McIntosh](https://github.com/Simon-McIntosh) can be found in Slack and below.
<img width="1629" height="433" alt="image" src="https://github.com/user-attachments/assets/619e8e6f-1d97-4624-b9c6-9f04da9a331d" />
<img width="1634" height="497" alt="image" src="https://github.com/user-attachments/assets/351c633e-89a0-4c26-8c43-da88e7fd1a29" />
* You can find more information about this MCP server at [https://github.com/iterorganization/imas-mcp](https://github.com/iterorganization/imas-mcp). Don't hesitate to try it and give feedback about the relevance of the answers with such tool.

## Next relevant IMAS software releases
* IMAS-Data-Dictionary 4.1.0 (coming 1-2 weeks)
   * Will involve updates of the identifier libraries in some languages.
* AL-Core 5.5.0
   * Shall contain the fix for making UDA compatible with complex numbers (requires also a new upcoming release of the IMAS [UDA-plugins](https://github.com/iterorganization/UDA-Plugins/pull/1) as well as a release of UDA-core 2.8.2 which is pending)
   * Fix nocache mode which will make the UDA backend fully compatible with IMAS-Python's lazy loading
* SimDB/Dashbaord soon in production at ITER
