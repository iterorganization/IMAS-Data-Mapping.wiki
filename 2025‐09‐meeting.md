# Notes for the meeting on 17 September 2025 (9:00-9:50 CEST)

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
   * Shall contain the fix for making UDA compatible with complex numbers (requires also a new upcoming release of the IMAS [UDA-plugins](https://github.com/iterorganization/UDA-Plugins/pull/1) as well as a release of UDA-core 2.8.2)
   * Fix nocache mode which will make the UDA backend fully compatible with IMAS-Python's lazy loading
* SimDB/Dashbaord soon in production at ITER
