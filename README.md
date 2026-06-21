# IMDB Top 1000 电影票房影响因素分析

## 📖 项目简介
本项目对 Kaggle IMDB Top 1000 电影数据集进行深度探索性分析（EDA）与多元回归建模，系统性地探究影响电影票房（Gross）的关键因素。

## 🔧 工具与库
- Python 3
- Pandas（数据处理）
- Matplotlib & Seaborn（可视化）
- SciPy & Statsmodels（统计检验与回归建模）

## 📊 分析亮点
1. **电影分级（Certificate）与票房**：Kruskal-Wallis 检验显示不同分级（All Age、PG、Restricted）票房存在显著差异（p=0.0022）。
2. **时长与票房**：Spearman 相关分析显示存在显著但微弱的正相关（r=0.18, p<0.001），长片更易获高票房。
3. **年代趋势**：折线图显示，2000年后高票房电影的“头部效应”急剧增强，均值与中位数的差距显著拉大。
4. **类型偏好**：通过 Mann-Whitney U 检验筛选出对票房有显著影响的类型，并利用回归森林图发现 **Adventure、Biography、Sci-Fi** 类型对票房有显著正向影响，而 **Crime、Drama** 类型则显著抑制票房。

## 📈 回归模型结论
- 模型 R² ≈ 0.30，整体显著（F检验 p < 0.001）。
- **Runtime** 每增加 1 分钟，票房约增加 0.9%（对数尺度）。
- 控制其他变量后，**年份（Released_Year）** 的直接影响不再显著，其效应主要通过类型和时长传递。

## 📂 文件说明
- `IMDB.ipynb`：包含完整的代码、可视化图表及分析结论。
- `regression_summary.txt`：多元回归模型的详细结果输出（可选）。

## 📚 数据来源
[IMDB Top 1000 Dataset - Kaggle](https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows)

## 👤 作者
yuncat