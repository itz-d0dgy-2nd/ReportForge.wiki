<p align="center">
<img src="https://github.com/itz-d0dgy-2nd/ReportForge-template/blob/main/report/0_report_template/html/images/logo.png">
</p>

# Summary

ReportForge is an attempt to develop a high-performance report generation tool built with Go, designed for speed, efficiency, and flexibility. Using HTML and CSS for templating, it enables fully customisable, visually stunning reports that can be exported to PDF. 

# Features 

- **Customisable Templates**: Create a report template to match your needs.
- **Automatic Report Generation**: Generates reports from markdown.
- **Export Options**: Export reports to various formats (PDF, Excel).
- **User-Friendly**: Simple command-line interface for easy interaction, and GitHub worker as an added bonus!

# Generating a report

There are two ways to generate a report: 
- 1<sup>st</sup> is by using one of the precompiled binaries, which requires only the [ReportForge-Template](https://github.com/itz-d0dgy-2nd/ReportForge-Template)
- 2<sup>nd</sup> is by running it from the source code, which requires both [ReportForge](https://github.com/itz-d0dgy-2nd/ReportForge) and [ReportForge-Template](https://github.com/itz-d0dgy-2nd/ReportForge-Template). When building a report via source please use the `-developmentMode` flag as the report itself is a submodule

The following sections explain each method in detail. 

### Precomipled Binaries

    //////
    // Linux
    //////
    wget $(curl -s https://api.github.com/repos/itz-d0dgy-2nd/ReportForge-Template/releases | grep "zipball_url" | head -n 1 | cut -d '"' -f 4) -O template.zip
    unzip -q template.zip -d ReportForge-Template
    top_folder=$(find ReportForge-Template -mindepth 1 -maxdepth 1 -type d)
    mv "$top_folder"/* ReportForge-Template/
    rm -rf "$top_folder"
    cd ReportForge-Template
    
    wget $(curl -s https://api.github.com/repos/itz-d0dgy-2nd/ReportForge/releases | grep "browser_download_url" | grep "linux" | head -n 1 | cut -d '"' -f 4)
    chmod +x amd64_linux_ReportForge
    ./amd64_linux_ReportForge

    //////
    // Darwin
    //////
    wget $(curl -s https://api.github.com/repos/itz-d0dgy-2nd/ReportForge-Template/releases | grep "zipball_url" | head -n 1 | cut -d '"' -f 4) -O template.zip
    unzip -q template.zip -d ReportForge-Template
    top_folder=$(find ReportForge-Template -mindepth 1 -maxdepth 1 -type d)
    mv "$top_folder"/* ReportForge-Template/
    rm -rf "$top_folder"
    cd ReportForge-Template

    wget $(curl -s https://api.github.com/repos/itz-d0dgy-2nd/ReportForge/releases | grep "browser_download_url" | grep "darwin" | head -n 1 | cut -d '"' -f 4)
    chmod +x amd64_darwin_ReportForge
    ./amd64_darwin_ReportForge

    //////
    // Windows
    //////
    Invoke-WebRequest -Uri (Invoke-RestMethod -Uri "https://api.github.com/repos/itz-d0dgy-2nd/ReportForge-Template/releases")[0].zipball_url -OutFile template.zip
    Expand-Archive -Path template.zip -DestinationPath ReportForge-Template -Force
    
    $topFolder = Get-ChildItem ReportForge-Template | Where-Object {$_.PSIsContainer} | Select-Object -First 1
    if ($topFolder -and (Test-Path $topFolder.FullName)) {
      Get-ChildItem -Path $topFolder.FullName | ForEach-Object { Move-Item $_.FullName -Destination ReportForge-Template }
      Remove-Item -Recurse -Force $topFolder
    }
    
    Remove-Item -Force template.zip
    Set-Location ReportForge-Template
    
    Invoke-WebRequest -Uri (
      Invoke-RestMethod -Uri "https://api.github.com/repos/itz-d0dgy-2nd/ReportForge/releases" |
      ForEach-Object { $_.assets } |
      ForEach-Object { $_ } |
      Where-Object { $_.browser_download_url -like "*windows*" } |
      Select-Object -First 1 -ExpandProperty browser_download_url
    ) -OutFile "amd64_windows_ReportForge.exe"
    ./amd64_windows_ReportForge.exe

### Running from source

    git clone https://github.com/itz-d0dgy-2nd/ReportForge --recurse && cd ReportForge
    go mod init ReportForge
    go get gopkg.in/yaml.v3
    go get github.com/russross/blackfriday/
    go get github.com/microcosm-cc/bluemonday
    go get github.com/xuri/excelize/v2
    go get github.com/chromedp/cdproto/page
    go get github.com/chromedp/chromedp
    go mod tidy 
    go run engine/main.go --developmentMode
    

# Building a binary
> [!WARNING]
> Apparently when building on windows you need to omit  
> `GOOS=XXX GOARCH=XXX CGO_ENABLED=XXX`

    //////
    // Build Flags:
    // -ldflags="-s -w": Strips symbol table, debug info (-s) and DWARF data (-w),
    // -trimpath: Strips file paths from the binary,
    // -a: Forces a clean build by recompiling all packages,
    // -CGO_ENABLED=0: Disables CGO to create a fully static binary.
    //////
    
    git clone https://github.com/itz-d0dgy-2nd/ReportForge.git --recurse && cd ReportForge
    go mod init ReportForge
    go get gopkg.in/yaml.v3
    go get github.com/russross/blackfriday/
    go get github.com/microcosm-cc/bluemonday
    go get github.com/xuri/excelize/v2
    go get github.com/chromedp/cdproto/page
    go get github.com/chromedp/chromedp
    go mod tidy 
    GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -C engine -a -trimpath -ldflags="-s -w" -o ../amd64_linux_ReportForge
    GOOS=darwin GOARCH=amd64 CGO_ENABLED=0 go build -C engine -a -trimpath -ldflags="-s -w" -o ../amd64_darwin_ReportForge
    GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -C engine -a -trimpath -ldflags="-s -w" -o ../amd64_windows_ReportForge.exe
    upx --best --lzma amd64_linux_ReportForge

    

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