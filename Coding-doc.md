Welcome to the Fortress-Documentation wiki!
### Financial Deshborad Green color view 

Html file Path :- imports/ui/components/tabPanels/financialDashboard.html
Js file Path :- imports/ui/components/tabPanels/financialDashboard.js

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
Once user create folder there is two filed is important Accout open and Account close date and periodType.
periodType is one from 
1. month
2. quarter
3. annual

Usig Accout open and Account close date i'll give red color in Dashbord and will create periods between Account open and close date.

Once user is moving file into Folder there will Periods  between Account Open date and Account close date filed user can select multiple period from drop down list .

in code `folder.periodType` if period type is month than it will exicute `{{#each period in periodTemplate "month" folder}}` from here to `{{/each}}` in code.

In financial Dashboard there will red and green color.

Red color is define when period between Account open and Account close date. if box is from Account open and close date than it's color is red. in code `{{period.color}}` is red.

Green color is define when there is file. when user move file from Submit Document to Document and select folder at that time user will select multiple or one period from periods list and click on submit button at that time data base will update with `period.fileId` default it will `null`. if there is `period.fileId` is not null than box will green. When user click on that Green color box it will open file in new tab.


### Session variable

1) headerTab
   `Session.set('headerTab',headerTab)`
   `Session.get('headerTab')`
  
   `headerTab` is any from 'financialDashboard', 'PersonalDashboard','documents', 'submitDocuments', 
 or 'search'.
    
2) contextmenuFileId
   Use for move file, Edit file ,delete file, view information of file and restore file.
   `Session.set('contextmenuFileId',FileId)'
   `Session.get('contextmenuFileId')`
   
    FileId is Selected file id
3) assignFolderId
   Use for assign a file to selected folder

   `Session.set('assignFolderId',FolderId)'
   `Session.get('assignFolderId')`
   
    FolderId is Selected folder id
4) EditInfo
   Use for edit selected file
 
   `Session.set('EditInfo',FileId)'
   `Session.get('EditInfo')`
   
    FileId is Selected file id 
5) viewInfo
   Use for view information of selected file
 
   `Session.set('viewInfo',FileId)'
   `Session.get('viewInfo')`
   
    FileId is Selected file id 
6) EyeviewFile
    Use for view file in full screen
 
   `Session.set('EyeviewFile',FileId)'
   `Session.get('EyeviewFile')`
   
    FileId is Selected file id 
7) DeleteFile
    Use for delete selected file
 
   `Session.set('DeleteFile',FileId)'
   `Session.get('DeleteFile')`
   
    FileId is Selected file id 
8) Restore
   Use for restore selected file from archive folder
 
   `Session.set('Restore',FileId)'
   `Session.get('Restore')`
   
    FileId is Selected file id 
9) url
   Use for get temporary url after send get requirest
 
   `Session.set('url',Url)'
   `Session.get('url')`
   
    Url is selected file url
10) fileToShowId
   Use when user select file
 
   `Session.set('fileToShowId',FileId)'
   `Session.get('fileToShowId')`
   
    FileId is selected file id
11) activeLicenseeId
    `activeLicenseeId` store current user is for know user is licence or admin or superAdmin
    
   `Session.set('activeLicenseeId',userId)'
   `Session.get('activeLicenseeId')`
   
    userId is selected user id or login User id
12) jstree-data
    `jstree-data` store tree folder data
    
   `Session.set('jstree-data',folders)'
   `Session.get('jstree-data')`
   
13) search_criteria
  Use for search file 
   `Session.set('search_criteria',SearchResult)'
   `Session.get('search_criteria')`

    `SearchResult` is search string

