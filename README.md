# Turkish Corpus Statistics

Version 1.0.0 summarizes approximately 1.48 billion valid word tokens from Turkish Wikipedia, OpenSubtitles, HPLT and the Ottoman Text Corpus. The SQLite archives provide frequencies, morphological analyses, capitalization statistics and phrase counts. [Downloads](https://github.com/namidanokisetsu/turkish-corpus-stats/releases/tag/v1.0.0)

| Archive | Contents |
| --- | --- |
| Core (1.81 GB compressed) | Corpus metadata, word and lemma frequencies, casing, morphological readings, known phrases and combined ranks |
| N-grams (765 MB compressed) | Counts for 2-, 3- and 4-token sequences, with surface and lemma-tail representations |

The files contain aggregate counts. The three modern corpora contribute to the combined rankings, and Ottoman Turkish is available as a separate partition. The [manifest](manifest.json) identifies all five source inputs and the [checksums](SHA256SUMS) identify the two archives.

## Example query

Decompress the core archive with `zstd -d turkish-corpus-stats-v1-core.sqlite.zst`, then open it with `sqlite3 -readonly turkish-corpus-stats-v1-core.sqlite`. Use `.schema` to list the tables. This query ranks the corpus analyses for `kaldı`.

```sql
SELECT lemma, pos, SUM(count) AS observations
FROM disambiguated_readings
WHERE surface = 'kaldı'
GROUP BY lemma, pos
ORDER BY observations DESC;
```

## Sources

- Turkish Wikipedia contributors, December 2026 articles dump. [Wikimedia database dumps](https://dumps.wikimedia.org/trwiki/20261201/) · [Wikimedia Terms of Use](https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use)
- OpenSubtitles.org contributors, distributed through the OPUS OpenSubtitles v2024 release. [OpenSubtitles.org](https://www.opensubtitles.org/) · [OPUS dataset](https://opus.nlpl.eu/datasets/OpenSubtitles/v2024)
- High Performance Language Technologies (HPLT) 3.0, Turkish shards `10_1` and `8_4`. [HPLT dataset and terms](https://huggingface.co/datasets/HPLT/HPLT3.0)
- Boğaziçi University Computational Linguistics Lab, BUCOLIN Ottoman Text Corpus, snapshot `c8a8e82`, licensed CC BY-NC 4.0. [Corpus snapshot](https://huggingface.co/datasets/BUCOLIN/OTC-Corpus/tree/c8a8e82c6fc46aaadde130f4e39d0cb6488268e8) · [Corpus paper](https://arxiv.org/abs/2501.04828)

The morphological analyses use Zeyrek 1.1.0.
