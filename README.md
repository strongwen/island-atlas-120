# 海岛 GNSS 站位与垂向运动 | Atlas120

浏览器直接访问 [Atlas120](https://strongwen.github.io/island-atlas-120/) 。地图覆盖 120 个海岛研究区、171 个 GNSS 测站及 8 个有 USGS 雷达垂向速率数据的区域。点击站号可定位。

## 单个 GNSS 速率能否代表研究区

171 站均在原 GSHHG 多边形内。各区使用 NGL IGS20 日解估计并经地震校正的垂向速度，向上为正。89 区仅 1 站，31 区用 2–5 站中位数。以各区几何中心为原点建立 WGS84 方位等距投影，计算有效建筑代表点与区内最近站的平面距离。土地距离按岸线多边形长边约 320 格的规则格网采样，未用 DEM 掩膜。建筑统计用全部 1,235,100 个有效轮廓，地图展示点位合并到长边 900 格的显示网格。距离只描述空间覆盖，10 km 是描述性阈值。

- 单站区有 487,603 个有效轮廓，其中 29,196 个在默认情景下暴露。30 个单站区的建筑距站第 90 百分位超过 10 km。单站资料本身不能检验岛内一致性。
- 多站区的站间速率极差中位数为 0.80 mm/年，14 区超过 1 mm/年，6 区超过 2 mm/年，4 区有正负两种符号。6 个多站区最远站间距离不足 1 km。限制站间距离至少 1 km、记录起止跨度交集至少 5 年后，23 区的 59 对站中有 23 对、涉及 9 区的绝对速率差超过 1 mm/年。未对共同历元重拟合，极差不代表统计显著性。
- 保持同一组建筑、地形、海平面与潮位，逐站用单站速率替换原区内中位数，按原基准高程计算 2100 年相对水位修正 −0.076 × v 米，v 单位 mm/年。BDRL 的预测为 624–1,843 个，TXGA 为 1,772–2,405 个，SDYK 为 42,697–42,787 个。站点集中时，即使极差小，也可能共同偏离远端区域。KYW5 两站相距约 24 m 而速率相差 1.98 mm/年，站基、时段和处理因素需要与真实空间梯度区分。
- 建议把区内统一速率作为基线假设。优先复核 SDYK、NJBL、NMTR、KSOC、POR8 等绝对暴露量大的区域，以及 BDRL、TXGA、NCBX 等对选站敏感的区域。独立检验应统一时段与参考框架，比较站旁和暴露建筑附近的相对速率，并识别局地异常点。

## InSAR 结果和限制

从 USGS [美国大西洋沿岸](https://doi.org/10.5066/P9BQQTCI) 和 [卡罗来纳沿岸](https://doi.org/10.5066/P9W91314) 读取 NJ、NY、RI、MA、NC、FL、MD、VA 8 个分包，按发布页核对文件 MD5。仅保留 GSHHG 岸线内记录，删除完全重复行，速率与误差由 cm/年转换至 mm/年。得到 8 区共 159,940 条记录。卫星时段为 ALOS 2007–2011 和 Sentinel-1 2015–2020，原产品约 50–75 m。大西洋岸产品在反演及参考框架对齐中使用 GNSS，详见 [USGS 元数据](https://cmgds.marine.usgs.gov/catalog/pcmsc/DataReleases/CMGDS_DR_tool/DR_P9BQQTCI/VerticalLandMotion_Rate_metadata.html)。覆盖时段及参考框架与本项目不同，不能视为独立的同期验证。

地图采用 500 m 网格内的雷达垂向速率中位数，符号位置为格内点坐标中位数。USGS.csv 的 p10/p50/p90 为原点分位数，cell10/50/90 为有观测网格等权分位数。near.csv 在站旁 500 m 内取原始雷达点中位数。built_radar.csv 将建筑匹配到 500 m 内最近的有观测网格代表点，按已匹配建筑统计，缺数据不外推。NJBL 单站靠近一端，GNSS 为 −2.34 mm/年，站旁为 −1.91，建筑附近中位数为 −2.16。MDAI 单站 −1.98，站旁为 −3.52，建筑附近中位数 −3.88。二者的差值还包含误差和时段差异。KSOC 仅 41.3% 的建筑匹配成功，NPRI 只有 7 个有效网格。这些区不可直接以网格统计代替岛面真值。

InSAR清单.csv 覆盖 120 区。除 8 区实际提取结果外，另列有论文的地区、区域服务线索、分包内未命中及待核查。尚未确认的区域可能存在公开结果。区域服务包括 [EGMS](https://land.copernicus.eu/en/products/european-ground-motion-service)、[日本 GSI](https://sarprod.gsi.go.jp/guide)、[InSAR Norway](https://insar.ngu.no/api-docs/) 和 [荷兰地面运动图](https://www.skygeo.com/bodemdalingskaart)。

## 文件索引

regions.csv 为逐区结果，stations.csv 与 stations.geojson 为逐站位置和速率，pairs.csv 为 81 对测站。range_v 为区内最大减最小速率，range_cm_2100 为 76 年线性外推对应水位差。单站区极差列的 0 仅是计算结果，不能认为不存在岛内差异。b_p90_km 为有效建筑最近站距离第 90 百分位，exposed_p90_km 只统计暴露建筑。full_b 为主情景建筑暴露数，single_min_b / single_max_b 为逐站试验极值。本仓库发布交互地图与派生统计表，不包含原始 DEM、原始建筑轮廓及卫星数据分包。


## 数据来源

[GSHHG 2.3.7](https://www.soest.hawaii.edu/pwessel/gshhg/) · [NGL](https://geodesy.unr.edu/) · [IPCC AR6](https://doi.org/10.5281/zenodo.6382554) · [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints) · [荷兰 BAG](https://www.pdok.nl/)。地形来源包括 USGS 3DEP、GSI、IGN、AHN、Kartverket 和 LINZ。数据遵循各自来源的使用条款。
