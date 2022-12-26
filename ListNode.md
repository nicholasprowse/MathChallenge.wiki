We start by creating a class to represent each node. Each node contains an element, and two children, each of which is also a node. All of these are optional, however, when we create our List class, we will enforce the rule that each node will have either an element, or both children, but cannot have an element and children.

    class ListNode<T>(var element: T? = null, leftChild: ListNode<T>? = null, rightChild: ListNode<T>? = null ) {
        ...
    }

I have not specified the left and right children as instance variables, since it is convenient to have a custom setter for them to ensure the parent is always set correctly

    private var parent: ListNode<T>? = null
    var leftChild: ListNode<T>? = null
        set(node) {
            node?.parent = this
            field = node
        }
    var rightChild: ListNode<T>? = null
        set(node) {
            node?.parent = this
            field = node
        }

    init {
        this.rightChild = rightChild
        this.leftChild = leftChild
    }

As mentioned earlier, we also want references to the next and previous nodes to make iteration efficient. Again, we have custom setters to make sure that every time we set the next node, the previous node on the other node is set accordingly. In this case, we need private backing variables to ensure we do not get in an infinite loop setting the next/previous nodes

    private var _nextNode: ListNode<T>? = null
    var nextNode: ListNode<T>? get() = _nextNode
        set(node) {
            node?._previousNode = this
            _nextNode = node
        }

    private var _previousNode: ListNode<T>? = null
    var previousNode: ListNode<T>? get() = _previousNode
        set(node) {
            node?._nextNode = this
            _previousNode = node
        }

Each node can contain many children. Starting from a given node, you can move through the children until you reach the bottom layer (indicated by null children, or alternatively, a non null element). This bottom layer contains the elements in the list. When it comes to creating the List class, we will find it convenient to have access to the first and last nodes that are children of a given node. That is, for some node, a reference to the left most and right most children of the node on the bottom layer of the tree. It is fairly straight forward to create getters for these using recursion. If the node has no children, it is both the first and last node. Otherwise, a nodes first child is the same as the left childs first node, and an analogous statement can be said of the last node

    val firstNode: ListNode<T> get() = leftChild?.firstNode ?: this
    val lastNode: ListNode<T> get() = rightChild?.firstNode ?: this

One final thing required for the node is the ability to make a copy of it. This will be needed when it comes to resizing a list. Again, this is fairly straight forward using recursion, simply by creating a new node with the same element, and setting the left and right children to be copies of the existing nodes left and right children. The only thing we need to be careful about is ensuring the next and previous node references are all set correctly. Assuming the left and right children are copied properly (next and previous references set), there will only be one link that needs to be set. The link from the last node on the left side, to the first node on the right side. It turns out, these are the only nodes we need to link in this method. All the other nodes will be properly linked in recursive calls to copy. One thing to note here is that we are not copying the elements. If the elements are mutable objects, this could in theory pose a problem. However, due to the way this method is going to be used in the List class, this will not be an issue, as all the duplicated elements will ultimately be replaced with another object

    fun copy() : ListNode<T> {
        val newNode = ListNode(element)
        newNode.leftChild = leftChild?.copy()
        newNode.rightChild = rightChild?.copy()
        newNode.leftChild?.lastNode?.nextNode = newNode.rightChild?.firstNode
        return newNode
    }