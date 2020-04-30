# General
Both Loop Check tools have equivalent functionality and use the same approach to generating a Loop Check document.

## Pre-requisites
Before using, the tool expects the user to have the following set up:
* A DOCX file for each IO Type in the IO List. These DOCX files should be in a single folder isolated from other files and should be named the exact same name as the IO Type that it represents.
* An IO List in Excel format.

## Templating Guidelines
As stated above, a template should be made for each IO Type in the IO List. For now, each template must be named exactly the name of the IO Type that it represents. In the future, there will be a feature that allows this mapping to be modified. Please see the [Template Mapping Concept section](https://github.com/snhardin/LoopCheckTool/wiki/User-Guide#template-mapping-concept) of this document for examples.

To pull information from the IO List into the template, `DOCPROPERTY` fields that are named exactly after the Columns that they're supposed to pull from must be used. For example, if a field in the template is named "AlarmHi", then it will pull from the "AlarmHi" column in the IO List. Fields are used so that 100% of the formatting is retained from the template.

# Windows Application
The front-end to the Loop Check Tool consists of one screen with several configuration options. Each set of configuration options are split into the different sections.

## Sections
### Spreadsheet
The Spreadsheet section contains all options that pertain to reading the IO List.
* **Input**: This is the IO List that the tool will read from. The **Browse** button can be used to open a file dialog to find the IO List Excel file.
* **Output**: This is the path that the tool will write the final document to when clicking on the **Generate Document** button.
* **Sheet**: This is the Excel sheet to read from. This drop down will populate when **Input** has been specified.

### Templates
* **Folder**: This is the path that the tool will pull the Word Document templates from. Templates are matched up to tags using values from the column specified below.
* **Key**: Defines the column that the tool will look at to determine what template to use for each row in the  IO List. The drop down is populated with values from the first row in the IO List. This is elaborated on in the appendix below.
* **Modify Mappings**: Opens a menu to modify the value of **Key** that each template maps to. Currently not fully implemented, so this will always be disabled.

### Misc.
* **Ignore Errors**: Silently ignores all errors rather than prompting to continue. Errors are still logged to disk for later review. Note that certain unrecoverable errors cannot be ignored.
* **Generate Document**: Generates the Loop Check document. This button is only enabled when all requisites have been fulfilled.

# Command Line

# Common Errors

# Appendix
## Template Mapping Concept
The tool determines what template to use based on the configured key column. The tool will pick the appropriately named template based on the value of the Key column in the IO List. So, for example, if I select "IO Type" as my Key column in the tool and a Tag has an IO Type of "AO", then the tool will select the `AO.docx` template from the configured Template Directory.

**Full example:**

Suppose a snippet of an IO List looks like so:

| Tag Name                               | IO Type | Description           | ... |
| -------------------------------------- | ------- | --------------------- | --- |
| AMER.SOUTHEAST.RDU.MACHINE_01.ATTR_01  | AI      | Machine 1 Attribute 1 | ... |
| AMER.SOUTHEAST.RDU.MACHINE_01.ATTR_02  | AI      | Machine 1 Attribute 2 | ... |
| AMER.SOUTHEAST.RDU.MACHINE_01.INPUT_01 | DO      | Machine 1 Input 1     | ... |
| ...                                    | ...     | ...                   | ... |

If the Key column is set to "IO Type" and the user proceeds to generate a document, the tool will use `AI.docx` for the `AMER.SOUTHEAST.RDU.MACHINE_01.ATTR_01` and `AMER.SOUTHEAST.RDU.MACHINE_01.ATTR_02` tags. Then it will use `DO.docx` for the `AMER.SOUTHEAST.RDU.MACHINE_01.INPUT_01` tag.