# Rust Rules: Unsafe Code And Memory

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Never pass null pointers to `ptr::read`, `ptr::read_unaligned`, `ptr::read_volatile`, `ptr::replace`, `ptr::write`, `ptr::write_bytes`, `ptr::write_unaligned`, `ptr::write_volatile`, `ptr::copy`, `ptr::copy_nonoverlapping`, `ptr::swap`, `ptr::swap_nonoverlapping`, `slice::from_raw_parts`, or `slice::from_raw_parts_mut`; use `NonNull::dangling().as_ptr()` for zero-length access.
- Create null pointers with `std::ptr::null()` or `std::ptr::null_mut()`, never with `0 as *const T` or `0 as *mut T`.
- Never perform pointer arithmetic (`offset`, `wrapping_add`, `wrapping_sub`) on pointers to zero-sized types; it has no effect.
- Never transmute between types where the conversion is invalid on every architecture, for example `transmute::<char, *const T>`; use an explicit, valid conversion.
- Never transmute a collection into a collection of another element type (`Vec<u16>` into `Vec<u32>`); convert the elements with `into_iter().map(u32::from).collect()`.
- Never transmute a null pointer into a reference; use `Option<&T>` to represent absence.
- Never create a null function pointer via `transmute`; use `Option<fn()>` to represent absence.
- Never evaluate `std::mem::transmute` eagerly, for example as the argument of `bool::then_some`; use the lazy `then(|| unsafe { transmute(value) })` so the transmute executes only after the validity check succeeds.
- Never call `MaybeUninit::uninit().assume_init()` except to produce an array or tuple of `MaybeUninit` values; initialise the value first.
- Never call `set_len` directly after `Vec::with_capacity`, `Vec::new`, `Vec::default`, or `reserve` without initialising the elements; use `vec![0; length]` or `resize`.
- Never replace a value with `mem::uninitialized()` or `mem::zeroed()` via `mem::replace`; a panic exposes the uninitialised value. Use `take_mut::take`, or `mem::take` where the type implements `Default`.
- Never pass `size_of::<T>()` or `size_of_val` as an element count, for example to `ptr::copy_nonoverlapping`, which counts elements, not bytes; pass the element count.
- Never cast slice pointers between element types of different sizes (`*const [u8]` to `*const [u32]`); construct the resulting slice pointer with `ptr::slice_from_raw_parts` and a recomputed length.
