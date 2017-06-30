```{r}

#install.packages("XML")
#library(XML)

```

Com o RMarkdown se tem uma nova forma de escrever. A escrita pode ser dividida em duas partes: 
um parágrafo com este de apenas texto e, num retângulo, programas 
(no caso na linguagem R, mas poderia ser em Python, Rcpp, SQL ou Stan) para ser lido e respondido pelo computador. 
Assim, o texto será sempre atualizado, quando for aberto. Além do RMarkdown, outros programas fazem essa 
interação texto-processamento como o Jupyter Notebook, do Anaconda, que utiliza a linguagem Python, 
e Beaker Notebook, onde é pode-se escolher 17 linguagens.

1a - Incluir chatbot
```{r}
<center>
<iframe width="450" height="330"  src="https://console.api.ai/api-client/demo/embedded/CursoDSAChatbot" ></iframe>
</center>
```

1b - Hoje é

```{r}
library(xml2)
format(Sys.Date(),"%A, %d de %B de %Y")
```

2a - Uma tabela

```{r}
library(knitr)
trial <- matrix(c(150,200,500,100,350,1700,1000,2000), ncol=4)
colnames(trial) <- c("Setor 1","Setor 2","Excedente", "Produção total")
rownames(trial) <- c("Setor 1","Setor 2")
trial.table <- as.table(trial)
kable(trial.table)
```

2b - Tabela com Excel

```{r}
library(readxl)
df <- read_excel("<name and extension of your file>") 
```
2c - Tabela em Excel
```{r}
library(readxl)
data.raw <- read_excel("example.xlsx", skip = 1)
library(knitr) 
kable(data.raw)
```

3a - Informações vindas de um site (Netcraft, mês, número de sites e provedores)


```{r}
library(rvest)
site <- read_html("https://news.netcraft.com")
nsites <- html_nodes(site,"div b")
totalsites <-as.list(nsites)
totalsites = gsub("<b>","",totalsites)
totalsites = gsub("</b>","",totalsites)
totalsites = gsub("<b>","",totalsites)
totalsites = gsub("</b","",totalsites)
totalsites = gsub(",",".",totalsites)
totalsites[c(2,3,4)]
```

3b - Texto vindo de um site

```{r}
#http://alfredo-braga.pro.br/discussoes/rigor.html
library(RCurl)
library(XML)
html <- getURL("http://www.cambui.wiki.br/index.php/Helena_tem_cada_ideia!", followlocation = TRUE)
doc = htmlParse(html, asText=TRUE)
plain.text <- xpathSApply(doc, "//p", xmlValue)
cat(paste(plain.text, collapse = "\n"))
```

4 - Um mapa a partir de coordenadas

```{r}
library(leaflet)
m <- leaflet()
m <- addTiles(m)
m <- addMarkers(m, lng=-46.057, lat=-22.611, popup="Cambuí")
m
```

5 - Colocando uma imagem no texto

```{r}
library(png)
library(grid)
img <- readPNG("cambuipng.png")
grid.raster(img)
```

Fim.