# EDP2 RR Lyrae Candidates

Light curves, phase-folded plots, and catalog data associated with the research note:
> **"A Colorful Approach to Finding RR Lyrae Stars in the Vera C. Rubin Observatory Data Preview 2"**

## RRL Candidate Phase Curves

The phase curves for the two RRL candidates (in the best sampled band and all bands) are present in the RRab_Candidate_744856867972331680 & RRc_Candidate_744851920170007570 folders respectively.  These folders also contain EDP2 summary parameters (info_table.png) about the two candidates and additional phase curves from all Rubin bands in the 'extra_phase_curves' folder.  

The phase curves of the remaining objects present in the research note can be found in the 'dp2_RRL_matches' folder (see overall structure below).

## Repository Structure

```text
EDP2_RR_Lyrae_Candidates/
├── RRab_Candidate_744856867972331680/   # light curves & info of RRab candidate
│   └── all_band_phase_curve.png         # Phase curves across all Rubin bands
│   └── r_band_phase_curve.png           # r band phase curve
│   ├── info_table.png                   # EDP2 summary parameters
│   └── extra_phase_curves/              # Phase curves across all Rubin bands
├── RRc_Candidate_744851920170007570/    #light curves & info of RRc candidate
│   └── all_band_phase_curve.png         # Phase curves across all Rubin bands
│   └── g_band_phase_curve.png           # g band phase curve
│   ├── info_table.png                   # EDP2 summary parameters
│   └── extra_phase_curves/              # Phase curves across all Rubin bands
├── data/                                # Extracted DP2 catalogs & period-fit tables
│   ├── edp2_rr_lyrae_candidates.csv     # csv version of the research note table
│   └── cc_pycycle.csv                   # Top pycycle period-finder fit results for each object
├── dp2_RRL_matches/[objectId]           # Data and plots for all 49 color-selected matches
│   ├── days/                            # Multi-band PSF flux vs. time plots
│   ├── pycycle_fit/                     # Multi-band phase-folded curves (pycycle period)
│   └── info_table.png                   # Summary parameter tables for each match
└── matches_CC_plot.png                  # Color-color diagram showing all 49 matches
