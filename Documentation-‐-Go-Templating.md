# GoLang Templating

> [!IMPORTANT]
> The following examples do not depict all of the ways the Control Logic can be used.  
> If you would like to update this please feel free to make a PR.  

This project uses the GoLang’s standard `text/template` library for interacting with the `Report{}` struct:

```Go
type Report struct {
  Frontmatter     FrontmatterJSON
  Severity        [5][5]string
  ReportSummaries []Markdown
  Findings        []Markdown
  Suggestions     []Markdown
  Appendices      []Markdown
}
```

This allows you to use control and comparator logic to conditionally render content based on a given field. These actions enable dynamic content generation, making templates more flexible and reusable. In Go's text/template, a field refers to a value you access from a Go data structure while rendering a template. You can access a field using dot notation, like `{{ .Field }}` or `{{ .Field.SubField }}`. This syntax is used to navigate through the data passed into the template and retrieve the associated values. For specific examples used within ReportForge please go to:

- [Frontmatter Breakdown](#Frontmatter-Breakdown)
- [Severity Breakdown](#Severity-Breakdown)
- [Report Summaries Breakdown](#Report-Summaries-Breakdown)
- [Findings Breakdown](#Findings-Breakdown)
- [Suggestions Breakdown](#Suggestions-Breakdown)
- [Appendices Breakdown](#Appendices-Breakdown)

Otherwise The following table depict some of the control and comparator logic available using the dot notation:

| Template Syntax Control Logic | Description |
| ----- | ----- |
| `{{ /* comment */ }}` | Comment |
| `{{ . }}` | Outputs the value of the current context |
| `{{ .Field }}` | Access a field of the current context |
| `{{ .Field.SubField }}` | Access nested fields or methods |
| `{{ if .Condition }} ... {{ end }}` | Conditional execution (If) |
| `{{ if .Condition }} ... {{ else }} ... {{ end }}` | Conditional execution (If Else) |
| `{{ if .Condition }} ... {{ else if Condition  }} ... {{ else }} ... {{ end }}` | Conditional execution (If Else If Else) |
| `{{ range .Field }} ... {{ end }}` | Loop execution (Foreach) |
| `{{ range $index, $item := .Field }} ... {{ end }}` | Loop execution (For Index Value) |

| Template Syntax Comparator Logic | Description |
| ----- | ----- |
| `{{ eq arg1 arg2 }}` | Check if arg1 == arg2 |
| `{{ ne arg1 arg2 }}` | Check if arg1 != arg2 |
| `{{ lt arg1 arg2 }}` | Check if arg1 < arg2 |
| `{{ le arg1 arg2 }}` | Check if arg1 <= arg2 |
| `{{ gt arg1 arg2 }}` | Check if arg1 > arg2 |
| `{{ ge arg1 arg2 }}` | Check if arg1 >= arg2 |
| `{{ and arg1 arg2 }}` | Logical AND |
| `{{ or arg1 arg2 }}` | Logical OR |
| `{{ not arg }}` | Logical NOT |

# Frontmatter Breakdown

<strong> GoLang Frontmatter Structs </strong>

```GO
type FrontmatterJSON struct {
  Title                  string             `json:"title"`
  Client                 string             `json:"client"`
  TargetInformation      map[string]string  `json:"target_information"`
  DocumentInformation    []map[string]any   `json:"document_information"`
  StakeholderInformation []map[string]any   `json:"stakeholder_information"`
}
```

<strong> GoLang Frontmatter Template Fields </strong>

| Field | Requirements |
| --- | ----- | 
| `{{ .Frontmatter }}` | None | 
| `{{ .Frontmatter.Client }}` | None | 
| `{{ .Frontmatter.TargetInformation }}` | None | 
| `{{ .Frontmatter.DocumentInformation }}` | None | 
| `{{ .Frontmatter.StakeholderInformation }}` | None | 

| SubField | Requirements |
| --- | ----- | 
| `{{ .StakeholderName }}` | `{{ range .Frontmatter.StakeholderInformation }}` |
| `{{ .StakeholderRole }}` | `{{ range .Frontmatter.StakeholderInformation }}` |
| `{{ .StakeholderCompany }}` | `{{ range .Frontmatter.StakeholderInformation }}` |

| SubField | Requirements |
| --- | ----- | 
| `{{ .DocumentCurrent}}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentStatus }}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentVersion }}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentDate }}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentStage }}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentContributor }}` | `{{ range .Frontmatter.DocumentInformation }}` |

<strong> GoLang Frontmatter Template Implementation Example </strong>

```HTML
{{ if .Frontmatter }}
  <section id="frontmatter" class="frontmatter-section">
    <div>
      <h1>{{ .Frontmatter.TargetInformation.TargetName }}</h1>
      <h1>{{ .Frontmatter.TargetInformation.TargetTest }}</h1>
        <table>
          <tbody>
            <tr>
              <td>Client: </td>
              <td>{{ .Frontmatter.Client }}</td>
            </tr>
            {{ range .Frontmatter.DocumentInformation }}
            {{ if .DocumentCurrent }}
            <tr>
              <td>Document Status: </td>
              <td>{{ .DocumentMetadata.DocumentStatus }}</td>
            </tr>
            <tr>
              <td>Document Version:  </td>
              <td>{{ .DocumentMetadata.DocumentVersion }}</td>
            </tr>
            <tr>
              <td>Document Date: </td>
              <td>{{ .DocumentMetadata.DocumentDate }}</td>
            </tr>
            <tr>
              <td>Document Stage: </td>
              <td>{{ .DocumentMetadata.DocumentStage }}</td>
            </tr>
            {{ end }}
            {{ end }}
          </tbody>
        </table>
      </div>
    <div class="page-break"></div>
  </section>
{{ end }}
```

# Severity Breakdown

<strong> GoLang Severity Structs </strong>

```GO
type SeverityMatrix struct {
  //SNIP
  Matrix      [5][5]string
}
```

<strong> GoLang Severity Template Fields </strong>

> [!NOTE]
> {{ .Severity }} is a slice of slices
> - $impact represents an impact level
> - $likelihood represents a likelihood level
> - $intersection represents a severity calculated by the intersection of $impact and $likelihood

| Fields | Requirements |
| --- | ----- | 
| `{{ .Severity }}` | None | 
| `{{ if eq $impact 0 }}` | `{{ range $impact, $intersections := .Severity }}` |
| `{{ if eq $impact 1 }}` | `{{ range $impact, $intersections := .Severity }}` |
| `{{ if eq $impact 2 }}` | `{{ range $impact, $intersections := .Severity }}` |
| `{{ if eq $impact 3 }}` | `{{ range $impact, $intersections := .Severity }}` |
| `{{ if eq $impact 4 }}` | `{{ range $impact, $intersections := .Severity }}` |
| `{{ $intersection }}` | `{{ range $likelihood, $intersection := $intersections }}` |

<strong> GoLang Severity Template Implementation Example </strong>

```HTML
{{ if .Severity }}
  <section id="findings-assessment" class="findings-section-assessment">
    <h1>Findings Assessment</h1> 
    <table>
      <thead>
        <tr>
          <th></th>
          <th>Almost Never</th>
          <th>Possible but Unlikely</th>
          <th>Possible</th>
          <th>Highly Probable</th>
          <th>Almost Certain</th>
        </tr>
      </thead>
      <tbody>
        {{range $impact, $intersections := .Severity}}
        <tr>
          <th>
          {{if eq $impact 0}}Severe
          {{else if eq $impact 1}}Significant
          {{else if eq $impact 2}}Moderate
          {{else if eq $impact 3}}Minor
          {{else if eq $impact 4}}Minimal
          {{end}}
          </th>
          {{ range $likelihood, $intersection := $intersections }}
            <td id="severity-{{$impact}}-{{$likelihood}}">{{$intersection}}</td>
          {{end}}
        </tr>
        {{end}}
      </tbody>
    </table>
    <div class="page-break"></div>
  </section>
{{ end }}
```
</details>

# Report Summaries Breakdown

<strong> GoLang Report Summaries Structs </strong>

```GO
type Markdown struct {
  Directory string
  FileName  string
  Headers   MarkdownYML
  Body      string
}

type MarkdownYML struct {
  ReportSummariesAuthor    string `yaml:"ReportSummariesAuthor"`
  ReportSummariesReviewers string `yaml:"ReportSummariesReviewers"`
  // SNIP
}
```

<strong> GoLang Report Summaries Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .ReportSummaries }}` | None | 
| `{{ .Directory }}` | `{{ range .ReportSummaries }}` |
| `{{ .FileName }}` | `{{ range .ReportSummaries }}` |
| `{{ .Headers }}` | `{{ range .ReportSummaries }}` |
| `{{ .Body }}` | `{{ range .ReportSummaries }}` | 

<strong> GoLang Report Summaries Template Implementation Example </strong> 

```HTML
{{ if .ReportSummaries }}
  <section id="execsum" class="execsum-section">
    <h1>Executive Summary</h1>
    {{ range .ReportSummaries }}
    {{ if eq .FileName "execsum" }}
      {{ .Body }}
    {{ end }}
    {{ end }}
    <div class="page-break"></div>
  </section>
  <section id="techsum" class="techsum-section">
    <h1>Technical Summary</h1> 
    {{ range .ReportSummaries }}
    {{ if eq .FileName "techsum"}}
      {{ .Body }}
    {{ end }}
    {{ end }}
    <div class="page-break"></div>
  </section>
{{ end }} 
```
</details>

# Findings Breakdown

<strong> GoLang Findings Structs </strong>

```GO
type Markdown struct {
  Directory string
  FileName  string
  Headers   MarkdownYML
  Body      string
}

type MarkdownYML struct {
  FindingID                string `yaml:"FindingID"`
  FindingName              string `yaml:"FindingName"`
  FindingTitle             string `yaml:"FindingTitle"`
  FindingStatus            string `yaml:"FindingStatus"`
  FindingImpact            string `yaml:"FindingImpact"`
  FindingLikelihood        string `yaml:"FindingLikelihood"`
  FindingSeverity          string `yaml:"FindingSeverity"`
  FindingAuthor            string `yaml:"FindingAuthor"`
  FindingReviewers         string `yaml:"FindingReviewers"`
  // SNIP
}
```

<strong> GoLang Findings Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .Findings }}` | None | 
| `{{ .Directory }}` | `{{ range .Findings }}` |
| `{{ .FileName }}` | `{{ range .Findings }}` |
| `{{ .Headers }}` | `{{ range .Findings }}` |
| `{{ .Body }}` | `{{ range .Findings }}` | 

<strong> GoLang Findings Template Implementation Example </strong>

```HTML
{{ if .Findings }}
  {{ $lastDirectory := "" }}
  {{ range .Findings }}
  {{ if ne .Directory $lastDirectory }} 
  {{ if ne $lastDirectory "" }}</section>{{ end }} 
  <section id="findings-{{ .Directory }}" class="findings-section">
    <h1>{{ .Directory }} Findings</h1> 
    {{ end }}
    <article id="{{ .FileName }}" class="finding">
      <h2>{{ .Headers.FindingID }} - {{ .Headers.FindingTitle }}</h2>
        <table>
          <thead>
            <tr>
              <th>Finding Status</th>
              <th>Finding Impact</th>
              <th>Finding Likelihood</th>
              <th>Finding Severity</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td class="finding-status-{{.Headers.FindingStatus}}">{{ .Headers.FindingStatus }}</td>
              <td>{{ .Headers.FindingImpact }}</td>
              <td>{{ .Headers.FindingLikelihood }}</td>
              <td class="finding-severity-{{.Headers.FindingSeverity}}">
              {{if eq .Headers.FindingSeverity "0"}}Critical
              {{else if eq .Headers.FindingSeverity "1"}}High
              {{else if eq .Headers.FindingSeverity "2"}}Medium
              {{else if eq .Headers.FindingSeverity "3"}}Low{{end}}
              </td>
            </tr>
          </tbody>
        </table>
        {{ .Body }}
      </article>
    <div class="page-break"></div>
    {{ $lastDirectory = .Directory }}
  {{ end }}
  </section>
{{ end }}
```
</details>

# Suggestions Breakdown

<strong> GoLang Suggestions Structs </strong>

```GO
type Markdown struct {
  Directory string
  FileName  string
  Headers   MarkdownYML
  Body      string
}

type MarkdownYML struct {
  SuggestionID             string `yaml:"SuggestionID"`
  SuggestionName           string `yaml:"SuggestionName"`
  SuggestionTitle          string `yaml:"SuggestionTitle"`
  SuggestionStatus         string `yaml:"SuggestionStatus"`
  SuggestionAuthor         string `yaml:"SuggestionAuthor"`
  SuggestionReviewers      string `yaml:"SuggestionReviewers"`
  // SNIP
}
```

<strong> GoLang Suggestions Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .Suggestions }}` | None | 
| `{{ .Directory }}` | `{{ range .Suggestions }}` |
| `{{ .FileName }}` | `{{ range .Suggestions }}` |
| `{{ .Headers }}` | `{{ range .Suggestions }}` |
| `{{ .Body }}` | `{{ range .Suggestions }}` | 

<strong> GoLang Suggestions Template Implementation Example </strong>

```HTML
{{ if .Suggestions }}
  {{ $lastDirectory := "" }}
  {{ range .Suggestions }}
  {{ if ne .Directory $lastDirectory }} 
  {{ if ne $lastDirectory "" }}</section>{{ end }} 
  <section id="suggestions-{{ .Directory }}" class="suggestions-section">
    <h1>{{ .Directory }} Suggestions</h1> 
    {{ end }}
    <article id="{{ .FileName }}" class="suggestion">
      <h2>{{ .Headers.SuggestionID }} - {{ .Headers.SuggestionTitle }}</h2>
      {{ .Body }}
    </article>
    <div class="page-break"></div>
    {{ $lastDirectory = .Directory }}
    {{ end }}
  </section>
{{ end }}
```
</details>

# Appendices Breakdown

<strong> GoLang Appendicies Structs </strong>

```GO
type Markdown struct {
  Directory string
  FileName  string
  Headers   MarkdownYML
  Body      string
}

type MarkdownYML struct {
  AppendixName             string `yaml:"AppendixName"`
  AppendixTitle            string `yaml:"AppendixTitle"`
  AppendixStatus           string `yaml:"AppendixStatus"`
  AppendixAuthor           string `yaml:"AppendixAuthor"`
  AppendixReviewers        string `yaml:"AppendixReviewers"`
  // SNIP
}
```

<strong> GoLang Appendicies Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .Appendices }}` | None | 
| `{{ .Directory }}` | `{{ range .Appendices }}` |
| `{{ .FileName }}` | `{{ range .Appendices }}` |
| `{{ .Headers }}` | `{{ range .Appendices }}` |
| `{{ .Body }}` | `{{ range .Appendices }}` | 

<strong> GoLang Appendicies Template Implementation Example </strong>

```HTML
{{ if .Appendices }}
{{ $lastDirectory := "" }}
{{ range .Appendices }}
  {{ if ne .Directory $lastDirectory }} 
  {{ if ne $lastDirectory "" }}</section>{{ end }} 
  <section id="appendices-{{ .Directory }}" class="appendices-section">
    <h1>{{ .Directory }} Appendices</h1> 
    {{ end }}
    <article id="{{ .FileName }}" class="appendices">
      <h2>{{ .Headers.AppendixTitle }}</h2>
      {{ .Body }}
    </article>
    <div class="page-break"></div>
    {{ $lastDirectory = .Directory }}
    {{ end }}
  </section>
{{ end }}
```
</details>