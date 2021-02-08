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
    Dim condition, fc As FormatCondition
    Const formula As String = "=7=7"
    
    For Each fc In ActiveSheet.Cells.FormatConditions
        If fc.Formula1 = formula Then
            If IsEmpty(condition) Then
                Set condition = fc
            Else
                fc.Delete 'Delete values from copy paste
            End If
        End If
    Next fc
    
    If IsEmpty(condition) Then
        With Target.EntireRow.FormatConditions _
         .Add(xlExpression, Formula1, formula)
         With .Interior
             .ColorIndex = 36
         End With
         'With .Borders '#(xlEdgeBottom)
         '   .LineStyle = xlContinuous
         'End With
        End With
        Set condition = ActiveSheet.Cells.FormatConditions(1)
    End If
    'Set targetRange = Union(Target.EntireRow, Target.EntireColumn) 'mark crosshair (row and column)
    'Set targetRange = Target.EntireColumn 'mark column
    Set targetRange = Target.EntireRow ' mark row
    condition.ModifyAppliesToRange targetRange
End Sub
```

<details>
<summary> short version without conditional formatting</summary>

```VB.net
Private Sub Worksheet_SelectionChange(ByVal Target As Range)
    If Application.CutCopyMode = False Then
        ActiveSheet.Cells.Interior.ColorIndex = 0
        Target.EntireRow.Interior.ColorIndex = 36
    End If
End Sub
```
</details>

<details>
<summary> pure conditional formatting 
refreshes only on f9 or when entering data</summary>

`
=OR(ROW()=ROW(INDIRECT(CELL("address"))),COLUMN()=COLUMN(INDIRECT(CELL("address"))))
`
=ODER(ZEILE()=ZEILE(INDIREKT(ZELLE("adresse")));SPALTE()=SPALTE(INDIREKT(ZELLE("adresse"))))
</details>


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
| =IFERROR(HLOOKUP(A1; {"L","M","H";0,0.5,1};2;0);"") | in this function you check in cell a1 for the existence of the values l, m, or h. If one of these values is found it will return the defined numerical value 0,0.5 or 1. If it can not find the value it just returns an empty string.  Example in German '=WENNFEHLER(WVERWEIS(E13; {"L"."M"."H";0.0,5.1};2;0);"n/a")'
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

| Description | Function | notes |       
| --- | --- | --- |       
| list => table | `=OFFSET($A$1;(ROW(A1)-1)*5+MOD(COLUMN(A1)-1;5);)` | will transform the list above to the table (in this example with 5 columns ) |
| table => list  | `=OFFSET($A$1,ROUNDDOWN((ROW(A1)-1)/5,0),MOD(ROW(A1)-1,5))` | will transform the table above to the list (reverses the upper function) |

# autoincrement sub chapters in the format 1.1 

|   | A   | B   |
| --- | --- | --- |
| 1 | 1	  | number 1 as Text
| 2 | 1.1 | calculated
| 3 | 1.2 | calculated
| 4 | 2	  | number 2 entered as text
| 5 | 2.1 | calculated
| 6 |   3 | number 3 as number
| 7 | 3.1 | 
| 8 | 3.3 | manually entered value 
| 9 | 3.4 | calculated (just continues with max +1)
<details>
<summary> 


how to do this: 
</summary>

1. enter 1 in to A1
2. enter 
```excel
=MAX(IFERROR(VALUE(IF(ISERROR(FIND(".",A1:A$1)),A1:A$1,0)),0))
&"."&
MAX(IFERROR(VALUE(IF(
ISERROR(FIND(".",A1:A$1))+
(VALUE((IF(ISERROR(FIND(".",A1:A$1)),-5,MID(A1:A$1,1,FIND(".",A1:A$1)-1))))<>MAX(IFERROR(VALUE(IF(ISERROR(FIND(".",A1:A$1)),A1:A$1,0)),0)))>0,0,MID(A1:A$1,FIND(".",A1:A$1)+1,20))),-3))+1
```
or in German

```
=MAX(WENNFEHLER(WERT(WENN(ISTFEHLER(FINDEN(".";A1:A$1));A1:A$1;0));0))
&"."&
MAX(WENNFEHLER(WERT(WENN(
ISTFEHLER(FINDEN(".";A1:A$1))+
(WERT((WENN(ISTFEHLER(FINDEN(".";A1:A$1));-5;TEIL(A1:A$1;1;FINDEN(".";A1:A$1)-1))))<>MAX(WENNFEHLER(WERT(WENN(ISTFEHLER(FINDEN(".";A1:A$1));A1:A$1;0));0)))>0;0;TEIL(A1:A$1;FINDEN(".";A1:A$1)+1;20)));-3))+1
```
3. use  `<ctrl>+<shift>+<enter>` to change it to a array function
4. copy formula down (make sure to not overwrite the orignial field)
5. manually change the values needed


**how does it work**
= max(f(x1), ..., f(xn)) &"."& Max( f(y1),...,f(yn) ) +1 

with f(xi) = if "." in field(i) then use field(i) else use (0) because there is no counter yet => convert to number and replace error with 0

with f(yi) = if "." in field(i) and value in front equals to  then use everything after "." => convert to number and replace error with 0 => add 1


</details>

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
