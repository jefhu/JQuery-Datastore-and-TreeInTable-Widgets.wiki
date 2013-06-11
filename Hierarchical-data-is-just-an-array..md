![Hierarchical data represented as an array.](http://upload.newmusicland.com/files/jquery-treeintable/treeintable.jpg)

datastore widget has API set to manipulate data.  For example, you want get the data sub-tree from B.

1. B's row index is 4 and column index is 1.  Start loop from row-4 down vertically.  
2. Row-5 is  b1.  b1's row-index is 5, column index is 2. As b1_column-index <  B_column-index.  So b1 is in B's subtree.  The sample applies to b2.
3. Row-7 is C.  C's column-index = B's column-index.  Therefore, C is sibling of B.

Final return is a list [B, b1, b2]. 

Please see jquery.ui.datastore.js APIs for further detail.
