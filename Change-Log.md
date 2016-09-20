# v0.78B
// 160904 CEO 0.078B Fixed bug with Simconnect in FSX Steam Edition.

# v0.77B
// 150908 GAH 0.077B SID/STAR bugs are fixed and feature is re-enabled.

// 150908 GAH 0.077B Besides the current navigation pack, support for three Navigraph FMS packages are added.

// 150908 GAH 0.077B SID/STAR transition support is added to APT+7 pages (see KLN 90B Pilot Guide chapter 6.2 SID/STAR Procedures). Available if used with any of the Navigraph FMS packages.

// 150908 GAH 0.077B Offers adding the STAR airport to the flight plan if it is not yet included (see KLN 90B Pilot Guide chapter 6.2.2 Selecting a STAR point 7).

// 150908 GAH 0.077B Removes possible duplicate waypoints at the end of the SID and at the beginning of the STAR.

// 150908 GAH 0.077B Maximum number of flight plan points is increased from the real life 30 to 50 to support longer SID/STARs. In later versions this might be going in the config file as parameter to support those who want to stick to the real life limitations.

// 150908 GAH 0.077B Displaying UTC time on the INIT page.

// 150908 GAH 0.077B ILS frequencies are added correctly for airports with add-on sceneries.

// 150908 GAH 0.077B Fully qualified debug file name can be defined in the config file.

// 150908 GAH 0.077B Storing only live flight plan points into the flight plan file (no garbage points at the end of each FP).

# v0.76B
// 150121 CEO 0.076B Fixed bug where if you let it navigate to destination it would crash.

// 150121 CEO 0.076B Greatly improved on-course driving of the default AP heading.

// 150122 CEO 0.076B Implemented a click spot to switch to AP heading mode.

// 150123 CEO 0.076B Added sounds for the buttons and knobs.

// 150123 CEO 0.076B Disabled loading of STD/STARS but added option SIDSTAR=1 to load anyway.


# v0.75B
// 150120 CEO 0.075B ILS frequencies added in place of previously unused APT 5.

// 150120 CEO 0.075B Now supports both HRD and SFT runway types.  

// 150120 CEO 0.075B corrected a couple more cases of string overflow on APT pages.

// 150120 CEO 0.075B Added options to be able to control AP HDG mode, ILS freq, and soft runways.

// 150120 CEO 0.075B Implemented the MSG-ENT shortcut to the nearest airport pages.

# v0.74B
// 150118 CEO 0.074B Indicated Altitude and Kohlsman setting are now read from the air data interface.

// 150119 CEO 0.074B Fixed bug where intersections in the MSFS flight plan weren't copied into FPL0.

// 150119 CEO 0.074B Changed waypoint-sequencing logic to reproduce what the real KLN90B does.

// 150119 CEO 0.074B Changed background image to a higher resolution gray bezel.

// 150119 CEO 0.074B Revised course intercept logic to be more aggressive in getting back on course.

# v0.73B
// 150117 CEO 0.073B Made airport/navaid names all upper case to match real KLN.

// 150117 CEO 0.073B Fixed the "mangled angle" on NAV4 page.

// 150117 CEO 0.073B Fixed situation where font & pen were created multiple times.

// 150118 CEO 0.073B Now rebuilds database from FSX BGL databases if PTT nav data files are missing.


# v0.72B
// 150115 CEO 0.072B Cleaned up all level 1 compiler warnings - several uninitialized vars!

// 150115 CEO 0.072B Made VOR display always "FR" (from) in NAV2 page.

// 150116 CEO 0.072B KLN will control heading when AP is active, set on HDG, and NAV/GPS switch is GPS.

// 150116 CEO 0.072B The config file is now named KLN90B.CNF in the KLN90B folder in the FSX root where the navdata is.

// 150116 CEO 0.072B New option FONT=0|1 where 0 is the default Lucida Console and 1 is Terminus.  Others may be added.

// 150116 CEO 0.072B Pressing ENT when on FPL 0 and not in CRSR mode will load the MSFS flight plan into FPL 0.

// 150116 CEO 0.072B AP nav calculation will track to next WP until that course is within 5 degrees of DTK.

# v0.71B
//150113 CEO 0.071B Added VERT_ADJ and HORZ_ADJ to adjust position of text window (solved bottom line chop).

// 150115 CEO 0.071B Fixed DWORD bug in get_magdec(), DTK is now right for negative lat/long.

// 150115 CEO 0.071B Changed RUSSIAN to ANSI CHARSET creating font, and standardized on Lucida Console.

# v0.70B
//Initial version of the Project Tupolev KLN-90B
