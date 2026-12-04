# EDP2_RR_Lyrae_Candidates
Repository to store light curves and data associated with the research note: 

"A Colorful Approach to Finding RR Lyrae Stars in the Vera C. Rubin Observatory Data Preview 2"

The structure of this repository is as follows:

- data (folder): contains the DP2 data extracted for the 49 matches in the research note.
  - cc_pycycle.csv: top period fits for each objects along with other info from pycycle
  - edp2_rr_lyrae_candidates.csv: csv version of table from research note
  - expanded_matches_df.csv: data from EDP2 object table for each match
  - expanded_sources_df.csv: data from EDP2 ForcedSource table for each match (I recommend grouping by objectId when working with this)
  - ptp_matches_df.csv: peak to peak values across multiple bands using EDP2 data for each match
- dp2_RRL_matches (folder): contains the following results for each match...
  - days (folder): plots of the PSF Flux data for each match across each band (ignore difference image flux panel)
  - lomb (folder: plots of the phase curve for each match across each band according to the Lomb–Scargle periodogram fit
  - pycycle_fit (folder): plots of the phase curve for each match across each band according to the pycycle fit
  - coadd_image.png: co-add image of the specific match
  - info_table.png: table containing important information on specific match
*NOTE* The two new RRL matches are in folder of 744856867972331680 & 744851920170007570 of the dp2_RRL_matches
- matches_CC_plot.png: image showing where each match falls in the color-color plot described in the research note
  - The polygon is an approximation of Z. Ivezic et al. 2005
  - We chose to have looser match constraints to maximize the potential for finding RRL candidates
  
