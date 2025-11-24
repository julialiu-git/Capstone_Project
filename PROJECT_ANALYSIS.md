# Capstone Project - 项目技术分析报告

## 📊 项目概览

这是一个基于 **IBM Data Analyst 认证课程** 的顶点项目，主要分析 Stack Overflow 开发者调查数据，涵盖数据探索、清洗、分析和可视化的完整数据分析流程。

---

## 🛠️ 技术栈分析

### 核心技术
- **编程语言**: Python 3.x
- **开发环境**: Jupyter Notebook

### 主要库和框架

#### 数据处理
- **pandas** - 数据处理和分析的核心库
- **numpy** - 数值计算和数组操作

#### 数据可视化
- **matplotlib** - 基础绘图库
- **seaborn** - 高级统计可视化

#### 数据采集
- **requests** - HTTP 请求
- **BeautifulSoup (bs4)** - HTML 解析和网络爬虫

#### 数据库
- **sqlite3** - 轻量级关系数据库

#### 其他工具
- **openpyxl** - Excel 文件处理
- **json** - JSON 数据处理
- **html5lib** - HTML 解析器

---

## 📏 项目规模统计

### 文件统计
| 文件名 | 大小 | 行数 | 说明 |
|--------|------|------|------|
| M1ExploreDataSet-lab.ipynb | 24KB | 718 | 数据集探索 |
| M2DataWrangling-lab.ipynb | 24KB | 1,040 | 数据清洗 |
| M3ExploratoryDataAnalysis-lab.ipynb | 142KB | 1,066 | 探索性数据分析 |
| M4DataVisualization-lab.ipynb | 831KB | 1,720 | 数据可视化 |
| Web-Scraping-Lab.ipynb | 8.5KB | 297 | 网络爬虫 |
| **总计** | **~1MB** | **4,841** | - |

### 代码量
- **实际代码行数**: ~315 行 (排除注释和空行)
- **代码单元格数**: 3,425 个
- **Markdown 文档**: 大量教学说明和文档

### 数据规模
- **调查样本**: 11,552 条记录 (去重后 11,398 条)
- **特征维度**: 85 列
- **覆盖国家**: 135 个国家
- **数据源**: Stack Overflow Developer Survey 2019

---

## 🎯 项目功能模块

### 1️⃣ M1 - 数据探索
- 加载 CSV 数据集
- 查看数据结构和基本信息
- 识别数据类型
- 计算基础统计指标（均值、中位数等）

### 2️⃣ M2 - 数据清洗
- **去重处理**: 发现并删除 154 条重复记录
- **缺失值处理**:
  - 识别 30,967 个缺失值
  - 使用众数填充（如 WorkLoc 列）
- **数据标准化**:
  - 创建 NormalizedAnnualCompensation 列
  - 统一不同支付频率的薪资数据

### 3️⃣ M3 - 探索性数据分析
- **分布分析**: 薪资和年龄的分布曲线
- **离群值检测**:
  - 使用箱线图识别异常值
  - IQR 方法检测到 879 个薪资离群值
- **相关性分析**: 年龄与其他数值变量的相关系数

### 4️⃣ M4 - 数据可视化
- 使用 SQLite 数据库进行数据查询
- 创建多种类型的图表（直方图、散点图、箱线图等）
- 高级可视化分析

### 5️⃣ Web Scraping
- 爬取编程语言薪资数据
- 提取语言名称和平均年薪
- 保存数据到 CSV 文件

---

## ✅ 项目优势

1. **结构清晰**: 模块化设计，每个 notebook 专注一个主题
2. **完整流程**: 涵盖数据分析的完整生命周期
3. **文档详实**: 包含大量 Markdown 说明和注释
4. **实战导向**: 使用真实的 Stack Overflow 调查数据
5. **技术全面**: 涵盖爬虫、数据库、可视化等多个领域

---

## 🚀 可改进之处

### 1. 代码组织和结构

**问题**:
- 所有代码都在 Jupyter Notebook 中，没有模块化的 Python 脚本
- 缺少配置文件和环境管理
- 没有 requirements.txt 或 environment.yml

