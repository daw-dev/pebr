## Epoch-Based Reclamation
### API rules

It aims to improve on synchronization costs by protecting *multiple local pointers* at once.

EBR provides the following functions:
<v-clicks depth="2">

* `set_active()`, `set_quiescent()`: A thread accessing shared memory or not. 
User makes sure that: 
    1. Shared memory is accessed only inside an active state.
    2. A local pointer created in an active state by reading shared memory, should be dereferenced only in the same active state without switching to a quiescent state.
* `retire(l)`: Requesting the reclamation of the referent of `l` (similar to HP). It has to be called in an active state.
* `collect()`: Reclaiming blocks that are retired in an old enough active state.

</v-clicks>


---
hideInToc: true
layout: two-cols-header
---

## Epoch-Based Reclamation

::left::
````md magic-move
```rust {*} {lines:true}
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
```
```rust {*} {lines:true}
    pub fn push(&self, data: T) {
        let node = Node::new(data);

        set_active();
        loop {
            let cur = self.head.load();
            (*node).next = cur;

            if self.head.cas(cur, node)
            {
                break;
            }
        }
        set_quiescent();
    }
```
````

::right::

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
        set_active();
        loop {
            let cur = self.head.load();
            if cur.is_null() { return None; }

            let next = (*cur).next;
            if self.head.cas(cur, next)
            {
                let data = (*cur).data;
                retire(cur); // replaces drop(cur)
                set_quiescent();
                return Some(data);
            }
        }
    }
```
````
<style>
.two-cols-header {
  column-gap: 20px; /* Adjust the gap size as needed */
}
</style>

---
hideInToc: true
---

## Epoch-Based Reclamation
### Safety
We can show that use-after-free is prevented, thanks to *epoch consensus*:
1. An active thread is pinned at a **local epoch**.
2. The local epochs of the concurrent active threads might be different, but the are guaranteed not to skew too much.
3. Only those pointers retired at old enough epochs are reclaimed.

Or in other words...

---
hideInToc: true
---

## Epoch-Based Reclamation
### Safety

<img src="/images/epoch_consensus.png" alt="Epoch Consensus" class="w-120 mx-auto my-4" />


- $A(e)$: An active state of a thread pinned at local epoch $e$, bounded by its beginning $B(e)$ and its end $E(e)$.
- $G(e)$: The global epoch advancing to value $e$.
- $R(b)$: Retiring block $b$ (calling `retire(b)`).
- $D(b)$: Dereferencing a pointer to block $b$ (e.g., reading <code>b$\rightarrow$data</code>).
- $F(b)$: Freeing (reclaiming) block $b$ from memory (inside `collect()`).

---
hideInToc: true
---

## Epoch-Based Reclamation
### Safety

The two rules in epoch consensus are:

1. $G(e) \rightarrow B(e)$: A thread cannot start an active state pinned at $e$ until the global epoch has reached $e$.
2. $E(e) \rightarrow G(e + 2)$: The global epoch cannot advance to $e + 2$ until every active state pinned at $e$ has ended.

---
hideInToc: true
---

## Epoch-Based Reclamation
### Remarks

Epoch reduces synchronization cost because RAW synchronization happens not for each dereference but only at the beginning of each active state.

More specifically, RAW synchronization is necessary at $B(e)$ to publish that the epoch $e$ is protected, thereby preventing the global epoch from advancing to $e + 2$.

<v-click>

BUT...

</v-click>

<v-click>

It is **not robust**, i.e. a non cooperative thread may not exit an active state, thereby blocking the global epoch advancements.

</v-click>
