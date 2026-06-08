# GIS & Interactive Maps with Leafmap

Interactive geospatial data visualization using **Leafmap** and **Folium**. Demonstrates 7 GIS techniques with real-world data focused on Turkey — city populations, earthquake zones, and regional analysis.

---

## English

### Features

| Section | Technique | Description |
|---------|-----------|-------------|
| 1 | **Basemap Comparison** | OpenStreetMap vs Satellite/Hybrid tiles |
| 2 | **City Markers** | 15 Turkish cities with popup info (population, region) |
| 3 | **Earthquake Heatmap** | Density heatmap of seismic activity in Turkey |
| 4 | **Population Bubble Map** | Circle size + color gradient by city population |
| 5 | **Split Map** | Side-by-side map layer comparison |
| 6 | **Marker Clusters** | Clustered markers with measure tool |
| 7 | **Regional Analysis** | 7 regions of Turkey — population & city count charts |

### Data Used

| Dataset | Source | Type |
|---------|--------|------|
| Turkey city populations | TÜİK (approx. 2023) | Hardcoded |
| Earthquake locations | AFAD / USGS historical fault zones | Representative coordinates |
| Basemaps | OpenStreetMap, ESRI Satellite | Tile services |

### Tech Stack

Python · Leafmap · Folium · Pandas · NumPy · Matplotlib · GeoPandas

### How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/gis-leafmap
cd gis-leafmap

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook GIS_Leafmap.ipynb
```

> **Note:** Interactive maps render in Jupyter Notebook / JupyterLab. Google Colab has limited folium support.

### Project Structure

```
├── GIS_Leafmap.ipynb    # Main notebook (7 GIS techniques)
├── requirements.txt
└── README.md
```

---

## Türkçe

### Özellikler

| Bölüm | Teknik | Açıklama |
|-------|--------|----------|
| 1 | **Altlık Harita Karşılaştırması** | OpenStreetMap ve Uydu/Hibrit karşılaştırması |
| 2 | **Şehir İşaretçileri** | 15 Türk şehri — nüfus ve bölge bilgisiyle |
| 3 | **Deprem Isı Haritası** | Türkiye'deki sismik aktivite yoğunluk haritası |
| 4 | **Nüfus Kabarcık Haritası** | Şehir nüfusuna göre daire boyutu + renk gradyanı |
| 5 | **Bölünmüş Harita** | İki katman yan yana karşılaştırma |
| 6 | **Kümeleme Haritası** | Kümelenmiş işaretçiler ve ölçüm aracı |
| 7 | **Bölgesel Analiz** | 7 Türkiye bölgesi — nüfus ve şehir sayısı grafikleri |

### Nasıl Çalıştırılır

```bash
# 1. Repoyu klonlayın
git clone https://github.com/YOUR_USERNAME/gis-leafmap
cd gis-leafmap

# 2. Bağımlılıkları yükleyin
pip install -r requirements.txt

# 3. Notebook'u açın
jupyter notebook GIS_Leafmap.ipynb
```
