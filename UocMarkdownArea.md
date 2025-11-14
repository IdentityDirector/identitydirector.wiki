This is a simple control to show formatted text in the UI, is read only. It utilizes the MarkDown languages. Many of the formatting features can be seen in the sample section. If you want to open links in new tab you have to add {:target=&quot;_blank&quot;} with ' as quot;. ._.
__Properties__

- Only standard properties (Source)
__Sample Section__

```
<my:Control my:Name="SampleMarkdown" my:TypeName="UocMarkdownArea" my:Caption="My Markdown Area">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="
# Heading._.
._.
## Sub-heading._.
._.
### Another deeper heading._.
 ._.
Paragraphs are separated._.
by a blank line.._.
._.
Two spaces at the end of a line leave a  ._.
line break.._.
._.
Text attributes _italic_, *italic*, __bold__, **bold**, &lt;b&gt;not bold&lt;/b&gt;`monospace`.._.
._.
Horizontal rule:._.
._.
---._.
._.
Bullet list:._.
._.
  * apples._.
  * oranges._.
  * pears._.
._.
Numbered list:._.
._.
  1. apples._.
  2. oranges._.
  3. pears._.
._.
A [link](http://example.com).._.
&lt;script&gt;alert('xss');&lt;/script&gt;._.
._.
hello &lt;a name='n' href='javascript:alert(\'xss\')'&gt;*you*&lt;/a&gt;._.
._.
[some text](javascript:alert('xss'))._.
._.
&gt; hello &lt;a name='n'._.
&gt; href='javascript:alert(\'xss\')'&gt;*you*&lt;/a&gt;._.
._.
The end. :D
        "/>
    </my:Properties>
</my:Control>
```
