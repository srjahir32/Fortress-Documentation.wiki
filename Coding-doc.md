Welcome to the Fortress-Documentation wiki!
### Financial Deshborad Green color view 

**Html file Path** :- imports/ui/components/tabPanels/financialDashboard.html <br>
**Js file Path** :- imports/ui/components/tabPanels/financialDashboard.js

#### HTML

``` 
          {{#each folder in folders folderTemplate._id }}
            <tr>
              <th scope="row" id={{folder._id}} style="padding-left: 14px;">
                <input type="checkbox" class="tableCheckbox">
                {{folder.title}}
              </th>
              {{#if $equal folder.periodType "month"}}
                {{#each period in periodTemplate "month" folder}}
                  {{#if period.fileId}}
                    <td id={{period._id}} fileId={{period.fileId}} style="background-color: {{period.color}}"><a  data-taggroup={{period.fileId}} class="viewDoc" target="_blank" style="display: block;">&nbsp;</a></td>
                {{else}}
                  <td id={{period._id}} fileId={{period.fileId}} style="background-color: {{period.color}}"></td>
                {{/if}}
                {{/each}}
              {{else if $equal folder.periodType "quarter"}}
                {{#each period in periodTemplate "quarter" folder}}
                {{#if period.fileId}}
                  <td colspan="3" id={{period._id}} style="background-color: {{period.color}}"><a data-taggroup={{period.fileId}} target="_blank" class="viewDoc" style="display: block;">&nbsp;</a></td>
                 {{else}}
                  <td colspan="3" id={{period._id}} style="background-color: {{period.color}}"></td>
                 {{/if}}
                {{/each}}
              {{else if $equal folder.periodType "annual"}}
                {{#each period in periodTemplate "annual" folder}}
                {{#if period.fileId}}
                  <td colspan="12" id={{period._id}} style="background-color: {{period.color}}"><a data-taggroup={{period.fileId}} class="viewDoc" target="_blank"  style="display: block;">&nbsp;</a></td>
                  {{else}}
                  <td colspan="12" id={{period._id}} style="background-color: {{period.color}}"></td>
                   {{/if}}
                {{/each}}
              {{else}}
                <td colspan="12" class="white"></td>
              {{/if}}
              {{#if $equal folder.type "account"}}
                <td>{{findBalanceF folder}}</td>
                <td>{{findBalanceS folder}}</td>
              {{else if $equal folder.type "detail"}}
                <td>{{viewBalanceF folder}}</td>
                <td>{{viewBalanceS folder}}</td>
              {{else}}
                <td colspan="2"></td>
              {{/if}}
            </tr>
          {{/each}}
```

#### Js
```
    periodTemplate(type, folder) {
        const year = (new Date()).getFullYear();
        const firstYear = Template.instance().firstYear.get();
        const secondYear = Template.instance().firstYear.get() + 1;
        const periodTemplate = PeriodTemplate.find({
            $and: [
                { "type": type },
                {
                    "year": {
                        $in: [firstYear, secondYear]
                    }
                }
            ]
        }, { sort: { year: 1, month: 1 } }).fetch();
        let currentPeriod;
        return periodTemplate.map((period) => {
            folder.periods.filter((el) => {
                if (el.periodTemplateId === period._id && el.red) {
                    period.color = 'red';
                }
                if (el.periodTemplateId === period._id && el.fileId) {
                    period.color = 'green';
                    period.fileId = el.fileId;
                    var file = Files.findOne({ _id: el.fileId });
                    if (file) {
                        period.url = file.url;
                    }
                }
            });
            var file = Files.findOne({ periodId: period._id });
            if (file && file.meta) {
                period.balance = Files.findOne({ periodId: period._id }).meta.balance;
            }
            return period;
        });
    },
```


In code `folder.periodType` if period type is month than it will exicute `{{#each period in periodTemplate "month" folder}}` from here to `{{/each}}` in code.

In financial Dashboard there will red and green color.

Red color is define when period between Account open and Account close date. if box is from Account open and close date than it's color is red. in code `{{period.color}}` is red.

Green color is define when there is file. when user move file from Submit Document to Document and select folder at that time user will select multiple or one period from periods list and click on submit button, at that time database will updated with `period.fileId` . default it is `null`. It there is File Id in `period.fileId`, that month will be green on dashboard.


### Session variables

1) headerTab
   ##### Path
   Set: `/imports/ui/components/header.js`
   line number 46

   Get: `imports/ui/components/tabPanels/administration.js`
   line number 246

   `Session.set('headerTab',headerTab)`
   `Session.get('headerTab')`
  
   `headerTab` is any from 'financialDashboard', 'PersonalDashboard','documents', 'submitDocuments', 
 or 'search'.
    
