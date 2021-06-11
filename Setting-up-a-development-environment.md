This app was developed using dart, the flutter framework and Tensorflow (lite).
Tensorflow (lite). <br/>
The Machine Learning project can be found [here](https://github.com/CaptainDario/DaKanji-ML). </br><br/>

To set up an development environment first this repository needs to be cloned:
```
git clone https://github.com/CaptainDario/DaKanji-Mobile
```

Than all necessary packages need to be installed:

```{bash}
flutter pub get
```

Now the TensorFlow lite interpreter needs to be compiled. For this refer to the [`tflite_flutter` package](https://github.com/am15h/tflite_flutter_plugin/wiki)

Additionally the tflite models need to be copied from the Machine Learning repository.
Go to [the release page](https://github.com/CaptainDario/DaKanji-ML/releases) and download the models and move them to the `dakanji\assets\`