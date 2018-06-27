# copy and paste the position and/or size of a shape
Sometimes you want to make sure you have exactly the same size of a shape on the same slide or another, or you want to align the shapes on different slides to be on the exact same position. 
With this macros you need to select and copy the source shape first and afterwards you paste the size and/or position to the target shape (you can paste as many times as you want)

<details>
 <summary>click to open code</summary>


```vba
Sub copySizeAndPosition()

   Dim w, h, l, t, cx, cy, z As Single
   Dim Sld As slide
   Dim selShp As shape
   Dim Shp As shape
   Dim res As Variant
   

   'Pick up position
   Set selShp = ActiveWindow.Selection.ShapeRange(1)
   
   With selShp
      w = .Width
      h = .Height
      l = .Left
      t = .Top
      z = ZOrderPosition
   End With
   cx = l + (w / 2)
   cy = t + (h / 2)
   
   res = SetCustomProperty("sizeAndPosWidth", msoPropertyTypeFloat, w)
   res = SetCustomProperty("sizeAndPosHeight", msoPropertyTypeFloat, h)
   res = SetCustomProperty("sizeAndPosLeft", msoPropertyTypeFloat, l)
   res = SetCustomProperty("sizeAndPosTop", msoPropertyTypeFloat, t)
   res = SetCustomProperty("sizeAndPosCenterLeft", msoPropertyTypeFloat, cx)
   res = SetCustomProperty("sizeAndPosCenterTop", msoPropertyTypeFloat, cy)
   
  
   End Sub

Sub paste(Optional size As Boolean = True, Optional position As Boolean = True)

   Dim w As Single
   Dim h As Single
   Dim l As Single
   Dim t As Single
   Dim selShp As shape

   'Pick up position
   Set selShp = ActiveWindow.Selection.ShapeRange(1)
   
    w = ActivePresentation.CustomDocumentProperties("sizeAndPosWidth").value
    h = ActivePresentation.CustomDocumentProperties("sizeAndPosHeight").value
    l = ActivePresentation.CustomDocumentProperties("sizeAndPosLeft").value
    t = ActivePresentation.CustomDocumentProperties("sizeAndPosTop").value
    
   
    With selShp
        If size Then
          .Width = w
          .Height = h
        End If
        If position Then
          .Left = l
          .Top = t
        End If
    End With
   End Sub

Sub pasteSizeAndPosition()
    paste
End Sub

Sub pastePosition()
    paste False
End Sub

Sub pasteSize()
    paste True, False
End Sub

Function SetCustomProperty(key As String, type_ As Integer, value As Variant) As Variant
Dim propertyExists As Boolean
Dim prop
propertyExists = False

SetCustomProperty = key & type_
If ActivePresentation.CustomDocumentProperties.Count = 0 Then
    ActivePresentation.CustomDocumentProperties.Add Name:=key, LinkToContent:=False, Type:=type_, value:=value
    Else
        For Each prop In ActivePresentation.CustomDocumentProperties
            If prop.Name = key Then
                    ActivePresentation.CustomDocumentProperties(key).value = value
                    propertyExists = True
                End If
        Next prop
        If propertyExists = False Then
           ActivePresentation.CustomDocumentProperties.Add Name:=key, LinkToContent:=False, Type:=type_, value:=value
        End If
End If

End Function
```
</details>

# add and remove slides to presentation mode
If you have 2 (or more) sets of slides in 1 file and you want to enable or disable these slides according to the audience this macros can help. 
just enter the slides that should be hidden for a specific audince and execute the macro

<details>
    <summary>click to open code</summary>

```vba
Sub hideDescriptions()
 Dim hidden As Boolean
 hidden = msoTrue
 hideSlide Array(8, 10, 13, 15, 17), hidden
End Sub
Sub showDescriptions()
 hidden = msoFalse
 hideSlide Array(8, 10, 13, 15, 17), hidden
End Sub

Sub hideSlide(slides As Variant, Optional display As Boolean = msoFalse)
    For Each element In slides
        ActivePresentation.slides(element).SlideShowTransition.hidden = display
    Next element
End Sub
```
</details>


# change language for all shapes in the entire presentation 
This macro allows changing the spell checking language accross the whole presentation in all shapes to a predifined value (English US in this case)
<details>
    <summary>click to open code</summary>

```vba
Public Sub ChangeSpellCheckingLanguage()
    Dim j, k, scount, fcount As Integer
    Dim slide As slide, shape As shape
    
    scount = ActivePresentation.slides.Count
    For j = 1 To scount
        Set slide = ActivePresentation.slides(j)
        fcount = slide.Shapes.Count
        For k = 1 To fcount
            Set shape = slide.Shapes(k)
            If shape.HasTextFrame Then
                shape _
                .TextFrame.TextRange.LanguageID = msoLanguageIDEnglishUS
            End If
        Next k
    Next j
End Sub
```
</details>

## idea: replace copies of the same shape 
(not working)
<details>
    <summary>idea only code does nothing yet</summary>

```vba
Sub detectDuplicates()
 Dim oSl As slide
 Dim osh As shape
 Dim shapeName As String
 Dim referenceShapeName As String
'    Dim sTemp As String
'    Dim lCtr As Long
'    Dim sFlagString As String
'    Dim sAddMe As String
'  For Each oSl In ActivePresentation.slides
'        For Each osh In oSl.Shapes
referenceShapeName = "Freeform 224"
Set oSl = ActivePresentation.slides(2)
    For Each osh In oSl.Shapes
        If osh.Name = referenceShapeName Then
            shapeName = osh.Id
            
        End If
    Next
End Sub
```
</details>