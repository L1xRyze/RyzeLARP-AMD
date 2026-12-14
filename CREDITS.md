# Credits — RyzeLARP-AMD v1.1.0

*Français plus bas.*

RyzeLARP-AMD is L1xRyze's own distribution of LARP for AMD Radeon cards. It is built on the work of the
original developers and on community contributions. Every author keeps the credit for their work. The
source code is GPL-3.0-or-later, like the projects it comes from ([LICENSE](LICENSE)).

## Projects it is built on

- **[LARP AMD](https://github.com/iceboerg00/larp-amd)** by iceboerg00: the base of this distribution, tag
  `v2026.12.06-amd-4.5.1`, commit `f074d77`. Its README describes it as a modified version of
  [VIctory](https://github.com/Marvisak/VIctory) and links the community fork
  [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp).
- **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)**: the original fix of the RDNA 4
  optimizer crash ([pull request 1723](https://github.com/gamingwithhomie/larp/pull/1723)), and other fixes below.
- **[larpcity/larp](https://github.com/larpcity/larp)** and its contributors: most of the fixes below.
- **[Darp](https://github.com/Zackpaul15/Darp)** by Zackpaul15: the dedicated present queue, FSR frame
  generation on an async compute queue, and the fixes of its STAB-005 review.
- **[vodka-rdna](https://github.com/VGLALALA/vodka-rdna)** by VGLALALA, **[larp-amd-mix](https://github.com/unluckiestly/larp-amd-mix)**
  by unluckiestly, and the forks they credit (SousaTrashBin/larp, ReVIctory, larp-xmem).
- **L1xRyze**: choice and integration of the changes, ports to this tree, builds, packaging and tests
  of RyzeLARP-AMD.

Third-party components and their licenses: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Crédits (français)

RyzeLARP-AMD est la distribution de LARP de L1xRyze pour les cartes AMD Radeon. Elle repose sur le
travail des développeurs d'origine et sur des contributions de la communauté, listés ci-dessus et dans le
tableau ci-dessous. Chaque auteur garde le crédit de son travail. Le code source est sous GPL-3.0-or-later,
comme les projets dont il provient.

## The 79 changes of v1.1.0 on LARP AMD `f074d77` / Les 79 changements de la v1.1.0 sur LARP AMD `f074d77`

In the order they were integrated. "Author" is the author of the original change; "port" means L1xRyze
adapted someone else's change to this tree. The full source change is
[sources/RyzeLARP-AMD-v1.1.0-on-larp-amd-f074d77.diff](sources/RyzeLARP-AMD-v1.1.0-on-larp-amd-f074d77.diff).

Dans l'ordre d'intégration. « Author » est l'auteur du changement d'origine ; « port » signifie que
L1xRyze a adapté le changement d'un autre auteur à cet arbre.

| # | Change | Author | Origin |
|---|---|---|---|
| 1 | shader: the optimiser keeps the index of a non-uniform heap handle apart from an equal uniform one (amdxc64 +0x861b9f on RDNA 4; port of gamingwithhomie/larp#1723 to 4.5.1) | L1xRyze (port) | [gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723) (original optimizer fix), ported to LARP AMD 4.5.1 |
| 2 | Ports from larpcity: heap indices of one kind still merge after one of the other kind (c17045a); #1836, #1742, #1765, #1329, #1419; FSR frame generation paced from the generated frame (ba5dd55, 01a17c4, adapted: LARP_FG_PACE_MADE) | L1xRyze (ports) | larpcity/larp: [c17045a](https://github.com/larpcity/larp/commit/c17045ac3c877657240f628177018639455015fc) (gamingwithhomie), [#1836](https://github.com/larpcity/larp/pull/1836) (RedactedMule), [#1742](https://github.com/larpcity/larp/pull/1742) and [#1765](https://github.com/larpcity/larp/pull/1765) (Antoan Peychev), [#1329](https://github.com/larpcity/larp/pull/1329) (ZOT), [#1419](https://github.com/larpcity/larp/pull/1419) (weidana678-star), [ba5dd55](https://github.com/larpcity/larp/commit/ba5dd55c01f002bb9d12404c5ac6a97f1b250724) (Oliwier Kulczycki), [01a17c4](https://github.com/larpcity/larp/commit/01a17c4540fce6beb10be05085b4c61bf95b99e5) (Logan) |
| 3 | AMD: two more pixel programs in the default safer-form list, each learned after a device removal on two players' PCs (35dff73759428365 on RX 9000, issues 476 and 479; b37565055f2f7d3b on RX 7000, issues 493 and 526) | larp-amd-fix (iceboerg00/larp-amd), with Claude Opus 5.5 | iceboerg00/larp-amd [a36fdaf6d](https://github.com/iceboerg00/larp-amd/commit/a36fdaf6d8e928e498ba33d661f480e54ea7140c) |
| 4 | Descriptors: host slots that showed textures the title released are made null | larp-amd-fix (iceboerg00/larp-amd), with Claude Opus 5.5 | iceboerg00/larp-amd [88c323fcf](https://github.com/iceboerg00/larp-amd/commit/88c323fcfe11940fd82d04ef6708d4cbc995e089) |
| 5 | Descriptors: the line of slots made null after a release counts those not counted made | larp-amd-fix (iceboerg00/larp-amd), with Claude Opus 5.5 | iceboerg00/larp-amd [5c926aae0](https://github.com/iceboerg00/larp-amd/commit/5c926aae0c5dc9dba09f1d315876520ff4599d1c) |
| 6 | docs: the LARP_NO_LIVE_QUADS line of a36fdaf (its documentation half, kept apart from the cherry-pick above where it conflicted) | L1xRyze (port) | documentation part of iceboerg00/larp-amd [a36fdaf](https://github.com/iceboerg00/larp-amd/commit/a36fdaf6d8e928e498ba33d661f480e54ea7140c) (larp-amd-fix) |
| 7 | shader: LARP_LOOP_EXIT and LARP_JOIN_EDGES (AMD register pressure), on by default on Windows, off under Wine | ambrosia-works | larpcity/larp [ca64b8f7f](https://github.com/larpcity/larp/commit/ca64b8f7f1446c4d3de0b24ae75bd09b7ccafc4d) |
| 8 | sparse: the graphics queue goes behind the copies sent so far before it maps or unmaps tiles of the pieces' buffers (issue 698) | larp-amd-fix (iceboerg00/larp-amd), with Claude Opus 5.5 | iceboerg00/larp-amd [be97eb589](https://github.com/iceboerg00/larp-amd/commit/be97eb589c889b744fd5552a76bf806c3040c403) |
| 9 | fix(gpu): retire a descriptor reference before reusing its slot (pull request 726) | TibixDev, with Claude Opus 5.5 | iceboerg00/larp-amd [c7d9aa164](https://github.com/iceboerg00/larp-amd/commit/c7d9aa1640d7f0ac264919f18aa59187740f61d1) |
| 10 | fix(gpu): reserve the local placement budget atomically (pull request 727) | TibixDev, with Claude Opus 5.5 | iceboerg00/larp-amd [b53f699e0](https://github.com/iceboerg00/larp-amd/commit/b53f699e00b9fe15c2f90522a6b7359d0f9950d2) |
| 11 | fix(gpu/rt): scan all block records when sizing packed index buffers (#2282) | turnip | larpcity/larp [e94d3ce22](https://github.com/larpcity/larp/commit/e94d3ce225ec4f49c756bb160a4a725690b8263e) |
| 12 | fix(gpu/queue): held queue waits and signals retain a reference to their fence (#3033) | egemego | larpcity/larp [6e1c82a24](https://github.com/larpcity/larp/commit/6e1c82a249eb1ccbfc7827e426aa54cdb86d12d6) |
| 13 | shader: LARP_LOOP_EXIT keeps a lane's loops bounded after it meets a limit (larpcity 844) | ambrosia-works | [larpcity/larp pull request 844](https://github.com/larpcity/larp/pull/844); same code as [iceboerg00/larp-amd pull request 911](https://github.com/iceboerg00/larp-amd/pull/911) |
| 14 | shader: test that a lane cut by an inner loop's limit leaves the outer loop (larp-amd 911) | mahhnameisjeff | [iceboerg00/larp-amd pull request 911](https://github.com/iceboerg00/larp-amd/pull/911) |
| 15 | fix(shader/isa): v_interp_*_f16 omod/clamp/op_sel (the interpolation part of larpcity/larp pull request 2095) | egemego | iceboerg00/larp-amd [3891806](https://github.com/iceboerg00/larp-amd/commit/3891806ccf813b22f786c8db690631c5245d7ccc), port of larpcity/larp pull request 2095 |
| 16 | fix(gpu/draw): build a table's list whole when the list before is short of records | jfm1894, with Claude Opus 5.5 | larpcity/larp [cc28bd6b8](https://github.com/larpcity/larp/commit/cc28bd6b8126b2fcd527a62c86145da1e0603730) |
| 17 | fix(gpu/draw): build a table's list whole when the list before has words or places of another size | jfm1894, with Claude Opus 5.5 | larpcity/larp [68017d430](https://github.com/larpcity/larp/commit/68017d430fce0bf66d7f8bed1ae985d1b9086e75) |
| 18 | fix(gpu): refuse rectangles draws whose scratch size overflows u64 (#2251) | turnip | larpcity/larp [f243a15a8](https://github.com/larpcity/larp/commit/f243a15a8f955f5ee025acf6683884f8bec4553b) |
| 19 | fix(gpu): bound rectangles() vertex range in u64 | amazedturnip | larpcity/larp [bcbba29df](https://github.com/larpcity/larp/commit/bcbba29df27e23f484689b8efdc0217dba995c97) |
| 20 | Descriptors: a sampler's record in a heap of views becomes a null view (supersedes #665) (#3196) | Jeff Mitchell, with Claude Opus 5.5, SnakeD | larpcity/larp [c5afd02d7](https://github.com/larpcity/larp/commit/c5afd02d7601963fae1d01bc31e0920f953189d7) |
| 21 | fix(gpu/readbacks): fix seqlock ordering and stale-hash race in closing()/check() (#1774) | Antoan Peychev | larpcity/larp [590f3e7db](https://github.com/larpcity/larp/commit/590f3e7db5360b96c8e0d07f8f6d08cd9ea3c698) |
| 22 | fix(gpu/fence): block on ID3D12Fence::SetEventOnCompletion(NULL) (#2201) (#2215) | Mert Bak | larpcity/larp [1a2857790](https://github.com/larpcity/larp/commit/1a285779067b182b4b155840e0353e1409c2f390) |
| 23 | fix(gpu): normalize invalid enhanced barrier scopes (#2389) | vanya890 | larpcity/larp [365b2487c](https://github.com/larpcity/larp/commit/365b2487c9cb95b8ae49d216f0550e5b7ccb26cd) |
| 24 | fix(gpu): saturate sparse buffer range arithmetic (#2197) | vanya890 | larpcity/larp [555f45316](https://github.com/larpcity/larp/commit/555f453167d550a2a0eeac8b683fda6920b2c91f) |
| 25 | fix(xgamesave): a save blob that cannot be read is not lost moving the old layout (#1760) | Kal0s-design, with Claude Opus 5.5 | larpcity/larp [71db81435](https://github.com/larpcity/larp/commit/71db8143536496ddd7e4249d06d64c62cbeb91d0) |
| 26 | Merge #2293 | Mike | larpcity/larp [7fcf1b3de](https://github.com/larpcity/larp/commit/7fcf1b3deebf30c46bc3c91e012b0e8fec767fd0) |
| 27 | [FATAL, crash etc] Stop ray-tracing loops from running forever (fixes crashes and stutter) | shadowdev, with Claude Opus 5.5 | [iceboerg00/larp-amd pull request 873](https://github.com/iceboerg00/larp-amd/pull/873) |
| 28 | Clamp indirect dispatches of the ray-traced lighting (GPU hang guard) | shadowdev, with Claude Opus 5.5 | [iceboerg00/larp-amd pull request 873](https://github.com/iceboerg00/larp-amd/pull/873) |
| 29 | Keep the selected swap-chain size with a larger HUD plane | yyc160 | larpcity/larp [3bde1023c](https://github.com/larpcity/larp/commit/3bde1023c1c608a728ba5bccca5e14689bcd625a) |
| 30 | pipelines: SEH guard around host Create*PipelineState (LARP_COMPILER_GUARD, on by default on AMD) (pull request 584) | Gabriel, with Claude Opus 5.5 | [iceboerg00/larp-amd fdfe2bd8f](https://github.com/iceboerg00/larp-amd/commit/fdfe2bd8f48c5cb273e8cf1e560062d50b441f02) |
| 31 | pipelines: name the caller of a driver call to a null address under LARP_COMPILER_GUARD | L1xRyze, with unluckiestly | [unluckiestly/larp-amd-mix 64eb86eb5](https://github.com/unluckiestly/larp-amd-mix/commit/64eb86eb5255d36da1f28e1bad82c49fd86b43f4) |
| 32 | byteviews: saturate the 4 GiB view guard, sanitize the null SRV description, check the byte-offset multiplications (pull request 189) | ending3729, with Claude Opus 5.5 | [iceboerg00/larp-amd f5642cce4](https://github.com/iceboerg00/larp-amd/commit/f5642cce4518e715f30dba8794ea3f6170fd46d7) |
| 33 | fix(gpu/bvh): guard the console prebuild call and empty-buffer sizing (#4927) | Saurabh Bhoir | [larpcity/larp de4ae5b48](https://github.com/larpcity/larp/commit/de4ae5b484c93a630ab53598582582271b9fe3c8) |
| 34 | fix(gpu/rt): bounds-check meshlet decode indices and sanitize NaN/Inf vertices before BLAS builds (#2004) | egemego | [larpcity/larp c5f9a1d1a](https://github.com/larpcity/larp/commit/c5f9a1d1ac5cf92566610a59701f26d0a8f6b5a1) |
| 35 | fix(gpu/memory): leave pages past the directory offsets unmapped (#4974) | Saurabh Bhoir | [larpcity/larp bc1f1dbbf](https://github.com/larpcity/larp/commit/bc1f1dbbf99f724bd1b09cfe05d9e53813ab43e9) |
| 36 | fix(gpu/texture): validate cached Through layouts against current resource descriptions (#1998) | egemego | [larpcity/larp 5345a1c96](https://github.com/larpcity/larp/commit/5345a1c960d30cb7adda975db7144f92b2d4c209) |
| 37 | formats: reject overlapping depth slices before volume copies (pull request 422) | Yoshi-233, with Claude Opus 5.5 | [iceboerg00/larp-amd 4f3d904b1](https://github.com/iceboerg00/larp-amd/commit/4f3d904b1a2c45135895c8b8f4d2e0e803b6fe9b) |
| 38 | audio: keep the XMA carry host-side, only a marker in the overlap buffer (larpcity/larp pull request 722) | smacket, with Claude Opus 5.5 | [iceboerg00/larp-amd 3db0ed660](https://github.com/iceboerg00/larp-amd/commit/3db0ed660c04161731bdd239dbd03602db685b3a) |
| 39 | fix(hooks): give the title's alias pool the most pages its count holds (#4585) | gamingwithhomie | [larpcity/larp 897761985](https://github.com/larpcity/larp/commit/89776198575392cf696dceeb957fb85f05c25b5a) |
| 40 | Card waits: the relay's fetch and a level read back go through wait_card; release builds wait in 1 s slices | larp-amd-fix (iceboerg00/larp-amd), with Claude Opus 5.5 | [iceboerg00/larp-amd ec87aa3d5](https://github.com/iceboerg00/larp-amd/commit/ec87aa3d596a298f88113805dcace6bd204a3c0d) |
| 41 | diag(gpu): device-removed reports bound the window by Enhanced Barriers too, and learn each pixel program once (from pull request 489) | mishap, with Claude Opus 5.5 | [iceboerg00/larp-amd 0873478f5](https://github.com/iceboerg00/larp-amd/commit/0873478f514679979a736d4ae21086bf17171950) |
| 42 | fix(gpu): zero the MIPS read buffer before taking the lock, not under it (mips.rs part of #6276) | Yahia Kemari, with vanya890, yahiake | [larpcity/larp 134918fa5](https://github.com/larpcity/larp/commit/134918fa5e03208c5e47b06b8c3052d0eab2e0a3) |
| 43 | fix(shader): preserve heap index kinds across FOLD (port of larpcity #6121) | vanya890, with Test | [larpcity/larp 5a58cdce4](https://github.com/larpcity/larp/commit/5a58cdce4cc0caf9c25b649778086c44e8be468c) |
| 44 | fix(shader): s_add_i32, s_sub_i32 and s_addk_i32 set SCC to their signed overflow (#1837) | DanteP, with Claude Opus 5.5 | [larpcity/larp ebee99cfb](https://github.com/larpcity/larp/commit/ebee99cfb5552708d46e71a3b6b58698cbfb5241) |
| 45 | fix(shader/rayquery): clamp negative TMin before ordering check and TraceRayInline (#3586) | ExzoTikStyle | [larpcity/larp 3303f36c1](https://github.com/larpcity/larp/commit/3303f36c1a71a8beb1a444540c42b9082ba96437) |
| 46 | shader: fix operandless VOP1 lengths and VOP3 CMPX destinations | Yoshi-233, with Claude Opus 5.5 | [iceboerg00/larp-amd 4385d7370](https://github.com/iceboerg00/larp-amd/commit/4385d7370dc74669c357f7716e008c055592c45f) |
| 47 | fix(gpu): the console sampler's secondary LOD bias reaches the host | mythical, with Claude Opus 5.5 | [Zackpaul15/Darp acf12ab29](https://github.com/Zackpaul15/Darp/commit/acf12ab29ace50028b0e314e2a144f4ff109a5b8) |
| 48 | fix(gpu): keep the sampler heap's linear samplers past the title's slots | mythical, with Claude Opus 5.5 | [Zackpaul15/Darp 0af4d31ca](https://github.com/Zackpaul15/Darp/commit/0af4d31ca29bbe8d4aee657c68a3d63f3b68677d) |
| 49 | samplers: LARP_SECONDARY_BIAS to compare the FSR sharpness fix, LARP_ANISOTROPY opt-in | L1xRyze, with VGLALALA | [VGLALALA/vodka-rdna abd7f390c](https://github.com/VGLALALA/vodka-rdna/commit/abd7f390c6217f47dcda72a263bece14ee0b79aa) |
| 50 | Fit three picked commits to this tree (names they expect from upstream) | L1xRyze | [larpcity/larp file at ebee99cfb](https://github.com/larpcity/larp/blob/ebee99cfb/crates/larp-shader/tests/page_boundaries/page_boundary_input.rs) |
| 51 | gpu: use dedicated high-priority present queue for FG pacing (port of Darp 6bf34ec) | Zackpaul15 | [Zackpaul15/Darp 6bf34ec07](https://github.com/Zackpaul15/Darp/commit/6bf34ec075615cad7df108437698376e808aba33) |
| 52 | fix(shaders): read and mark the cascade tile list as R32_UINT words (port of larpcity #6313) | lysergia25 | [larpcity/larp c90812f21](https://github.com/larpcity/larp/commit/c90812f2106993040d5bc8d33df65aab1de544f6); [larpcity/larp eab552ed5](https://github.com/larpcity/larp/commit/eab552ed5b1be104bc93aa27ed0525c599ad01df) (b8f3f7979d6bbc50.compute.hlsl, view only) |
| 53 | window: keep the display on for the whole run, from a thread of its own (port of larp-amd amd-4.7.3) | larp-amd-fix (iceboerg00/larp-amd) | [iceboerg00/larp-amd 3b762b791](https://github.com/iceboerg00/larp-amd/commit/3b762b791) |
| 54 | gpu/fsrfg: dispatch AMD FSR FG on dedicated async compute queue (port of Darp eff9a83) | Zackpaul15 | [Zackpaul15/Darp eff9a8322](https://github.com/Zackpaul15/Darp/commit/eff9a8322fc17922164848eb58d970620886e968) |
| 55 | fix(gpu): a timed-out FG wait is not done (port of larpcity pull request 2438) | RedactedMule, with Keelan Jones | [larpcity/larp pull request 2438](https://github.com/larpcity/larp/pull/2438) |
| 56 | AMD: skip ray-tracing dispatches over structures nothing has built (port of vodka-rdna 48c2cb4d) | VGLALALA | [VGLALALA/vodka-rdna 48c2cb4d7](https://github.com/VGLALALA/vodka-rdna/commit/48c2cb4d7accbbaf8efcffe20761bbbfa1085336) |
| 57 | STAB-005 D-1: cut direct dispatches to 65,535 groups a dimension | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 27fabaadc](https://github.com/Zackpaul15/Darp/commit/27fabaadc2e0194675be0067875d79dfbd5ebd18) |
| 58 | STAB-005 RT-5: a structure copy's list holds the source's slab lease | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp a2c4dea5a](https://github.com/Zackpaul15/Darp/commit/a2c4dea5a7e3eee02c8c4bc3de3a7dc204a3f881) |
| 59 | STAB-005 RT-6: heap-slot entries of a top level end with it | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp e6ad80c22](https://github.com/Zackpaul15/Darp/commit/e6ad80c2242ecd81eb9852ee3e721d9262e913bb) |
| 60 | STAB-005 D-8: run no mesh groups when y or z is 0 | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 478a6392d](https://github.com/Zackpaul15/Darp/commit/478a6392de845f4f1a430ae16162710030f033e4) (port of Darp 478a6392) |
| 61 | STAB-005 RT-2: put a UAV barrier between bottom- and top-level builds of one call | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp bee45bb83](https://github.com/Zackpaul15/Darp/commit/bee45bb8302109fb6e46eef41511707c84e41b42) (port of Darp bee45bb8) |
| 62 | STAB-005 H-6: present-queue and frame-generation waits go on past 2 s | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp dfc457947](https://github.com/Zackpaul15/Darp/commit/dfc4579479eadbed608ee9d228786817a2cb6da6) (port of Darp dfc45794) |
| 63 | STAB-005 GP-B5: no title submission between the present's signal and wait | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp d8a066553](https://github.com/Zackpaul15/Darp/commit/d8a066553b7f92284bed7c4ac1e6c9cb27d642e5) (port of Darp d8a06655) |
| 64 | STAB-005 GP-B2: the present-queue list holds the planes it reads | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 38f001644](https://github.com/Zackpaul15/Darp/commit/38f0016448703047264eae9d0ebc9f1c722e8850) (port of Darp 38f00164) |
| 65 | STAB-005 GP-B3: frame generation keeps the title's planes until its copy has run | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 1cfdb96c0](https://github.com/Zackpaul15/Darp/commit/1cfdb96c0d0154767f92d006264c73b4f3fd2357) (port of Darp 1cfdb96c) |
| 66 | fix(gpu): write_mapped says whether every byte reached title memory (part of larpcity #5122) | liam-mcelhaney122 | [larpcity/larp cdaa2a703](https://github.com/larpcity/larp/commit/cdaa2a70332add3f05a44b8e6e2f5f093a271393); [larpcity/larp pull request 5122](https://github.com/larpcity/larp/pull/5122) |
| 67 | STAB-005 CB-2: a readback landing not written whole is not taken as landed | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp d44c8095e](https://github.com/Zackpaul15/Darp/commit/d44c8095ea6b1b84d60af925f59a48f3b0e51941) |
| 68 | STAB-005 CB-5: release and creation let go of the readback map before waiting on a landing | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 58729b21b](https://github.com/Zackpaul15/Darp/commit/58729b21bc03e5bce2d7eb8b9eee8e2bddf922f3) |
| 69 | STAB-005 H-3: a host list's indirect budget is kept only once made | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 3b0053665](https://github.com/Zackpaul15/Darp/commit/3b00536653c3409ee707c94fcedc9864927dc1a4) |
| 70 | STAB-005 H-15: a host list's timestamp heap is kept only once made | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp c7027c0eb](https://github.com/Zackpaul15/Darp/commit/c7027c0eb97b3e0c0d285398e1842ad7f2462028) |
| 71 | STAB-005 CB-4: readback copies whose list behind was not recorded are owed to the next submission | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 97c3b1452](https://github.com/Zackpaul15/Darp/commit/97c3b14520c7b5c7763714609c3f282c873eda89) |
| 72 | STAB-005 H-2: texture read-backs write title memory as the layer's own write | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 164fd03f9](https://github.com/Zackpaul15/Darp/commit/164fd03f95da19a8fd658b2a935063c8bdc98d30) |
| 73 | STAB-005 H-4: zeros for an unreadable source go into title memory through the kernel | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 28cb73b87](https://github.com/Zackpaul15/Darp/commit/28cb73b87dfa993a874e769441226bf35637c558) |
| 74 | STAB-005 CB-3: an item's block stops naming its texture once the title releases it | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp abaf0d457](https://github.com/Zackpaul15/Darp/commit/abaf0d457a14a01167c43959288dfe4a78c4c507) |
| 75 | STAB-005 H-11: a depth twin's copy reads a barrier's range as crate::barriers does | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 965740518](https://github.com/Zackpaul15/Darp/commit/96574051844ec96b8b943d431ae99d6a624711ec) |
| 76 | STAB-005 H-12: the wide refresh adds its wall time instead of subtracting | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp fa84d05ab](https://github.com/Zackpaul15/Darp/commit/fa84d05ab2f9fdd5f2fd21a39e3f28eae2ae5190) |
| 77 | STAB-005 H-4: CopyMemoryToMemory goes through the deferred buffer copy | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 650c23ad0](https://github.com/Zackpaul15/Darp/commit/650c23ad023c1f987e2f0f54b4d95c0a4c5c5042) |
| 78 | STAB-005 CB-6: say once when a readback item names a level or slice its texture lacks | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp 875d4d726](https://github.com/Zackpaul15/Darp/commit/875d4d726b23a2d09c2d10944627773a42b3a811) |
| 79 | STAB-005 GP-B4, H-10: count how much of each view ring a frame takes | Zackpaul15, with Claude Opus 5.5 | [Zackpaul15/Darp ac59684f5](https://github.com/Zackpaul15/Darp/commit/ac59684f544fd08a3dc74dbf601f6342e086023f) |
