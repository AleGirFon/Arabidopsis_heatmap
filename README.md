# Arabidopsis Heatmap Web Application

This repository contains a Shiny web application (R) for visualizing **Arabidopsis thaliana** gene expression data.  
The tool allows users to input gene IDs and explore their expression patterns across tissues to generate expression heatmaps, with some extra visualization tools like network structure plot, and genomic locations.

---

## Features

The app provides several interactive modules:

- **Gene list**  
  - Paste or upload a list of Arabidopsis gene IDs (ATG identifiers).  
  - Query expression datasets (Microarray or RNA-seq) stored in a MySQL database.  
  - Display expression values in a table.

- **Expression profile**  
  - Visualize tissue-specific gene expression with interactive heatmaps.  
  - Options to show/hide dendrograms, adjust label sizes, margins, and choose color palettes.

- **Network structure**  
  - Explore gene–gene interaction networks.  

- **Genomic Location**  
  - Visualize gene positions on chromosomes using circular (circos) plots.

---

## Requirements

The following R packages are used (the app auto-installs any missing ones):

- `shiny`  
- `ggfortify`  
- `gplots`  
- `DBI`, `RMySQL`  
- `RCurl`  
- `d3Network`, `networkD3`  
- `ggplot2`  
- `OmicCircos`

---

## Data Dependencies

The app requires the following files and database:

- `Athal_Expression.sql` → MySQL database dump containing expression data.  
- `MisLinks` / `MisNodes` → network edge and node files.  
- `network.txt` → supplementary network data.  
- `www/` → static resources (CSS/JS, e.g. `darkly.css` theme).  

IMPORTANT: The app connects to a **local MySQL instance**. Make sure to import the database and update connection credentials in `app.R` if needed:

```r
conn1 <- dbConnect(
  drv = RMySQL::MySQL(),
  dbname = "Athal_Expression",
  host = "localhost",
  username = "USER",
  password = "PASSWORD"
)
