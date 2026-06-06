<p align="center">
<img src="https://github.com/itz-d0dgy-2nd/ReportForge-template/blob/main/report/0_report_template/html/images/logo.png">
</p>

# Summary

ReportForge is an attempt to develop a high-performance report generation tool built with Go, designed for speed, efficiency, and flexibility. Using HTML and CSS for templating, it enables fully customisable, visually stunning reports that can be exported to PDF. 

> [!WARNING]
> This WIKI is quite out of date, as the project goes through changes, and additional features... and honestly writing documentation is hard, let alone good documentation that someone may find useful. For that I am sorry 😂, please be patient, I will get to it soon™.

# Features 

- **Customisable Templates**: Create a report template to match your needs.
- **Automatic Report Generation**: Generates reports from markdown.
- **Export Options**: Export reports to various formats (PDF, Excel).
- **User-Friendly**: Simple command-line interface for easy interaction, and GitHub worker as an added bonus!

# Generating a report
### Running from a pre-compiled binary

1. **Download the binary**:
   - [ReportForge releases page](https://github.com/itz-d0dgy-2nd/ReportForge/releases).
2. **Download a report template:**
   - [Technical Template](https://github.com/itz-d0dgy-2nd/ReportForge-Technical-Template/releases)
   - [SRA Template](https://github.com/itz-d0dgy-2nd/ReportForge-SRA-Template/releases)
3. **Extract the template**:
   - The default expected path is `ReportForge/report`.
   - If your template is in a different location, use the `-customPath <path>/report/` flag to specify it.
4. **Build your report** by running amd64_<version>_ReportForge. 

### Running from source

    git clone https://github.com/itz-d0dgy-2nd/ReportForge && cd ReportForge && git clone https://github.com/itz-d0dgy-2nd/ReportForge-SRA-Template template && mv template/report . && rm -rf template
    go mod init ReportForge
    go get gopkg.in/yaml.v3
    go get github.com/russross/blackfriday/
    go get github.com/microcosm-cc/bluemonday
    go get github.com/xuri/excelize/v2
    go get github.com/chromedp/cdproto/page
    go get github.com/chromedp/chromedp
    go mod tidy 
    go run engine/main.go 

# Special Thanks

This project wouldn’t be what it is without the support [@kaiwhata](https://github.com/kaiwhata/), [@NZLostboy](https://github.com/NZLostboy/), and [@bstlaurentnz](https://github.com/bstlaurentnz/). They offered their time, ideas, insightful feedback, and helpful criticism along the way. 

# Dependencies

The following dependencies are required when using ReportForge:
- [Yaml](https://gopkg.in/yaml.v3)
- [Blackfriday](https://github.com/russross/blackfriday/)
- [Bluemonday](https://github.com/microcosm-cc/bluemonday)
- [Excelize](https://github.com/xuri/excelize/v2)
- [ChromeDP cdproto](https://github.com/chromedp/cdproto/page)
- [ChromeDP chromdp](https://github.com/chromedp/chromedp)
- [fsnotify](https://github.com/fsnotify/fsnotify)

For dependency licencing information please click [here](https://github.com/itz-d0dgy-2nd/ReportForge/wiki/Licencing)  