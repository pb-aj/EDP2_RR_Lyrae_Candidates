# EDP2_RR_Lyrae_Candidates
Repository to store light curves and data associated with the research note: 

"A Colorful Approach to Finding RR Lyrae Stars in the Vera C. Rubin Observatory Data Preview 2"

The phase curves for the two RRL candidates (in the best sampled band and all bands) are present in the RRab_candidate_744856867972331680 & RRc_candidate_744851920170007570 folders respectively.  These folders also contain EDP2 information (info_table.png) about the two candidates and additional phase curves from all Rubin bands in the 'extra_phase_curves' folder.  

The phase curves of the remaining objects present in the research note can be found in the 'dp2_RRL_matches' folder (see overall structure below).

The overall structure of this repository is as follows:

- data (folder): contains the DP2 data extracted for the 49 matches in the research note.
  - edp2_rr_lyrae_candidates.csv: csv version of table from research note
  - cc_pycycle.csv: fit results for top match of pycycle finder
- dp2_RRL_matches (folder): contains the following results for each match...
  - days (folder): plots of the PSF Flux data for each match across each band (ignore difference image flux panel)
  - pycycle_fit (folder): plots of the phase curve for each match across each band according to the pycycle fit
  - info_table.png: table containing important information on specific match
    - This table contains lomb fit results which have been removed from repo for simplicity.  I can share those if requested.
- matches_CC_plot.png: image showing where each match falls in the color-color plot described in the research note
  - The polygon is an approximation of Z. Ivezic et al. 2005
  - We chose to have looser match constraints to maximize the potential for finding RRL candidates
  
