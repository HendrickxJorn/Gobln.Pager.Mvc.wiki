#Translation

You can easly change the text display in the pager.
This can be done by changing the label-properties.

```csharp

    new PagerOptions()
        {
            LabelFirstPageItem = "left most",
            LabelJumpPageItem = "jump",
            LabelLastPageItem = "right most",
            LabelNextPageItem = "move 1 to right",
            LabelPreviousPageItem = "move 1 to left"
        }

```