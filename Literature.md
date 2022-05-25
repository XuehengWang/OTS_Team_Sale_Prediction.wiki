### #1
* Kaggle’s Competition: Grupo Bimbo Inventory Demand (1st place solution)
<br>https://www.kaggle.com/c/grupo-bimbo-inventory-demand/discussion/23863

> Similarity: do not have historical data of sales

**Models: Multilevel models**

<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170246648-dc5c8ae3-fcf7-4425-83b1-ebbd8082f401.png">


> <br>Level1: most of 1st level models was XGBoost classifier
> <br>Level2: used ExtraTrees classifier and linear model from Python scikit-learn, the results from the first level classifiers were treated as the features for the classifiers on the second level
> <br>Level3: weighted average of level2 models.

**Key step: Create a set of product features that characterizes each product** 
> Using product description (text parsing) , names, weight, package feature, promo, store (need to characterize stores)…
> <br>Target var: logarithm of total amount of sales for a definite product in a definite store

**Feature selection:** 
> Random Forest classifier for feature importance
<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170248126-b81404f4-8d53-40f4-94e1-461b166369b4.png">

**Important ideas:** 
<br>`know previous weeks’ sales -> If previous week too many products were supplied and they were not sold, next week this product amount, supplied to the same store, will be decreased. `

> So, include lagged values of target variable “Demanda_uni_equil” as a feature to predict next sales.

* **Takeaway:**

1. Create product features (text parsing of product name variable, lagged value, store info…), merge back to original data frame via key (product_ID)
2. Select top features (subset of feature) using function xgb.importance() of ‘xgboost’ R package
3. Prepare validation set
4. Multi-level models, reduce correlation of results of level1 models to take into level2 models (drop features?)


> Codes:
<br>https://www.kaggle.com/lyytinen/grupo-bimbo-inventory-demand/basic-preprocessing-for-products
<br>https://www.kaggle.com/ybabakhin/grupo-bimbo-inventory-demand/products-clustering
<br>https://www.kaggle.com/mlandry/grupo-bimbo-inventory-demand/h2o-gbm/run/263502


***

### #2
* How to Predict Demand for Your New Product
<br>https://insight.kellogg.northwestern.edu/article/how-to-predict-demand-for-your-new-product-2

product life-cycle (PLC) curves: the shape of the curve when the product’s demand over time is made into a graph

<img width="250" alt="image" src="https://user-images.githubusercontent.com/71973702/170249327-20a4b1c6-4ab0-4693-86fa-7e943e07605a.png">
<img width="250" alt="image" src="https://user-images.githubusercontent.com/71973702/170249337-0a842971-3e56-48e4-b5f4-78acaaf9d6b4.png">
<img width="250" alt="image" src="https://user-images.githubusercontent.com/71973702/170249344-05d875c6-c845-4a49-84ad-2ce3239ec35a.png">

> Different kinds of life-cycle curves
> <br>`triangular life-cycle curve should be a good fit for any product without a significant maturity phase, such as clothes or accessories pegged to the latest fashions, as well as electronics.` 

* **Ideas:** 
1. Also classify the historical products according to their PLC curves
2. Use the PLC curves of the similar historical products to determine the sale curve of the new products, which might be helpful for the prediction of the amount of sale



***

### #3

* 快消品产品特征对销量的影响研究——基于牙膏行业的分析
<br>https://zhuanlan.zhihu.com/p/396495644

> “SOR”模型

<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170244387-8fd44ba4-7adc-4cfb-ad9e-2b5d53037d4d.png">

> 产品特征（功能)：Ax (categorical variable)
> <br>产品独特度（品牌，外观)：Bx
> <br>产品价格: Cx
> <br>购买意愿：Dx
> <br>后续购买行为：Ex

    问卷调查法做描述性统计分析

* **Takeaway:**

结构模型:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170245590-22844338-fdd0-4ec8-bfd9-72b3591355c4.png">


***

### #4

* How to Effectively Forecast Demand for New Products and Optimize for Launch (一篇广告…)
<br>https://retalon.com/blog/forecasting-new-products

**Difficulties of prediction:**

1. Geography
2. Demographics
3. Personalized assortment
4. Space constraints
5. cannibalization effect 


***

### #5

* Stock Market Prediction Using Ensemble of Graph theory, Machine Learning and Deep Learning Models
<br>https://scholarworks.sjsu.edu/cgi/viewcontent.cgi?article=1692&amp;context=etd_projects

* **Takeaway:**

`Correlation-based relationship`
1) Pearson correlation coefficient 
2) Spearman correlation coefficient 
3) Kendall correlation coefficient

<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170250771-f61996e6-0cb5-4420-adf9-e89181eec32e.png">

> Graph representation
> <br>Might be helpful for clustering existed products and classify the new product


***


### #6

* 基于环境因素的医药销售预测研究
<br>https://cdmd.cnki.com.cn/Article/CDMD-10741-1019104234.htm

**特征选择(Feature selection):**

1. 过滤式算法 (Filter): 用特征与目标值相关系数选出最优特征子集
<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170251490-57b707ef-8ca1-44b9-b46a-b0d0439ee1a6.png">

2. 封装式算法（Wrapper）-> 重复:feature importance，drop feature
<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170251657-ad9348bb-06c1-4fd1-939d-f2394712dffc.png">

3. 嵌入式算法（Embedded）：计算feature importance和设定阈值
<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170251738-e5bbba11-f117-48f2-9c93-9c6d7da81a43.png">



**用validation set进行参数选择:**

<img width="250" alt="image" src="https://user-images.githubusercontent.com/71973702/170251861-45823165-f1b5-46ae-b73c-ab98724fd303.png">
<img width="250" alt="image" src="https://user-images.githubusercontent.com/71973702/170251869-2770607f-3013-4998-bc68-a2fcaa0c3539.png">
<img width="250" alt="image" src="https://user-images.githubusercontent.com/71973702/170251875-4ae9c94d-8150-4d2e-89d3-022f07a76af2.png">


<img width="600" alt="image" src="https://user-images.githubusercontent.com/71973702/170251940-7cbf71be-6424-451d-98a2-a0f45486914f.png">


**相关模型**
> <br>Xgboost, random forest

