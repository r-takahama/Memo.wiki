## 概要
scikit-learn の AdaBoost 読んだメモ

## 内容
- https://github.com/scikit-learn/scikit-learn/blob/master/sklearn/ensemble/weight_boosting.py
- AdaBoostClassifier では `fit` を呼んで学習してる
- `fit` は AdaBoostClassifier の継承元である BaseWeightBoosting のものが使われてる
- が、BaseWeightBoosting の `fit` でが各弱学習器の学習ループで `_Boost` を呼んでおり、`_Boost` は継承先クラスで override される前提なので、結局 AdaBoostClassifier の `_Boost` で学習が回ってる
- 見た感じ **全ての学習データを使って学習し、全ての学習データを使って予測、重みの更新を行う** という処理をしてるということで間違いなさそう