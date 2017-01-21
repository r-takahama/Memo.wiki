## 概要
StdFlock で特徴が10個ずつ手に入った場合の精度変化をシミュレートする実験の結果のメモ

## 実験結果
```bash
/Users/takahama/Development/ynews/src% time python Experiment_AdaFlock_Pics.py
20161005_StdFlock_pics_Labels.csv
n_iter = 100, n_features = 10
DecisionTreeClassifier Train Score: 0.859 (+/- 0.035)
DecisionTreeClassifier Test Score: 0.690 (+/- 0.042)
AdaBoostClassifier Train Score: 0.737 (+/- 0.024)
AdaBoostClassifier test Score: 0.745 (+/- 0.032)
n_iter = 100, n_features = 20
DecisionTreeClassifier Train Score: 0.979 (+/- 0.015)
DecisionTreeClassifier Test Score: 0.675 (+/- 0.040)
AdaBoostClassifier Train Score: 0.770 (+/- 0.021)
AdaBoostClassifier test Score: 0.763 (+/- 0.030)
n_iter = 100, n_features = 30
DecisionTreeClassifier Train Score: 0.996 (+/- 0.004)
DecisionTreeClassifier Test Score: 0.676 (+/- 0.032)
AdaBoostClassifier Train Score: 0.792 (+/- 0.020)
AdaBoostClassifier test Score: 0.771 (+/- 0.027)
n_iter = 100, n_features = 40
DecisionTreeClassifier Train Score: 0.999 (+/- 0.002)
DecisionTreeClassifier Test Score: 0.683 (+/- 0.041)
AdaBoostClassifier Train Score: 0.807 (+/- 0.018)
AdaBoostClassifier test Score: 0.769 (+/- 0.024)
n_iter = 100, n_features = 50
DecisionTreeClassifier Train Score: 1.000 (+/- 0.001)
DecisionTreeClassifier Test Score: 0.675 (+/- 0.034)
AdaBoostClassifier Train Score: 0.819 (+/- 0.016)
AdaBoostClassifier test Score: 0.770 (+/- 0.022)
n_iter = 100, n_features = 60
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.668 (+/- 0.038)
AdaBoostClassifier Train Score: 0.828 (+/- 0.015)
AdaBoostClassifier test Score: 0.769 (+/- 0.020)
n_iter = 100, n_features = 70
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.655 (+/- 0.041)
AdaBoostClassifier Train Score: 0.839 (+/- 0.014)
AdaBoostClassifier test Score: 0.767 (+/- 0.020)
n_iter = 100, n_features = 80
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.637 (+/- 0.042)
AdaBoostClassifier Train Score: 0.846 (+/- 0.013)
AdaBoostClassifier test Score: 0.767 (+/- 0.019)
n_iter = 100, n_features = 90
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.607 (+/- 0.034)
AdaBoostClassifier Train Score: 0.860 (+/- 0.012)
AdaBoostClassifier test Score: 0.767 (+/- 0.015)
n_iter = 100, n_features = 100
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.582 (+/- 0.016)
AdaBoostClassifier Train Score: 0.875 (+/- 0.000)
AdaBoostClassifier test Score: 0.755 (+/- 0.000)
python Experiment_AdaFlock_Pics.py  69.94s user 0.40s system 99% cpu 1:10.73 total
```

