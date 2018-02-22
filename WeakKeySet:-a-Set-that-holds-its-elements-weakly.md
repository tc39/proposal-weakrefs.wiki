The following code implements the `Set` API, including enumeration, and thus makes visible the non-determinism of garbage collection.

In the following code, `NULL` stands for either `null` or `undefined` depending on
https://github.com/tc39/proposal-weakrefs/issues/25

```js
function makeDerefIterator(ws, refIter, isPair = false) {
  return {
    next() {
      while (true) {
        const refResult = refIter.next();
        if (refResult.done) {
          return refResult;
        }
        let value = refResult.value.deref();
        if (value !== NULL && ws.has(value)) {
          if (isPair) {
            value = [value, value];
          }
          return { value, done: false };
        }
      }
    },
    [Symbol.toStringTag]: 'WeakKeySet Iterator'
  };
}

/**
 * Set API, but does not inherit from Set
 */
class WeakKeySet {
  #ws = undefined;
  #group = undefined;
  #refSet = undefined;

  #init() {
    this.#ws = new WeakSet();
    const refSet = new Set();
    this.#group = new WeakRefGroup(iter => {
      for (const wr of iter) {
        refSet.delete(wr);
      }
    });
    this.#refSet = refSet;
  }

  constructor(opt_iterable = undefined) {
    this.#init();
    if (opt_iterable) {
      for (const v of opt_iterable) {
        this.add(v);
      }
    }
  }

  static get [Symbol.species]() { return this; }
  delete(v) { return this.#ws.delete(v); }
  has(v) { return this.#ws.has(v); }

  add(v) {
    this.#ws.add(v);
    const wr = this.#group.makeRef(v, undefined);
    this.#refSet.add(wr);
  }

  clear() {
    this.#group.shutdown();
    this.#refSet.clear();
    this.#init();
  }

  values() {
    const refIter = this.#refSet[Symbol.iterator]();
    return makeDerefIterator(this.#ws, refIter);
  }

  entries() {
    const refIter = this.#refSet[Symbol.iterator]();
    return makeDerefIterator(this.#ws, refIter, true);
  }

  forEach(callback, thisArg = undefined) {
    for (const e of this) {
      callback.call(thisArg, e, e, this);
    }
  }

  get size() {
    let count = 0;
    for (const e of this) {
      count++;
    }
    return count;
  }
}

WeakKeySet.prototype[Symbol.iterator] =
  WeakKeySet.prototype.keys =
  WeakKeySet.prototype.values;

WeakKeySet.prototype[Symbol.toStringTag] = 'WeakKeySet';
```