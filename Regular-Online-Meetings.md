# 2025-05-13

## Discussions on remote data access
* A prototype IMAS-Core backend based on gRPC was created by @adam-parker1, early tests show similar perf compared to UDA backend, which is not entirely a surprise if reading IDS data field by field (pattern from the Access-Layer HLIs). Note that this may still have added-value if it allows to rely on a more standard software which is better maintained (but we need to take into account that UDA allows for various options and features).

* @DavidPCoster mentioned that EUROfusion Long Term Storage Facility is investigating the use of S3, shown great performance for entire dataset migration. While this still requires local data access via Access-Layer, it was said that performance of local access is usually sufficient, and that S3 API could be used directly to get further.
* @Simon-McIntosh emphasizes that the access pattern currently followed by AL HLIs is the main driving factor for poor performance, so alternate routes (netCDF, Zarr, etc...) shall be explored. He also mentioned https://virtualizarr.readthedocs.io/en/stable/ that could have the potential to bridge both cloud-ready data format and virtual data mapping. While this could be explored this summer by an intern student at IO, we would benefit from having feedback and first return from experience from @NathanCummings who may look at it for FAIR-MAST.

## Other topics
* @adam-parker1 asked about the status and plans for transp2imas scripts which can be used to map some processed data (`core-profiles`, `core-transport`) from experiments on which TRANSP is applied (work done in the context of EUROfusion DMP). The repository is not open, and the script is not updated recently. Adam has a few updates locally that could be contributed and benefit others. @olivhoenen will contact @pankin to inquire about the repository.



# 2025-12-11

## IMAS news
* As announced in ITER's [newsline](https://www.iter.org/node/20687/release-imas-infrastructure-and-physics-models-open-source), several new software and applications have been made available under an open source license
  * [IMAS-Core](https://github.com/iterorganization/IMAS-Core), [IMAS-Fortran](https://github.com/iterorganization/IMAS-Fortran), [IMAS-Cpp](https://github.com/iterorganization/IMAS-Cpp), [IMAS-Matlab](https://github.com/iterorganization/IMAS-Matlab), [IMAS-Java](https://github.com/iterorganization/IMAS-Java), [IDStools](https://github.com/iterorganization/IDStools), [GGD](https://github.com/iterorganization/GGD)
  * [DINA-IMAS](https://github.com/iterorganization/DINA-IMAS), [SOLPS-ITER](https://github.com/iterorganization/SOLPS-ITER) (with [B2.5](https://github.com/iterorganization/B2.5), [EIRENE](https://github.com/iterorganization/EIRENE), [CARRE](https://github.com/iterorganization/CARRE),[DivGeo](https://github.com/iterorganization/DivGeo), [MSCL](https://github.com/iterorganization/MSCL), [GR](https://github.com/iterorganization/GR-Software), [SOLPS-GUI](https://github.com/iterorganization/SOLPS-GUI)), [HCD-WF](https://github.com/iterorganization/HCD-WF)
* Latest releases available on PyPI: [imas-data-dictionary/4.1.0](https://pypi.org/project/imas-data-dictionary/4.1.0/), [imas-core/5.3.3](https://pypi.org/project/imas-core/5.5.3/), [imas-python/2.1.0](https://pypi.org/project/imas-python/2.1.0.post1/) and [imas-idstools/2.4.0](https://pypi.org/project/imas-idstools/2.4.0/)  

## Presentation on ongoing GA data mapping activity by [@AreWeDreaming](https://github.com/AreWeDreaming)
[IMAS_composer.pdf](https://github.com/user-attachments/files/24188152/IMAS_composer.pdf)
* Using [Awkard Array](https://awkward-array.org/doc/main/) improves performance for using nested arrays, e.g. speeds up mapping equilibrium IDS compared to OMAS (50s -> 5s)
* Currently GA is sticking to DD=3.41.0, the documentation is now available for this [version on readthedocs](https://imas-data-dictionary.readthedocs.io/en/3.41.0-post/)
* OMAS does not store IDS in IMAS-compatible HDF5/MDS+ files, but [FUSE](https://github.com/ProjectTorreyPines/IMASdd.jl) can read OMAS and write IMAS 
* [IMAS-Composer](https://github.com/GA-FDP/imas_composer) is being develop (with Claude.ai) to replace OMAS data mapping 
  * Mapping is directly coded in Python, no mapping dictionary/textual description 
  * Targeting in-memory data-mapping 
  * Could look synergies with IMAS-Python to allow storing mapped data in compatible IMAS file format

## Preparing the Data Mapping Workshop
* Over the course of the coming 2-3 months, we are going to prepare content/ideas/plans to back up the various topical tracks of the workshop, check for instance https://github.com/iterorganization/IMAS-Data-Mapping/issues/14 and use the `workshop-2026` [milestone](https://github.com/iterorganization/IMAS-Data-Mapping/milestone/1) to flag further issues/discussions. 



# 2025-11-12

## IMAS news
* Final approval for getting IMAS-Core, IMAS-Fortran, IMAS-Cpp, IMAS-Matlab, IMAS-Java, IDStools and GGD released under open source
* [IDStools](https://github.com/iterorganization/IDStools) is available and being finalize, [IMAS-Core](https://github.com/iterorganization/IMAS-Core) will follow in coming days
* [IMAS-Data-Dictionary](https://github.com/iterorganization/IMAS-Data-Dictionary) release 4.1.0 is in its [final PR](https://github.com/iterorganization/IMAS-Data-Dictionary/pull/164)
* [IMAS-Python](https://github.com/iterorganization/IMAS-Python) release 2.0.2 will follow shortly after the DD 4.1.0 release
<img width="750" height="400" alt="image" src="https://github.com/user-attachments/assets/e91071d9-66e7-4bf8-b617-e9cf3ecd09ee" />


## Data Mapping 
* Update on DMP project with limited/best effort in the coming two years due to budget cuts from EUROfusion
* @DavidPCoster noted that IDS are often generated by specific tools that consume mapping files (like JSON-based UDA plugins) but also by programs and scripts (e.g. TRVIEW for AUG) that are implemented for a given version of the IMAS-Data-Dictionary. This has a direct impact on the complexity and effort of migrating from DD3 to DD4
* IMAS-Python can be used to tentatively convert DD3 to DD4, giving a temporary solution if mappings are expressed in older DD versions
  * Next release of IMAS-Python won't allow implicit data conversion when crossing DD3->4 or DD4->3, to avoid unexpected behaviors
* Question from the approach followed by KSTAR with [imap](https://github.com/icyspirit/imap), its relationship with UDA client/server, potential interest from @fleuryl-ai for some use cases at WEST

## Mapping Workshop 
* Reminder to register before the end of the year (note that a scam email from "globaltravel" circulates since a few days, please disregard it)
* Important focus on finding a common mapping syntax (that may be an intermediate syntax/format from which specific tool formats may be translated back and forth), which could simplify migration effort to newer DD versions, including DD4
* Another focus to discuss data mapping priorities from existing/ready use cases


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