**建议**:
```
Capstone_Project/
├── data/               # 数据目录
│   ├── raw/           # 原始数据
│   └── processed/     # 处理后的数据
├── notebooks/         # Jupyter notebooks
├── src/               # 源代码模块
│   ├── data_loader.py
│   ├── data_cleaner.py
│   ├── visualizer.py
│   └── utils.py
├── tests/             # 单元测试
├── requirements.txt   # 依赖管理
├── config.py          # 配置文件
└── README.md
```

### 2. 依赖管理

**建议创建 requirements.txt**:
```txt
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
beautifulsoup4>=4.10.0
requests>=2.26.0
openpyxl>=3.0.0
html5lib>=1.1
jupyter>=1.0.0
```

### 3. 代码质量

**当前问题**:
- 存在注释掉的代码（如 `#print(df.columns)`）
- 变量命名不够规范（如 `df_ConComp`）
- 缺少函数封装，代码复用性差
- 没有错误处理机制

**改进建议**:
```python
# 封装数据加载函数
def load_survey_data(url: str) -> pd.DataFrame:
    """
    Load survey data from URL

    Args:
        url: Data source URL

    Returns:
        DataFrame with survey data

    Raises:
        ConnectionError: If unable to fetch data
    """
    try:
        df = pd.read_csv(url)
        return df
    except Exception as e:
        raise ConnectionError(f"Failed to load data: {e}")

# 封装数据清洗函数
def remove_duplicates(df: pd.DataFrame) -> pd.DataFrame:
    """Remove duplicate rows from dataframe"""
    initial_rows = len(df)
    df_clean = df.drop_duplicates()
    removed = initial_rows - len(df_clean)
    print(f"Removed {removed} duplicate rows")
    return df_clean

# 封装缺失值处理
def impute_missing_values(df: pd.DataFrame,
                         column: str,
                         method: str = 'mode') -> pd.DataFrame:
    """Impute missing values in specified column"""
    if method == 'mode':
        fill_value = df[column].mode()[0]
    elif method == 'mean':
        fill_value = df[column].mean()
    elif method == 'median':
        fill_value = df[column].median()

    df[column].fillna(fill_value, inplace=True)
    return df
```

### 4. 文档改进

**当前状态**:
- README.md 只有一行标题
- 缺少项目说明、安装指南、使用方法

**建议增强 README.md**:
```markdown
# Capstone Project - Stack Overflow Developer Survey Analysis

## 项目简介
对 2019 年 Stack Overflow 开发者调查数据进行全面分析，包括数据清洗、探索性分析和可视化。

## 技术栈
- Python 3.7+
- pandas, numpy
- matplotlib, seaborn
- BeautifulSoup, requests

## 安装指南
\`\`\`bash
# 克隆项目
git clone <repository-url>

# 安装依赖
pip install -r requirements.txt

# 启动 Jupyter
jupyter notebook
\`\`\`

## 数据集说明
- **来源**: Stack Overflow Developer Survey 2019
- **样本量**: 11,398 条记录
- **特征数**: 85 个特征
- **地理覆盖**: 135 个国家

## 使用方法
1. M1: 数据探索
2. M2: 数据清洗
3. M3: EDA 分析
4. M4: 数据可视化

## 主要发现
- 开发者平均年龄: 30.8 岁
- 薪资中位数: $57,745 USD
- 主要编程语言: JavaScript, Python, Java

## 许可证
MIT License
```

### 5. 版本控制

**当前问题**:
- Git 提交信息不规范（如 "Add files via upload"）
- 缺少 .gitignore 文件
- 没有分支管理策略

**建议**:
```gitignore
# .gitignore
*.pyc
__pycache__/
.ipynb_checkpoints/
*.csv
*.sqlite
*.db
.DS_Store
.env
venv/
```

**提交信息规范**:
```
feat: Add exploratory data analysis notebook
fix: Correct missing value imputation logic
docs: Update README with installation guide
refactor: Extract data cleaning functions
```

### 6. 数据管理

