## 概要
画像実験の簡単な機械学習手法での実験結果
ML /w off-the-shelf

## 結果
※ Flock論文中では Accuracy = 0.69 と記載

```
n_components: 5
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.55
AdaBoostClassifier Train Score: 0.92
AdaBoostClassifier Test Score: 0.545

n_components: 10
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.48
AdaBoostClassifier Train Score: 0.93
AdaBoostClassifier Test Score: 0.54

n_components: 20
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.58
AdaBoostClassifier Train Score: 0.995
AdaBoostClassifier Test Score: 0.575

n_components: 30
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.605
AdaBoostClassifier Train Score: 1.0
AdaBoostClassifier Test Score: 0.575

n_components: 40
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.555
AdaBoostClassifier Train Score: 1.0
AdaBoostClassifier Test Score: 0.63

n_components: 50
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.565
AdaBoostClassifier Train Score: 1.0
AdaBoostClassifier Test Score: 0.58

n_components: 60
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.53
AdaBoostClassifier Train Score: 1.0
AdaBoostClassifier Test Score: 0.56

n_components: 70
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.49
AdaBoostClassifier Train Score: 1.0
AdaBoostClassifier Test Score: 0.56

n_components: 80
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.515
AdaBoostClassifier Train Score: 1.0
*AdaBoostClassifier Test Score: 0.65*

n_components: 90
DecisionTreeClassifier Train Score: 1.0
DecisionTreeClassifier Test Score: 0.54
AdaBoostClassifier Train Score: 1.0
AdaBoostClassifier Test Score: 0.585
```