# 介绍
## 支持3d模型 支持数据动态变换 支持时间轴 
# 配置
## android studio 配置ndk
### 在 Project Structure 中配置好 SDK、JDK、NDK 路径
#### NDK 版本 r10d 及以上版本

# import
## 导入 libnchart3d.so 库 及 Nchart3D.jar 包

# 视图
## 类似于自定义view 实现nchart 中需要实现的接口 如 NChartSeriesDataSource NChartValueAxisDataSource
### 在其构造器中配置初始化属性 如颜色 创建 NChartBrush 数组 ,该数组可以是多维数组,区分在于需求是否需要多阶数据
### 其中NChartBrush数组需要设置到各类型的Series中,类型根据图表类型创建
#### Series就是图表中的点,因此图表的类型设置都是通过Series调用所暴露出的方法实现

```java
     NChartColumnSeries series = new NChartColumnSeries();
            series.setDataSource(this);
            series.tag = i;
            series.setBrush(brushes[i]);
            mNChartView.getChart().addSeries(series);
```
## 设置模型需要基于多面三角形,3ds ply 部分格式可以运行
### 模型通过 inputstream 读取放置与android studio 中 的 asset中的上述格式文件读取
```java
  try {
            InputStream is = activity.getAssets().open("moxing.3ds");
            byte[] fileBytes = new byte[is.available()];
            is.read(fileBytes);

            is.close();
            model = new NChartModel(fileBytes);
        } catch (Exception e) {
            Log.d("Exception", e.getMessage());
        }
```


```

# 优化
## 建议在activity/fragment 中 onResume方法中执行初始化
## 及时调用Series 的 remove 方法
## 界面销毁时注意释放内存
## 初始化卡顿,可以考虑新起线程处理 设置等待框 或 设置过渡动画处理 
  mCtr.updateData();
  mNChartView.getChart().playTransition(1.20f, false);
### 如遇卡顿,oom 等情况请考虑以上