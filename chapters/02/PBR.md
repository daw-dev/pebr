## Hazard Pointer

````md magic-move
```rust {*} {lines:true}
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
```
```rust {*} {lines:true}
    pub fn pop(&self) -> Option<T> {
        loop {
            let cur = self.head.load();
            if cur.is_null() { return None; }

            protect(cur);
            if self.head.load() != cur {continue};

            let next = (*cur).next;
            unprotect(cur);

            if self.head.cas(cur, next)
            {
                // drop(cur); 
                retire(cur);
                return Some((*cur).data);
            }
        }
    }
```
````
