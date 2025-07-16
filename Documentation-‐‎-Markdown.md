# Markdown Summary

Markdown is a lightweight markup language designed to make writing and formatting text easy and consistently. Markdown uses a simple syntax such as asterisks for emphasis, hashes for headings, and dashes for lists to enable writers to create formatted documents without the need for complex code ( E.g. [LaTeX](https://simonmicro.de/blog/random/latex-is-shit/) 👀 ). 

# Markdown Placeholders

> [!IMPORTANT]
> The following examples do not depict all of the ways the Markdown Placeholders can be used.  
> If you would like to update this please feel free to make a PR.  

ReportForge supports dynamic string replacement using special tokens. When these tokens are encountered in any of the reports markdown content, it will automatically be replaced with a context-specific value. The current tokens implemented are:

| Tokens | Description |
| --- | ----- |
| !Client | Populates the token with the Client value in the frontmatter.json |
| !TargetAsset0 | Populates the token with the TargetAsset0 value in the frontmatter.json |
| !TargetAsset1 | Populates the token with the TargetAsset1 value in the frontmatter.json | 

However, if additional tokens are needed this functionality can be easily extended by modifying the `process_markdown.go` file by including additional `strings.Contains()` conditionals. The following checks reflect the table above:

```go
if strings.Contains(processedMD, "!Client") {
    processedMD = strings.ReplaceAll(processedMD, "!Client", frontmatter.Client)
}

if strings.Contains(processedMD, "!TargetAsset0") {
    processedMD = strings.ReplaceAll(processedMD, "!TargetAsset0", frontmatter.TargetInformation["TargetAsset0"])
}

if strings.Contains(processedMD, "!TargetAsset1") {
    processedMD = strings.ReplaceAll(processedMD, "!TargetAsset1", frontmatter.TargetInformation["TargetAsset1"])
}
```

# Markdown Examples

~~~MD
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5

<retest_fixed> - Example of retest fixed box including nested placeholders
  !Client
  !TargetAsset0
  !TargetAsset1
</retest_fixed>

<retest_not_fixed> - Example of retest not fixed box including nested placeholders
  !Client
  !TargetAsset0
  !TargetAsset1
</retest_not_fixed>

- First un-ordered item
- Second un-ordered item
  - First un-ordered Subitem
  - Second un-ordered Subitem 
- Third un-ordered item

**Bold Text**
*Italic Text*
`Inline Text`
<mark>Highlighted Text</mark>
<qa>QA Text</qa>

[Google](https://www.google.com) - External Link
[Google](#0_web_squeely) - Internal Link

![Image Alt Text](Report/Screenshots/troll.png) - Image

> This is a blockquote.

```php
// This is a PHP code block
<?php echo "Hello World"; ?>
```

```csharp
// This is a csharp code block
Console.WriteLine("Hello World");
```

```python
# This is a python code block
print("Hello World")
```

```go
// This is a golang code block
fmt.Println("Hello World")
```

| Name | Age |
| ---- | --- |
| Bob  | 27  |
| Jo   | 23  |
~~~