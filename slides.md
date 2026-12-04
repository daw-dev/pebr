---
theme: tokyo-night-storm
hideInToc: true
---
# A Marriage of Pointer- and Epoch-Based Reclamation

## Bogni Francesco & Dalla Betta Davide

---
hideInToc: true
---

# A Marriage of Pointer- and Epoch-Based Reclamation

## Table of Contents

<Toc minDepth="1" maxDepth="1" />

---

# The Problem

![CAS Linked List](/images/cas-list.svg)

---

# The Desired Solution

- **Robust**: A non-cooperative thread does not prevent the other threads from reclaiming an unbounded number of blocks;
- **Fast**: Significant time overhead is not incurred due to, e.g., expensive fence synchronization for each dereference
    to the shared memory;
- **Compact**: Significant space overhead is not incurred due to, e.g., per-block metadata;
- **Self-contained**: It neither relies on special hardware/OS supports nor intrusively affects execution environments,
    e.g., installing an interrupt handler;
- **Widely applicable**: It supports a variety of data structures without significant restrictions.

---

# Example

## Treiber's stack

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
            let cur = self.head.load(Ordering::Acquire);
            if cur.is_null() {
                return None;
            }

            let next = unsafe { (*cur).next };
            if self
                .head
                .compare_exchange_weak(cur, next, Ordering::Release, Ordering::Relaxed)
                .is_ok()
            {
                // Reproduces the exact bug from the C++ snippet:
                // 1) Unsafe reclamation while other threads might read `(*cur).next`
                // 2) Reading `cur.data` after freeing `cur`
                unsafe {
                    drop(Box::from_raw(cur)); // unsafe reclamation
                    return Some(ptr::read(&(*cur).data));
                }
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