2) contextmenuFileId
   ##### Path
   Set: `imports/ui/components/tabPanels/files/file.js`
   line number 26,33,40

   Get: 
  `imports/ui/components/tabPanels/document-settings.js`
   line number 48,183,268,
   `imports/ui/components/tabPanels/documents.js`
   line number 119,201,212,217

   Use for move file, Edit file ,delete file, view information of file and restore file.
   `Session.set('contextmenuFileId',FileId)'
   `Session.get('contextmenuFileId')`
   
    FileId is Selected file id
3) assignFolderId
   ##### Path
   Set: 
  `imports/ui/components/tabPanels/documents.js`
   line number 201
   `imports/ui/components/folders-treeF.js` 
   line number 211
   `imports/ui/components/folders-treeP.js` 
   line number 203

   Get: 
  `imports/ui/components/tabPanels/document-settings.js`
   line number 49,163,175,224
   `imports/ui/components/tabPanels/documents.js`
   line number 40

   Use for assign a file to selected folder

   `Session.set('assignFolderId',FolderId)'
   `Session.get('assignFolderId')`
   
    FolderId is Selected folder id
4) EditInfo
   ##### Path
   Set: 
  `/imports/ui/components/tabPanels/documents.js`
   line number 204,209,216
   
   Get: 
  `imports/ui/components/tabPanels/document-settings.js`
   line number 88,141,225,268,324

   Use for edit selected file
 
   `Session.set('EditInfo',FileId)'
   `Session.get('EditInfo')`
   
    FileId is Selected file id 
5) viewInfo
   ##### Path
   Set: 
  `/imports/ui/components/tabPanels/documents.js`
   line number 270
   
   Get: 
  `imports/ui/components/tabPanels/document-settings.js`
   line number 100

   Use for view information of selected file
 
   `Session.set('viewInfo',FileId)'
   `Session.get('viewInfo')`
   
    FileId is Selected file id 
6) EyeviewFile
   ##### Path
   Set: 
  `imports/ui/components/tabPanels/files/file.js`
   line number 212
   
   Get: 
  `imports/ui/components/tabPanels/document-settings.js`
   line number 104

    Use for view file in full screen
 
   `Session.set('EyeviewFile',FileId)'
   `Session.get('EyeviewFile')`
   
    FileId is Selected file id 
7) DeleteFile
   ##### Path
   Set: 
  `imports/ui/components/tabPanels/documents.js`
   line number 267
   
   Get: 
  `imports/ui/components/tabPanels/document-settings.js`
   line number 147,395

    Use for delete selected file
 
   `Session.set('DeleteFile',FileId)'
   `Session.get('DeleteFile')`
   
    FileId is Selected file id 
8) Restore
   ##### Path
   Set: 
  `imports/ui/components/tabPanels/documents.js`
   line number 212
   
   Get: 
  `imports/ui/components/tabPanels/document-settings.js`
   line number 157,495

   Use for restore selected file from archive folder
 
   `Session.set('Restore',FileId)'
   `Session.get('Restore')`
   
    FileId is Selected file id 
9) url
   ##### Path
   Set: 
  `imports/ui/components/tabPanels/documents.js`
   line number 137,331,361
   
   Get: 
  `imports/ui/components/tabPanels/document-settings.js`
   line number 188

   Use for get temporary url after send get requirest
 
   `Session.set('url',Url)'
   `Session.get('url')`
   
    Url is selected file url
10) fileToShowId
   ##### Path
   Set: 
  `imports/ui/components/tabPanels/submitDocuments.js`
   line number 101
   
   Get: 
  `imports/ui/components/tabPanels/submitDocuments.js`
   line number 90

   Use when user select file
 
   `Session.set('fileToShowId',FileId)'
   `Session.get('fileToShowId')`
   
    FileId is selected file id
11) activeLicenseeId
   ##### Path
   Set: 
  `imports/ui/components/licenseeDropdown.js`
   line number 55
   
   Get: 
  `imports/ui/components/tabPanels/documents.js`
   line number 123,168,220,274,317

    `activeLicenseeId` store current user is for know user is licence or admin or superAdmin
    
   `Session.set('activeLicenseeId',userId)'
   `Session.get('activeLicenseeId')`
   
    userId is selected user id or login User id
12) jstree-data
   ##### Path
   Set: 
  `imports/ui/components/folders-treeF.js`
   line number 297
   
   Get: 
  `imports/ui/components/folders-treeF.js`
   line number 47

    `jstree-data` store tree folder data
    
   `Session.set('jstree-data',folders)'
   `Session.get('jstree-data')`
   
13) search_criteria
   ##### Path
   Set: 
  `fortress/imports/ui/components/header.js`
   line number 64
   
   Get: 
  `imports/ui/components/tabPanels/search.js`
   line number 17

  Use for search file 
   `Session.set('search_criteria',SearchResult)'
   `Session.get('search_criteria')`

    `SearchResult` is search string

