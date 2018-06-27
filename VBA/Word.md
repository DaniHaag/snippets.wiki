### set background for revisions
color codes all revisions in a certain background color as long as they are actively tracked with Track changes. 
The background color is blue in this case. 
<details>
 <summary>click to open code</summary>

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
</details>
