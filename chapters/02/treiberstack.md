## Example: Treiber's stack

```rust {*} {lines:true}
struct Node<T> {
    data: T,
    next: *mut Node<T>,
}

struct Stack<T> {
    head: Atomic<*mut Node<T>>, // initially null
}
```

---
hideInToc: true
layout: two-cols-header
---
## Example: Treiber's stack
::left::
```rust {*} {lines:true}
impl<T> Stack<T> {
    pub fn push(&self, data: T) {
        let node = Node::new(data);

        loop {
            let cur = self.head.load();
            (*node).next = cur;

            if self.head.cas(cur, node)
            {
                break;
            }
        }
    }
}
```
::right::
```rust {*} {lines:true}
impl<T> Stack<T> {
    pub fn pop(&self) -> Option<T> {
        loop {
            let cur = self.head.load();
            if cur.is_null() { return None; }

            let next = (*cur).next;
            if self.head.cas(cur, next)
            {
                drop(cur); // unsafe reclamation
                return Some((*cur).data);
            }
        }
    }
}
```

<style>
.two-cols-header {
  column-gap: 20px; /* Adjust the gap size as needed */
}

</style>
<!--
The load needs to be there to prevent the compiler to optimize out the read and fetch it from cache instead of memory.

Another thread might concurrently read (*cur).next;
-->
