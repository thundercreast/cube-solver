# Stockfish engine (self-hosted)

`stockfish-19-lite-single.js` and `.wasm` are unmodified files from the
[stockfish](https://www.npmjs.com/package/stockfish) npm package, version 19.0.1
(Stockfish.js by Chess.com, based on [Stockfish](https://github.com/official-stockfish/Stockfish)).
They are licensed under the GNU GPL v3, see `COPYING.txt`. Source code is available at
https://github.com/nmrugg/stockfish.js and https://github.com/official-stockfish/Stockfish.

The page loads this copy first and falls back to the jsDelivr and unpkg CDNs only if it is missing.
