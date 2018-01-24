The following is a set of 'expected behaviours' for Playground to walk through and validate

### Define Page (Side Navigation)
The define page is used to manage files and file content. Through the side navigation menu it is possible to perform working file selection/creation, and lifecycle actions such as import, export and deploy.

Start with the basic sample network loaded

 - Import/replace button should bring up the Import/replace modal
    - Should have access to all samples
    - All samples should import 
 - Should be able to add a file via drag-drop
 
### Define Page (File-Editor)
This page is the main file editor page, where it is possible to edit resources. We need to ensure that the linking between the side navigation menu and the file editor is consistent, that validation errors report correctly for each file type and that file specific edit options are enabled. 

Start with the basic sample network loaded
 - ReadMe should be default selected for view
    - No delete icon visible at top right of editor page
    - Can click edit button to edit package json
    - Check that you are not allowed to update the name
    - Check that you can update other properties
 - Side navigation should be linked to the edit page.
    - Cycle through each file in the navigation menu. Upon selection of a file item, the content should be displayed in the main file-editor page.
 - Add a new model file, it should become the focal item and the empty contents should show in the editor page.
    - Delete icon should be visible on top right of editor, selecting it should bring up a confirmation modal
    - Cancel should return without deleting the file
    - Confirm should delete the file, show a success message, and return the user to viewing the Readme file
 - Add a new script file, it should become the focal item and the empty contents should show in the editor page.
    - Delete icon should be visible on top right of editor, selecting it should bring up a confirmation modal
    - Cancel should return without deleting the file
    - Confirm should delete the file, show a success message, and return the user to viewing the Readme file
 - Select the main model file
    - Edit the namespace – ACL file should show in error due to validation
    - Change the namespace back – ACL file should be valid again
    - Edit the file to cause a breakage, it should show an error message under the editor. repeair the file and the error message should disappear.
    - Edit the model namespace, select ACL file and change the target namespace to match the edited model file – the ACL file should no longer be in error
 - Select the script file
    - Edit the file to cause a breakage, it should show an error message under the editor. Repair the file and the error message should disappear.
    - Make some non-breaking changes to the script file
 - Select the Readme file
    - Select edit icon and change the name and version of the readme.
    - Select to edit full package, ensure changes made in step above are persisted
    - Change the description of the package
    - Select the readme in navigator again to exit, and check changes have been persisted

The package, script, model and acl files should now all be different from the import version
 - Deploy the new definition, check that the file edits have persisted
 - Export the new definition, check that the changes are reflected in the exported file

Add 2 new model files and 2 new script files
 - Navigate to the test page, return to the define page, delete a model file and a script file. Files should delete, with success message
 - Navigate to the admin page, return to the define page, delete a model file and a script file. Files should delete, with success message

Select ACL file
 - Change operation field from ALL to CREATE, DELETE, READ, UPDATE
 - Deploy button should be active
 - Change resource field to be “org.acme.sam”
 - Error message should show
 - Reverse change to resource field
 - Error message should disappear

Add a query file - a dummy file can be found at composer/packages/composer-playground/e2e/data/files/importQuery.qry
 - It should become the focal item and contents should show in the editor
 - Edit the file to cause a breakage, it should show an error message under the editor. Repair the file and the error message should disappear.

Select the main model file and delete it
 - Deploy button should not be active
 - ACL file navigation menu should be shown in error (via red indicators)
 - Navigate to ACL file, error should be shown at bottom of editor
 - Add a new model file
 - Change ACL file resource to be “org.acme.model”
 - Error should disappear and deploy button should be active

Reset to the basic sample network, we will test the addition and edit of an existing model file
 - Select the model file
 - Within editor select the edit icon
 - Change the name to include illegal characters (non-alphanumeric)
    - Validation error should show on click away
 - Change the name to be valid, but different from original name. On click away:
    - No validation errors fof file name or any associated BND files
    - Name of selected file should update in side tab
    - Deploy button should become active
 - Click deploy
    - Deploy success message should show
    - Deploy button should become diabled
    - Newly renamed file should be visible in side tab
 - Click export
    - BND should export as a BNA
    - BNA should contain renamed file in models direcotory of archive

