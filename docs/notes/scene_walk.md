# The scene walk that leaves out what is not in view

libIGSg.dll. Every frame `igFrustCullTraversal` visits the scene's nodes; the steps below run for each.

- `igTraversal::dispatch(node)`, `Traversal_Dispatch` (`0x10063410`), thiscall, one argument popped. With the
  traversal's byte `+0x08` clear, it calls the handler for the node's type: the traversal's handler list is at `+0x1c`,
  the list's data at `+0x10`, the index the node's word `+0x18`. The handler is cdecl, `(traversal, node)`, and its
  answer is the dispatch's: 0 to go on, 1 to stop this group, 2 to stop the walk.
- `igTraverseGroup` (`0x10063550`) dispatches each child of a group, from the list the node names at `+0x1c`. Around
  its call, which returns to `TraverseGroup_Visited` (`0x10063579`), ESI is the child's place in the list and EDI the
  list's end; an answer of 0 moves ESI on by one place, and EAX, ECX and EDX are set again before they are read.
- `igFrustCullNode`, `FrustCull_Node` (`0x100485B0`), is the handler of every type that can be left out. When the
  traversal's flags `+0xe4` have bit `0x200` and the node has a bound (`+0x0c`), it runs `FrustCull_TestBox` on the
  bound, which is used as it is when its `getMeta` (virtual `+0x50`) is `igAABox::_Meta` (import slot
  `imp_AABoxMeta`), and otherwise first turned into a box in the traversal's scratch box (`+0x1d8`).
- `0x100484C0(traversal, node, verdict)` acts on the verdict. 2 and 4, outside the view, answer 0 and touch nothing.
  1 and 5, wholly inside, visit the node with a handler list that no longer tests. 3, crossing the edge, visits it with
  the ordinary one.
