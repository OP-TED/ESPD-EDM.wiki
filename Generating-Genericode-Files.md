The genericode files in the [./dist/cl/gc](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/cl/gc) folder of the ESPD-EDM repository are generated from the [ESPD-CodeLists-V2.1.1.xlsx](https://github.com/ESPD/ESPD-EDM/blob/2.1.1/docs/src/main/asciidoc/dist/cl/xlsx/ESPD-CodeLists-V2.1.1.xlsx) file located at [./dist/cl/xlsx ](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/cl/xlsx) folder. 

The precise steps for gc conversion are as follows:
* Open the above-mentioned ESPD-CodeLists-V2.1.1.xlsx file.
* Save it locally as an **XML Spreadsheet** file named "ESPD-CodeLists-V2.1.1.xml". 
* Use your preferred XLS-T transformation method and the Stylesheet [Excel_to_GC_Multilang_v1.0.xsl](https://github.com/ESPD/ESPD-EDM/blob/2.1.1/docs/src/main/asciidoc/dist/xslt/XLSX%20CodeLists%20to%20Genericode/Excel_to_GC_Multilang_v1.0.xsl), located at [./dist/xslt/XLSX CodeLists to Genericode](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/xslt/XLSX%20CodeLists%20to%20Genericode) folder, as an input to generate the *.gc files. Note that each tab of the xlsx file will be transformed into a separate *.gc file).
