## Example: Treiber's stack

````md magic-move
```rust {*} {lines:true}
struct Node<T> {
    data: T,
    next: *mut Node<T>,
}

struct Stack<T> {
    head: Atomic<*mut Node<T>>, // initially null
}
```
```rust {*} {lines:true}
impl<T> Stack<T> {
    pub fn push(&self, data: T) {
        todo!()
    }

    pub fn pop(&self) -> Option<T> {
        todo!()
    }
}
```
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

    pub fn pop(&self) -> Option<T> {
        todo!()
    }
}
```
```rust {*} {lines:true}
impl<T> Stack<T> {
    pub fn push(&self, data: T) {
        // ...
    }

    pub fn pop(&self) -> Option<T> {
        todo!()
    }
}
```
```rust {*} {lines:true}
impl<T> Stack<T> {
    pub fn push(&self, data: T) {
        // ...
    }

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
```rust {*} {lines:true}
impl<T> Stack<T> {
    pub fn push(&self, data: T) {
        // ...
    }

    pub fn pop(&self) -> Option<T> {
        // ...
    }
}
```
````

<!--
The load needs to be there to prevent the compiler to optimize out the read and fetch it from cache instead of memory.

Another thread might concurrently read (*cur).next;
-->
