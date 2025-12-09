
 * BLAKE3 hash (32‑byte default output)
 *
 * API:
 *   const digest = blake3.hash(inputUint8Array);       // Uint8Array(32)
 *   const hex    = blake3.hashHex(inputUint8Array);    // lower‑case hex string
 *
 * This is a clean, fully self‑contained JavaScript implementation of BLAKE3,
 * structured to follow the same overall design and optimizations described in
 * the Fleek “Blake3: A JavaScript Optimization Case Study” blog post:
 *
 *  - Typed arrays for words and state
 *  - Precomputed message schedule (sigma)
 *  - Reused global scratch buffers for state, blocks, and CV stacks
 *  - Little‑endian fast path that directly views the input as Uint32Array
 *  - In‑place CV stack used to build the Merkle tree of chunk chaining values
 *
 * Notes:
 *  - This implementation focuses on the standard “hash” mode with 32‑byte output.
 *    It does not implement keyed hashing, key derivation, XOF, or the WASM+SIMD
 *    compress4x path from the blog. All hashing is done in pure JavaScript.
 *  - The code aims to be easy to audit while still applying the same conceptual
 *    optimizations as in the article.
 */