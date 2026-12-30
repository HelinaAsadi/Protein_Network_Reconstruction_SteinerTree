# Protein_Network_Reconstruction_SteinerTree
Using disease–target association data to select 25 initial proteins as terminal nodes, then reconstructing a protein interaction network using the Steiner tree algorithm to identify intermediate (Steiner) nodes in a PPI network.  
Network reconstruction can be very useful when it comes to finding latent or lost elements of a system, through this project I aimed to learn the theory, computational, and coding aspect of this process as I do a network reconstruction for proteins associated with ovarian cancer.  
<br>

**Note** that this project is a computational learning project in a biological context, and not an attempt to discover clinically meaningful biomarkers. Neither the initial network nor the latter claims to be comprehensive.  
<br>
<br>
**Explaining what each file does retrieving_terminal_nodes jupyter notebook:**
25 initial network nodes are retrieved from [Open Targets Platform](https://platform.opentargets.org/disease/MONDO_0008170/associations?sort=score%3Adesc&weights=1), from its target-disease association dataset for the ovarian cancer (EFO: MONDO_0008170)
