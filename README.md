# CoreRepacking_FynSH3
Data on core repacked variants of Fyn SH3 domain

DataGithub.xlsx --> Raw data used to plot the manuscript figures.
FynVariants.zip --> Zipped file with the 625 Fyn variants (including the WT). Numbered as FYN_0.pdb (WT), FYN_1.pdb etc.

**Figure 1**

Figure1A.pse --> PyMol readable file. Showing the Fyn SH3 structure as shown in Figure 1A.
Fyn_preTSE_353K.pse --> PyMol readable file. The intermediate ensemble from Figure 1D.
Fyn_TSE_353K.pse --> PyMol readable file. The TSE from Figure 1E.

**Figure 2**

DSCs.mat --> Matlab readable mat file. When loaded, the workspace will be be populated by the DSC curves of all mutants including the WT. The units are kJ/(mol.K). The temperature values are 280 to 380 K in steps of 2 K. 

ContactDensityMapping.pse --> PyMol readable file. Figure 2F.

**Figure 3**

FEPs_303KTm.mat --> Matlab readable mat file. When loaded, the workspace will be populated by the 1D free energy profile of all the 625 variants at both the temperatures (303 K and respective Tm). Free energy units in kJ/mol.

max_bhTm_top5.pse --> PyMol readable file. The variants with the highest barrier heights.
min_bhTm_top5.pse --> PyMol readable file. The variants with the lowest barrier heights.

**Figure 4**

Figure4A.pse --> PyMol readable file. Figure 4A.

PositiveCouplingFE.mat --> Matlab readable mat file. Positive coupling free energy matrix. Size is 57*625 matrix with the first column being that of the WT. Every column represents one mutant.

DDGpVsDist.mat --> Data for Figure 4C. Can be plotted in Matlab as follows

"binscatter(mean_Ca_Ca_dist_array(:),deldelG_array(:),[100 100]); colormap jet
colorbar;
xlabel('Mean Calpha-Calpha distance')
ylabel('|<Δ⁢Δ⁢𝐺+>|')

set(gca,'fontweight','bold','LineWidth',1.5,'FontSize',20,'FontName','Aptos');
axis([3 20 0 3.5])
set(gca,'ytick',[0 1 2 3])"

max_PosCpl_top5.pse --> PyMol readable file. Figure 4D.
