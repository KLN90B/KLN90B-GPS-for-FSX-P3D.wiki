#Supported AIRAC packages

The following FMS packages are supported:
1. PT proprietary package (no updates are planned)
2. EADT KLN 90B from Navigraph
3. PSS Airbus/Boeing/Dash from Navigraph
4. vasFMC Flight Management from Navigraph
The numbers above are acting as package identifiers.
The packages can be installed to anywhere (maybe together with another add-on) and the location of the FMS folder can be defined in the [KLN90B] section of the KLN configuration file (spaces in path are allowed). Example below:

    [KLN90B] 
    NAVDATA=4 ; Navigation data package number (0-4)
    ; 0: no external navigation database
    ; 1: traditional PTT database (no transitions)
    ; 2: "EADT KLN 90B" pack
    ; 3: "PSS Airbus/Boeing/Dash" pack
    ; 4: "vasFMC Flight Management" pack
     NAVDIR=D:\SIM\FSX\KLN90B\DB\VASFMC ; Navigation data directory