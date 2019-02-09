[btnFirst]: images/btnFirst.jpg "First button"
[btnJump]: images/btnJump.jpg "Jump button"
[btnPrevious]: images/btnPrevious.jpg "Previous button"
[btnLast]: images/btnLast.jpg "Last button"
[btnNext]: images/btnNext.jpg "Next button"
[btnNumber]: images/btnNumber.jpg "Pages button"
[btnNumberRange]: images/btnNumberRange.jpg "Pages range button"
[ex001]: images/ex001.jpg "Example 001"
[ex002]: images/ex002.jpg "Example 002"
[ex003]: images/ex003.jpg "Example 003"
[ex004]: images/ex004.jpg "Example 004"

#ItemShowOrder

ItemShowOrder is used to show the items of the pager.
By changing the array, you can rearange the order of the pager and leave out or add items.

| ItemShow | Description | Bootstrap example |
|---|---|---|
| FirstItem | Display the first item | ![Can not display image][btnFirst] |
| PreviousItem | Display the previous item | ![Can not display image][btnFirst] |
| JumpPreviousItem | Display the jump previous item | ![Can not display image][btnPrevious] |
| PagesItems | Display the an series of number item | ![Can not display image][btnNumber] |
| JumpNextItem | Display the jump next item | ![Can not display image][btnJump] |
| NextItem | Display the next item | ![Can not display image][btnNext] |
| LastItem | Display the last item | ![Can not display image][btnLast] |
| PagesItemsRange | Display the series of range number item | ![Can not display image][btnNumberRange] |

##Examples

```csharp

    ItemShowOrder = new ItemShow[] { ItemShow.FirstItem, ItemShow.LastItem }

```

![Can not display image][ex001]

```csharp

    ItemShowOrder = new ItemShow[] { ItemShow.FirstItem, ItemShow.PagesItemsRange, ItemShow.LastItem }

```

![Can not display image][ex002]

```csharp

    ItemShowOrder = new ItemShow[] { ItemShow.PagesItems, ItemShow.JumpPreviousItem, ItemShow.NextItem, ItemShow.FirstItem, ItemShow.LastItem }

```

![Can not display image][ex003]

```csharp

    ItemShowOrder = new ItemShow[] { ItemShow.FirstItem, ItemShow.LastItem, ItemShow.PagesItemsRange, ItemShow.FirstItem, ItemShow.LastItem }

```

![Can not display image][ex004]
