Below is specific information on how we created our ArcGIS WebMapping App that we used, and how to replicate our process.

## Account Information
Ensure you have a [Cal Poly ArcGIS](https://calpoly.maps.arcgis.com/home/index.html) account. If you do not, you can obtain an ID from Russ White. 

## Creating the Web Mapping App - General Points
1. **[Make a public field view layer](https://enterprise.arcgis.com/en/portal/latest/use/create-hosted-views.htm)** Add data to this layer. Refer to [ArcGIS Usage](https://github.com/bglossner/tree-tracking-app/wiki/ArcGIS-Usage)
2. **Create a new map.** From the Map tab, add the new public field view layer ([or use the one we use](https://calpoly.maps.arcgis.com/home/item.html?id=f06ca3ae829f471e87ec203448ff78c2)). Optionally, refer to adding an icon below. Hit save and name it. Ensure it is viewable by everyone when you save it, as it may default to being viewable only by those in the organization.
3. **Create the web app.** From the My Content tab of the Content section, hit Create App. Then select WebApp Builder. Title the map and launch the application. 
4. **Populate the web app.** Select the "Choose web map" button from the Map tab and select the map you created above in step 2.
5. **Customize the Map.** See below.
6. Saving and viewing the map from the details page will result in the link you can embed in the program. 

## Change Data Point Icon
1. Open the map in map viewer classic.
2. Go to Details/Content pane.
3. Under Contents, your view layer should appear. Hit the change style button that appears as three small colored shapes. 
4. Under "Select a Drawing Style," hit the Options button under "Location (Single Symbol)." A new window appears. Select Symbols, then Use an Image.
5. In the submission box for Use an Image, paste the link of an image you want the points to refer to. [This is the icon we use](https://i.ibb.co/Xzdvcsn/tree-icon-modified.png).
6. Adjust pixel size appropriately. 30px works well for the icon linked above. 
7. After hitting OK, the icons will be modified.

## Customize the Web App
* **Themes** This can be selected from the Themes tab. We use the foldable theme. Our Style color is custom: #457537
* **Widgets** Refer to [this tutorial](https://doc.arcgis.com/en/web-appbuilder/create-apps/widget-overview.htm) for a list of widgets you can choose from and their uses. The widgets we use are Header, Overview, Scalebar, Search, Zoom Slider, and Filter. All of these except Filter are automatically enabled when you create the map. Note that the header uses the title from the Attributes tab, so if you change the title under Attributes you can change the header title. 
* **Modifying the Search Widget** Hit the edit button in the lower right of the search widget icon. Hit Add search source and then feature layer. Select the feature layer you want to use. Then you can write what you want to be displayed in the search bar (eg fields the user can search by) in the box labeled Placeholder text. You can modify the fields to search by in Display field. 
* **Modifying the Filter Widget** Add a new widget by hitting the "+" icon at the bottom of the Widgets tab and select Filter. Hit the lower right corner edit button on the widget to open a new window to edit the widget. Add the feature layer you used before and (optionally) change the icon. Under the expressions tab, choose expressions to add appropriate to those you want the user to filter by. We use "Tree Species contains ...", "Planter Contains ...", and "Tree ID is..."
