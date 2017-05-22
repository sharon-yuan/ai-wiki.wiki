# skin detection ways 
* Explicitly defined methods (精确定义范围)
* Statistical methods are based on actuarial information extracted from histogram of training skin and non-skin pixels
->example:[统计发的论文](https://wenku.baidu.com/view/bcaf7ded19e8b8f67c1cb935.html)
* Spatial analysis methods which have been recently developed not only concentrate on in-pixel information, but they often exploit neighboring pixels to boost the performance of classification.
* ANN 方法，输入层像素邻域的矩阵，隐藏层1 RGBNT 隐藏层2 全连接节点，输出一个像素的结果
