# Lab 5 - Binary Search Tree

## Description

This lab focuses on using a Binary Search Tree, also known as a BST, in Java. The program creates a BST object called `lab5Tree`, inserts a list of integer values, deletes one value, and then displays the tree using different traversal methods. The lab also includes searching for specific values and displaying paths from the root to selected nodes.

## Values Inserted

The following values were inserted into the BST:

```java
13, 22, 36, 5, 48, 17, 39, 2, 26, 40, 29, 34, 10
```

After inserting the values, the program deletes the value:

```java
17
```

## Program Features

This program completes the following tasks:

* Creates a Binary Search Tree object named `lab5Tree`
* Inserts all required values into the tree
* Deletes the value `17`
* Prints the tree using inorder traversal
* Prints the tree using postorder traversal
* Prints the tree using preorder traversal
* Searches for the value `36`
* Searches for the value `37`
* Displays the path from the root to `2`
* Displays the path from the root to `34`

## Expected Output

```text
Inorder: 2 5 10 13 22 26 29 34 36 39 40 48
Postorder: 2 10 5 34 29 26 40 39 48 36 22 13
Preorder: 13 5 2 10 22 36 26 29 34 48 39 40
Search for 36: true
Search for 37: false
Path from root to 2: 13 5 2
Path from root to 34: 13 22 36 26 29 34
```

## Tree Visualization

For the visualization portion of the lab, I used the Binary Search Tree visualization tool from the University of San Francisco:

https://www.cs.usfca.edu/~galles/visualization/BST.html

I inserted the original values into the visualization tool in the same order given in the assignment:

```text
13, 22, 36, 5, 48, 17, 39, 2, 26, 40, 29, 34, 10
```

A screenshot of the completed tree visualization was submitted to Brightspace.

## Files Included

* `Main.java`
* `BST.java`
* `Tree.java`

## What I Learned

In this lab, I practiced working with Binary Search Trees in Java. I learned how values are inserted based on whether they are less than or greater than the current node. I also practiced deleting a value from the tree, using different traversal methods, searching for values, and finding the path from the root to a specific node.
