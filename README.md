# 用Rasterio读取并显示Sentinel-2影像的红、绿、蓝、近红外波段

## 1、导入函数库
<img width="306" height="60" alt="image" src="https://github.com/user-attachments/assets/36355ad2-52fe-46c1-9e8a-1e00ec35af80" />


## 2、读取红、绿、蓝、近红外波段
<img width="1562" height="231" alt="image" src="https://github.com/user-attachments/assets/20d9a4fa-0eae-493e-af7f-c7c70ce54ba2" />

## 3、显示单个波段
<img width="809" height="423" alt="image" src="https://github.com/user-attachments/assets/dd05fe63-f14b-47df-9864-7c562959c158" />
<br>
需要注意，因为Sentinel-2的像素值是用16位二进制存储的，所以可视化波段时需要拉伸对比度（我一开始没有拉伸显示一片黑），设置vmin、vmax参数即可。结果如图所示，<img width="1590" height="969" alt="image" src="https://github.com/user-attachments/assets/daf1db63-f778-4388-af61-08d52b1a627a" />
<br>
## 4、输出真彩色影像
<br>
<img width="411" height="213" alt="image" src="https://github.com/user-attachments/assets/af10ae49-c5ab-49c0-82a8-8e26d813b233" />
<br>
其中normalize函数的作用时归一化拉伸，同样因为是16位数据，结果如图所示，<img width="1001" height="970" alt="image" src="https://github.com/user-attachments/assets/91d729fa-8a34-4356-9e87-f17125a4760c" /><br>

## 5、归一化植被指数NDVI计算和可视化
<br>
<img width="515" height="165" alt="image" src="https://github.com/user-attachments/assets/559c8b62-e6cb-4c6c-aaee-ee2fa3765863" /><br>
这里面需要注意两点，首先是要避免分母为0，其次就是Sentinel-2 L2A产品（已经过大气校正）的 DN 值需要除以10000才能得到地表反射率（0~1），这是计算真实NDVI的前提，结果如图所示，<img width="997" height="978" alt="image" src="https://github.com/user-attachments/assets/f2eace86-6739-4670-a1e6-89c1798e7af3" /><br>


                         
