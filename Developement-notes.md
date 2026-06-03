# USEFUL LINKS

## Documentation
* GSC Symbol standard: https://doi.org/10.4095/327025
* Bedrock database model and user guide publication: https://doi.org/10.4095/314673

## ArcPro NuGet
* https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-ArcGIS-Pro-Extensions-NuGet

## ArcPro API references
* https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic1.html
* https://marketplace.visualstudio.com/items?itemName=Esri.ArcGISProSDKTemplates

## TypeID reference list
* https://github.com/Esri/arcgis-pro-sdk/wiki/ArcGIS-Pro-TypeID-Reference

## Samples
* https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master 

## Snippets
* [Geometry](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-Geometry)
* [File geodatabase](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-Geodatabase)
* [Layout](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-Layouts)

## Icons
* https://github.com/Esri/arcgis-pro-sdk/wiki/DAML-ID-Reference-Icons

# LIMITATIONS AND NOTES

## Localization
For french/english terms, there is a small fix needed to be applied to the resources files, for them to work. Else it crashes indicating an error with x:static.
https://stackoverflow.com/questions/9773610/staticextension-value-cannot-be-resolved

## Template styling
Having a style xaml meant for templating all the other xaml, does have a lot of convenience, but it seems like any margins defined in this main style file aren't applied. Margins needs to be defined within the original view xaml files.

## Unknown spatial reference in XML workspace
https://community.esri.com/t5/arcgis-pro-questions/unable-to-define-projection-on-undefined/td-p/1622501
