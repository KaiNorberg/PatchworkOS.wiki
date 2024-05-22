<!---
## File paths

A file path can contain the following tokens:

* Names that match this regex: `[A-Za-z0-9_.\- ]`.
* The separator character `/` separates directory and file names within the file hierarchy.
* The volume accessor character  `@` separates directory and file names within the file hierarchy.

### File path Formats

Patchwork OS supports three file path formats

| Path | Description    |
| -------- | ------- |
| `@volume/folder/file.txt` | An absolute path from the root of the volume "volume". |
| `/folder/file.txt` | A relative path from the current working volume. |
| `file.txt` | A relative path from the current working directory. |

-->