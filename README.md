# The Fortune Barrel

A tavern luck barrel that lives on-chain, on the Gno.land **Onyx testnet**.
Anyone can call `Draw()` to pull a fortune out of the barrel; every draw is
written into a public on-chain ledger, and the realm's `Render()` serves a
gnoweb page showing the latest draws, a per-fortune tally, the rarest
fortune drawn so far, and the luckiest patrons.

Built for the **Gnome Tavern Hackathon** (Gno.land, on DoraHacks).

## Live deployment

- **Realm:** `gno.land/r/g1r62tk6as4j8atnxt5x6yy5zx8u3yzkqx2w2mjq/fortunebarrel`
- **gnoweb page:** https://onyx.testnets.gno.land/r/g1r62tk6as4j8atnxt5x6yy5zx8u3yzkqx2w2mjq/fortunebarrel
- **Deploy tx:** `DLhvQ4qm56CJ5Hye733vtA0QEGcFbpCUqER61uUXtJg=` (block 1596929, Onyx `onyx-1`)
- **First draw tx:** `1SgHqwTiPIiwlW9cWlA1bVFrCr+cTeRTnQ7cxAkVuH4=` (block 1596948)

## Demo video

A 72-second captioned walkthrough (no narration): the live deployment on
gnoweb, a real `Draw()` call from the terminal, and the realm page afterwards
with the new draw recorded in the ledger.

- **Release page:** https://github.com/lovelife7818-cyber/fortune-barrel/releases/tag/demo-v1
- **Direct download:** https://github.com/lovelife7818-cyber/fortune-barrel/releases/download/demo-v1/fortune-barrel-demo.mp4

## How it works

One realm file (`fortunebarrel.gno`, stdlib-only) holds the whole game:

- **24 written fortunes** are kept in the realm.
- **`Draw()`** picks a fortune by mixing the caller's address with the
  current block height (an FNV-1a style hash), so the result is
  deterministic for a given caller and block but not trivially gameable in
  advance. The draw — caller, fortune, block height — is appended to a
  public ledger that keeps the latest 50 draws.
- **`Render()`** serves the gnoweb page: total draws, the latest draws,
  the per-fortune tally, the rarest fortune drawn, and the top-5 luckiest
  patrons (most draws). No frontend, no off-chain state — the page is
  rendered by the chain itself.

## Draw a fortune yourself

You need a Gno.land account with some test GNOT from
[faucet.gno.land](https://faucet.gno.land) (Onyx testnet) and the `gnokey`
CLI from the [gno toolchain](https://github.com/gnolang/gno) (v1.8.1):

```sh
gnokey maketx call \
  -pkgpath gno.land/r/g1r62tk6as4j8atnxt5x6yy5zx8u3yzkqx2w2mjq/fortunebarrel \
  -func Draw \
  -gas-fee 1000000ugnot \
  -gas-wanted 10000000 \
  -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 \
  <your-key-name>
```

Then refresh the gnoweb page above — your draw is in the ledger.

## Run the tests

With the gno toolchain (v1.8.1) and a Gno source tree as `GNOROOT`:

```sh
gno test -v .
gno lint .
```

13 tests, all passing: fortune-list integrity (24, unique, non-empty),
picker determinism / range / variation by height and by caller, ledger and
tally bookkeeping, the 50-entry ledger cap, `Draw()` through a real realm
frame (caller and height recorded correctly), the rarest-fortune and
luckiest-patrons helpers, and `Render()` on an empty and a used barrel.

## Layout

| File | What it is |
|---|---|
| `fortunebarrel.gno` | The realm: fortunes, `Draw()`, ledger, `Render()` |
| `fortunebarrel_test.gno` | The test suite (13 tests) |
| `gnomod.toml` | Module `gno.land/r/g1r62tk6as4j8atnxt5x6yy5zx8u3yzkqx2w2mjq/fortunebarrel` |
