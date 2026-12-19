## Hi, I'm Aleksander — Suprematist

I work on making World of Warcraft 3.3.5a run properly. Engine-level optimization,
Lua runtime work, and addons that fix things the client got wrong sixteen years ago.

Everything here targets **WotLK 3.3.5a (build 12340)** and is MIT licensed.

### Main projects

| Project | What it does |
|---|---|
| **[WowClient64](https://github.com/suprepupre/64-Releases)** &nbsp;·&nbsp; C++ | Native 64-bit WoW 3.3.5a client with Native Vulkan, D3D11, D3D9, built-in updater, and engine optimizations. |
| **[wow_optimize](https://github.com/suprepupre/wow-optimize)** &nbsp;·&nbsp; C++ | Engine-level optimization DLL. Replaces the allocator, adds Lua VM and file I/O fast paths, fixes the 16-year combat log bug, and ships a frame-time benchmark so you can check any of it yourself. |
| **[LuaBoost](https://github.com/suprepupre/LuaBoost)** &nbsp;·&nbsp; Lua | Addon-side companion. Garbage collection control, loading-screen event suppression, and shared APIs for addon authors. |

The two are designed to work together — the DLL handles the engine, LuaBoost
handles what runs on top of it.

### Addons

| Project | What it does |
|---|---|
| **[WA_SafeGuard](https://github.com/suprepupre/WA_SafeGuard)** &nbsp;·&nbsp; Lua | Backs up WeakAuras so a forced disconnect cannot wipe your auras. |
| **[DefileAlert](https://github.com/suprepupre/DefileAlert)** &nbsp;·&nbsp; Lua | Calls out the Defile target on Lich King the same frame the server packet arrives. |

### How I work on this

Optimizations get removed when they turn out not to help. Several features shipped
on the assumption that skipping an engine call only skips work, and each was wrong
about what the call did — so they are gone, and the release notes say why. The
frame-time benchmark exists because for a long time there was no way to tell.

Bug reports with a log attached are the most useful thing anyone sends me.

### Support

If you find these projects useful and want to support development:

- **Boosty:** https://boosty.to/suprematistwow/donate

| Currency | Network | Address |
|---|---|---|
| **BTC** | Bitcoin | `bc1qxjf9xlsmewpxmqv5dpusrx8s4552cpqztzvu97` |
| **USDT** | TRC20 (Tron) | `TE9QmGm32cRG5uTbLEgKQUD7qJGUqhgVyi` |
| **USDT** | Arbitrum One | `0xc044323E1945E7962E73ADc1eC982dde2D6A1D36` |
| **ETH** | ERC20 (Ethereum) | `0xc044323E1945E7962E73ADc1eC982dde2D6A1D36` |
| **BNB** | BEP20 (BNB Smart Chain) | `0xc044323E1945E7962E73ADc1eC982dde2D6A1D36` |

> Double-check the selected network before sending.
