# Modelo de terreno do Purple Pen (Rust)

Modelo de terreno do porte para Rust do [Purple Pen](http://purple-pen.org): transforma as curvas de nível de um mapa de orientação numa rede planar de faces, atribui a cada curva um nível relativo, constrói uma superfície de alturas e mede o desnível ao longo dos troços dos percursos.

Este código vivia no repositório [purplepen-Rust](https://github.com/pedrofsolival-ship-it/purplepen-Rust) (pastas `crates/pp-terrain` e `crates/pp-terrain-cli`) e foi daí extraído com o respetivo histórico git. A funcionalidade foi retirada do programa Purple Pen.

## Resumo em inglês (English summary)

The terrain model of the Rust port of Purple Pen (contour network, levels, height surface, climb along legs), moved out of the purplepen-Rust workspace with its git history. The map reader (`pp-map`), the graphics types (`pp-graphics`) and the .NET compatibility helpers (`pp-dotnet`) are taken from purplepen-Rust as git dependencies pinned to one commit. Build with `cargo build --workspace`; test with `cargo test --workspace`. Licence: three-clause BSD, as the original Purple Pen (see `LICENSE`).

## Organização

| Pasta | Conteúdo |
|---|---|
| `crates/pp-terrain` | Biblioteca do modelo de terreno (rede de curvas, níveis, superfícies, desnível, exportação DEM/GeoTIFF e dados do visualizador) |
| `crates/pp-terrain-cli` | Ferramenta de linha de comandos (`pp-terrain`) que corre o modelo sobre entradas de referência |

## Dependências

`pp-dotnet`, `pp-graphics` e `pp-map` são lidos do repositório purplepen-Rust, fixados no commit `c162838` (ver `Cargo.toml`). Para usar uma versão mais recente desses crates, altere o `rev` nas três linhas do `[workspace.dependencies]` e corra `cargo update`.

## Compilar e testar

Requisitos: Rust edição 2024 e acesso à rede na primeira compilação.

```
cargo build --workspace
cargo test --workspace
```

Ferramenta de linha de comandos:

```
cargo run -p pp-terrain-cli -- <pasta>
cargo run --release -p pp-terrain-cli -- bench <pasta> [execuções]
```

`<pasta>` contém `layers.json` (e, opcionalmente, `legs.json`), no formato das saídas de referência do programa C#.

## Testes excluídos

A equivalência com o programa C# foi verificada, durante a migração, com dados de referência que não vêm neste repositório (resultados de referência do terreno em `out/sample/terrain` e o corpus de eventos). Os ficheiros de teste que dependiam deles foram retirados:

| Ficheiro | N.º de testes | Motivo |
|---|---|---|
| `crates/pp-terrain/tests/equivalence.rs` | 22 | Resultados de referência do terreno (`out/sample/terrain`) e corpus |
| `crates/pp-terrain/tests/from_map.rs` | 4 | Resultados de referência do terreno (`out/sample/terrain`) e corpus |
| `crates/pp-terrain/tests/common/` (módulo comum) | 0 | Módulo de apoio usado só por ficheiros retirados |
| `crates/pp-terrain/tests/tps_haiku.rs` | 3 | Incluía código do piloto (`pilot/`), que não vem no repositório |

Fica ainda marcado com `#[ignore]` um teste unitário em `crates/pp-terrain/src/levels.rs` (medição de tempo sobre `out/sample/terrain/layers.json`). Quem tiver os dados da migração pode colocá-los na pasta `reference/` (excluída pelo `.gitignore`) e correr `cargo test --workspace -- --ignored`.

## Licença

BSD de três cláusulas, como o Purple Pen original (ver `LICENSE`). As crates de terceiros usadas diretamente (`serde`, `serde_json`, `geo`, `rstar`, `spade`, `approx`) têm licença MIT OR Apache-2.0.
