Welcome to the Fortress-Documentation wiki!
### Financial Deshborad Green color view 

Html file Path :- imports/ui/components/tabPanels/financialDashboard.html
Js file Path :- imports/ui/components/tabPanels/financialDashboard.js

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
in code `folder.periodType` is return one period from 
1. month
2. quarter
3. annual




