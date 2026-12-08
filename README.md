# EDP2 RR Lyrae Candidates

Light curves, phase-folded plots, and catalog data associated with the research note:
> **"A Colorful Approach to Finding RR Lyrae Stars in the Vera C. Rubin Observatory Data Preview 2"**

## Repository Structure

```text
EDP2_RR_Lyrae_Candidates/
├── RRab_Candidate_744856867972331680/   # Primary RRab candidate light curves & info
│   ├── info_table.png                   # EDP2 summary parameters
│   └── extra_phase_curves/              # Phase curves across all Rubin bands
├── RRc_Candidate_744851920170007570/    # Primary RRc candidate light curves & info
│   ├── info_table.png                   # EDP2 summary parameters
│   └── extra_phase_curves/              # Phase curves across all Rubin bands
├── data/                                # Extracted DP2 catalogs & period-fit tables
│   ├── edp2_rr_lyrae_candidates.csv     # Machine-readable version of the research note table
│   └── cc_pycycle.csv                   # Top pycycle period-finder fit results
├── dp2_RRL_matches/                     # Data and plots for all 49 color-selected matches
│   ├── days/                            # Multi-band PSF flux vs. time plots
│   ├── pycycle_fit/                     # Multi-band phase-folded curves (pycycle period)
│   └── info_table.png                   # Summary parameter tables for each match
└── matches_CC_plot.png                  # Color-color diagram showing all 49 matches
