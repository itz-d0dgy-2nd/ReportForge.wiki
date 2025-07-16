<p align="center">
<img src="https://github.com/itz-d0dgy-2nd/ReportForge/blob/main/engine/template/html/images/logo.png">
</p>

# Summary

ReportForge is an attempt to develop a high-performance report generation tool built with Go, designed for speed, efficiency, and flexibility. Using HTML and CSS for templating, it enables fully customisable, visually stunning reports that can be exported to PDF. 

# Features 

- **Customizable Templates**: Create a report template to match your needs.
- **Automatic Report Generation**: Generates reports from markdown.
- **Export Options**: Export reports to various formats (PDF, Excel).
- **User-Friendly**: Simple command-line interface for easy interaction, and GitHub worker as an added bonus!

# Running via Source Code

    sudo apt install chromium
    git clone https://github.com/itz-d0dgy-2nd/ReportForge.git && cd ReportForge
    go mod init ReportForge
    go get gopkg.in/yaml.v3
    go get github.com/russross/blackfriday/
    go get github.com/microcosm-cc/bluemonday
    go get github.com/xuri/excelize/v2
    go get github.com/chromedp/cdproto/page
    go get github.com/chromedp/chromedp
    go mod tidy 

# Generate a report    
    go run Engine/main.go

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

For dependency licencing information please click [here](https://github.com/itz-d0dgy-2nd/ReportForge/wiki/Licencing)  

# Logging an Issue

What to include in your issue and or sub-issue:

```MD
- [ ] Your environment details:
  - [ ] Operating system
  - [ ] Go version
  - [ ] Go dependencies
- [ ] Description of the error
- [ ] Reproduction Steps
- [ ] Error message
- [ ] Error screenshots
```