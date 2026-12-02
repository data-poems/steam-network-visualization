# Steam Network Visualization

I built this static D3 visualization to explore Steam games released from 2005 through 2025 and their aggregate co-review relationships. The catalog, network, and force view cover different subsets of games.

![Steam Network Visualization](social-card.png)

[Launch the visualization](https://dr.eamer.dev/datavis/interactive/steam/)

## Views and data coverage

- The catalog contains 82,928 games with at least one review, including genre, tag, developer, rating, and price metadata.
- The bundled co-review graph contains 25,996 nodes and 173,404 weighted links. Links represent shared reviewers, not verified ownership or friendships.
- The force view uses only graph nodes with bundled layout positions. The layout file contains 8,905 positions; it does not cover the full catalog.
- Scatter, chord, treemap, Sankey, tree, and flower views offer other ways to explore the data. Search, genre filters, year and rating sliders, zoom, and game details support exploration.

## Running locally

No build step is required. Serve the bundled HTML, JavaScript, and JSON files with Python 3:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. The repository is [data-poems/steam-network-visualization](https://github.com/data-poems/steam-network-visualization).

The data is bundled, but the page loads D3 v7 from `d3js.org` and an analytics script from `stats.dr.eamer.dev`. A first browser load therefore requires network access for D3. There is no live Steam API query, and the snapshots do not update automatically.

## Data sources and regeneration

The third-party catalog metadata comes from the Kaggle dataset `fronkongames/steam-games-dataset` (the bundled metadata identifies the January 2026 snapshot). The co-review network comes from `artermiloff/steam-games-reviews-2024`; its metadata describes 128 million reviews from 2012 through 2024. The builders restrict game release years to 2005-2025.

Raw inputs are not included. Set `STEAM_DATA_DIR` to a local input directory, or use the default `data/` directory beside the scripts. The expected files are:

```text
data/
  enriched/games.csv                    # fronkongames metadata CSV
  reviews_2024/SteamReviews2024/*.csv    # artermiloff per-game review CSVs
```

The network builders and `enrich_data.py` use the Python 3 standard library. `compute_layout.py` also requires NetworkX and NumPy. These dependencies are not bundled. Redact developer contact details in the input metadata before rebuilding.

With those inputs and dependencies available, the current-format pipeline is:

```bash
export STEAM_DATA_DIR=/path/to/input-directory
python3 build_network_v2.py
python3 enrich_data.py
python3 compute_layout.py
```

`build_network_v2.py` writes `steam_network.json`. `enrich_data.py` writes the nine-field records in `steam_all_2005.json` and adds genres, tags, and developers to the network. `compute_layout.py` writes `steam_force_layout.json` and trims the network to connected nodes at its configured weight threshold; `--full-only` skips rewriting the network. Rebuilding can change the bundled counts because the current layout settings differ from the saved snapshot.

`build_network_full.py` is an optional larger co-review export to the ignored `steam_network_full.json`. The layout script prefers that file when present, so keep it outside the repository directory when following the pipeline above. The enrichment script updates only `steam_network.json`, not the optional full export.

`build_all_games.py` is a legacy builder for a different `games.csv` schema at the input directory root. Its platform-flag records are incompatible with the visualization. It writes only the ignored `steam_all_legacy.json`; use `enrich_data.py` for the current catalog.

## License

The project code is available under the [MIT license](LICENSE). The Kaggle-derived datasets are third-party material; their redistribution terms and required notices have not been confirmed here, and the code license does not establish rights to them. Rights for the bundled PNG images also need confirmation.
