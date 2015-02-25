* Reinforcement and supplement of data of KNaPSAcK adding references that may include chemical compounds and species.
 * Members: Atsuko Yamaguchi, Toshiaki Tokimatsu
 * KNaPSAcK: a database of metabolites and organisms (mainly plants and microbes).   
                          http://kanaya.naist.jp/knapsack_jsp/top.html
   *  Problem: 50,899 metabolite and 109,820 species-metabolite pairs are in KNApSAcK database. Average species-metabolite pairs per metabolite is only about two. We would like to know as many organisms as possible (for mass productions, etc). 
   * Solution: We will try to add information from annotated abstracts.
   * Annotation: 
      * PubTator (http://www.ncbi.nlm.nih.gov/CBBresearch/Lu/Demo/PubTator/)
         * Sample data in pubannotation.org (http://pubannotation.org/projects/pubtator-sample)
      * tmChem (through PubTator)
   * Outline of our method: 
      * 1. Extract papers that contain both chemical names and organisms using annotations.
      * 2. Compute correspondence between chemical ID of KNaPSAcK and 
                       MeSH/ChEBI (that are used in PubTator)
      * 3. Manually check these papers (or automatic support?)
   * TODO: 
      * 1. Estimate the cover ratio of chemical compounds appearing in annotations to those included in
                     KNapSAcK (A goal of this hackathon).
         * 1-1. How to link from KNapSAcK ID to MeSH/ChEBI?
             * plan: 
                * Convert KNapSAcK ID->KEGG compound ID->PubChem or ChEBI
                * Convert MeSH->PubChem
                * Compare two IDs.
             * Problem: Because of stereoisomers, ID conversion is not one-to-one mapping.
      * 2. Consider how to narrow down candidate papers (Future work).

***
* Reinforcement and supplement of data of PRIDE adding references that may include proteins.
 * Members: Shin Kawano
 * PRIDE: The PRIDE PRoteomics IDEntifications database is a centralized, standards compliant, public data repository for proteomics data, including protein and peptide identifications, post-translational modifications and supporting spectral evidence.    
                          http://www.ebi.ac.uk/pride/archive/
   *  Problem: PRIDE provides only detected proteins and peptides list, the proteins have no annotations.
   * Solution: We will try to add information of cellular localization from annotated abstracts.
   * Annotation: 
      * LocText (https://www.tagtog.net/-corpora/loctext)
         * Sample data in pubannotation.org (http://pubannotation.dbcls.jp/projects/LocText)
   * Outline of our method: 
      * 1. Extract papers that contain both chemical names and organisms using annotations.
      * 2. Compute correspondence between chemical ID of KNaPSAcK and 
                       MeSH/ChEBI (that are used in PubTator)
      * 3. Manually check these papers (or automatic support?)
   * TODO: 
      * 1. Estimate the cover ratio of chemical compounds appearing in annotations to those included in
                     KNapSAcK (A goal of this hackathon).
         * 1-1. How to link from KNapSAcK ID to MeSH/ChEBI?
             * plan: 
                * Convert KNapSAcK ID->KEGG compound ID->PubChem or ChEBI
                * Convert MeSH->PubChem
                * Compare two IDs.
             * Problem: Because of stereoisomers, ID conversion is not one-to-one mapping.
      * 2. Consider how to narrow down candidate papers (Future work).