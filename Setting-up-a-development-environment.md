This app was developed using dart, the flutter framework and Tensorflow (lite). <br/>
The Machine Learning project can be found [here](https://github.com/CaptainDario/DaKanji-ML). <br/>
Flutter needs to be installed. For this please follow the [guide on the official website.](https://flutter.dev/docs/get-started/install)

Now the repository of DaKanji needs to be cloned:
```
git clone https://github.com/CaptainDario/DaKanji-Mobile
```

Than all necessary packages need to be installed:

```{bash}
flutter pub get
```

Setting up the TensorFlow lite interpreter depends on the platform you want to develop for. Therefore refer to the [`tflite_flutter` package](https://github.com/am15h/tflite_flutter_plugin/wiki) for the installation.

Additionally the tflite models (and their labels) need to be copied from the Machine Learning repository.
Go to [the release page](https://github.com/CaptainDario/DaKanji-ML/releases), download the files and move them to the `dakanji\assets\`