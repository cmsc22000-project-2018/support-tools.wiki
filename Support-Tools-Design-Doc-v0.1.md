# Purpose
A tool which, when given a trie, will print out a visualization of the trie for debugging purposes. 

# Method
Given a dictionary stored in a trie, we will use the shell to print out representations of the trie in alphabetical order. There will be four different types of visualizations.
 
## Exhaustive Visualization
The first will be exhaustive and print out all possible paths:
***
b

b-e

b-e-t

b-e-t-s

b-e-t-t

b-e-t-t-e

b-e-t-t-e-r

b-e-t-t-e-r-s
***

## Leaf Visualization
The second visualization will print out each leaf of the trie. 
***
b-e-t-t-e-r-e-d

b-e-t-t-e-r-m-e-n-t

b-e-t-t-e-r-s
***

## Word Visualization
The third visualization will print out every word in the trie.
***   
b-e-t

b-e-t-s

b-e-t-t-e-r

b-e-t-t-e-r-s

b-e-t-t-e-r-m-e-n-t
***   

## Subtree Visualization
The fourth visualization will take a string (not necessarily a word) and print all of its children
***
input: 

b-e-t-t


output:

b-e-t-t 

b-e-t-t-e

b-e-t-t-e-r

b-e-t-t-e-r-m

b-e-t-t-e-r-m-e

b-e-t-t-e-r-m-e-n

b-e-t-t-e-r-m-e-n-t

b-e-t-t-e-r-s
***

# Shell Functionality
_API (These simply call the API, written by their respective teams):_
+ trie_t* new_trie();
+ void import_trie(trie_t*);
+ void add_node(trie_t*);
+ void remove_node(trie_t*, node_t*);

_Our functions:_
+cvoid visualize(trie_t*);
+ trie_t* trace(trie_t*, node_t*);
+ trie_t* isolate_subtreee(trie_t*, node_t*);

**Elaborations:**

_visualize_ - Takes a pointer to a trie, and produces a list of all the leafs step by step.
For example, for a trie that terminates in the leafs nodes "thee", "then", and "thrice", it produces:

+ t-h-e-e
+ t-h-e-n
+ t-h-r-i-c-e

Then, from this visualization, it is clear that "the" (as well as "th" and "t" etc.) are also nodes of the trie.

_trace_ - This function takes a node and traces the path from that node to the head of the tree. It then produces this as a trie. For example, from the above tree and the node of the terminal "e" in "thee" it produces the full path from the head of the tree to that "e" as a seperate tree. 

_isolate_subtree_ - This will take a trie and a node and output a pointer to a subtree with the given node as its head and all child entries as in the original tree.
