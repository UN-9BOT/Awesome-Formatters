# Awesome Formatters [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 📚 Curated list of code formatters for multiple languages and file types.

A well-maintained collection of tools that automatically format your code and configs.
Contributions welcome! Check out the [contributing guide](CONTRIBUTING.md).

---

## Contents

- [Programming Languages](#programming-languages)
  - [Python](#python)
  - [Lua](#lua)
  - [C](#c)
  - [C++](#c-1)
  - [Cairo](#cairo)
  - [Rust](#rust)
  - [Go](#go)
  - [Bash](#bash)
  - [Jupyter](#jupyter)
  - [Assembly](#assembly)
  - [BrighterScript](#brighterscript)
  - [Caramel](#caramel)
  - [Clojure](#clojure)
  - [CodeQL](#codeql)
  - [Crystal](#crystal)
  - [C#](#c-2)
  - [Dart](#dart)
  - [D](#d)
  - [D2](#d2)
  - [Elixir](#elixir)
  - [Elm](#elm)
  - [Erlang](#erlang)
  - [F#](#f)
  - [Fennel](#fennel)
  - [Fish](#fish)
  - [Fortran](#fortran)
  - [Futhark](#futhark)
  - [GDScript](#gdscript)
  - [Gleam](#gleam)
  - [Gluon](#gluon)
  - [GLSL](#glsl)
  - [Grain](#grain)
  - [Groovy](#groovy)
  - [Haskell](#haskell)
  - [Haxe](#haxe)
  - [Matlab](#matlab)
  - [Imba](#imba)
  - [Inko](#inko)
  - [Janet](#janet)
  - [Java](#java)
  - [Julia](#julia)
  - [Kotlin](#kotlin)
  - [Liquidsoap](#liquidsoap)
  - [Mojo](#mojo)
  - [Nim](#nim)
  - [Nickel](#nickel)
  - [Nix](#nix)
  - [Nushell](#nushell)
  - [OCaml](#ocaml)
  - [Odin](#odin)
  - [Objective-C](#objective-c)
  - [Objective-C++](#objective-c-1)
  - [OpenSCAD](#openscad)
  - [Pascal](#pascal)
  - [Pawn](#pawn)
  - [Perl](#perl)
  - [PHP](#php)
  - [PowerShell](#powershell)
  - [Prolog](#prolog)
  - [PureScript](#purescript)
  - [Reason](#reason)
  - [R](#r)
  - [Racket](#racket)
  - [ReScript](#rescript)
  - [Roc](#roc)
  - [Ruby](#ruby)
  - [Scala](#scala)
  - [Solidity](#solidity)
  - [SQL](#sql)
  - [Standard ML](#standard-ml)
  - [Swift](#swift)
  - [TLA+](#tla)
  - [Tcl](#tcl)
  - [TypeSpec](#typespec)
  - [Typst](#typst)
  - [VALA](#vala)
  - [V](#v)
  - [VHDL](#vhdl)
  - [Verilog](#verilog)
  - [Zsh](#zsh)
  - [Zig](#zig)
  - [Ada](#ada)
  - [Apex](#apex)
  - [Hoon](#hoon)
  - [Idris](#idris)
  - [Motoko](#motoko)
  - [Scheme](#scheme)
  - [Wolfram](#wolfram)
- [Config & Infra Formats](#config--infra-formats)
  - [KDL](#kdl)
  - [SBT](#sbt)
  - [YAML](#yaml)
  - [TOML](#toml)
  - [Dockerfile](#dockerfile)
  - [Caddyfile](#caddyfile)
  - [HCL](#hcl)
  - [Terraform](#terraform)
  - [INI](#ini)
  - [Android BP](#android-bp)
  - [Ansible](#ansible)
  - [Bazel](#bazel)
  - [Beancount](#beancount)
  - [Bicep](#bicep)
  - [Cabal](#cabal)
  - [Cedar](#cedar)
  - [CMake](#cmake)
  - [CUE](#cue)
  - [Dhall](#dhall)
  - [Dune](#dune)
  - [GN](#gn)
  - [Gherkin](#gherkin)
  - [Gradle](#gradle)
  - [Hledger](#hledger)
  - [Hurl](#hurl)
  - [Justfile](#justfile)
  - [Jsonnet](#jsonnet)
  - [KCL](#kcl)
  - [Makefile](#makefile)
  - [Maven](#maven)
  - [Nginx](#nginx)
  - [Nomad](#nomad)
  - [OpenTofu](#opentofu)
  - [Packer](#packer)
  - [Protocol Buffers](#protocol-buffers)
  - [Puppet](#puppet)
  - [Rego](#rego)
  - [RON](#ron)
  - [SnakeMake](#snakemake)
  - [Tree-sitter Queries](#tree-sitter-queries)
  - [Ziggy](#ziggy)
  - [Git](#git)
  - [editorconfig](#editorconfig)
- [Web & Markup](#web--markup)
  - [Astro](#astro)
  - [HTML](#html)
  - [CSS](#css)
  - [Less](#less)
  - [JS / TS](#js--ts)
  - [JSON](#json)
  - [CSV](#csv)
  - [GraphQL](#graphql)
  - [Ember/Handlebars](#emberhandlebars)
  - [Markdown](#markdown)
  - [BibTeX](#bibtex)
  - [Blade](#blade)
  - [ERB](#erb)
  - [Pug](#pug)
  - [HTTP](#http)
  - [Prisma](#prisma)
  - [Svelte](#svelte)
  - [LaTeX](#latex)
  - [LilyPond](#lilypond)
  - [QML](#qml)
  - [reStructuredText](#restructuredtext)
  - [templ](#templ)
  - [Text](#text)
  - [Vue](#vue)
  - [Twig](#twig)
  - [XHTML](#xhtml)
  - [XML](#xml)
- [Misspelling](#misspelling)
- [Resources](#resources)
- [Contributing](#contributing)
- [License](#license)

---

## Programming Languages

### Python

- [**auto_optional**](https://auto-optional.daanluttik.nl/)
- [**autoflake**](https://github.com/PyCQA/autoflake)
- [**autopep8**](https://github.com/hhatto/autopep8)
- [**Black**](https://github.com/psf/black)
- [**blue**](https://github.com/grantjenks/blue)
- [**darker**](https://github.com/akaihola/darker)
- [**docformatter**](https://pypi.org/project/docformatter/)
- [**isort**](https://github.com/PyCQA/isort)
- [**pycln**](https://github.com/hadialqattan/pycln)
- [**pyink**](https://github.com/google/pyink)
- [**pyproject-fmt**](https://github.com/tox-dev/toml-fmt/tree/main/pyproject-fmt)
- [**pyupgrade**](https://github.com/asottile/pyupgrade)
- [**reorder-python-imports**](https://github.com/asottile/reorder-python-imports)
- [**Ruff format**](https://docs.astral.sh/ruff/formatter/)
- [**ruff_fix**](https://docs.astral.sh/ruff/)
- [**ruff_format**](https://docs.astral.sh/ruff/)
- [**ruff_organize_imports**](https://docs.astral.sh/ruff/)
- [**ufmt**](https://github.com/omnilib/ufmt)
- [**usort**](https://github.com/facebook/usort)
- [**YAPF**](https://github.com/google/yapf)

### Lua

- [**lua-format**](https://github.com/Koihik/LuaFormatter)
- [**StyLua**](https://github.com/JohnnyMorganz/StyLua)

### C

- [**clang-format**](https://clang.llvm.org/docs/ClangFormat.html)
- [**indent**](https://www.gnu.org/software/indent/)
- [**uncrustify**](https://github.com/uncrustify/uncrustify)

### C++

- [**astyle**](https://astyle.sourceforge.net/astyle.html)
- [**clang-format**](https://clang.llvm.org/docs/ClangFormat.html)
- [**uncrustify**](https://github.com/uncrustify/uncrustify)

### Cairo

- [**scarb fmt**](https://docs.swmansion.com/scarb/docs/guides/formatting.html)

### Rust

- [**dioxus**](https://github.com/dioxuslabs/dioxus)
- [**leptosfmt**](https://github.com/bram209/leptosfmt)
- [**rustfmt**](https://github.com/rust-lang/rustfmt)
- [**yew-fmt**](https://github.com/schvv31n/yew-fmt)

### Go

- [**crlfmt**](https://github.com/cockroachdb/crlfmt)
- [**gci**](https://github.com/daixiang0/gci)
- [**gofmt**](https://pkg.go.dev/cmd/gofmt)
- [**gofumpt**](https://github.com/mvdan/gofumpt)
- [**goimports**](https://pkg.go.dev/golang.org/x/tools/cmd/goimports)
- [**goimports-reviser**](https://github.com/incu6us/goimports-reviser)
- [**swag**](https://github.com/swaggo/swag?tab=readme-ov-file#the-swag-formatter)
- [**golines**](https://github.com/segmentio/golines)

### Bash

- [**beautysh**](https://github.com/lovesegfault/beautysh)
- [**shfmt**](https://github.com/mvdan/sh?tab=readme-ov-file#shfmt)

### Jupyter

- [**dprint Jupyter**](https://dprint.dev/plugins/jupyter/)

### Assembly

- [**asmfmt**](https://github.com/klauspost/asmfmt)

### GLSL

- [**clang-format**](https://clang.llvm.org/docs/ClangFormat.html)
- [**prettier-plugin-glsl**](https://github.com/NaridaL/glsl-language-toolkit/tree/main/packages/prettier-plugin-glsl)

### BrighterScript

- [**bsfmt**](https://github.com/rokucommunity/brighterscript-formatter)

### Caramel

- [**caramel_fmt**](https://caramel.run/manual/reference/cli/fmt.html)

### Clojure

- [**cljfmt**](https://github.com/weavejester/cljfmt)
- [**cljstyle**](https://github.com/greglook/cljstyle)
- [**joker**](https://github.com/candid82/joker)
- [**standard-clj**](https://github.com/oakmac/standard-clojure-style-js)
- [**zprint**](https://github.com/kkinnear/zprint)

### CodeQL

- [**codeql**](https://docs.github.com/en/code-security/codeql-cli/codeql-cli-manual/query-format)

### Crystal

- [**crystal**](https://crystal-lang.org/)

### C\#

- [**csharpier**](https://github.com/belav/csharpier)
- [**dotnet-format**](https://learn.microsoft.com/ru-ru/dotnet/core/tools/dotnet-format)

### Dart

- [**dart_format**](https://dart.dev/tools/dart-format)
- [**dcm_fix**](https://dcm.dev/docs/cli/formatting/fix/)
- [**dcm_format**](https://dcm.dev/docs/cli/formatting/format/)

### D

- [**dfmt**](https://github.com/dlang-community/dfmt)

### D2

- [**d2**](https://github.com/terrastruct/d2)

### Elixir

- [**mix**](https://hexdocs.pm/mix/main/Mix.Tasks.Format.html)

### Elm

- [**elm_format**](https://github.com/avh4/elm-format)

### Erlang

- [**efmt**](https://github.com/sile/efmt)
- [**erlfmt**](https://github.com/WhatsApp/erlfmt)

### F\#

- [**fantomas**](https://github.com/fsprojects/fantomas)

### Fennel

- [**fnlfmt**](https://git.sr.ht/~technomancy/fnlfmt)

### Fish

- [**fish_indent**](https://fishshell.com/docs/current/cmds/fish_indent.html)

### Fortran

- [**findent**](https://github.com/wvermin/findent)
- [**fprettify**](https://github.com/fortran-lang/fprettify)

### Futhark

- [**futhark-fmt**](https://futhark.readthedocs.io/en/stable/man/futhark-fmt.html)

### GDScript

- [**gdformat**](https://github.com/Scony/godot-gdscript-toolkit)

### Gleam

- [**gleam**](https://github.com/gleam-lang/gleam)

### Gluon

- [**gluon_fmt**](https://github.com/gluon-lang/gluon)

### Grain

- [**grain_format**](https://grain-lang.org/docs/tooling/grain_cli#grain-format)

### Groovy

- [**npm-groovy-lint**](https://github.com/nvuillam/npm-groovy-lint)

### Haskell

- [**brittany**](https://github.com/lspitzner/brittany/blob/master/README.md)
- [**fourmolu**](https://hackage.haskell.org/package/fourmolu)
- [**hindent**](https://github.com/mihaimaruseac/hindent)
- [**ormolu**](https://hackage.haskell.org/package/ormolu)
- [**stylish-haskell**](https://github.com/haskell/stylish-haskell)

### Haxe

- [**haxe-formatter**](https://github.com/HaxeCheckstyle/haxe-formatter)

### Matlab

- [**matlab-formatter-vscode**](https://github.com/affenwiesel/matlab-formatter-vscode)

### Imba

- [**imba_fmt**](https://imba.io/)

### Inko

- [**inko**](https://inko-lang.org/)

### Janet

- [**janet-format**](https://github.com/janet-lang/spork)

### Java

- [**google-java-format**](https://github.com/google/google-java-format)

### Julia

- [**runic**](https://github.com/fredrikekre/Runic.jl)

### Kotlin

- [**ktfmt**](https://github.com/facebook/ktfmt)
- [**ktlint**](https://ktlint.github.io/)

### Liquidsoap

- [**liquidsoap-prettier**](https://github.com/savonet/liquidsoap-prettier)

### Mojo

- [**mojo_format**](https://docs.modular.com/mojo/cli/format)

### Nim

- [**nimpretty**](https://nim-lang.github.io/Nim/tools.html)
- [**nph**](https://github.com/arnetheduck/nph)

### Nickel

- [**nickel**](https://nickel-lang.org/)

### Nix

- [**alejandra**](https://kamadorueda.com/alejandra/)
- [**nixfmt**](https://github.com/NixOS/nixfmt)
- [**nixpkgs_fmt**](https://github.com/nix-community/nixpkgs-fmt)

### Nushell

- [**nufmt**](https://github.com/nushell/nufmt)

### OCaml

- [**ocamlformat**](https://github.com/ocaml-ppx/ocamlformat)
- [**ocp-indent**](https://github.com/OCamlPro/ocp-indent)

### Odin

- [**odinfmt**](https://github.com/DanielGavin/ols)

### Objective-C

- [**astyle**](https://astyle.sourceforge.net/astyle.html)
- [**clang-format**](https://clang.llvm.org/docs/ClangFormat.html)
- [**uncrustify**](https://github.com/uncrustify/uncrustify)

### Objective-C++

- [**astyle**](https://astyle.sourceforge.net/astyle.html)
- [**clang-format**](https://clang.llvm.org/docs/ClangFormat.html)
- [**uncrustify**](https://github.com/uncrustify/uncrustify)

### OpenSCAD

- [**openscad-format**](https://github.com/Maxattax97/openscad-format)

### Pascal

- [**ptop**](https://www.freepascal.org/docs-html/user/userse44.html)

### Pawn

- [**uncrustify**](https://github.com/uncrustify/uncrustify)

### Perl

- [**perlimports**](https://github.com/perl-ide/App-perlimports)
- [**perltidy**](https://github.com/perltidy/perltidy)

### PHP

- [**easy-coding-standard**](https://github.com/easy-coding-standard/easy-coding-standard)
- [**mago_format**](https://github.com/carthage-software/mago)
- [**mago_lint**](https://github.com/carthage-software/mago)
- [**php_cs_fixer**](https://github.com/PHP-CS-Fixer/PHP-CS-Fixer)
- [**phpcbf**](https://phpqa.io/projects/phpcbf.html)
- [**phpinsights**](https://github.com/nunomaduro/phpinsights)
- [**pint**](https://github.com/laravel/pint)
- [**pretty-php**](https://github.com/lkrms/pretty-php)
- [**tlint**](https://github.com/tighten/tlint)

### Prolog

- [**prolog**](https://github.com/jamesnvc/lsp_server)

### PureScript

- [**purs-tidy**](https://github.com/natefaubion/purescript-tidy)

### PowerShell

- [**PowerShell-Beautifier**](https://github.com/DTW-DanWard/PowerShell-Beautifier)
- [**PSScriptAnalyzer**](https://github.com/PowerShell/PSScriptAnalyzer)

### Reason

- [**refmt**](https://reasonml.github.io/docs/en/refmt)

### R

- [**air**](https://github.com/posit-dev/air)
- [**styler**](https://github.com/devOpifex/r.nvim)

### Racket

- [**raco fmt**](https://docs.racket-lang.org/fmt/)

### ReScript

- [**rescript format**](https://rescript-lang.org/)

### Roc

- [**roc**](https://github.com/roc-lang/roc)

### Ruby

- [**prettier-plugin-ruby**](https://github.com/prettier/plugin-ruby)
- [**rubocop**](https://github.com/rubocop/rubocop)
- [**rubyfmt**](https://github.com/fables-tales/rubyfmt)
- [**rufo**](https://github.com/ruby-formatter/rufo)
- [**standardrb**](https://github.com/standardrb/standard)
- [**syntax_tree**](https://github.com/ruby-syntax-tree/syntax_tree)

### Scala

- [**scalafmt**](https://github.com/scalameta/scalafmt)

### Solidity

- [**forge_fmt**](https://github.com/foundry-rs/foundry)

### SQL

- [**pg_format**](https://github.com/darold/pgFormatter)
- [**sleek**](https://github.com/nrempel/sleek)
- [**sql_formatter**](https://github.com/sql-formatter-org/sql-formatter)
- [**sqlfluff**](https://github.com/sqlfluff/sqlfluff)
- [**sqlfmt**](https://docs.sqlfmt.com)
- [**sqruff**](https://github.com/quarylabs/sqruff)

### Standard ML

- [**smlfmt**](https://github.com/shwestrick/smlfmt)

### Swift

- [**swift**](https://github.com/swiftlang/swift-format)
- [**swift_format**](https://github.com/swiftlang/swift-format)
- [**swiftformat**](https://github.com/nicklockwood/SwiftFormat)
- [**swiftlint**](https://github.com/realm/SwiftLint)

### TLA+

- [**tlafmt**](https://github.com/domodwyer/tlafmt)

### Tcl

- [**tclfmt**](https://wiki.tcl-lang.org/page/format)

### TypeSpec

- [**typespec**](https://github.com/microsoft/typespec)

### Typst

- [**prettypst**](https://github.com/antonWetzel/prettypst)
- [**typstfmt**](https://github.com/astrale-sharp/typstfmt)
- [**typstyle**](https://github.com/Enter-tainer/typstyle)

### V

- [**v**](https://docs.vlang.io/tools.html#v-fmt)

### VALA

- [**uncrustify**](https://github.com/uncrustify/uncrustify)

### VHDL

- [**vsg**](https://github.com/jeremiah-c-leary/vhdl-style-guide)

### Verilog

- [**verible**](https://github.com/chipsalliance/verible/blob/master/verilog/tools/formatter/README.md)

### Zig

- [**zigfmt**](https://fig.io/manual/zig/fmt)
- [**zigformat**](https://github.com/Himujjal/zigformat)

### Zsh

- [**shfmt**](https://github.com/mvdan/sh)

### Ada

- [**gnatformat**]([https://github.com/steve-cs/afmt](https://github.com/AdaCore/gnatformat))

### Apex

- [**prettier-plugin-apex**](https://github.com/dangmai/prettier-plugin-apex)

### Hoon

- [**hoon-format**]([https://github.com/fuuth/hoonfmt](https://github.com/tloncorp/hoon-format))

### Idris

- [**IdrisFMT**](https://github.com/hejfelix/IdrisFMT)

### Motoko

- [**prettier-plugin-motoko**](https://github.com/dfinity/prettier-plugin-motoko)
- [**vscode-motoko**](https://github.com/dfinity/vscode-motoko)

### Scheme

- [**scmfmt**](https://github.com/paines/scmfmt)
- [**schemat**](https://github.com/raviqqe/schemat)

### Wolfram

- [**codeformatter**](https://github.com/WolframResearch/codeformatter)

---

## Config & Infra Formats

### SBT

- [**scalafmt**](https://github.com/scalameta/scalafmt)

### Caddyfile

- [**caddy fmt**](https://caddyserver.com/docs/command-line#caddy-fmt)

### KDL

- [**kdl-fmt**](https://github.com/hougesen/kdlfmt)

### YAML

- [**Prettier**](https://prettier.io/)
- [**Pretty YAML**](https://dprint.dev/plugins/yaml/)
- [**yamlfix**](https://github.com/lyz-code/yamlfix)
- [**yamlfmt**](https://github.com/google/yamlfmt)
- [**yq**](https://github.com/mikefarah/yq)

### TOML

- [**dprint TOML**](https://dprint.dev/plugins/toml/)
- [**taplo**](https://github.com/tamasfe/taplo)
- [**tombi**](https://github.com/tombi-toml/tombi)

### Dockerfile

- [**dockerfmt**](https://github.com/reteps/dockerfmt)
- [**dprint Dockerfile**](https://dprint.dev/plugins/dockerfile/)

### HCL

- [**hclfmt**](https://github.com/fatih/hclfmt)
- [**terragrunt_hclfmt**](https://terragrunt.gruntwork.io/docs/reference/cli-options/#hclfmt)

### Terraform

- [**terraform fmt**](https://developer.hashicorp.com/terraform/cli/commands/fmt)

### INI

- [**prettier-plugin-ini**](https://github.com/kddnewton/prettier-plugin-ini)

### Android BP

- [**bpfmt**](https://source.android.com/docs/setup/reference/androidbp)

### Ansible

- [**ansible-lint**](https://github.com/ansible/ansible-lint)

### Bazel

- [**buildifier**](https://github.com/bazelbuild/buildtools/tree/master/buildifier)

### Beancount

- [**bean-format**](https://beancount.github.io/docs/running_beancount_and_generating_reports.html#bean-format)

### Bicep

- [**bicep**](https://github.com/Azure/bicep)

### Cabal

- [**cabal_fmt**](https://hackage.haskell.org/package/cabal-fmt)

### Cedar

- [**cedar**](https://github.com/cedar-policy/cedar)

### CMake

- [**cmake_format**](https://github.com/cheshirekow/cmake_format)
- [**gersemi**](https://github.com/BlankSpruce/gersemi)

### CUE

- [**cue_fmt**](https://cuelang.org)

### Dhall

- [**dhall format**](https://dhall-lang.org)

### Dune

- [**format-dune-file**](https://github.com/ocaml/dune)

### GN

- [**gn**](https://gn.googlesource.com/gn/)

### Gherkin

- [**ghokin**](https://github.com/antham/ghokin)
- [**reformat-gherkin**](https://github.com/ducminh-phan/reformat-gherkin)

### Gradle

- [**spotless_gradle**](https://github.com/diffplug/spotless)

### Hledger

- [**hledger-fmt**](https://github.com/mondeja/hledger-fmt)

### Hurl

- [**hurlfmt**](https://hurl.dev/)

### Justfile

- [**just**](https://github.com/casey/just)

### Jsonnet

- [**jsonnetfmt**](https://github.com/google/go-jsonnet/tree/master/cmd/jsonnetfmt)

### KCL

- [**kcl**](https://www.kcl-lang.io/docs/tools/cli/kcl/fmt)

### Makefile

- [**bake**](https://github.com/EbodShojaei/bake)

### Maven

- [**spotless_maven**](https://github.com/diffplug/spotless)

### Nginx

- [**nginxfmt**](https://github.com/slomkowski/nginx-config-formatter)

### Nomad

- [**nomad_fmt**](https://developer.hashicorp.com/nomad/docs/commands/fmt)

### OpenTofu

- [**tofu_fmt**](https://opentofu.org/docs/cli/commands/fmt/)

### Packer

- [**packer_fmt**](https://developer.hashicorp.com/packer/docs/commands/fmt)

### Protocol Buffers

- [**buf**](https://buf.build/docs/reference/cli/buf/format)

### Puppet

- [**puppet-lint**](https://github.com/puppetlabs/puppet-lint)

### Rego

- [**opa_fmt**](https://www.openpolicyagent.org/docs/latest/cli/#opa-fmt)

### RON

- [**ronfmt**](https://github.com/barafael/ronfmt)

### SnakeMake

- [**snakefmt**](https://github.com/snakemake/snakefmt)

### Tree-sitter Queries

- [**format-queries**](https://github.com/nvim-treesitter/nvim-treesitter/blob/main/CONTRIBUTING.md#formatting)

### Ziggy

- [**ziggy fmt**](https://ziggy-lang.io/documentation/ziggy-fmt/)

### Git

- [**commitmsgfmt**](https://gitlab.com/mkjeldsen/commitmsgfmt)

### editorconfig

- [**EditorConfig**](https://editorconfig.org/)

---

## Web & Markup

### Astro

- [**Prettier Astro**](https://github.com/withastro/prettier-plugin-astro/)

### HTML

- [**djlint**](https://github.com/Riverside-Healthcare/djLint)
- [**dprint**](https://dprint.dev/)
- [**html_beautify**](https://github.com/beautifier/js-beautify)
- [**htmlbeautifier**](https://github.com/threedaymonk/htmlbeautifier)
- [**markup_fmt**](https://github.com/dprint/markup_fmt)
- [**Prettier**](https://prettier.io/)
- [**superhtml**](https://github.com/kristoff-it/superhtml)

### CSS

- [**css_beautify**](https://github.com/beautifier/js-beautify)
- [**csscomb**](https://github.com/csscomb/csscomb.js)
- [**dprint**](https://dprint.dev/)
- [**Malva**](https://github.com/dprint/malva)
- [**Prettier**](https://prettier.io/)
- [**prettier-plugin-tailwindcss**](https://github.com/tailwindlabs/prettier-plugin-tailwindcss)
- [**rustywind**](https://github.com/avencera/rustywind)
- [**stylelint**](https://github.com/stylelint/stylelint)

### Less

- [**csscomb**](https://github.com/csscomb/csscomb.js)
- [**Prettier**](https://prettier.io/)
- [**prettierd**](https://github.com/fsouza/prettierd)
- [**stylelint**](https://github.com/stylelint/stylelint)

### JS / TS

- [**biome**](https://biomejs.dev/reference/cli/#biome-format)
- [**biome-organize-imports**](https://github.com/biomejs/biome)
- [**deno_fmt**](https://deno.land/manual/tools/formatter)
- [**dprint**](https://dprint.dev/)
- [**esformatter**](https://github.com/millermedeiros/esformatter)
- [**eslint_d**](https://github.com/mantoni/eslint_d.js/)
- [**js_beautify**](https://github.com/beautifier/js-beautify)
- [**Prettier**](https://prettier.io/)
- [**prettierd**](https://github.com/fsouza/prettierd)
- [**semistandard**](https://github.com/standard/semistandard)
- [**standardjs**](https://standardjs.com)

### JSON

- [**biome**](https://biomejs.dev/reference/cli/#biome-format)
- [**deno_fmt**](https://deno.land/manual/tools/formatter)
- [**dprint-json**](https://dprint.dev/plugins/json/)
- [**fixjson**](https://github.com/rhysd/fixjson)
- [**gojq**](https://github.com/itchyny/gojq)
- [**jq**](https://jqlang.github.io/jq/)
- [**Prettier**](https://prettier.io/)
- [**yq**](https://github.com/mikefarah/yq)

### CSV

- [**csvformat**](https://csvkit.readthedocs.io/en/latest/scripts/csvformat.html)
- [**prettydiff**](https://github.com/prettydiff/prettydiff)

### GraphQL

- [**Prettier**](https://prettier.io/)
- [**Pretty GraphQL**](https://github.com/dprint/pretty-graphql)

### Ember/Handlebars

- [**Prettier**](https://prettier.io/)

### Markdown

- [**cbfmt**](https://github.com/lukas-reineke/cbfmt)
- [**deno_fmt**](https://deno.land/manual/tools/formatter)
- [**doctoc**](https://github.com/thlorenz/doctoc)
- [**dprint Markdown**](https://dprint.dev/plugins/markdown/)
- [**markdown-toc**](https://github.com/jonschlinkert/markdown-toc)
- [**markdownfmt**](https://github.com/shurcooL/markdownfmt)
- [**markdownlint**](https://github.com/DavidAnson/markdownlint)
- [**markdownlint-cli2**](https://github.com/DavidAnson/markdownlint-cli2)
- [**mdformat**](https://github.com/executablebooks/mdformat)
- [**mdsf**](https://github.com/hougesen/mdsf)
- [**mdslw**](https://github.com/razziel89/mdslw)
- [**Prettier Markdown**](https://prettier.io/docs/en/options.html#prose-wrap)
- [**pymarkdownlnt**](https://github.com/jackdewinter/pymarkdown)

### BibTeX

- [**bibclean**](https://github.com/tobywf/bibclean)
- [**bibtex-tidy**](https://github.com/FlamingTempura/bibtex-tidy)

### Blade

- [**blade-formatter**](https://github.com/shufo/blade-formatter)

### ERB

- [**erb_format**](https://github.com/nebulab/erb-formatter)
- [**htmlbeautifier**](https://github.com/threedaymonk/htmlbeautifier)

### Pug

- [**pug-beautifier**](https://github.com/vingorius/pug-beautifier)

### HTTP

- [**kulala-fmt**](https://github.com/mistweaverco/kulala-fmt)

### Prisma

- [**Prettier Prisma**](https://github.com/umidbekk/prettier-plugin-prisma)

### LaTeX

- [**latexindent**](https://github.com/cmhughes/latexindent.pl)
- [**llf**](https://repo.or.cz/llf.git)
- [**tex-fmt**](https://github.com/WGUNDERWOOD/tex-fmt)

### LilyPond

- [**python-ly**](https://github.com/frescobaldi/python-ly)

### QML

- [**qmlformat**](https://doc.qt.io/qt-6/qtqml-tooling-qmlformat.html)

### reStructuredText

- [**docstrfmt**](https://github.com/LilSpazJoekp/docstrfmt)
- [**rstfmt**](https://github.com/dzhu/rstfmt)

### templ

- [**templ**](https://templ.guide/developer-tools/cli/#formatting-templ-files)

### Svelte

- [**prettier-plugin-svelte**](https://github.com/UnwrittenFun/prettier-plugin-svelte)
- [**prettierd**](https://github.com/fsouza/prettierd)

### Text

- [**autocorrect**](https://github.com/huacnlee/autocorrect)
- [**pangu**](https://github.com/vinta/pangu.py)

### Twig

- [**twig-cs-fixer**](https://github.com/VincentLanglet/Twig-CS-Fixer)

### Vue

- [**Prettier**](https://prettier.io/)
- [**prettierd**](https://github.com/fsouza/prettierd)

### XHTML

- [**tidy-html5**](https://github.com/htacg/tidy-html5)

### XML

- [**xmlformatter**](https://github.com/pamoller/xmlformatter)
- [**xmllint**](http://xmlsoft.org/xmllint.html)
- [**xmlstarlet**](http://xmlstar.sourceforge.net/)

---

## Misspelling

- [**codespell**](https://github.com/codespell-project/codespell)
- [**typos**](https://github.com/crate-ci/typos)

---

## Resources

- [Prettier Playground](https://prettier.io/playground/) – Try Prettier online.

---

## Contributing

Contributions welcome!
Please read the [contribution guidelines](CONTRIBUTING.md) first.
Follow [Awesome List guidelines](https://github.com/sindresorhus/awesome/blob/main/awesome.md).

---

## License

[![CC0](https://licensebuttons.net/l/zero/1.0/80x15.png)](https://creativecommons.org/publicdomain/zero/1.0/)
This work is licensed under a [CC0 1.0 Universal](LICENSE) license.
