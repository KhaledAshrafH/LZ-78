<div align="center">

<img src="LZ-78-cover-rounded.png" alt="LZ-78 Compression cover" width="100%" />

# LZ-78 Compression

**Lempel–Ziv 78 in Java: builds a phrase dictionary on the fly, encodes text as ⟨dictionary index, next symbol⟩ tags, and rebuilds the text and the dictionary from the tags alone.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/lempel-ziv-78"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/LZ-78/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**LZ-78** (Abraham Lempel and Jacob Ziv, 1978) is the dictionary method that LZW, Unix `compress` and the GIF format grew out of. Where LZ-77 points back into the raw text, LZ-78 keeps an explicit, numbered **dictionary of phrases**. Every new phrase is a phrase that is already in the dictionary plus one more symbol, so it is sent as a two-part **tag**:

```text
⟨ index, next symbol ⟩
   index   dictionary entry of the longest known prefix (0 = the empty phrase)
   next    the symbol that makes the phrase new
```

The new phrase then becomes the next dictionary entry. The decoder never receives the dictionary: it rebuilds the same entries, in the same order, from the tags alone.

This Java program implements both directions with a console menu: it compresses `Compression/input.txt` into tags and rebuilds text (and the dictionary) from tags typed by the user.

## ✨ Highlights

- **Greedy phrase parsing**: the current phrase grows while it is still in the dictionary. The first symbol that makes it new closes the phrase, emits `⟨index of the prefix, symbol⟩` and adds the phrase as the next entry.
- **End-of-input marker**: when the text ends in the middle of a known phrase, the last tag is `⟨index, NULL⟩`, as in the sample tags of [`TEST.txt`](TEST.txt).
- **Dictionary rebuilt while decoding**: each tag yields `dictionary[index] + symbol`, which is both appended to the output and stored as the next entry.
- **Multi-digit indices**: tags such as `<13,B>` or `<28,B>` are parsed up to the comma, so the dictionary can grow without limit.
- **Size report**: original size (8 bits per symbol) against the size of the tags.
- **Files**: the tags are written to `Compression/compressed.txt`, and the decoded text to `DeCompression/decompressed.txt`.

## 🧠 How It Works

```mermaid
flowchart LR
    A["Read the next symbol c<br/>phrase = phrase + c"] --> B{"phrase already<br/>in the dictionary?"}
    B -- yes --> A
    B -- no --> C["Emit ⟨index of phrase without c, c⟩"]
    C --> D["Add phrase as the next entry<br/>and start a new phrase"]
    D --> A
```

### Worked example

Option **1** on the textbook string `ABAABABAABBBBBBBBBBBBA` prints these nine tags (real output). The dictionary column is the entry each tag creates:

| Entry | Tag | Prefix (entry) | + symbol | New phrase |
|:-:|:-:|:-:|:-:|:-:|
| 1 | `<0,A>` | empty | `A` | `A` |
| 2 | `<0,B>` | empty | `B` | `B` |
| 3 | `<1,A>` | `A` (1) | `A` | `AA` |
| 4 | `<2,A>` | `B` (2) | `A` | `BA` |
| 5 | `<4,A>` | `BA` (4) | `A` | `BAA` |
| 6 | `<2,B>` | `B` (2) | `B` | `BB` |
| 7 | `<6,B>` | `BB` (6) | `B` | `BBB` |
| 8 | `<7,B>` | `BBB` (7) | `B` | `BBBB` |
| 9 | `<7,A>` | `BBB` (7) | `A` | `BBBA` |

Reading the last column top to bottom, `A·B·AA·BA·BAA·BB·BBB·BBBB·BBBA`, gives back the input. The largest index is 7, which fits in 3 bits, so each tag needs 3 + 8 = 11 bits: **9 × 11 = 99 bits instead of 176 (56.3 %)**.

```text
1- compression
2- decompression
<0,A>
<0,B>
<1,A>
<2,A>
<4,A>
<2,B>
<6,B>
<7,B>
<7,A>

     Compare Size
    --------------
Original Size = 176 Bits
Compressed Size = 126 Bits
```

> [!NOTE]
> The program's **Compressed Size** counts a fixed 14 bits per tag (3 + 3 + 8). The Results table below sizes the index field from the largest index that actually occurs, as in the 99-bit calculation above.

## 🖥️ Sample Run: Decompression

Option **2** with the 30 sample tags from [`TEST.txt`](TEST.txt), which end with the `<8,NULL>` marker:

```text
1- compression
2- decompression
Enter Number of tags : Enter the tags in this form : <1,A>..
ABAABABAABABBBBBBBBBBABBBBBBBBBAAAAAAABABABBABABABABABABBABABABABABABABBABABABABABABABABBABABBBBBBBBBBBBBBBBBBBBBBBBBB
```

The 30 tags expand to 118 symbols. Compressing those 118 symbols with option 1 reproduces the 30 tags of `TEST.txt` exactly, including the final `<8,NULL>`.

## 📊 Results

Every input below was compressed with the program's compressor, and the tags were decoded again and compared with the input: all match. (The three licence texts contain tags whose symbol is the letter `N`, so they were decoded with the one-line `NULL` fix from the Roadmap.) Compressed size = tags × (bits of the largest index + 8). The last column is the [LZ-77](https://github.com/KhaledAshrafH/LZ-77) project on the same input, for comparison.

| Input | Symbols | Tags | Max index | Bits per tag | Original → compressed | Ratio | LZ-77 |
|---|--:|--:|--:|:-:|--:|--:|--:|
| Textbook string `ABAABABAABBBBBBBBBBBBA` | 22 | 9 | 7 | 11 | 176 → 99 | **56.3 %** | 63.6 % |
| `Compression/input.txt` (`ABABCABCD`) | 9 | 6 | 3 | 10 | 72 → 60 | 83.3 % | 66.7 % |
| `TEST.txt`, decoded | 118 | 30 | 28 | 13 | 944 → 390 | 41.3 % | 34.2 % |
| MIT licence text (`LICENSE.md`) | 1,077 | 458 | 441 | 17 | 8,616 → 7,786 | 90.4 % | 88.6 % |
| Apache 2.0 licence text | 11,358 | 2,901 | 2,760 | 20 | 90,864 → 58,020 | 63.9 % | 57.9 % |
| GNU GPL v3 licence text | 35,149 | 8,044 | 7,984 | 21 | 281,192 → 168,924 | **60.1 %** | 55.0 % |

What the numbers show:

- LZ-78 wins on the textbook string: it needs one tag more than LZ-77 (9 against 8), but its tags have no length field, so each one is 11 bits instead of 14.
- On the other inputs LZ-77 is ahead, because one LZ-77 tag can copy a long phrase at once, while LZ-78 learns a phrase one symbol at a time before it can reuse it.
- The dictionary grows with the text (indices reach 7,984 for the GPL), so the index field widens from 3 bits to 13 bits.
- Compressing the 35 KB GPL text takes about 0.5 s and decoding about 0.2 s (JDK 21, Intel Xeon 2.1 GHz).

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java |
| **Interface** | Console menu |
| **IDE** | IntelliJ IDEA (LZ78.iml) |
| **Concepts** | Lossless dictionary compression, Growing phrase dictionary, ⟨index, symbol⟩ tags with a NULL end marker, Dictionary rebuilt during decoding |

## 📁 Project Structure

```text
LZ-78
├── src/lZ78.java                      # compression, decompression and the console menu
├── Compression/
│   ├── input.txt                      # input for option 1 (ABABCABCD)
│   └── compressed.txt                 # tags written by option 1
├── DeCompression/decompressed.txt     # text written by option 2
├── TEST.txt                           # 30 sample tags for option 2
└── LZ78.iml                           # IntelliJ IDEA module
```

## 🚀 Getting Started

**Prerequisites:** JDK 8 or newer.

```bash
git clone https://github.com/KhaledAshrafH/LZ-78.git
cd LZ-78
javac -d out src/lZ78.java
java -cp out lZ78
```

The class name starts with a lower-case `l` (`lZ78`).

- **1**: compresses `Compression/input.txt`, prints the tags and sizes, and writes the tags to `Compression/compressed.txt`.
- **2**: enter the number of tags, then the tags separated by spaces or new lines, for example `6` and `<0,A> <0,B> <1,B> <0,C> <3,C> <0,D>`. This decodes to `ABABCABCD`.

On Linux or macOS you can feed the sample file directly: `(echo 2; echo 30; cat TEST.txt) | java -cp out lZ78`.

> [!NOTE]
> The file paths in `lZ78.java` use Windows separators (`"Compression\\input.txt"`). On Linux or macOS, switch them to `/` before compiling, for example with GNU sed: `sed -i 's#\\\\#/#g' src/lZ78.java`.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