**问题**:
- 数据通过 URL 直接加载，缺少本地缓存
- 没有数据版本管理
- 缺少数据字典和说明文档

**建议**:
- 创建 `data/` 目录保存数据
- 添加数据字典文档说明每个字段含义
- 使用 DVC (Data Version Control) 管理大型数据集

### 7. 测试和验证

**当前状态**: 无测试代码

**建议添加**:
```python
# tests/test_data_cleaning.py
import pytest
import pandas as pd
from src.data_cleaner import remove_duplicates, impute_missing_values

def test_remove_duplicates():
    df = pd.DataFrame({
        'A': [1, 1, 2],
        'B': [1, 1, 2]
    })
    result = remove_duplicates(df)
    assert len(result) == 2

def test_impute_missing_values():
    df = pd.DataFrame({
        'A': [1, 2, None, 4]
    })
    result = impute_missing_values(df, 'A', method='mean')
    assert result['A'].isnull().sum() == 0
```

### 8. 性能优化

**建议**:
- 使用 `pd.read_csv()` 的 `usecols` 参数只加载需要的列
- 对大数据集使用 `chunksize` 分块处理
- 使用 `category` 数据类型减少内存占用
- 添加进度条 (tqdm) 提升用户体验

```python
# 优化内存使用
def optimize_dataframe(df):
    for col in df.columns:
        if df[col].dtype == 'object':
            if df[col].nunique() / len(df) < 0.5:
                df[col] = df[col].astype('category')
    return df
```

### 9. 可视化改进

**建议**:
- 统一可视化风格（使用 seaborn 主题）
- 添加交互式可视化（Plotly, Bokeh）
- 创建仪表板（Dash, Streamlit）
- 保存高质量图片（SVG 格式）

```python
# 设置统一的可视化风格
import seaborn as sns
import matplotlib.pyplot as plt

sns.set_style("whitegrid")
sns.set_palette("husl")
plt.rcParams['figure.figsize'] = (12, 6)
plt.rcParams['font.size'] = 12
```

### 10. 部署和分享

**建议**:
- 创建 Streamlit 应用展示分析结果
- 使用 nbviewer 或 GitHub Pages 发布 notebooks
- 容器化（Docker）便于环境复现
- 生成 HTML 报告（使用 nbconvert）

```dockerfile
# Dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8888
CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--allow-root"]
```

---

## 📈 项目评级

| 维度 | 评分 | 说明 |
|------|------|------|
| **功能完整性** | ⭐⭐⭐⭐⭐ | 涵盖完整数据分析流程 |
| **代码质量** | ⭐⭐⭐ | 功能实现良好，但缺少模块化 |
| **文档质量** | ⭐⭐⭐ | Notebook 内文档详细，但项目文档不足 |
| **可维护性** | ⭐⭐ | 缺少模块化和测试 |
| **可扩展性** | ⭐⭐ | 代码耦合度高，难以扩展 |
| **专业性** | ⭐⭐⭐⭐ | 适合学习项目，但需改进才能用于生产 |

**总体评价**: ⭐⭐⭐ (3.5/5)

这是一个**优秀的学习项目**，展示了扎实的数据分析技能。通过上述改进，可以将其提升为**生产级别**的数据分析项目。

---

## 🎓 学习价值

该项目非常适合：
- 数据分析初学者学习完整流程
- 准备数据分析面试的候选人
- IBM Data Analyst 认证学员
- 了解真实调查数据的分析方法

---

## 📝 总结

**项目亮点**:
✅ 完整的数据分析工作流
✅ 使用真实大规模数据集
✅ 涵盖多种分析技术
✅ 良好的教学文档

**待改进点**:
❌ 缺少模块化代码结构
❌ 没有依赖管理和测试
❌ 项目文档不完善
❌ 代码复用性差

**建议下一步**:
1. 重构代码为模块化结构
2. 添加 requirements.txt 和完善的 README
3. 编写单元测试
4. 创建可视化仪表板
5. 发布为开源项目

---

*分析日期: 2025-11-24*
*分析工具: Claude Code*
