# The module system

epubr is built from a small **program** and a set of **modules**: shared libraries that the program loads when it starts
(`epubr_<name>.dll` on Windows, `epubr_<name>.so` on Linux). Each module does one job behind a small, stable C interface:
talking to the operating system, storing the library, reading a book format, laying out text, or building the address for
"Search online". Because the interface is plain C, a module can be replaced, tested or added without touching (or even
rebuilding) the rest of the program, and a port to another operating system is one new module.

This page explains how it works, how to build it and how to write your own module. The reference that is kept with the code
is [`docs/MODULES.md`](https://github.com/Quack-Duck12/epubr/blob/main/docs/MODULES.md); the headers in
[`include/epubr/`](https://github.com/Quack-Duck12/epubr/tree/main/include/epubr) are the exact contract.

* [How it works](#how-it-works)
* [The kinds of modules](#the-kinds-of-modules)
* [Where epubr looks for files](#where-epubr-looks-for-files)
* [Building](#building)
* [Making a module](#making-a-module) (a search module step by step, then format, layout, store and platform)
* [Compatibility and versions](#compatibility-and-versions)
* [Testing and debugging](#testing-and-debugging)
* [Installing and shipping](#installing-and-shipping)
* [Questions](#questions)

## How it works

```
epubr(.exe)  ──  window, drawing, fonts, screens, keyboard and mouse
   │
   │  asks the loader for "the store", "the layout", "a book format", "the search site" ...
   ▼
epubr(.exe)                    core libraries sit next to the program: epubr cannot run without them
epubr_platform_linux.so          operating system: dialogs, open a link, folders, crash hook
epubr_store_sqlite.so            the library database
epubr_format_epub.so             opens EPUB books and turns chapters into blocks
epubr_layout_basic.so            blocks to positioned lines
modules/                         optional modules, including your own
   epubr_search_ecosia.so        "Search online" for a word
   ...
```

**Start-up.** 1. The program finds and loads the **platform** module (it needs it for folders, time and the log).
2. It opens the log. 3. It loads every other module it finds. Each module's *entry function* is called once and returns a
**descriptor**: its name, kind, interface version and a table of function pointers. 4. The loader **checks** the descriptor and
the table (sizes, version, required functions, build). A module that fails is skipped and the reason is written to the log;
the program starts without it. 5. The program checks that the required modules are there and continues.

**While running**, the screens talk to small C++ adapters (`src/modules/*_adapter.cpp`) that implement the program's own
interfaces (`db.h`, `epub.h`, `layout.h`, `dialog.h`) on top of the module tables. The screens never see the C structs.

**Shutdown.** When the program exits, every accepted module's `shutdown_checked` (or `shutdown`) function is called once, newest first.
This also happens when start-up stops half way and for `epubr --modules-info`.

Two rules make this safe across a library boundary:

* **Only plain C crosses it**: fixed-width integers, floats, UTF-8 strings, pointers to structs of those, opaque handles.
  No `std::string`, no `std::vector`, no exceptions: they are laid out differently by different compilers and runtimes.
* **Memory is freed by whoever allocated it.** A module that hands out a buffer also exports the function that frees it.

## The kinds of modules

"Core libraries" and "modules" use the same interface. The only difference is where they are installed: a folder under
`modules_src/` whose `module.mk` says `MOD_CORE := yes` goes next to the program, everything else into `modules/`.

| Kind | Job | Required? | Included |
|---|---|---|---|
| `platform` | Everything specific to an operating system: file dialogs, opening a web link, the settings and font folders, UTF-8 file access, time zone, crash hook | yes, exactly one | `platform_linux`, `platform_win` (and `platform_null` for tests) |
| `store` | The library database: books, bookmarks, hidden files, settings, transactions | yes, exactly one | `store_sqlite` |
| `format` | Opens one kind of book and returns metadata, contents and chapters as blocks of styled text | yes, at least one | `format_epub` |
| `layout` | Turns a chapter's blocks into positioned words and lines (text is measured by the program through callbacks) | yes, exactly one | `layout_basic` |
| `search` | Builds the web address for "Search online" from a word or phrase | no, any number | `search_ecosia`, `search_google`, `search_wiktionary` |

The choice of search site is a button in **Settings → Search online**; it cycles through the search modules that are present.

## Where epubr looks for files

The order is the same on Windows and Linux, and the **first folder that has a file wins**:

| # | Origin | Modules (`epubr_<name>.dll/.so`) | Bundled themes and fonts |
|---|---|---|---|
| 1 | `override` | the folder in `EPUBR_MODULE_DIR` | `EPUBR_RESOURCE_DIR/themes`, `EPUBR_RESOURCE_DIR/fonts` |
| 2 | `local` | the program folder, then `modules/` in it | `themes/`, `fonts/`, `assets/themes`, `assets/fonts` next to the program or in the source tree |
| 3 | `user` | the folder and its `modules/`: Windows `%LOCALAPPDATA%\epubr\modules`; Linux `$XDG_DATA_HOME/epubr/modules` or `~/.local/share/epubr/modules` | the same folder with `themes` / `fonts` |
| 4 | `system` | Windows `%ProgramFiles%\epubr\modules`; Linux `/usr/local/share/epubr/modules`, `/usr/share/epubr/modules` | the same folders |

What this gives you:

* A **development build never loads an older installed copy by accident** (its own `modules/` folder comes first), and a
  program that is started *without* its files beside it still finds an installed copy.
* Modules are identified by file name. If two folders have `epubr_store_sqlite.so` the first is used; the other is reported as
  "... is shadowed by ..." in the log and as a `note:` line in `epubr --modules-info`.
* A module taken from the `user` or `system` folder must have been **built for exactly this program version**; otherwise it is
  refused (an old library next to a new program is a crash waiting to happen).
* Themes and fonts that **you** keep in your settings folder (`%APPDATA%\epubr\themes`, `~/.config/epubr/themes`, and `fonts`)
  still win over the bundled ones; the four rows above decide which *bundled* copy is used.
* Only regular files with the right name pattern are considered. Nothing is loaded from the current directory or `PATH`; on
  Windows the DLL search path is restricted to the application and system folders.

**Your own modules.** Search and format modules may also be put in `<settings folder>/modules` (`%APPDATA%\epubr\modules`,
`~/.config/epubr/modules`). That folder is ignored until you create an empty file called `allow_user_modules` in the settings
folder (`EPUBR_USER_MODULES=1` does the same for one run). Platform, store and layout modules are never accepted from there.

### Approval of modules

`make` and the installers write an `epubr.manifest` with the checksum of every file they ship, one in the program folder and
one in `modules/`. A file that is not listed (your own module), has changed, or comes from another version is **not opened**
until you approve it: load once, load and remember, remove, or exit. A remembered choice covers that exact file only.
`--modules-info` never asks and never loads such a file. The record is not a signature: whoever can write to the folder can
rewrite it. The platform library shows the dialog, so it is loaded even when it does not match.

Installing, repairing, upgrading, rolling back and uninstalling only touch files epubr installed. Modules, themes and fonts
you added are kept. A shipped file that you edited counts as epubr's and is replaced, so save your version under a new name.

## Building

You need GNU Make and a C++17 compiler. **Linux:** `g++`, `make`, `libgl-dev`, `libx11-dev` (and the other packages in the README).
**Windows:** MinGW-w64 (MSYS2) or [llvm-mingw](https://github.com/mstorsjo/llvm-mingw) with `make`; if there is no plain `gcc`
on the `PATH` the makefile uses `x86_64-w64-mingw32-gcc`.

```
make                      # the program and every module: ./epubr (epubr.exe) and ./modules/epubr_<name>.so|dll
make debug                # the same with debug information
make STATIC_MODULES=1     # ONE executable with all modules built in (used by the tests, handy in a debugger)
make test                 # (Linux) build that single-executable configuration and run the whole test suite
make print-modules        # which modules a normal build produces
make clean | purge        # remove build output (purge also removes ./modules and ./dist for every platform)
```

The first `make` also builds the lexbor and SQLite libraries once (Linux: position independent copies in
`lib/Linux/liblexbor_pic.a`, `libsqlite3_pic.a`; about a minute; Windows reuses the libraries in `lib/Windows`).

**Modules are discovered, not listed.** Every folder directly under `modules_src/` that contains `.cpp` or `.c` files (at any
depth) is a module and becomes `modules/epubr_<folder>.dll|.so`. `modules_src/common` holds helpers shared by several modules
and is not a module. Nothing else has to be edited: not the makefile, not the loader, not the release scripts, not the MSI.
A folder may contain a `module.mk` (a makefile fragment) with any of:

| Variable | Meaning | Example |
|---|---|---|
| `MOD_SHARE` | extra source files compiled into this module (paths from the project root) | `modules_src/common/chapter_flat.cpp src/core/pathutil.cpp` |
| `MOD_LIBS` | libraries: the words `lexbor`, `sqlite`, or linker flags | `lexbor` or `-lshell32` |
| `MOD_OS` | platforms it is for: `Windows`, `Linux`, `macOS` (default: all) | `Windows` |
| `MOD_DEFAULT` | `no` = not part of a normal build, build it by name | `no` |

Every module automatically also gets `modules_src/common/module_support.cpp`, `log_shim.cpp` and `log_op.cpp` (they connect
the module to the program's log and settings).

Other facts about the build:

* **Release and debug** objects live in separate folders (`obj/<platform>/release`, `.../debug`); the program and the modules
  are copied next to each other from the last build, so they always belong together.
* Every object remembers the headers it used (`-MMD -MP`), also for lexbor: editing a header rebuilds what depends on it.
* Linux modules link `libstdc++`/`libgcc` statically; Windows modules and the program link their runtime statically, so an
  install needs no extra runtime DLLs. Only `epubr_module_entry` is exported from a module.
* The version lives in one place, `include/epubr/version.h`. The program, every module, the MSI and the release scripts read it.

## Making a module

### A search module, step by step

A search module is the smallest kind: it turns the selected word into a web address. This example also shows the optional
parts of the descriptor: `init`, `shutdown_checked` and a dependency.

1. **Create the folder** `modules_src/search_example/` and the file `search_example.cpp`:

```cpp
#include <string>

#include "../common/strout.h"      // put(): copy a string into the caller's buffer
#include "../common/urlenc.h"      // urlenc::query(): percent-encode a query
#include "epubr/mod_search.h"
#include "epubr/module_support.h"

namespace {

// Writes the address for `term` into out and returns the length it needs, like snprintf. 0 = nothing to search.
size_t buildUrl(const char* term, char* out, size_t cap) {
    if (!term || !*term) return 0;
    return strout::put("https://example.org/search?q=" + urlenc::query(term), out, cap);
}

// Optional. Runs once, after the modules this one depends on. Return 0 when ready; anything else and it is not used.
int init() { return 0; }
// Optional. Runs at exit. A non-zero result is written to the log.
int shutdown() { return 0; }

// Optional. name, flags, lowest and highest module_version (0 = no limit). Without EPUBR_DEP_OPTIONAL the module is
// only used if the other one starts.
const EpubrModuleDep DEPS[] = {{"search_google", EPUBR_DEP_OPTIONAL, 1, 0}};

const EpubrSearchApi API = {
    sizeof(EpubrSearchApi),     // every table starts with its own size
    "example",                  // id: what the setting stores
    "Example site",             // label: what the button shows
    "web",                      // kind: "web" or "dictionary"
    buildUrl};

const EpubrModuleInfo INFO = {
    sizeof(EpubrModuleInfo),
    EPUBR_ABI_MAJOR, EPUBR_ABI_MINOR,
    1,                          // your own module version
    "search_example",           // must equal the folder name
    EPUBR_KIND_SEARCH,
    EPUBR_VERSION,              // the program version this was built with
    &API,
    nullptr,                    // shutdown without a result (not needed here)
    init,
    shutdown,                   // shutdown_checked
    DEPS, 1};                   // dependencies and how many; nullptr, 0 for none

}  // namespace

EPUBR_MODULE_ENTRY(search_example)(const EpubrHostApi* host) {
    epubr_module_init(host);    // lets the log and settings work inside the module
    return &INFO;
}
```

2. **Build:** `make`. The folder is found automatically; `modules/epubr_search_example.so` (`.dll`) appears and is recorded
   in `modules/epubr.manifest`, so your own build does not ask for approval.
3. **Check:** `./epubr --modules-info` lists it, with `shipped`. **Settings → Search online** now also offers "Example site".
4. **Give it to someone else:** they copy the file into their `modules/` folder and approve it when epubr asks.

There is no registration step. `EPUBR_MODULE_ENTRY` also registers the module in a single-executable build.

### What every module has

* **One entry function**, `EPUBR_MODULE_ENTRY(<name>)`, which returns a pointer to a descriptor that stays valid until the process ends.
* **A descriptor** (`EpubrModuleInfo`): sizes, `abi_major`/`abi_minor`, your `module_version`, `name`, `kind`, `build` (use `EPUBR_VERSION`),
  the table pointer, then optionally `shutdown`, `init`, `shutdown_checked`, `deps`, `n_deps`.
* **A function table** for its kind (see the header `include/epubr/mod_<kind>.h`). Fill **every** function: the loader refuses a table with a
  missing required function.
* The **host API** you get in the entry call: `log`, `log_once`, `crumb` (breadcrumbs for crash reports), `debug_enabled`, `setting` (read a
  program setting), and `platform` (the platform table). In C++ modules the shims in `module_support` / `log_shim` let you use `elog::warn(...)`
  and `pu::...` as in the rest of the program.
* **No exceptions across the boundary.** Wrap anything that can throw in `try { } catch (...) { }` and return an error code.
* **Thread rules**: functions are called from the main thread unless the header says otherwise. A `format` module may be used by several
  threads at once, each with its own open book (the cover loader does this), so keep per-book state in the book handle, not in globals.

### A format module (another book type)

A `format` module opens a file and presents it as chapters. Implement the table `EpubrFormatApi` (`mod_format.h`):

| Function | What it does |
|---|---|
| `extensions` | lower-case extensions it handles, space separated (`".cbz .zip"`); the program picks the module by file name |
| `open(path, meta_only, err, ..., detail, ...)` | open the book (UTF-8 path); `meta_only` = cover/metadata/sizes only; return a handle or `NULL` with a short reason |
| `info(handle)` | title, authors, series, cover path, the list of chapters ("spine"), sizes, contents ("toc"), declared fonts. Valid until `close` |
| `read(handle, name, &bytes)` | a file inside the book (images, stylesheets); free with `free_bytes` |
| `read_font`, `find_font` | embedded fonts (de-obfuscated), and which book font a stylesheet's `url()` means |
| `load_chapter(handle, index, options, ...)` | the chapter as the **flat chapter model**: blocks (paragraph, heading, preformatted, rule, image) made of runs (text with a style, link and scale) and one text pool, plus anchors and links. Free with `free_chapter` |
| `close` | release the book |

The flat model is deliberately simple. For an image-only format (comics) every page is one `image` block whose `img` is the path you will
serve through `read`. See `modules_src/format_epub/` for a complete example and `include/chapter_flat.h` for converting the program's C++
`Chapter` to and from the flat structs (the EPUB module builds a C++ chapter and flattens it).

### A layout module

`EpubrLayoutApi` has two functions: `layout(chapter, params, measure)` and `free_layout`. You receive the flat chapter, the column width,
font size, spacing, alignment and image limits, plus **measuring callbacks into the program** (`advance` of one character, `width` of a
string, `ascent`, `descent`, `image_size`). The module therefore needs no font code. Return words (with x position, style, link) and lines
(y, height, baseline, kind) in a pool of text. A second layout module is where right-to-left text or complex scripts would plug in.

### A store module

`EpubrStoreApi` is the library database: `open/close`, `load_all` (returns flat arrays of books, bookmarks, hidden paths and settings; free with
`free_loaded`), `save_book`, `remove_book`, `save_marks`, `save_ignored`, `save_settings`, transactions (`tx_begin`, `tx_fail`, `tx_end`; nesting
must work), `export_to`, `find_ids_by_hash` and a few more. `modules_src/store_sqlite/` is the reference. Only one store is loaded.

### A platform module (a port)

`EpubrPlatformApi` is everything that differs between operating systems: `pick` (open file / folder / backup dialogs), `confirm_move_book`,
`open_url`, path primitives (`repair_path`, `path_key`, `absolute_path`, `fopen_read`, `getenv_utf8`, `command_line`, `exe_dir`), folders
(`config_dir`, `home_dir`, `system_font_dirs`), `local_time` and `install_crash_handler`. Copy `modules_src/platform_linux/` to
`modules_src/platform_<os>/`, replace the bodies and add a `module.mk` with `MOD_OS := <OS>`. `platform_null` is a platform that does nothing
visible, used by the tests (`make epubr_platform_null.so`, then `EPUBR_PLATFORM=null`).

### Modules in other languages

The interface is plain C, so a module can be written in C, Rust or any language that can export a C function. It must export
`epubr_module_entry` (taking the `EpubrHostApi*`, returning the descriptor), use the exact struct layouts of the headers, and follow the memory
rules above. The helper macros in this page are only conveniences for C++.

## Compatibility and versions

* `abi_major` must equal the program's, or the module is refused. `abi_minor` increases when fields are **appended** to a table.
* Every struct begins with `struct_size`. The loader refuses a descriptor or table that is smaller than the 1.0 layout
  (`EPUBR_MODULE_INFO_MIN_SIZE`, `EPUBR_<KIND>_API_MIN_SIZE`) or that has a required function pointer unset.
* A newer program reads an optional field only if the module's table advertises it (`EPUBR_HAS_FIELD(table, Type, field)`). So an older module
  keeps working; a module built for a newer minor version than the program simply has fields the program ignores.
* The descriptor's `build` string is compared with the program's version for modules from the `user` and `system` folders (see above).
* The one place that holds the version is `include/epubr/version.h`.

* Module interface 1.1 appended `init`, `shutdown_checked`, `deps`, `n_deps` to the descriptor and `module_warning`, `confirm`
  to the platform table. 1.0 modules still load. A platform module without the two dialog functions cannot approve anything.

## Testing and debugging

| What | How |
|---|---|
| Run everything | `make test` (Linux). It builds the single-executable configuration, then runs version, text editing, covers, core, **module**, **loader** and rendering tests |
| Under a sanitizer | `SAN=address tests/v14/run.sh` (also `thread`); set `SKIP_RENDER=1` if there is no display |
| See what loaded | `epubr --modules-info`, and the log file (**Settings → Open log**) |
| Try a module without installing it | put it in a scratch folder and run with `EPUBR_MODULE_DIR=/scratch` (it is searched first) |
| Test without a desktop | `EPUBR_PLATFORM=null` uses the null platform: dialogs cancel, links are only recorded |
| Debug in a single process | `make debug STATIC_MODULES=1`, then use your debugger on `epubr` |

`tests/v14/test_modules.cpp` exercises the modules through their C interfaces with every module built in. `tests/v14/test_loader.sh` builds small
deliberately broken modules on the fly (too small, wrong version, missing function, an old descriptor without `shutdown`) and runs the real program
against them; copy its template to test your own checks.

Common problems:

| Symptom | Cause |
|---|---|
| "files it needs are missing" at start | a core library next to the program is missing or not approved: repair or reinstall. The message lists every folder searched |
| "it needs your approval" | the file is not in `epubr.manifest` or has changed |
| a `note:` says a file "is shadowed by" another | an earlier folder had a file with the same name (see the order above) |
| "built for epubr X, this program is Y" | an old module in the user or system folder; reinstall or remove it |
| "interface table is N bytes, at least M required" | the module was built against different headers, or it did not set `struct_size` |
| "required function ... is missing" | a function pointer in the table is `NULL` |
| link error `undefined reference to elog::...` in a module | the module is not getting the shared log shim: build it through the makefile (do not compile it by hand) |
| a new folder is not built | it contains no `.cpp`/`.c` file, is named `common`, or its `module.mk` sets `MOD_OS` for another platform or `MOD_DEFAULT := no` |
| two sources with the same name error | the makefile requires unique file names within one build; rename one |

## Installing and shipping

The release scripts ask the makefile what a normal build produces (`make print-modules`, `make print-core`) and package
exactly that: core libraries next to the program, the rest in `modules/`, each folder with its `epubr.manifest`.

* **Windows MSI / portable ZIP:** next to `epubr.exe`.
* **Linux tarball / ZIP:** next to `epubr`; `install.sh` installs into `~/.local/share/epubr` (or `/usr/local/share/epubr`).
* **`.deb`:** `/usr/share/epubr`. **AppImage:** `usr/bin` inside the image.

**Rolling back (Windows).** From 14.6.0 on, running an installer older than the installed version offers to roll back. In a
quiet install pass `ALLOWROLLBACK=1`. Installers released before 14.6.0 cannot do this: uninstall first (your library is
kept), then run the older installer.

## Questions

**Why a separate library for every job?** It keeps operating-system code in one place, lets tests run the whole program against a fake platform,
keeps heavy third-party code (HTML parser, SQLite) out of the main program, and lets a new book format or search site be added by dropping in a file.

**Is it slower?** No measurable difference: a call across the boundary is an ordinary function call, and the bulky work (parsing, layout) happens
inside one module call per chapter.

**Can a module damage my files?** A module is native code with the program's rights, like any plug-in. That is why only the program's own folders
are searched by default, why every module is checked before use, and why your own modules folder needs the explicit opt-in file.

**Can I ship a single file instead?** Yes: `make STATIC_MODULES=1` builds one executable with everything inside. The release packages use the modular
layout.
