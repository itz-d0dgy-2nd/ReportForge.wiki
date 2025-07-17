# HTML Template

> [!IMPORTANT]
> The following examples do not depict all of the ways the Control Logic can be used.  
> If you would like to update this please feel free to make a PR.  

This project uses the Go’s standard `text/template` library for interacting with the `Report{}` struct:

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

This allows you to use control and comparator logic to conditionally render content based on a given field. These actions enable dynamic content generation, making templates more flexible and reusable. In Go's `text/template`, a field refers to a value you access from a Go data structure or a variable defined in the template while rendering a template. 

You can use the `{{ .Field }}` or `{{ .Field.SubField }}` syntax, to use dot notation, where:
 - `.Field` is the Go data structure you want to access
 - `.Field.SubField` is the the nested field within that go data structure

You use the `{{ $var := value }}` syntax, to declare Variables, where:
 - `$var` is the variable name .
 - `:=` declares and assigns the variable.
 - `value` can be a field accessed using dot notation, a string, a number, or the result of a function.

This syntax is used to navigate through the data passed into the template and retrieve the associated values. For specific examples used within the current ReportForge template please go to:

- [Frontmatter Breakdown](#Frontmatter-Breakdown)
- [Severity Breakdown](#Severity-Breakdown)
- [Report Summaries Breakdown](#Report-Summaries-Breakdown)
- [Findings Breakdown](#Findings-Breakdown)
- [Suggestions Breakdown](#Suggestions-Breakdown)
- [Appendices Breakdown](#Appendices-Breakdown)

Additionally, the following table depicts some of the control and comparator logic available using the dot notation:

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

The `front_matter.yml` file contains all required information for ReportForge to populate the front page, document information, and document statekolders in the report, including:

- Client details
- Target information (with custom tokens usable throughout the report  - explained [here](https://github.com/itz-d0dgy-2nd/ReportForge/wiki/Documentation-%E2%80%90%E2%80%8E-Markdown))
- Document information
- Stakeholder information

This file populates the `frontmatterYML` struct, shown later in this document. The struct’s fields can be accessed within the template to dynamically insert relevant data.

<strong> Frontmatter Yaml </strong>

```YML
Client: Google
TargetInformation:
  TargetName: Google Search
  TargetTest: Multiple Assessment
  TargetAsset0: google.com
  TargetAsset1: Google APK
DocumentInformation:
- DocumentCurrent: false
  DocumentMetadata:
    DocumentStatus: Draft
    DocumentVersion: '0.1'
    DocumentDate: '2025-01-01'
    DocumentStage: Initial findings
    DocumentContributor: Jack Moran
- DocumentCurrent: false
  DocumentMetadata:
    DocumentStatus: Draft
    DocumentVersion: '0.2'
    DocumentDate: '2025-01-02'
    DocumentStage: QA - Technical
    DocumentContributor: Ben Miles
- DocumentCurrent: false
  DocumentMetadata:
    DocumentStatus: Draft
    DocumentVersion: '0.3'
    DocumentDate: '2025-01-03'
    DocumentStage: QA - Grammar
    DocumentContributor: Elf Eldridge
- DocumentCurrent: true
  DocumentMetadata:
    DocumentStatus: Release
    DocumentVersion: '1.0'
    DocumentDate: '2025-01-04'
    DocumentStage: QA - Final
    DocumentContributor: TC
StakeholderInformation:
- StakeholderName: Bob
  StakeholderRole: CISO
  StakeholderCompany: Secrets Inc
- StakeholderName: Alice
  StakeholderRole: Project Manager
  StakeholderCompany: Secrets? Inc
```

<strong> Frontmatter Structs </strong>

```GO
type FrontmatterYML struct {
	Client            string            `yaml:"Client"`
	TargetInformation map[string]string `yaml:"TargetInformation"`
	DocumentInformation []struct {
		DocumentCurrent  bool              `yaml:"DocumentCurrent"`
		DocumentMetadata map[string]string `yaml:"DocumentMetadata"`
	} `yaml:"DocumentInformation"`
	StakeholderInformation []map[string]any `yaml:"StakeholderInformation"`
}
```

<strong> Frontmatter Template Fields </strong>

| Field | Requirements |
| --- | ----- | 
| `{{ .Frontmatter }}` | None | 
| `{{ .Frontmatter.Client }}` | None | 
| `{{ .Frontmatter.TargetInformation }}` | None | 
| `{{ .Frontmatter.DocumentInformation }}` | None | 
| `{{ .Frontmatter.StakeholderInformation }}` | None | 

| SubField | Requirements |
| --- | ----- | 
| `{{ .DocumentCurrent}}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentStatus }}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentVersion }}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentDate }}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentStage }}` | `{{ range .Frontmatter.DocumentInformation }}` |
| `{{ .DocumentMetadata.DocumentContributor }}` | `{{ range .Frontmatter.DocumentInformation }}` |

| SubField | Requirements |
| --- | ----- | 
| `{{ .StakeholderName }}` | `{{ range .Frontmatter.StakeholderInformation }}` |
| `{{ .StakeholderRole }}` | `{{ range .Frontmatter.StakeholderInformation }}` |
| `{{ .StakeholderCompany }}` | `{{ range .Frontmatter.StakeholderInformation }}` |

<strong> Frontmatter Template Implementation Example </strong>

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

# Severity Assessment Breakdown

The `severity_assessment.yml` file contains all required information for ReportForge to conduct a severity assessment for each finding in the report, including:

- Impacts
- Likelihoods
- Matrix
- CalculatedMatrix

This file populates the `SeverityAssessmentYML` struct, shown later in this document. The struct’s fields can be accessed within the template to dynamically insert relevant data.

<strong> SeverityAssement Yaml </strong>

```YML
Impacts:
  0: Severe
  1: Significant
  2: Moderate
  3: Minor
  4: Minimal

Likelihoods:
  0: Almost Never
  1: Possible but Unlikely
  2: Possible
  3: Highly Probable
  4: Almost Certain

Matrix:
  - ["", "", "", "", ""]
  - ["", "", "", "", ""]
  - ["", "", "", "", ""]
  - ["", "", "", "", ""]
  - ["", "", "", "", ""]

CalculatedMatrix:
 - ["High", "High", "Critical", "Critical", "Critical"]
 - ["medium", "High", "High", "High", "Critical"]
 - ["medium", "medium", "medium", "High", "High"]
 - ["Low", "medium", "medium", "medium", "High"]
 - ["Low", "Low", "medium", "medium", "medium"]
```

<strong> SeverityAssement Structs </strong>

```GO
type SeverityAssessmentYML struct {
	Impacts          map[int]string `yaml:"Impacts"`
	Likelihoods      map[int]string `yaml:"Likelihoods"`
	Matrix           [5][5]string   `yaml:"Matrix"`
	CalculatedMatrix [5][5]string   `yaml:"CalculatedMatrix"`
}
```

<strong> SeverityAssement Template Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .Severity }}` | None | 
| `{{ .Severity.Impacts }}` | `{{ range $key, $value := .Severity.Impacts }}` | 
| `{{ .Severity.Likelihoods }}` | `{{ range $key, $value := .Severity.Likelihoods }}` | 
| `{{ .Severity.Matrix }}` | `{{ range $key, $value := .Severity.Matrix }}` | 
| `{{ .Severity.CalculatedMatrix }}` | `{{ range $key, $value := .Severity.CalculatedMatrix }}` | 

<strong> SeverityAssement Template Implementation Example </strong>

```HTML
{{ if .Severity }}
<section id="severity-assessment" class="severity-section-assessment">
    <h1>Findings Assessment</h1> 
    <table>
        <thead>
            <tr>
                <th></th>
                {{ range $key, $value := .Severity.Likelihoods }}
                <th>
                    {{ $value }}
                </th>
                {{ end }}
            </tr>
        </thead>
        <tbody>
            {{ range $impact, $intersections := .Severity.Matrix }}
            <tr>
                <th>
                    {{index $.Severity.Impacts $impact }}
                </th>
                {{ range $likelihood, $intersection := $intersections }}
                <td id="severity-{{$impact}}-{{$likelihood}}">{{ $intersection }}</td>
                {{ end }}
            </tr>
            {{ end }}
        </tbody>
    </table>
    <div class="page-break"></div>
</section>
{{ end }}
```
</details>

# Report Summaries Breakdown

<strong> Report Summaries Structs </strong>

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

<strong> Report Summaries Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .ReportSummaries }}` | None | 
| `{{ .Directory }}` | `{{ range .ReportSummaries }}` |
| `{{ .FileName }}` | `{{ range .ReportSummaries }}` |
| `{{ .Headers }}` | `{{ range .ReportSummaries }}` |
| `{{ .Body }}` | `{{ range .ReportSummaries }}` | 

<strong> Report Summaries Template Implementation Example </strong> 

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

<strong> Findings Structs </strong>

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

<strong> Findings Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .Findings }}` | None | 
| `{{ .Directory }}` | `{{ range .Findings }}` |
| `{{ .FileName }}` | `{{ range .Findings }}` |
| `{{ .Headers }}` | `{{ range .Findings }}` |
| `{{ .Body }}` | `{{ range .Findings }}` | 

<strong> Findings Template Implementation Example </strong>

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

<strong> Suggestions Structs </strong>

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

<strong> Suggestions Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .Suggestions }}` | None | 
| `{{ .Directory }}` | `{{ range .Suggestions }}` |
| `{{ .FileName }}` | `{{ range .Suggestions }}` |
| `{{ .Headers }}` | `{{ range .Suggestions }}` |
| `{{ .Body }}` | `{{ range .Suggestions }}` | 

<strong> Suggestions Template Implementation Example </strong>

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

<strong> Appendicies Structs </strong>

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

<strong> Appendicies Fields </strong>

| Fields | Requirements |
| --- | ----- | 
| `{{ .Appendices }}` | None | 
| `{{ .Directory }}` | `{{ range .Appendices }}` |
| `{{ .FileName }}` | `{{ range .Appendices }}` |
| `{{ .Headers }}` | `{{ range .Appendices }}` |
| `{{ .Body }}` | `{{ range .Appendices }}` | 

<strong> Appendicies Template Implementation Example </strong>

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