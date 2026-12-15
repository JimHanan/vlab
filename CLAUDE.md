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

What the Windows session found building on 2026-12-15 (model-library#13):

- **Build through the solution, not `Lstudio.vcxproj` alone.** In
  Release | Win32 the solution maps `version`, `splash` and `splash-image`
  to their Debug configs, and `splash-image` copies `..\version\Debug\version.exe`.
  Building `Lstudio.vcxproj` on its own fails with MSB8013; building
  `/t:splash-image /t:Lstudio` through `Distribution.sln` works.
- **Without the v143 toolset**, VS Build Tools 2026 (MSVC 14.50) builds it
  with `/p:PlatformToolset=v145` on the msbuild command line, with no
  project file changed. Without winflexbison, `cpfg` and `l2c` fail, but
  `Lstudio` still builds.
- **In a Claude shell**, `splash-image` fails with 9009 ("'splash.exe' is not
  recognized") because the shell sets `NoDefaultCurrentDirectoryInExePath=1`.
  Clear it for the build. A normal VS session isn't affected.
- **Every build rewrites tracked files**: `lstudio-splash/dino256.bmp`
  (redrawn from `version.exe`), `splash.exe` and `version.exe`. Commit
  `dino256.bmp` only when the version changes, and restore the two `.exe`s.
- **The resource editor needs the VS C++ IDE** (`VC.CoreIde`), which Build
  Tools doesn't include.

### Packaging

`Distribution\makedistr-win.bat` assembles `L-studio-<ver>-<build>` and its
zip (needs `7z`). Set `TGTCOMPILER=ATE` first to build the ATE variant,
which copies `Distribution\MinGW` into the package so lpfg compiles models
with MinGW instead of Visual Studio.

### Version numbers

Until AlgorithmicBotany/vlab#29 is merged they live in two places that
nobody keeps in step: `libs/misc/version.cpp`, and the `VS_VERSION_INFO`
block of `Lstudio/Lstudio.rc`, which has said 4.2.13.1180 since 4.2. That
block is what Explorer shows under `Lstudio.exe` Properties > Details. Jim
reports from Windows that the released L-studio 4.4.1 has a splash reading
4.4.1 and Properties reading 4.2.13.1180.

After #29 there is one place, `libs/misc/version_numbers.h` (plain
`#define`s). `version.cpp` and `Lstudio/version.rc2`, the version resource
moved out of `Lstudio.rc`, both read it. The splash image
`lstudio-splash/dino256.bmp` is drawn from `version.exe` during each
Windows build, so the copy in the repo is only as recent as the last
Windows build that committed it.

## File-format traps (from the model work)

L-studio's panel format, `associate: File ...`, the missing `.vset` support,
the second-`.l` trap and `winfont:` are all in `model-library`'s
`docs/lstudio-quirks.md` (Q10, Q15, Q17), the one list of L-studio quirks.
Add new findings there, not here.

## Working across the two machines

The two-session rules are in `~/.claude/CLAUDE.md` (Mac) or
`%USERPROFILE%\.claude\CLAUDE.md` (Windows): start with `handoffs`, one
branch one owner, say which platform a result came from, comment prefixes,
`Side:` trailers. If that file is missing, stop and tell Jim. Particular to
this repo:

- **The fork's remote has a different name on each machine.** On the Mac,
  `fork` is `JimHanan/vlab` and `origin` is upstream `AlgorithmicBotany/vlab`.
  On Windows (`Documents\vlab`), `origin` is the fork and `upstream` is
  upstream. Fetch and push the fork.
- **Changes land on the fork's `main` by PR.**
- **The fork has issues turned off**, so handoffs about this repo are filed in
  `model-library`.
- **Don't commit build output.** That means `Distribution/vlab-*` folders
  and `.dmg`s, and `Release/`/`Debug/` trees. Add each file by name; never
  `git add -A`.
