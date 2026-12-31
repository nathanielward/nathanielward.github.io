# Unruled Notebook web fonts

Self-hosted WOFF2 subsets, based on Source Serif 4 v4.005 (Adobe) and Inter v4.001 (Rasmus Andersson), distributed under SIL Open Font License 1.1. See the accompanying original license texts; the modified families are named Unruled Serif and Unruled Sans.

Upstream sources:
- https://github.com/adobe-fonts/source-serif (release branch, WOFF2/VAR/SourceSerif4Variable-Roman.ttf.woff2 and SourceSerif4Variable-Italic.ttf.woff2; original Git blobs cca344bfa7707992bf39271ee999e385c3727de2 and 9fcf4743dfa259398b94c430ca009ef9a98048dd).
- https://github.com/rsms/inter (master, docs/font-files/InterVariable.woff2; original Git blob 5a8d3e72ad7ffb62af3b146e1b1f54ab5813a212).

The subsets retain Latin and common extended Latin letters, punctuation, currency, marks and other common symbols, with OpenType layout features preserved where present. Source Serif uses optical size 20 and static weights; Inter uses optical size 14 and variable weights 400–600. Characters outside the subset use the CSS fallback fonts. See manifest.json for exact file sizes, SHA-256 hashes, and feature lists.

These files are copied as static assets by Jekyll, not regenerated on each build. When replacing any font, use a new versioned filename and update its @font-face URL and manifest. Keep the corresponding license notices.
