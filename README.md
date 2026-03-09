## Obsidian Pandoc Reference List

Displays a formatted reference in the sidebar for each pandoc citekey present in the current document.

Set up instructions:
- Ensure [Pandoc](https://pandoc.org/) is installed. **This plugin requires at least version 2.11**.
- Supply a path to a compatible bibliography file
- (Optional) Supply a path or URL to a compatible [CSL style](https://citationstyles.org/)
- Run "Pandoc Reference List: Show reference list" from Obsidian command palette to display References tab in the sidebar

<img src="https://raw.githubusercontent.com/mgmeyers/obsidian-pandoc-reference-list/main/Screen%20Shot.png" alt="A screenshot of the plugin's works cited list">

### Citation Syntax

Citations are placed inside square brackets and separated by semicolons. Each citation includes a key, which consists of an `@` followed by the citation identifier from your bibliography database. Optionally, you can add a prefix, locator (such as page numbers or chapter), and suffix.

```markdown
Simple citation [@smith04; @doe99].
With more details [see @doe99, pp. 33–35; also @smith04, ch. 1].
```

You can also include citations directly in the text (without brackets):

```markdown
@smith04 says blah.

@smith04 [p. 33] says blah.
```

