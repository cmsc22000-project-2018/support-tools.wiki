**Design Document:**
V.0.3 - Elizabeth and Marco @ 10:03PM 4.24.18

**Function Calls:**

enter_shell();

_Within Shell:_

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