```bash
/Users/takahama/Development/ynews/src% time python Experiment_AdaFlock_Articles.py 
20161023_StdFlock_articles_Labels.csv
n_iter = 100, n_features = 10
DecisionTreeClassifier Train Score: 0.815 (+/- 0.034)
DecisionTreeClassifier Test Score: 0.546 (+/- 0.040)
AdaBoostClassifier Train Score: 0.648 (+/- 0.032)
AdaBoostClassifier test Score: 0.583 (+/- 0.041)
n_iter = 100, n_features = 20
DecisionTreeClassifier Train Score: 0.975 (+/- 0.015)
DecisionTreeClassifier Test Score: 0.546 (+/- 0.038)
AdaBoostClassifier Train Score: 0.687 (+/- 0.030)
AdaBoostClassifier test Score: 0.596 (+/- 0.034)
n_iter = 100, n_features = 30
DecisionTreeClassifier Train Score: 0.997 (+/- 0.004)
DecisionTreeClassifier Test Score: 0.558 (+/- 0.035)
AdaBoostClassifier Train Score: 0.712 (+/- 0.024)
AdaBoostClassifier test Score: 0.607 (+/- 0.033)
n_iter = 100, n_features = 40
DecisionTreeClassifier Train Score: 1.000 (+/- 0.002)
DecisionTreeClassifier Test Score: 0.559 (+/- 0.036)
AdaBoostClassifier Train Score: 0.734 (+/- 0.023)
AdaBoostClassifier test Score: 0.616 (+/- 0.032)
n_iter = 100, n_features = 50
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.562 (+/- 0.032)
AdaBoostClassifier Train Score: 0.752 (+/- 0.023)
AdaBoostClassifier test Score: 0.625 (+/- 0.033)
n_iter = 100, n_features = 60
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.562 (+/- 0.032)
AdaBoostClassifier Train Score: 0.767 (+/- 0.018)
AdaBoostClassifier test Score: 0.631 (+/- 0.028)
n_iter = 100, n_features = 70
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.567 (+/- 0.034)
AdaBoostClassifier Train Score: 0.782 (+/- 0.020)
AdaBoostClassifier test Score: 0.637 (+/- 0.026)
n_iter = 100, n_features = 80
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.570 (+/- 0.032)
AdaBoostClassifier Train Score: 0.793 (+/- 0.017)
AdaBoostClassifier test Score: 0.647 (+/- 0.024)
n_iter = 100, n_features = 90
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.575 (+/- 0.028)
AdaBoostClassifier Train Score: 0.801 (+/- 0.015)
AdaBoostClassifier test Score: 0.642 (+/- 0.019)
n_iter = 100, n_features = 100
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.583 (+/- 0.017)
AdaBoostClassifier Train Score: 0.800 (+/- 0.000)
AdaBoostClassifier test Score: 0.660 (+/- 0.000)
python Experiment_AdaFlock_Articles.py  72.00s user 0.52s system 98% cpu 1:13.26 total
```

```bash
/Users/takahama/Development/ynews/src% time python Experiment_AdaFlock_Reviews.py 
20170114_StdFlock_Labels.csv
n_iter = 100, n_features = 10
DecisionTreeClassifier Train Score: 0.825 (+/- 0.035)
DecisionTreeClassifier Test Score: 0.616 (+/- 0.053)
AdaBoostClassifier Train Score: 0.700 (+/- 0.041)
AdaBoostClassifier test Score: 0.667 (+/- 0.050)
n_iter = 100, n_features = 20
DecisionTreeClassifier Train Score: 0.981 (+/- 0.012)
DecisionTreeClassifier Test Score: 0.646 (+/- 0.045)
AdaBoostClassifier Train Score: 0.766 (+/- 0.036)
AdaBoostClassifier test Score: 0.715 (+/- 0.040)
n_iter = 100, n_features = 30
DecisionTreeClassifier Train Score: 0.998 (+/- 0.003)
DecisionTreeClassifier Test Score: 0.668 (+/- 0.040)
AdaBoostClassifier Train Score: 0.807 (+/- 0.033)
AdaBoostClassifier test Score: 0.745 (+/- 0.037)
n_iter = 100, n_features = 40
DecisionTreeClassifier Train Score: 1.000 (+/- 0.001)
DecisionTreeClassifier Test Score: 0.692 (+/- 0.036)
AdaBoostClassifier Train Score: 0.840 (+/- 0.027)
AdaBoostClassifier test Score: 0.766 (+/- 0.035)
n_iter = 100, n_features = 50
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.704 (+/- 0.035)
AdaBoostClassifier Train Score: 0.868 (+/- 0.027)
AdaBoostClassifier test Score: 0.781 (+/- 0.027)
n_iter = 100, n_features = 60
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.712 (+/- 0.035)
AdaBoostClassifier Train Score: 0.891 (+/- 0.020)
AdaBoostClassifier test Score: 0.789 (+/- 0.024)
n_iter = 100, n_features = 70
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.714 (+/- 0.033)
AdaBoostClassifier Train Score: 0.909 (+/- 0.019)
AdaBoostClassifier test Score: 0.796 (+/- 0.020)
n_iter = 100, n_features = 80
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.725 (+/- 0.028)
AdaBoostClassifier Train Score: 0.924 (+/- 0.015)
AdaBoostClassifier test Score: 0.799 (+/- 0.019)
n_iter = 100, n_features = 90
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.722 (+/- 0.022)
AdaBoostClassifier Train Score: 0.935 (+/- 0.011)
AdaBoostClassifier test Score: 0.807 (+/- 0.017)
n_iter = 100, n_features = 100
DecisionTreeClassifier Train Score: 1.000 (+/- 0.000)
DecisionTreeClassifier Test Score: 0.716 (+/- 0.021)
AdaBoostClassifier Train Score: 0.940 (+/- 0.000)
AdaBoostClassifier test Score: 0.835 (+/- 0.000)
python Experiment_AdaFlock_Reviews.py  67.34s user 0.41s system 99% cpu 1:08.15 total