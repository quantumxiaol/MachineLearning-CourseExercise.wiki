Welcome to the MachineLearning-CourseExercise wiki!


kaggle房价预测项目：
数据集中的关于房子的79个特征数据去预测房价 (SalePrice)，但是这些特征数据既有离散型的也有连续型的，有数值型的也有字符型的，而且存在大量的缺失值，以及一定数量的异常值。
具体的数据解读可以查看data_description.txt。
训练集数据总共有1460条房屋记录，总共有81列数据，其中第一列是ID值，最后一列为目标值——房屋价格。
数据存在很多的缺失值，需要预处理。

查看各特征的缺失值数量：

aa = full.isnull().sum()
aa[aa>0].sort_values(ascending=False)

PoolQC          2908
MiscFeature     2812
Alley           2719
Fence           2346
SalePrice       1459
FireplaceQu     1420
LotFrontage      486
GarageQual       159
GarageCond       159
GarageFinish     159
GarageYrBlt      159
GarageType       157
BsmtExposure      82
BsmtCond          82
BsmtQual          81
BsmtFinType2      80
BsmtFinType1      79
MasVnrType        24
MasVnrArea        23
MSZoning           4
BsmtFullBath       2
BsmtHalfBath       2
Utilities          2
Functional         2
Electrical         1
BsmtUnfSF          1
Exterior1st        1
Exterior2nd        1
TotalBsmtSF        1
GarageCars         1
BsmtFinSF2         1
BsmtFinSF1         1
KitchenQual        1
SaleType           1
GarageArea         1


