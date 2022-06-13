## _What are Tree Numbers??_

A tree number and object id are synonymous. Underneath, ArcGIS uses object ids, which are just an incrementing counter. Thus, it's our tree number as well!

It is OK that trees get deleted. As long as not many are deleted, the object id will closely match the actual number of trees in the database.

## Organization of ArcGIS Content

- A hosted feature view layer for top level content that only admins have access to. This is used to edit the data and add extra fields not in the form.
    - Viewable by: Admins only
- A fieldworker view layer for more granular permissions for the survey form for what other people can do with the form.
   - Viewable by: Admins only
- The Survey123 form itself
   - Anyone can submit
   - Only admins can edit/view data directly through the form
- Public Field View layer for fields from the top level view layer we want anyone to be able to see. This is used to filter the fields.
   - Viewable by: Anyone
- Webapp for viewing trees on map
   - Viewable by: Anyone
   - Based from Public Field View layer
- Webapp for viewing/editing all tree information
   - Viewable by: Admins only

## Number of Trees

This value is retrieved using `queryFeatures()` function from the ArcGIS REST JS API (`@esri/arcgis-rest-feature-layer` specifically) (see [here](https://github.com/bglossner/tree-tracking-app/blob/f97d68d1af06869df952c91f102e72ddf5ea5d90/packages/frontend/src/util/common-queries.ts#L8-L15)), where we set the `resultRecordCount` to `1` and order descending so as to retrieve the highest object id.

## Survey/Form

The survey/form for submitting trees is from Survey123 (see [here](https://github.com/bglossner/tree-tracking-app/blob/main/packages/frontend/src/constants/ArcGIS.ts#L6)). We load in the Survey123 JS API (not the ArcGIS one) in the `index.html` file and then use the [`Survey123WebForm`](https://developers.arcgis.com/survey123/api-reference/web-app) to allow us to programmatically change/add to the form as needed and inject event listeners for form actions.

This is required for knowing when the form is submitted, when it has loaded, when it has resized, and when certain questions have changed.

### Setting the `Show Name` field

We have a field called `show_name` that is either set to _Anonymous_ or the inputted name based on whether the user says "yes" to whether the name can be shown publicly. The `show_name` field is hidden and computed by listening to the questions changing. This can be seen [here](https://github.com/bglossner/tree-tracking-app/blob/main/packages/frontend/src/new-tree/survey123-interface.ts).

#### Why not through Survey123 Online/Survey123 Connect

- Survey123 Online does not allow usage of XLSForms and the calculate by expression does not allow fancy enough expressions to do the above.
- Survey123 Connect does allow fancier expressions that can do this, but making a form with Survey123 Connect does not automatically make the fieldworker layer so permissions between the top hosted feature view layer and the form itself cannot be separated.
 
## Map

There is an existing ArcGIS webapp (view code [here](https://github.com/bglossner/tree-tracking-app/blob/f97d68d1af06869df952c91f102e72ddf5ea5d90/packages/frontend/src/constants/ArcGIS.ts#L11)).

You can edit how the map looks, what data is displayed, the icons for trees, what is search-able, how the popup looks and more through editing the webapp in ArcGIS online. For specific information on the map we use, refer to the [Creating the Web Mapping Application](https://github.com/bglossner/tree-tracking-app/wiki/Creating-the-Web-Mapping-Application) wiki.

## Recently Planted Trees

We pull the last 5 trees planted from the public data view layer and grab certain attributes from those trees and display them. This is done using the `queryFeatures()` function from the ArcGIS REST JS API (`@esri/arcgis-rest-feature-layer` specifically) (see [here](https://github.com/bglossner/tree-tracking-app/blob/f97d68d1af06869df952c91f102e72ddf5ea5d90/packages/frontend/src/map-contents/planted-dashboard/recently-planted-card/DataProcessor.tsx#L45-L55)).

### Getting Attachments

We use the `queryAttachments()` function from the ArcGIS JS API (`@arcgis/core/layers/FeatureLayer`) (not the REST one!). This can be seen [here](https://github.com/bglossner/tree-tracking-app/blob/f97d68d1af06869df952c91f102e72ddf5ea5d90/packages/frontend/src/map-contents/planted-dashboard/recently-planted-card/DataProcessor.tsx#L58-L61). You first have to make the retrieve the layer which is done above.
