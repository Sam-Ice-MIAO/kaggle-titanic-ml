# Kaggle Titanic Survival Prediction
本项目基于 Kaggle Titanic 数据集，完成了从数据分析、特征工程到模型优化的完整机器学习流程。
最终：
- Public LB Score：0.78468
- 5-Fold CV：0.816
- Top 30% 左右

项目重点：
- 特征工程实验
- 模型迭代分析
- 泛化能力验证
## Project Structure
├── titanic_final_pipeline.ipynb    
├── titanic_eda_for-blog.ipynb               
└── README.md                      
## EDA
主要分析：
- 性别与存活率关系
- 客舱等级与存活率关系
- 年龄分布
- 特征相关性热力图
## Feature Engineering
尝试的特征：
- FamilySize
- FamilyGroup
- Title Extraction
- Title Grouping

实验过程中发现：
- 冗余特征会降低模型性能
- Title 与 Sex 存在信息重叠
- 非线性关系需要分箱处理
## Model
使用 RandomForestClassifier：
- n_estimators=200
- max_depth=5
- random_state=42

原因：
- 能处理非线性关系
- 对异常值鲁棒
- 适合 Titanic 小规模数据
## Result
| Version | Score |
|---|---|
| Baseline | 0.75837 |
| FamilyGroup | 0.76794 |
| Title Optimization | 0.76287 |
| Tuned RandomForest | 0.78468 |
