# Contents
* Medline folder: 832 MEDLINE titles, annotated in the BRAT stand-off annotation format, and 3 BRAT configuration files
* The [annotations for the 832 MEDLINE citations](http://pubannotation.org/projects/QFMC_MEDLINE) have been uploaded to PubAnnotation (total: 11936 annotations, often nested)
  * They were converted from their initial BRAT format to PubAnnotation format; the [conversion script](https://perso.limsi.fr/pz/blah2015/) is available
  * Each annotated text span has both a UMLS semantic group and a UMLS Metathesaurus concept unique identifier (CUI)
  * A name space is defined for CUIs; in the visualisation, each is linked to the NLM's UMLS Metathesaurus Browser
* Examples: [search for angine](http://pubannotation.org/projects/QFMC_MEDLINE/docs/search?utf8=%E2%9C%93&sourcedb=&sourceid=&body=angine&commit=search), [view a document](http://textae.pubannotation.org/editor.html?mode=view&target=http://pubannotation.org/projects/QFMC_MEDLINE/docs/sourcedb/PubMed/sourceid/102294/annotations.json)
  *    The French title (VernacularTitle) bears annotations, which can be viewed for instance in TextAE
  *    The English title is present (within square brackets), as well as the English abstract if it exists
* Not yet in PubAnnotation:
  * EMEA folder: 3 EMEA documents, segmented into 11 files, annotated in the BRAT stand-off annotation format, and 3 BRAT configuration files                             
  * eval folder: brateval evaluation tool with specific functionalities developed for CLEF e-Health 2015 Task 1b, brateval-ehealth-2015-02-20.jar                  