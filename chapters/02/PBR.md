## Hazard Pointer scheme
#### API rules

* `protect(l)`: protects local pointer `l` to the shared memory.
Only protected local pointer should be dereferenced.
It adds `l` to the calling thread’s *hazard pointer* list. After protection, the
user is required to validate that the shared location from which the user reads `l`, still contains `l`.
* `unprotect(l)`: releases the protection of `l` by removing `l` from the HP list.
* `retire(l)`: requests the reclamation of the referent of `l`.
The user is required to make sure a pointer is unlinked (no longer present in shared memory before retiring it).
It adds `l` to the calling thread’s thread-local reclamation list.
* `collect()`: reclaiming the retired blocks that are no longer protected by any threads, i.e., those pointers in the reclamation list but not in any thread’s protected pointer lists.
It may be called by the user or by the runtime itself to guarantee robustness.


<!-- No longer present in shared memory for treiber's stack means that cas has been performed and the node is not reachable-->

---
hideInToc: true
---

### Hazard Pointer scheme
#### Safety
<v-clicks>

Is it safe?

Yes. Let's look at the use-after-free.

</v-clicks>

---
hideInToc: true
---

### Hazard Pointer scheme
#### Safety




---
hideInToc: true
---

### Hazard Pointer scheme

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
