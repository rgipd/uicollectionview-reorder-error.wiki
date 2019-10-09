Here is the error from the code of NSHint article

**Article**
https://nshint.github.io/blog/2015/07/16/uicollectionviews-now-have-easy-reordering

**Article's code**
https://github.com/nshint/uicollectionview-reordering

## Error 1

Look what happened when I dragged the "54 cell" before the "76 cell". The 54 turns out to be 76 after the drop. After I drag the "62 cell" to the same place and it turns to "44 cell" that is far away.

![](https://github.com/rgipd/uicollectionview-reorder-error/blob/master/screenshots/error-nshint-example-01.gif)

## Error 2

Look the "shake movement" that happens when I'm dragging a cell and the UICollectionView native animation is happening before the moveAt: method. The cell is "dancing" up and down without moving the cursor.

![](https://github.com/rgipd/uicollectionview-reorder-error/blob/master/screenshots/reorder-nshint-example-02.gif)


