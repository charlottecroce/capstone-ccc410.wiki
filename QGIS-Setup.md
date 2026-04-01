QGIS is a free and open source geographic information system software. It is capable of advanced GIS functionality, but for this project we found it a viable software to simply plot points of our surveys. It is installed on Charlotte’s Debian 12 laptop

## Installation Steps

1. Install dependencies

```
sudo apt install gnupg software-properties-common
```

2. Install GPG signing key

```
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```

3. Add the QCIS repo

```
sudo nano /etc/apt/sources.list.d/qgis.sources

Types: deb deb-src
URIs: https://qgis.org/debian
Suites: your-distributions-codename
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```

4. Install QCIS

```
sudo apt update
sudo apt install qgis qgis-plugin-grass
```


## Importing OSM Map Background

Install QuickMapServices plugin  
Web \> quickmapservices \> OSM

## Adding layer for plotting survey data points

Create new shapefile layers—point geometry

1. css\_surveys.shp  
   1. Location  
   2. Date  
   3. Notes

## References
[https://qgis.org/resources/installation-guide/\#debian--ubuntu](https://qgis.org/resources/installation-guide/#debian--ubuntu)

