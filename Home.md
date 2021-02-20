Welcome to the GoogleSheetsScripts wiki!
### Sort table by column
```
function onEdit(event){
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var editedCell = sheet.getActiveCell();

  var columnToSortBy = 1;
  var tableRange = "A2:I559";

  if(editedCell.getColumn() == columnToSortBy){   
    var range = sheet.getRange(tableRange);
    range.sort( { column : columnToSortBy } );
  }
}
```