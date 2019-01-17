## Resources
* The FAIR data principles [paper](https://www.nature.com/articles/sdata201618) (see box 2)

## FAIRifier walkthrough

[OpenRefine](http://openrefine.org) is a data wrangling tool “for working with messy data”, originally developed by Google. OpenRefine can be extended with plugins: e.g. the “RDF plugin” allows users to map the OpenRefine tabular model to any type of RDF model. 

In this walkthrough we will take a dataset that represents a number of genetic variants in human and take some initial steps to make this dataset more FAIR. The source data is represented as VCF (format specification [here](https://samtools.github.io/hts-specs/VCFv4.1.pdf)).


### Let’s first open the original variant file
1. Select “Create project”, “web addresses” and load from this URL: http://semlab2.liacs.nl/gonl.SV.r5-truncated-plus.vcf
1. Tell OpenRefine about the formatting of this VCF file. Use parameters: “ignore first 111 lines”, enable 1. 1.  “tabs(TSV)”, disable “quotation marks…”
1. Before you proceed, append the project name with your name, so that it is easy to retrieve your project later. Continue to create the Project.

### You are now in the main UI of OpenRefine where you can access all OpenRefine functions. Let’s first look at some of the basic options.

_Note the display and paging options right above the table headers. Do we have variants for each of the chromosomes?_

An easier way to answer this question is to use the built-in facet browsing.

1. Select the pull-down menu for the #CHROM (chromosome) column.
1. Select “facet -> text facet”. A view will appear on the left giving a summary of chromosome occurrences. You can use this view to select only certain variants. You can create additional facets and combine them.

In the VCF format each line represents a single variant. Let’s assume for the moment a variant-centric model. In this case the first step in our semantic model could be to assert our data contains variants:

1. Look for an ontology that defines “variant” in [Bioportal](http://bioportal.bioontology.org/) and copy the URL for the class variant
1. Now open the RDF plugin options (top right) and select “Edit Semantic Model”. A default (empty) skeleton is shown.
1. Select “add RDF type” and paste the “variant” class URL to indicate each row represents a thing of type variant.
1. Next select the “Preview” tab to see which triples we just defined.
1. Note the automatically generated subject URLs for the variants. In order to make sure our URL is unique ([principle F1](http://www.nature.com/articles/sdata201618)), use the “edit Base URI” option to change the BaseURI to a domain that you own (e.g. http://mysite.org/mydata/myvariants).
1. Click “ok” to save the skeleton and return to the main screen.

### Let’s continue to extend the model by providing identifiers for the values in the ID column.
1. In the VCF [spec](https://samtools.github.io/hts-specs/VCFv4.1.pd) it can be found that the rs identifiers originate from DBSNP. However, anyone could define identifiers that are strings and start with rs. So let’s try to find an identifier that is unique and persistent (as required by [principle F1](http://www.nature.com/articles/sdata201618)).
1. Search for “dbsnp” in the search box at http://identifiers.org, open the single search result.
1. This page explains that identifiers.org maintains URLs for each rs identifier under the prefix “http://identifiers.org/dbsnp/”. Check out for example http://identifiers.org/dbsnp/rs146863629: it resolves to a page with information about variant rs146863629.
1. We are going to transform the ID column to use identifier.org URLs. In the ID column drop-down menu select “Edit cells -> Transform”
1. Select “language -> Jython” and use this expression to build the URL:
```
return "http://identifiers.org/dbsnp/" + value
```
However, in the preview we can see URLs are also generated for empty cells, so let’s fix this:
```
if value == ".":
 	raise Exception
return "http://identifiers.org/dbsnp/" + value
```
Select the option “On error: set to blank” and press OK.

### We can now use these URLs to extend our Skeleton
1. Go back to "Edit Semantic Model"
1. Select the option "add prefix" and add "dc". The URL for the Dublin Core ontology will be automatically filled in.
1. Next select the "property?" that links the row URI to ID, or (if it’s not visible), just select "add property".
1. Start typing "identifier" and the autocomplete will suggest **dc:identifier**
1. Complete the triple by clicking on the object part, indicated by the "Configure?" button, which will open the "RDF Node" dialog box.
1. Inside the dialog box, select the "ID" option on the "Use content from cell..." section and select the "as URI" option on the "The cell's content is used..." section. Click the "OK" button to finish.
1. Go to the preview and see the newly generated triples.
1. Save the skeleton and return to the main screen.

_Note: If at any point you are unhappy about any operations, you can undo them by selecting the Undo/Redo tab in the left panel_

### Finally, we’ll add an identifier for #CHROM column
1. A search in  [Bioportal](http://bioportal.bioontology.org/) for “chromosome 1” finds (among others) the NCIT. Open the NCIT result.
1. We can see that NCIT defines concepts for each human chromosome. However, note that the Chromosome URLs end with some code, so prepending a URL like in the case of ID will not work.
1. OpenRefine offers a function called “Reconciliation” to map column values to ontological terms. However, the #CHROM column contains too little information for the reconciliation to work.
1. Therefore prepend the cells of #CHROM with the string “Chromosome ” using the “Edit cells -> Transform” option. Type the expression below in the transformation editor (select the language: Python/Jython):
```
return "Chromosome " + value
```
1. Now use the “Reconcile” function on the #CHROM column and select the service called “NCIT small”. Accept the defaults and proceed through the reconciliation steps.
1. In each #CHROM cell, OpenRefine will show the best matching concepts. Accept the using the single or double check-marks. Or accept all with the option “Reconcile -> Action -> Match each cell to best candidate”

### Now that the #CHROM column has been reconciled, the can use the Chromosome URLs in our Skeleton
1. Go back to “Edit skeleton”
1. Add a triple to express “the variant is located on chromosome ...” . Find an existing predicate (Bioportal, OLS) or define your own URL.
1. For the object of the triple select “Use custom expression..” and add the expression that returns the reconciled URL:
1. Cell.recon.match.id
1. Finally check the triples in Preview and save the skeleton.

In the main screen use the “Export” button to export RDF for all the variants.



