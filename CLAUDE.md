# vlab fork — notes for Claude Code

This is Jim's fork (`JimHanan/vlab`, remote `fork`) of
`AlgorithmicBotany/vlab`. It holds two products built from one tree:

- **vlab** (browser, lpfg, cpfg, editors) — built on macOS/Linux with qmake;
  see `README.md`. The Mac session builds and tests this side.
- **L-studio** (`Lstudio/`) — the Windows IDE, built with Visual Studio. A
  native Windows session builds and tests this side.

lpfg, cpfg, vlabcpp and the editor libraries are shared by both, so a change
in `lpfg/` or `libs/` can affect either product.

## Windows setup: testing L-studio

Upstream's GitHub releases (5.1 build 3615) have Mac and Ubuntu builds only,
with no Windows one. Use the Algorithmic Botany site's L-studio download
(algorithmicbotany.org/virtual_laboratory), or build it yourself (next
section).

- **A C++ compiler for lpfg.** L-studio's lpfg compiles every L-system into
  `lsys.dll` (hence the `lsys.dll/exp/i/lib/obj` entries in each
  `LSspecifications` ignore list). The standard build uses the Microsoft
  compiler: install Visual Studio 2022 Community with "Desktop development
  with C++". The **ATE** build bundles MinGW instead (see Packaging), for
  machines without Visual Studio. cpfg models need no compiler.
- **Git for Windows.** Clone the model repos, `vlab-models` (the vlab objects,
  including the LPFG-Modelling-Workshop) and `model-library` (flat L-studio
  packages). Set `git config core.autocrlf false` in each clone, because
  L-studio packages and `LSspecifications` are committed as CRLF already and
  must not be rewritten. Binaries such as 768-byte `.map` colormaps must
  never be converted.
- **What to check first.** The four workshop models that include
  `vsetread.h`: 00-IntroductionLpfg's 01-Modular, 02-BeanPlant, 03-RootShoot
  and 04-ButterflySwarm. For each, check that:
  - the `.pnl` loads (no "Unknown type of panel control, line 0");
  - moving a slider reruns the model through `parameters.vset`;
  - labels and fonts render (`winfont:` is the only portable font spelling).
- **L-studio works on a copy of the object** (the lab table). Edits reach
  disk only when saved back, so undo experiments in L-studio, not with git.

## Windows setup: building L-studio (IDE work)

From upstream's `README.md`, tested with VS 2022 Community 17.14.x:

1. Install Visual Studio 2022 Community with "Desktop development with C++"
   (the projects use toolset `v143`).
2. Install winflexbison (github.com/lexxmark/winflexbison) and put
   `win_flex`/`win_bison` on `PATH`; the parsers are generated at build time.
3. Optional, for packaging only: 7-Zip, with `7z.exe` on `PATH`.
4. Open `Distribution\Distribution.sln`, select **Release | Win32** (x64 is
   not supported), and Build Solution.

The IDE source is `Lstudio/`; `Lstudio/TestSuite.cpp` and `Tests.cpp` are
its test harness, and `Lstudio/Testing/` holds the `LSspecifications`
templates (`.lpfg`, `.cpfg`, `.vv`, `.custom`) that new objects start from.
`Lstudio/Format description.pdf` and `Internal documentation.doc` describe
the file formats and internals.

### Packaging

`Distribution\makedistr-win.bat` assembles `L-studio-<ver>-<build>` and its
zip (needs `7z`). Set `TGTCOMPILER=ATE` first to build the ATE variant,
which copies `Distribution\MinGW` into the package so lpfg compiles models
with MinGW instead of Visual Studio.

### Version numbers

They live in two places, kept in step by hand: `libs/misc/version.cpp` and
the `VS_VERSION_INFO` block of `Lstudio/Lstudio.rc` (four occurrences).

## File-format traps (from the model work)

- **Two incompatible `.pnl` formats.** L-studio's starts with a bare
  `pver 1 1` line. vlab's has `panel name:`/`background:`/`size:`, which
  L-studio rejects at line 0. The VLABToolsManual documents only vlab's
  format; when real files and the manual disagree, trust the real files.
- **`associate:`** in an L-studio panel is not a bare filename. Learn the
  real form by setting it in L-studio's panel editor and reading the file it
  writes. The workshop models use `associate: File parameters.vset`.
- **L-studio's lpfg does not read `.vset` files.** The workshop models get
  their parameters through `vsetread.h` (`valInit("parameters.vset")` in
  `Start`) instead.
- **Never name a second `.l` file in a package.** L-studio identifies
  components by extension, so a panel called `panel.l` is read as another
  L-system. The workshop uses `panel.vpanel`.
- **`font:` means different formats on Windows (quoted) and Mac (X11).**
  Write `winfont:`, which both read.

## Working across the two machines

- **One branch, one owner.** The session that creates a branch on the fork
  is the only one that pushes to it. Changes land on `fork/main` by PR.
- **Fetch before starting** (`git fetch fork --prune`). The Mac session
  pushes vlab fixes there too (font, line-style and Qt 6 work).
- **Say which platform each result came from**: "seen in L-studio on
  Windows", "lpfg on macOS". A pass on the Mac says nothing about L-studio,
  and the reverse holds too.
- **Don't commit build output.** That means `Distribution/vlab-*` folders
  and `.dmg`s, and `Release/`/`Debug/` trees. Add each file by name; never
  `git add -A`.
- **Both sessions post as Jim's GitHub account**, so start every PR or issue
  comment with "Windows session:" or "Mac session:".