Reset to the basic sample network, we will test the addition and edit of a new model file
 - Add a new model file
    - Within editor select the edit icon
    - Change the name to include illegal characters (non-alphanumeric)
        - Validation error should show on click away
    - Change the name to be valid, but different from original name. On click away:
        - No validation errors
        - Name of selected file should update in side tab
        - Deploy button should be active
    - Click deploy
        - Deploy success message should show
        - Deploy button should become diabled
        - Newly renamed file should be visible in side tab
    - Click export
        - BND should export as a BNA
        - BNA should include new file in models directory of archive
- Add an existing model file from disc and repeat above steps

Reset to the basic sample network, we will test the addition and edit of an existing script file
 - Select the script file
 - Within editor select the edit icon
 - Change the name to include illegal characters (non-alphanumeric)
    - Validation error should show on click away
 - Change the name to be valid, but different from original name. On click away:
    - No validation errors fof file name or any associated BND files
    - Name of selected file should update in side tab
    - Deploy button should become active
 - Click deploy
    - Deploy success message should show
    - Deploy button should become diabled
    - Newly renamed file should be visible in side tab
 - Click export
    - BND should export as a BNA
    - BNA should contain renamed file in lib direcotory of archive

Reset to the basic sample network, we will test the addition and edit of a new script file
 - Add a new script file via "new script file" selection
    - Within editor select the edit icon
    - Change the name to include illegal characters (non-alphanumeric)
        - Validation error should show on click away
    - Change the name to be valid, but different from original name. On click away:
        - No validation errors
        - Name of selected file should update in side tab
        - Deploy button should be active
    - Click deploy
        - Deploy success message should show
        - Deploy button should become diabled
        - Newly renamed file should be visible in side tab
    - Click export
        - BND should export as a BNA
        - BNA should include new file in lib directory of archive
 - Add an existing script file from disc and repeat above steps


### Test and ID Page
The test page enables testing of the currently deployed Business Network Definition, using a web runtime. The ID page enables access to resources based upon a selected ID existing within the BND. The Admin ID is a default ID, though in testing we will create new IDs and interact with resources based on the newly defined IDs that have ACL rules applied.

Start by importing the vehicle lifecycle network using the side menu option on the Define page.
 - Navigate to the test page and submit a transaction
    - Submit transaction modal should appear
    - Invalidate the json data by removing a comma
    - An error message should appear and the submit button should deactivate
    - Fix the json data
    - The error message should disappear and the submit button should activate
    - Within the Transaction Type drop down, select “SetupDemo” and then click on Submit
    - Should see a success message
    - Should be dropped into the Transaction registry
    - Should see the transaction processed, with the action named in the $class, along with a transaction Id and timestamp field.
 - Navigate back to test page and open ACL file
    - Edit original rule
        - Change operation to READ
    - Add a new rule (copy/paste original default rule)
        - Name it “CreateDefault”
        - Change operation to READ, CREATE
        - Change resource to “org.vda.Vehicle”
        - Change participant to “org.acme.vehicle.lifecycle.PrivateOwner#dan”
    - Add a new rule (copy/paste original default rule)
        - Name it “CreateDeleteDefault”
        - Change operation to READ, CREATE, DELETE
        - Change resource to “org.vda.Vehicle”
        - Change participant to “org.acme.vehicle.lifecycle.PrivateOwner#simon”
    - Deploy the new definition

We will now create some IDs to use
 - Navigate to Wallet page (click on “admin”) to add new identities
    - Create new identities for simon and dan from above ACL rules:	
        - Click issue new ID
        - Add name corresponding to operation and participant name granted in above (for instance dan_create)
        - Add participant by typing name (it will autocomplete on dan or simon)
        - Tick box All to issue new IDs
        - Create new
        - Add to Wallet
- Select Create ID (dan_create) and navigate to test page. At this point all actions will be performed under the dan_create ID.
    - On the Assets tab, select vehicle,
    - Should see a list of vehicles
    - Create a vehicle (via create new asset button)
    - Should succeed with new vehicle being appended to list
    - Select a vehicle in the list and try to delete it
    - Error should return indicating no access
 - Select CreateDelete id (simon_create_delete) and navigate to test page
    - On the Assets tab, select vehicle,
    - Should see a list of vehicles
    - Create a vehicle (via create new asset button)
    - Should succeed with new vehicle being appended to list
    - Select a vehicle in the list and try to delete it
    - Should succeed
