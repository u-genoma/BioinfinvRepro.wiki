## Importación de datos en archivos de texto en R
### Tab delimited saved in MacOSX
`objectname <- read.delim("filename.txt" , fileEncoding="macintosh")`

### Tab delimited saved in Windows
`objectname <- read.delim("filename.txt" , fileEncoding="UCS-2LE")`

### Tab delimited saved in Windows using SPSS
`objectname <- read.delim("filename.txt" , fileEncoding="cp1252")`

### Tab delimited saved in Windows using UTF-7 (posiblemente OpenOffice)
`objectname <- read.delim("filename.txt" , fileEncoding="UTF-7")`

### Comma delimited saved in RedCap
`objectname <- read.csv("filename.txt" ,  fileEncoding = "UTF-8-BOM")`

## Ejercicio 10
Mis notas de la sesión 1.3 van aquí.