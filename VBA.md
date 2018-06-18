Excel snippets
--------------

### Excel VBA Functions

* Linkaddress returns the url saved in a hyperlink
```VB.net
Function LinkAddress(reference As Range)
 LinkAddress = ""
 If reference.Hyperlinks.Count > 0 Then
      'The cell contains a hyperlink
      LinkAddress = reference.Hyperlinks(1).Address
 End If
End Function
```


* Comment returns the comment of a cell if avalilable
```VB.net
Function Comment(reference As Range)
 Comment = ""
 If Not reference.Comment Is Nothing Then
      'The cell contains a hyperlink
      Comment = reference.Comment.Text
 End If
End Function
```

* Reverse the contents (eg to find the last / )
```VB.net
Option Explicit
Public Function Reverse(Text As String)
    Reverse = StrReverse(Text)
End Function
```
* use Regex
http://stackoverflow.com/questions/4556910/how-do-i-get-regex-support-in-excel-via-a-function-or-custom-function

* calculate how many times the prime is in number (Primfaktorzerlegung)
```VB.net
Public Function CountMod(Number As Long, Prime As Long)
    Dim x As Integer
    x = 0
    CountMod = 0
    Do
        If Number Mod Prime = 0 Then
            Number = Number / Prime
            CountMod = CountMod + 1
        Else
            Exit Do
        End If
    Loop
End Function
```

* worksheet function to mark the current row in a specific color
```VB.net
Private Sub Worksheet_SelectionChange(ByVal Target As Range)
    If Application.CutCopyMode = False Then
        ActiveSheet.Cells.Interior.ColorIndex = 0
        Target.EntireRow.Interior.ColorIndex = 36
    End If
End Sub
```

* worksheet function to check if the reference is in bold
```VB.net
Function IsBold(rCell As Range)
  IsBold = rCell.Font.Bold
End Function
```

### translate formulas from one excel language version to another
https://de.excel-translator.de/translator/

### Map Text to numbers

If you have a text like a priority ("l", "m", "h") and want to give the a weight or a score you can use the formula below. With this you can either do calculations or more natural ordering or conditional formatting wit data ranges.

| function | description
| --- | ---
| =IFERROR(HLOOKUP(A1; {"L","M","H";0,0.5,1};2;0);"") | in this function you check in cell a1 for the existence of the values l, m, or h. If one of these values is found it will return the defined numerical value 0,0.5 or 1. If it can not find the value it just returns an empty string.  
| =IFERROR(HLOOKUP(A1; A2:C3;2;0);"")  | same as above but better suited for more dynamic lists

### lookup like vlookup for values left from search field

| function | description
| --- | ---
| `=INDEX(<viewMatrix>;MATCH(<searchText>;<searchMatrix>;0))` | viewMatrix is column for the values to be displayed; searchText is the value to search for; searchMatrix is the column for the text that matches the searchtext
| `=INDEX($A$1:$A$100;MATCH(G1;$B1:$B$100;0))` | example shows values from column A if field G1 matches a value in column B exactly
| `INDEX(<viewMatrix>;1;MATCH(<searchText>;<searchMatrix>;0));1;5;"")`  `INDEX($B$2:$D$2;1;MATCH(B3;Bb3:D3;0));1;5;"")` | changes for hlookup instead of vlookup
| indes|
from: http://www.excelformeln.de/formeln.html?welcher=24

### List to Table

How to convert a list to a table

<table><tr><td>

| 1.1 | 
| --- | 
| 1.2 |  
| 1.3 | 
| 1.4 | 
| 1.5 | 
| 2.1 | 
| 2.2 | 
| 2.3 | 
| 2.4 | 
| 2.5 | 

</td><td> <=></td><td>

| 1.1 | 1.2 | 1.3 | 1.4 | 1.5 |
| --- | --- | --- | --- | --- |
| 2.1 | 2.2 | 2.3 | 2.4 | 2.5 |

</td></tr></table>

* Basics
    * Reference another Cell by name (INDEX, INDIRECT, OFFSET) 
    * Count rows and Columns with rounddown and mod
      
* transform a list into a table (e.g. with 5 columns )
  `=OFFSET($A$1;(ROW(A1)-1)*5+MOD(COLUMN(A1)-1;5);)`
  will transform the list above to the table 
* transform a table into a list (reverses the upper function)
`==OFFSET($A$1,ROUNDDOWN((ROW(A1)-1)/5,0),MOD(ROW(A1)-1,5))`
  will transform the table above to the list

###  ArrayFunctions

[http://www.cpearson.com/excel/ArrayFormulas.aspx]

### ScratchPad (special purpose no general use probably )
| description | code | 
| ----------- | ---- |
| get part of the link from Masterfile Search | `{{=MID(LinkAddress(A1);36;12)}}` |
|make table from multiple rows (4 rows in this case) | `=IF(AND(A1<>"";MOD(ROW(A1);4)=1);A1;"")`|
|check for existence of a string value in an array of values (3 in example below) <br/> Array funcition containing logical and <br/>return value is a product of primes so you can exactly find out which values are in (MOD) and how often (divide as long mod(x) is 0) <br/> col A contains a String to compare against (E8) and col D contains the actual |`=PRODUCT(1;IF(($A$3:$A$300=E8)*($D$3:$D$300="high");3;IF(($A$3:$A$300=E8)*($D$3:$D$300="medium");2;1)))\\=PRODUCT(IF((Table1!$A$3:$A$300=E8);IF(Table1!$D$3:$D$300="low";2;1)*IF(Table1!$D$3:$D$300="medium";3;1)*IF(Table1!$D$3:$D$300="medium";5;1);FALSE))`|
|exchange primes with text  \\ either prints high, or medium, falls back to low if n/a|`=IF(MOD(L16;3)=0;"high";IF(MOD(L16;2)=0;"medium";"low"))`|
|lookup max value from "low","medium","high"|`=IF(MOD(PRODUCT(1;IF((Table1!$A$3:$A$300=E8)*(Table1!$D$3:$D$300="high");3;IF((Table1!$A$3:$A$300=E8)*(Table1!$D$3:$D$300="medium");2;1)));3)=0;"high";IF(MOD(PRODUCT(5;IF((Table1!$A$3:$A$300=E8)*(Table1!$D$3:$D$300="high");3;IF((Table1!$A$3:$A$300=E8)*(Table1!$D$3:$D$300="medium");2;1)));2)=0;"medium";"low"))`|


Word snippets
--------------

### set background for revisions
color codes all revisions in a certain background color as long as they are actively tracked with Track changes. 
The background color is blue in this case. 

```VB.net
Sub markBlue()
    Dim color As Long, oldTrack As Boolean, oRevision As Revision
    
    'setColor in RGB
    color = &HF06666 'hexadecimal
    'color = RGB(36, 45, 240)
    'color = RGB(102, 102, 240)
    
    'switch of revisioning
    oldTrack = ActiveDocument.TrackRevisions
    ActiveDocument.TrackRevisions = False
    
    'iterate through all revisions
    For Each oRevision In ActiveDocument.Revisions
        'set background color for changes
        oRevision.Range.Shading.BackgroundPatternColor = color
    Next
    
    'revert
    ActiveDocument.TrackRevisions = oldTrack
End Sub
```
